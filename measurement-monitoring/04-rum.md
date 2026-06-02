# RUM 구축 — web-vitals + sendBeacon, 분포 집계, 차원 분할

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 자체 RUM을 구축할 때 web-vitals + `sendBeacon`이 표준 조합인 이유는?
- p75 하나만 봐도 되는가 — p50/p90/p95는 언제 봐야 하는가?
- 차원 분할(페이지/디바이스/지역/연결)이 평균값보다 유용한 이유는?
- 100% 샘플링은 왜 부담스럽지 않은가, 언제 샘플링이 필요한가?
- SaaS RUM(Datadog, Sentry, SpeedCurve)과 자체 구축의 트레이드오프는?

---

## 🔍 왜 이게 존재하는가

### 문제: Lab과 CrUX만으로는 부족하다

```
Lab(Lighthouse)의 한계:
  - INP 측정 불가
  - 단일 환경 1회
  - 사전 검증에는 좋지만 사후 임팩트 측정 어려움
  - 자기 사이트의 실제 사용자 분포를 모름

CrUX의 한계:
  - 28일 rolling → 변경 효과 희석
  - Chrome만, 동기화 사용자만 (부분 표본)
  - 임계 트래픽 미만이면 데이터 누락 (신규 페이지)
  - 차원 분할 제한적 (form_factor / country 정도)
  - 실시간 X (월 단위 업데이트)

자체 RUM이 채우는 공백:
  ✓ 100% 사용자 (Safari/Firefox 포함)
  ✓ 실시간 (배포 직후 1시간 내 확인)
  ✓ 자유로운 차원 분할 (user segment, A/B test bucket, ...)
  ✓ 커스텀 메트릭 (route transition, search latency 등)
  ✓ Attribution 데이터 (어떤 element가 원인인지)
```

### RUM(Real User Monitoring)의 데이터 흐름

```
[사용자 브라우저]
   ↓ web-vitals + custom metrics 수집
   ↓ sendBeacon으로 백엔드 전송
[수집 endpoint] (가벼운 HTTP receiver)
   ↓ 메시지 큐 (Kafka, SQS 등)
[집계 백엔드] (분포 계산, percentile)
   ↓
[저장소] (시계열 DB, ClickHouse, BigQuery)
   ↓
[대시보드] (Grafana, Looker, 자체 UI)
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 평균값(mean)으로 성능 추적

```javascript
// ❌ "평균 LCP = 2.1s, 좋아 보임"
//
// 실제 분포가:
//   p10: 0.8s   (빠른 디바이스/네트워크 사용자)
//   p50: 1.5s
//   p75: 2.4s
//   p90: 4.8s
//   p95: 8.2s   ← 5%는 8초+ 기다림!
//   mean: 2.1s  (긴 꼬리에 끌려가지만 여전히 "괜찮아 보임")
//
// 평균은 outlier에 휘둘리지만 percentile은 "X% 사용자 경험" 직관적
// CWV 표준이 p75인 이유: "75%가 이 값 이하 경험" = 사용자 다수의 경험
```

### Before: fetch/XHR로 RUM 데이터 전송

```javascript
// ❌ 일반 fetch — 페이지 unload 시 손실
window.addEventListener('beforeunload', () => {
  fetch('/rum', { method: 'POST', body: JSON.stringify(metric) });
  // 브라우저: "곧 페이지 닫을 거 같은데 이 요청 취소할게"
  // → 데이터 손실
});

// ✅ sendBeacon — unload 안전 전송
window.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    navigator.sendBeacon('/rum', JSON.stringify(metric));
    // 브라우저: 백그라운드에서 보장된 전송 (페이지 닫혀도 진행)
  }
});

// 또한 visibilitychange가 beforeunload보다 안정적
// (모바일에서 beforeunload는 종종 발화 안 함)
```

### Before: 모든 페이지뷰를 단일 메트릭으로 집계

```javascript
// ❌ "사이트 전체 LCP p75 = 3.2s"
//
// 페이지별로 보면:
//   /            (메인)        p75 1.4s  → 좋음
//   /product/:id (상품 상세)  p75 5.8s  ← 문제!
//   /search                   p75 2.1s
//   /cart                     p75 1.9s
//
// 전체 평균은 트래픽 가중치 때문에 의미가 흐려짐.
// 페이지별로 봐야 어디를 고쳐야 할지 보임.
```

---

## ✨ 올바른 이해와 사용

### After: 표준 RUM 클라이언트

```html
<!-- HTML <head>에 가능한 한 일찍 -->
<script type="module">
  import { onLCP, onINP, onCLS, onFCP, onTTFB }
    from 'https://unpkg.com/web-vitals@4.2.4?module';

  const queue = [];

  function send() {
    if (queue.length === 0) return;
    const body = JSON.stringify({
      url: location.pathname,
      referrer: document.referrer,
      timestamp: Date.now(),

      // 디바이스/네트워크 차원
      ua: navigator.userAgent,
      deviceMemory: navigator.deviceMemory,
      hardwareConcurrency: navigator.hardwareConcurrency,
      connection: navigator.connection ? {
        effectiveType: navigator.connection.effectiveType,
        downlink: navigator.connection.downlink,
        rtt: navigator.connection.rtt,
        saveData: navigator.connection.saveData,
      } : null,

      // viewport
      viewportWidth: window.innerWidth,
      viewportHeight: window.innerHeight,
      dpr: window.devicePixelRatio,

      metrics: queue.splice(0),
    });

    // sendBeacon (unload 안전), 실패 시 fetch fallback
    const ok = navigator.sendBeacon('/rum', body);
    if (!ok) {
      fetch('/rum', { method: 'POST', body, keepalive: true })
        .catch(() => {});
    }
  }

  const collect = (metric) => {
    queue.push({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      delta: metric.delta,
      id: metric.id,
      navigationType: metric.navigationType,
      // attribution
      attribution: metric.attribution
        ? extractAttribution(metric.name, metric.attribution)
        : undefined,
    });
  };

  function extractAttribution(name, attr) {
    if (name === 'LCP') {
      return {
        element: attr.element,
        url: attr.url,
        loadTime: attr.lcpResourceEntry?.responseEnd,
        renderDelay: attr.renderDelay,
      };
    }
    if (name === 'CLS') {
      return {
        largestShiftTarget: attr.largestShiftTarget,
        largestShiftValue: attr.largestShiftValue,
        loadState: attr.loadState,
      };
    }
    if (name === 'INP') {
      return {
        eventTarget: attr.interactionTarget,
        eventType: attr.interactionType,
        inputDelay: attr.inputDelay,
        processingDuration: attr.processingDuration,
        presentationDelay: attr.presentationDelay,
        loadState: attr.loadState,
      };
    }
    return undefined;
  }

  onLCP(collect, { reportAllChanges: false });
  onINP(collect, { reportAllChanges: false });
  onCLS(collect, { reportAllChanges: false });
  onFCP(collect);
  onTTFB(collect);

  // 페이지 hidden 시 flush
  addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'hidden') send();
  });
  addEventListener('pagehide', send);
</script>
```

### After: 백엔드 수집 (Node 예시)

```javascript
// Node.js 수신 endpoint (간단 버전)
import http from 'node:http';
import { Kafka } from 'kafkajs';

const producer = new Kafka({ brokers: ['kafka:9092'] })
  .producer();
await producer.connect();

const server = http.createServer(async (req, res) => {
  if (req.url !== '/rum' || req.method !== 'POST') {
    res.writeHead(404); res.end();
    return;
  }
  // sendBeacon는 보통 Content-Type: text/plain 으로 옴
  let body = '';
  req.on('data', chunk => body += chunk);
  req.on('end', async () => {
    try {
      const payload = JSON.parse(body);
      // IP -> country 변환 (geoip)
      payload.country = lookupCountry(req.headers['x-forwarded-for']);
      await producer.send({
        topic: 'rum-events',
        messages: [{ value: JSON.stringify(payload) }],
      });
      res.writeHead(204);
    } catch (e) {
      res.writeHead(400);
    }
    res.end();
  });
});

server.listen(8080);
```

### After: 분포 집계 + 차원 분할 (ClickHouse 예시)

```sql
-- 시계열 테이블
CREATE TABLE rum_events (
  ts          DateTime,
  url         String,
  metric      String,         -- 'LCP' / 'INP' / 'CLS' / ...
  value       Float64,

  -- 차원
  country     LowCardinality(String),
  device_type LowCardinality(String),  -- mobile / tablet / desktop
  connection  LowCardinality(String),  -- 4g / 3g / 2g / slow-2g
  device_memory UInt8,
  browser     LowCardinality(String),

  -- attribution
  lcp_element String,
  inp_target  String,
  cls_target  String
) ENGINE = MergeTree()
ORDER BY (url, metric, ts);

-- 페이지별 p75 (마지막 24시간, LCP)
SELECT
  url,
  quantile(0.75)(value)  AS p75,
  quantile(0.50)(value)  AS p50,
  quantile(0.95)(value)  AS p95,
  count()                AS samples
FROM rum_events
WHERE metric = 'LCP'
  AND ts > now() - INTERVAL 1 DAY
GROUP BY url
HAVING samples > 100         -- 통계적 의미
ORDER BY p75 DESC
LIMIT 20;

-- 차원 분할: 페이지 × 연결 타입
SELECT
  url,
  connection,
  quantile(0.75)(value) AS p75,
  count() AS samples
FROM rum_events
WHERE metric = 'LCP'
  AND url = '/product/123'
  AND ts > now() - INTERVAL 1 DAY
GROUP BY url, connection
ORDER BY p75 DESC;
-- 결과 예:
-- /product/123 | 4g       | 1.8s | 5400
-- /product/123 | 3g       | 4.2s | 1200
-- /product/123 | slow-2g  | 9.8s |  340
```

---

## 🔬 내부 동작 원리

### 1. sendBeacon — 비동기 안전 전송

```javascript
// sendBeacon 특징:
//   - 비동기 POST 큐에 요청 등록 후 즉시 true 반환
//   - 페이지 unload/hidden 후에도 브라우저가 백그라운드에서 전송 보장
//   - body 크기 제한: 64KB (브라우저별)
//   - Content-Type: application/x-www-form-urlencoded 또는 BLOB type
//
// 한계:
//   - HTTP method는 POST 고정
//   - 응답 확인 불가 (fire-and-forget)
//   - body 크기 초과 시 false 반환 → fallback 필요

const ok = navigator.sendBeacon(url, body);
if (!ok) {
  // body가 너무 크거나 큐가 가득 참
  fetch(url, { method: 'POST', body, keepalive: true });
  // keepalive: true → fetch도 unload 후 진행 (단 단일 출처당 64KB 제한)
}
```

### 2. percentile 계산 — 정확 vs 근사

```
정확 percentile:
  데이터를 메모리에 모두 정렬 → index 추출
  공간: O(n), 시간: O(n log n)
  → 트래픽 큰 사이트는 부담

근사 percentile:
  HyperLogLog, T-Digest, GK sketch
  공간: O(log n) ~ O(1)
  → ClickHouse: quantile() 기본 sketch 기반 근사
  → 정확도 99% 수준, 매우 큰 데이터에 적합

CrUX는 histogram 기반:
  메트릭 값을 정해진 bucket에 매핑 (예: LCP 100ms 단위)
  bucket count만 저장 → percentile은 누적 비율로 계산
```

### 3. 샘플링 전략

```javascript
// 100% 샘플링:
//   - CWV는 페이지뷰당 ~수 KB 보고 → 비용 적음
//   - 통계적 신뢰 100% 보장
//   - 대부분 사이트에서 권장 (월 1000만 PV 이하)

// 트래픽 매우 큰 사이트 (월 1억+ PV):
//   - 비용 부담 (저장/전송)
//   - 10% 또는 1% 샘플링 가능
//
// 단순 sampling:
if (Math.random() < 0.1) {
  // 10%만 수집
}
//
// 페이지뷰 단위 결정적 sampling (같은 PV는 일관된 결정):
const sessionId = getSessionId();
const hash = simpleHash(sessionId) % 100;
if (hash < 10) {
  // 10%만 수집, 같은 세션은 항상 같은 결정
}

// 페이지/사용자 segment별 sampling:
//   - 핵심 페이지(상품 상세)는 100%
//   - 부수 페이지(이용약관)는 1%
//   - VIP 사용자는 100%
//   - 익명 사용자는 5%
```

### 4. 메트릭별 보고 빈도

```javascript
// onLCP, onCLS, onINP는 누적/업데이트 메트릭
//
// reportAllChanges: false (기본, 권장)
//   - 최종값 1회만 보고 (pagehide/visibilitychange 시점)
//   - 백엔드 부하 적음, 분석 단순
//
// reportAllChanges: true
//   - 값이 변할 때마다 보고 (LCP candidate 바뀔 때마다 등)
//   - 디버깅에 유용, 일반 RUM에는 과함

onLCP(metric => {
  // 기본: pagehide 시 최종 LCP만 호출
}, { reportAllChanges: false });
```

### 5. attribution 데이터 활용

```javascript
// web-vitals/attribution은 "원인"을 추적
import { onLCP } from 'web-vitals/attribution';

onLCP(metric => {
  // metric.attribution.element  ← LCP element CSS selector
  // metric.attribution.url      ← LCP가 이미지면 URL
  // metric.attribution.timeToFirstByte
  // metric.attribution.resourceLoadDelay
  // metric.attribution.resourceLoadDuration
  // metric.attribution.elementRenderDelay
  //
  // → "내 LCP가 4초인데 그 중 3초가 elementRenderDelay다"
  //   → JS가 메인 스레드를 막고 있다는 진단

  send({
    name: 'LCP',
    value: metric.value,
    element: metric.attribution.element,
    ttfb: metric.attribution.timeToFirstByte,
    loadDelay: metric.attribution.resourceLoadDelay,
    loadDuration: metric.attribution.resourceLoadDuration,
    renderDelay: metric.attribution.elementRenderDelay,
  });
});
```

---

## 💻 실험으로 확인하기

### 실험 1: 자체 RUM 최소 구현

```javascript
// 클라이언트 (HTML <head>)
<script type="module">
  import { onLCP, onINP, onCLS } from 'https://unpkg.com/web-vitals@4?module';
  const send = (m) => navigator.sendBeacon('/rum',
    JSON.stringify({ name: m.name, value: m.value, url: location.pathname })
  );
  onLCP(send); onINP(send); onCLS(send);
</script>

// 서버 (Express + 메모리 저장)
import express from 'express';
const app = express();
app.use(express.text({ type: '*/*' }));
const samples = [];
app.post('/rum', (req, res) => {
  try { samples.push(JSON.parse(req.body)); } catch (_) {}
  res.sendStatus(204);
});
app.get('/stats/:metric', (req, res) => {
  const filtered = samples
    .filter(s => s.name === req.params.metric)
    .map(s => s.value)
    .sort((a, b) => a - b);
  const p = (q) => filtered[Math.floor(filtered.length * q)] ?? null;
  res.json({
    samples: filtered.length,
    p50: p(0.50), p75: p(0.75), p90: p(0.90), p95: p(0.95),
  });
});
app.listen(3000);
```

### 실험 2: 차원 분할로 원인 찾기

```sql
-- 1주일 데이터, /product/* 페이지 LCP

-- 차원 0: 전체
SELECT quantile(0.75)(value) FROM rum_events
WHERE metric='LCP' AND url LIKE '/product/%';
-- p75 = 4.2s

-- 차원 1: 디바이스 타입
SELECT device_type, quantile(0.75)(value), count()
FROM rum_events WHERE metric='LCP' AND url LIKE '/product/%'
GROUP BY device_type;
-- desktop  | 1.6s | 12,400
-- tablet   | 2.4s |  1,800
-- mobile   | 5.1s | 34,200  ← 모바일이 문제

-- 차원 2: 모바일 × 연결 타입
SELECT connection, quantile(0.75)(value), count()
FROM rum_events
WHERE metric='LCP' AND url LIKE '/product/%' AND device_type='mobile'
GROUP BY connection;
-- 4g      | 3.2s | 28,000
-- 3g      | 7.8s |  5,400
-- slow-2g | 14.2s |   800

-- 차원 3: 4G 모바일 × deviceMemory
SELECT device_memory, quantile(0.75)(value), count()
FROM rum_events
WHERE metric='LCP' AND url LIKE '/product/%'
  AND device_type='mobile' AND connection='4g'
GROUP BY device_memory;
-- 8GB | 1.8s | 8,200
-- 4GB | 3.0s | 12,000
-- 2GB | 5.4s | 5,800  ← 저사양 디바이스 문제

-- 결론: 4G 모바일 + 저사양 → JS 파싱/실행이 느림
-- 조치: lite 번들 분리, scheduler.yield, lazy hydration
```

### 실험 3: A/B 테스트와 RUM 결합

```javascript
// 페이지에 A/B bucket 정보 추가
const bucket = getABBucket('lcp-optimization-v2');
window.__experiment_bucket = bucket;

onLCP(metric => {
  navigator.sendBeacon('/rum', JSON.stringify({
    name: 'LCP', value: metric.value,
    experiment: 'lcp-optimization-v2',
    bucket,
  }));
});

// 분석
SELECT bucket, quantile(0.75)(value), count()
FROM rum_events
WHERE experiment='lcp-optimization-v2'
GROUP BY bucket;
-- control   | 3.8s | 50,400
-- variant_a | 2.4s | 50,800  ← 37% 개선
```

---

## 📊 before/after 정량 비교

### Case: SaaS RUM에서 자체 RUM으로 이전

```
SaaS(가격 사례):
  월 PV 1000만 × $0.005 = $50,000/월
  → 100% 샘플링 부담스러워 10% 샘플링 → 통계 신뢰 저하
  + 데이터 보관 90일 제한
  + 차원 분할 제한 (custom dim 5개까지)
  + raw 데이터 export 비싸거나 불가

자체 RUM (ClickHouse 클러스터):
  수집 endpoint:    EC2 t3.medium × 2 = ~$60/월
  Kafka 클러스터:    ~$200/월
  ClickHouse 노드 × 3: ~$600/월
  대시보드(Grafana):  $0
  ─────────────────────────────────────
  총: ~$860/월 + 운영 인력 시간
  → 100% 샘플링 가능, 무제한 보관, 자유로운 차원

트레이드오프:
  비용:      SaaS 비싸지만 운영 인력 0
  유연성:    자체 RUM 압승
  안정성:    SaaS 검증된 인프라
  → 트래픽 작거나 인력 적으면 SaaS, 크면 자체 ROI 빠름
```

### Case: 평균 vs percentile 차이 사례

```
평균만 보던 시점:
  "사이트 평균 LCP 2.4s, 문제 없음"

percentile 도입 후:
  p50: 1.6s
  p75: 2.8s   ← 임계 초과
  p90: 5.2s
  p95: 8.4s

  분석: 25% 사용자가 임계 초과
  → 차원 분할로 "이 25%가 누구인가" 확인
  → 모바일 × 3G × 저사양 segment 발견
  → 해당 segment 최적화

  6개월 후:
  p50: 1.5s (변화 적음)
  p75: 2.2s  ← 임계 만족
  p90: 3.4s
  p95: 5.8s

  평균은 2.4 → 2.0 (17% 개선)
  p75는 2.8 → 2.2 (21% 개선)
  p95는 8.4 → 5.8 (31% 개선) — 가장 큰 변화

  → "꼬리"를 개선한 것이 사용자 다수에게 실제 임팩트
```

---

## 🤔 트레이드오프

```
자체 RUM 구축:
  ✅ 100% 샘플링, 무제한 차원
  ✅ 원시 데이터 소유 (장기 분석)
  ✅ 자체 비즈니스 메트릭 연결 쉬움
  ❌ 인프라 운영 인력 필요
  ❌ 데이터 신뢰성/장애 대응 직접
  → 트래픽 큰 사이트, 데이터팀 있는 조직

SaaS RUM (Datadog/Sentry/SpeedCurve/New Relic):
  ✅ 즉시 시작 (인프라 0)
  ✅ 검증된 SDK + 대시보드
  ✅ 알림/이상감지 기본 제공
  ❌ 비용 PV에 비례
  ❌ 데이터 보관 제한
  ❌ 커스텀 분석 한계
  → 트래픽 작거나 빠른 시작이 필요

샘플링 100%:
  ✅ 통계 정확
  ✅ 분포 꼬리(p95+) 보임
  ❌ 트래픽 매우 크면 비용
  → 1억 PV/월 이하면 100% 권장

샘플링 1~10%:
  ✅ 비용 절감
  ❌ 저트래픽 페이지/segment 통계 부정확
  ❌ outlier(드물지만 큰 문제) 놓침
  → 부득이한 경우만, 핵심 segment는 항상 100%

attribution 데이터 수집:
  ✅ 원인 진단 강력 (어떤 element, 어떤 script)
  ❌ payload 크기 증가, PII 위험
  → 핵심 메트릭(LCP/INP/CLS)만 attribution, 가능하면 selector를 일반화
```

---

## 📌 핵심 정리

```
RUM 클라이언트
  web-vitals 라이브러리 (~3KB, CWV 정확 구현)
  navigator.sendBeacon (unload 안전 전송)
  visibilitychange/pagehide 시점 flush
  attribution 데이터로 원인 정보 포함

수집/저장 백엔드
  경량 수집 endpoint → 메시지 큐 → 시계열 DB
  ClickHouse/BigQuery/Druid가 percentile 집계에 적합
  100% 샘플링 권장 (대부분 사이트)

분석 차원
  필수: url, metric, country, device_type, connection
  유용: device_memory, browser, viewport, ab_bucket
  attribution: lcp_element, inp_target, cls_target
  → "누가 얼마나 느린가"를 답해야 진짜 분석

percentile
  p50: 중간 사용자 경험 (그래프 위치)
  p75: CWV 표준, "75%가 이 값 이하"
  p90: 다수가 경험하는 worst (집중 대상)
  p95: 분포 꼬리 (큰 문제 신호)
  평균(mean)은 outlier에 휘둘림 — 권장 X

도구 선택
  SaaS: Datadog RUM, Sentry, SpeedCurve, New Relic Browser, Calibre
  자체: web-vitals + 자체 backend + ClickHouse + Grafana
  하이브리드: SaaS로 시작 → 트래픽 증가 후 자체 이전
```

---

## 🤔 생각해볼 문제

**Q1.** `navigator.sendBeacon`가 false를 반환했다. 어떤 원인이 가능하며 fallback은 어떻게 짜야 하는가?

**Q2.** 평균 LCP는 1주일 전 1.8s에서 오늘 2.4s로 33% 나빠졌다. 그러나 p75는 2.6s에서 2.5s로 약간 좋아졌다. 무슨 일이 일어났을 가능성이 있는가?

**Q3.** 자체 RUM의 sample 수가 페이지마다 다르다(/main은 일 100,000, /support/contact는 일 50). 통계적으로 신뢰할 수 있는 최소 sample 수는 얼마이며, sample이 적은 페이지는 어떻게 다뤄야 하는가?

> 💡 **해설**
>
> **Q1.** sendBeacon이 false를 반환하는 원인: (a) body 크기가 브라우저 제한(보통 64KB) 초과, (b) 동일 사용자가 단시간에 너무 많은 beacon 요청 (Chrome에서 origin당 최대 누적 64KB 제한), (c) CSP나 권한 정책으로 endpoint 차단, (d) 브라우저 버그/구현 차이. fallback: `fetch(url, { method: 'POST', body, keepalive: true })`로 재시도. keepalive 옵션은 sendBeacon과 같이 unload 후에도 진행 가능하게 한다(단 같은 64KB 제한 공유). 또한 body가 너무 클 가능성이 있으면 사전 분할(메트릭별 개별 전송) 또는 압축(gzip via Content-Encoding 헤더, 단 sendBeacon은 헤더 제어 불가하므로 body 자체 압축). 최종 fallback으로 `localStorage`에 저장 후 다음 페이지 로드 시 재시도 큐 처리. 일반 fetch(no keepalive)는 unload 시 취소되므로 마지막 선택지.
>
> **Q2.** 평균과 p75가 반대 방향으로 움직이는 것은 분포의 형태가 변한 신호다. 가능한 시나리오: (1) **꼬리가 더 길어졌다** — 새로운 outlier(매우 느린 사용자) 발생. 예: 새 지역에서 트래픽 유입(인도네시아 광고 캠페인) → 일부 사용자 LCP 10초+ → 평균을 끌어올림. p75는 여전히 빠른 75% 영역 안. (2) **빠른 사용자 비율 감소** — 평균 사용자의 segment 변화. 예: 평소 데스크톱 60%였는데 캠페인으로 모바일 80%로 변함. 모바일 평균은 더 느려서 평균 LCP 증가, 그러나 p75는 모바일 75% 위치(약간 더 빠른 모바일 사용자)에 있어 변화 작거나 개선될 수도. (3) **A/B 테스트 일부 노출** — variant가 일부 사용자에게 매우 큰 영향(나쁜 쪽) 주면 outlier 증가. 조치: 분포를 히스토그램으로 시각화, p90/p95/p99도 함께 본다. country/device/connection 차원으로 segment 변화 확인. 평균 단일 지표는 신호로 적합하지 않으며 percentile + segment 분할이 필수.
>
> **Q3.** 통계적으로 percentile 계산의 신뢰는 sample 수와 percentile에 모두 의존한다. 대략의 가이드: p50은 30~100 sample이면 ±10% 정확, p75는 100~300 sample, p95는 500~1000 sample, p99는 수천 sample 필요. 신뢰구간(bootstrap)으로 정확 계산 가능. /support/contact 일 50 sample: p75 추정의 신뢰구간이 매우 넓음(±30% 이상). 처리 방안: (1) 윈도우 확장 — 일별 대신 주별/월별 집계로 sample 수 증가. (2) 페이지 그룹화 — `/support/*`로 묶어 합산 분석. (3) 메인 페이지와 별도 SLO — 저트래픽 페이지는 평균이나 percentile 대신 "임계 초과 비율"(예: LCP>2.5s 비율)로 추적. (4) 정기 합성 모니터링 추가 — 트래픽 적으면 Lighthouse CI나 WebPageTest 정기 측정으로 보완. 통계 신뢰 부족 시 noise를 trend로 오해하지 않도록 신뢰구간 표시 + 변화량이 신뢰구간보다 클 때만 알람.

---

<div align="center">

**[⬅️ Performance API](./03-performance-api.md)** | **[WebPageTest ➡️](./05-webpagetest.md)**

</div>
