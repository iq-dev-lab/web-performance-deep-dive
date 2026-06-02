# Lab vs Field — 통제된 측정과 실사용자 측정의 본질적 차이

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Lab data(합성 측정, synthetic)와 Field data(실사용자 측정, RUM)는 왜 항상 다른가?
- Lighthouse가 측정한 LCP 1.8s와 CrUX의 p75 LCP 4.2s 중 어느 쪽을 믿어야 하는가?
- Lab에서 INP를 정확히 측정할 수 없는 근본적 이유는?
- Lab Good + Field Poor 조합이 나오면 어디부터 의심해야 하는가?
- 두 측정 방식은 경쟁 관계가 아니라 역할이 다르다 — 각각 언제 쓰는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 단일 측정값은 사용자 경험을 대표할 수 없다

```javascript
// "우리 사이트 LCP는 1.5초입니다" 라는 주장을 검증해보자.

// 측정 1: 개발자 노트북, 광케이블, Chrome DevTools Lighthouse
//   → LCP 1.2s (Good)

// 측정 2: 미국 Virginia 서버에서 WebPageTest, Moto G4 + Slow 4G
//   → LCP 3.4s (Needs Improvement)

// 측정 3: CrUX(Chrome User Experience Report) 실사용자 28일 데이터
//   → LCP p75 = 4.8s (Poor)
//   → LCP p50 = 2.1s, p90 = 7.3s, p95 = 12.4s

// 같은 사이트, 같은 페이지, 같은 날짜 — 결과가 4배 차이
```

```
세 측정값이 모두 "사실"이다 — 단지 다른 환경을 측정했을 뿐.

  Lab 1.2s = 빠른 네트워크 + 강력한 CPU + 1회 시행 (best case)
  Lab 3.4s = 통제된 모바일/저속망 시뮬레이션 (representative)
  Field p75 = 진짜 사용자 중 75%가 경험한 값 (truth)

"무엇을 믿어야 하는가"는 잘못된 질문이다.
올바른 질문은 "각 측정값이 무엇을 의미하는가"이다.
```

### Lab과 Field의 본질적 차이

| 축 | Lab (Synthetic) | Field (RUM/CrUX) |
|---|---|---|
| **환경** | 통제됨 (고정 device/network) | 실사용자 분포 (모든 디바이스/지역) |
| **시행 횟수** | 보통 1~9회 | 수천~수백만 페이지뷰 |
| **결과 형태** | 단일 값(또는 median) | 분포 (p50/p75/p90/p95) |
| **INP** | 측정 불가 (TBT로 추정) | 실제 측정 가능 |
| **CLS** | 페이지 로드 동안만 | 페이지 전체 생애 동안 |
| **재현성** | 높음 (CI에 통합 가능) | 낮음 (사용자별 다름) |
| **변경 사전 검증** | 가능 (PR에서 회귀 감지) | 불가능 (배포 후에만 측정) |
| **변경 사후 영향 측정** | 제한적 | 가능 (실제 임팩트) |
| **무엇을 진단** | "왜 느린가" (root cause) | "누가 얼마나 느린가" (impact) |

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "Lighthouse 95점이니 우리는 빠르다"

```javascript
// ❌ Lighthouse Lab 점수만으로 성능 판단
//
// Lighthouse 결과:
//   Performance Score: 95
//   LCP: 1.4s (Good)
//   CLS: 0.05 (Good)
//   TBT: 120ms (Good)
//
// 실제 사용자(CrUX p75):
//   LCP: 4.8s (Poor)
//   CLS: 0.28 (Poor)
//   INP: 380ms (Poor)
//
// Lab은 통제된 환경 1회 시행. 실사용자는 다양한 환경 + 다양한 패턴.
// 95점은 "이 측정 환경에서 잘 나왔다"는 뜻이지 "사용자가 빠르다 느낀다"는 뜻이 아님.
```

### Before: CrUX 데이터가 나쁘면 코드를 의심한다 — 환경 차이를 무시

```javascript
// ❌ CrUX LCP가 나쁨 → "내가 잘못 짰나" 코드부터 본다.
//
// 가능한 원인은 코드 외에도 많음:
//   - 사용자 중 60%가 한국이 아닌 동남아 (RTT 250ms+)
//   - 모바일 사용자 비율 80% (CPU 4x 느림)
//   - 3G/Slow 4G 비율이 통계상 무시 못 함
//   - 광고/추적 스크립트(3rd party)가 LCP를 늦춤 (개발자 코드 아님)
//
// 코드 최적화 전에 "누가 사용자인가"를 먼저 본다.
// CrUX에는 form_factor(PHONE/DESKTOP/TABLET) 차원 분할 가능.
```

### Before: Lab과 Field가 다르면 둘 중 하나가 "버그"다

```javascript
// ❌ 두 값이 다른 것 자체를 문제로 본다.
//
// ✅ 둘이 다른 것은 정상. 둘이 같으면 오히려 의심해야 한다.
//   - Lab 환경이 사용자 분포 중앙값에 가까우면 두 값이 비슷
//   - Lab이 매우 빠른 환경이면 Lab << Field p75
//   - Lab이 매우 느린 환경(Slow 4G)이면 Lab ≈ Field p95
//
// 의미 있는 비교는: 분포의 어느 percentile에 Lab 값이 위치하는가.
```

---

## ✨ 올바른 이해와 사용

### After: 진단(Lab) → 검증(Field) 워크플로

```
1. Field로 "문제 발견"
   CrUX/RUM에서 어떤 페이지/디바이스/지역이 p75 임계 초과인가?
   → 우선순위 선정 (트래픽 × 나쁨 정도)

2. Lab으로 "원인 진단"
   해당 페이지를 Lighthouse/WebPageTest로 측정 (Moto G4 + Slow 4G)
   → waterfall, long task, opportunities로 root cause 찾기

3. Lab으로 "수정 검증"
   수정 후 Lab 재측정 → 회귀 없음 확인
   CI에 Lighthouse CI 추가 → PR에서 자동 검증

4. Field로 "임팩트 측정"
   배포 후 1~4주 모니터링
   CrUX/RUM p75가 실제로 개선되었는가?
   → 개선되었으면 종료, 안 되었으면 1로 돌아가서 다른 원인 탐색
```

### After: Lab/Field 진단 매트릭스

```
                    │ Lab Good          │ Lab Poor
────────────────────┼───────────────────┼──────────────────────
Field Good          │ ✅ 정상            │ ⚠️ Lab throttling 과함
                    │                   │ (실사용자보다 가혹한 환경)
────────────────────┼───────────────────┼──────────────────────
Field Poor          │ ⚠️ Lab 환경이      │ 🚨 명백한 문제
                    │ 너무 후함         │ 즉시 수정
                    │ (실사용자가 더    │ Lab에서 재현 가능
                    │ 가혹한 환경)      │ → 진단 쉬움
                    │ Lab을 더 느린     │
                    │ device로 재설정   │
```

### After: 메트릭별 Lab/Field 신뢰도

```
LCP:
  Lab = 정확 (page load 동안의 최대 paint)
  Field = 정확 (실측)
  → 둘 다 신뢰 가능, 단지 환경 차이만 보정

CLS:
  Lab = 페이지 로드 동안만 (부분적)
  Field = 페이지 전체 생애 (정확)
  → Field 우선. Lab은 초기 CLS만 잡음.

INP (Interaction to Next Paint):
  Lab = 측정 불가능 (실제 클릭이 없음)
       → TBT(Total Blocking Time)로 대체 측정
       → TBT가 좋아도 INP가 나쁠 수 있음 (long task 위치/시점 차이)
  Field = 정확 (실사용자 인터랙션 측정)
  → INP는 Field 절대 우선

FCP:
  Lab = 정확
  Field = 정확
  → 둘 다 신뢰

TTFB:
  Lab = 측정 위치(서버) 영향 큼 — 미국 서버에서 한국 사이트 측정 시 왜곡
  Field = 사용자 위치별 분포가 진실
  → 위치별 분할이 핵심
```

---

## 🔬 내부 동작 원리

### 1. Lighthouse Lab 측정 — Simulated Throttling

```javascript
// Lighthouse는 기본적으로 "simulated throttling" 사용
//
// 동작 원리:
//   1. 페이지를 빠른 환경에서 1번 로드 (실제 네트워크/CPU 그대로)
//   2. 모든 네트워크 요청의 timing, 모든 task의 CPU 시간 수집
//   3. Lantern이라는 시뮬레이터에 데이터 입력
//   4. "이 데이터를 Slow 4G + 4x CPU throttle로 다시 계산하면?" 시뮬레이션
//   5. 시뮬레이션 결과로 LCP/FCP/TBT 계산

// 장점:
//   - 빠름 (실제로 throttle 안 함, 측정 1회)
//   - 결과가 안정적 (실제 네트워크 변동 영향 없음)
// 단점:
//   - 시뮬레이션이라 실제와 다를 수 있음
//   - 일부 동적 동작(예: lazy-load 트리거)은 시뮬레이션과 어긋남

// 대안: devtools throttling
// chrome --throttling-method=devtools
//   → 실제로 CDP로 네트워크/CPU throttle
//   → 더 현실적이지만 측정마다 편차 큼
```

### 2. CrUX(Chrome User Experience Report) — Field 데이터의 출처

```javascript
// CrUX 데이터 수집 과정:
//
//   1. Chrome 사용자 중 동기화 켠 사용자에서 데이터 수집
//      (전체 Chrome 사용자의 일부, 익명화)
//   2. 사용자 동의 정책에 따라 navigation/CWV 메트릭 보고
//   3. 28일 rolling window로 집계
//   4. origin/URL/country/device 단위 p75 공개
//
// 접근 방법:
//   - PageSpeed Insights (브라우저)
//   - CrUX API (programmatic)
//   - CrUX BigQuery (raw 분포)
//   - Search Console (자기 사이트만)

// CrUX API 예시
const url = 'https://chromeuxreport.googleapis.com/v1/records:queryRecord';
const body = {
  origin: 'https://example.com',
  formFactor: 'PHONE',  // PHONE / DESKTOP / TABLET / ALL
  metrics: ['largest_contentful_paint', 'interaction_to_next_paint', 'cumulative_layout_shift']
};

const res = await fetch(`${url}?key=${API_KEY}`, {
  method: 'POST',
  body: JSON.stringify(body)
});
const data = await res.json();
// data.record.metrics.largest_contentful_paint.percentiles.p75
// data.record.metrics.largest_contentful_paint.histogram  ← 분포!
```

### 3. CrUX 데이터의 한계

```
임계: 충분한 트래픽이 있어야 함
  → 한 페이지/origin에 충분한 샘플 없으면 데이터 누락
  → 신규 페이지/저트래픽 사이트는 CrUX 못 씀 → 자체 RUM 필요

28일 윈도우:
  → 변경 효과가 28일 평균에 희석됨
  → 첫 1주 효과는 1/4 가중치로만 반영
  → 빠른 검증을 원하면 자체 RUM (실시간) 필요

샘플링 편향:
  → Chrome 사용자만 (Safari/Firefox 제외)
  → 동기화 켠 사용자만
  → "전체 사용자"의 추정값이지 완전한 truth는 아님

분포의 양 극단:
  → p75는 빠르지만 p95는 끔찍할 수 있음
  → "75%는 좋다"의 의미는 "25%는 나쁘다"
```

### 4. Lab에서 INP를 측정하지 못하는 근본 이유

```javascript
// INP는 "사용자 인터랙션 → 다음 paint 까지의 시간"
//
// Lighthouse Lab 환경:
//   페이지 로드 후 자동으로 페이지를 닫음
//   사용자 인터랙션 없음 (click, type, tap 없음)
//   → INP 이벤트 자체가 발생 안 함 → 측정 불가
//
// Lighthouse가 대신 측정하는 것: TBT(Total Blocking Time)
//   FCP ~ TTI 사이 long task의 (duration - 50ms) 합산
//   → "초기 로드 시 메인 스레드가 얼마나 막혔는가" 측정
//
// 문제:
//   TBT가 좋아도 사용자가 클릭한 시점에 long task가 시작되면 INP 나쁨
//   TBT는 초기 로드 시점만, INP는 페이지 전체 생애 중 worst interaction
//   상관관계는 있지만 일치하지 않음
//
// Field RUM에서만 정확한 INP 측정 가능

// 시뮬레이션 가능한 도구:
//   - Lighthouse User Flows: 스크립트로 인터랙션 시뮬레이션
//   - WebPageTest scripting: navigate → click → measure
//   → 하지만 "실제 사용자가 어떤 패턴으로 클릭하는가"는 추측일 뿐
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 페이지를 5가지 환경에서 측정

```bash
# 1. Lighthouse Desktop (빠른 환경)
npx lighthouse https://example.com \
  --preset=desktop \
  --output=json --output-path=./desktop.json

# 2. Lighthouse Mobile (기본, Moto G4 + Slow 4G simulated)
npx lighthouse https://example.com \
  --preset=perf \
  --form-factor=mobile \
  --output=json --output-path=./mobile-sim.json

# 3. Lighthouse Mobile with devtools throttling (실제 throttle)
npx lighthouse https://example.com \
  --throttling-method=devtools \
  --form-factor=mobile \
  --output=json --output-path=./mobile-real.json

# 4. CrUX API (실사용자 28일 p75)
curl "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$KEY" \
  -H "Content-Type: application/json" \
  -d '{"origin":"https://example.com","formFactor":"PHONE"}' > crux.json

# 5. WebPageTest (Virginia, Moto G4, Slow 4G)
curl "https://www.webpagetest.org/runtest.php?url=https://example.com&location=Dulles_MotoG4:Slow4G&runs=3&format=json&k=$WPT_KEY"
```

### 실험 2: 단일 페이지의 LCP 분포 측정 (자체 RUM)

```javascript
// public/rum-lcp.js
import { onLCP } from 'https://unpkg.com/web-vitals@4?module';

onLCP(metric => {
  // metric.value = LCP 값(ms)
  // metric.id = 측정 ID
  // metric.attribution.element = LCP 원인 element selector

  navigator.sendBeacon('/rum', JSON.stringify({
    metric: 'LCP',
    value: metric.value,
    page: location.pathname,
    deviceMemory: navigator.deviceMemory,    // 디바이스 RAM
    connection: navigator.connection?.effectiveType,  // 4g / 3g / slow-2g
    saveData: navigator.connection?.saveData,
    ts: Date.now(),
  }));
});
```

```javascript
// server: 받은 데이터로 분포 계산
const samples = await db.lcp.find({ page: '/product/123' });
const sorted = samples.map(s => s.value).sort((a, b) => a - b);
const p50 = sorted[Math.floor(sorted.length * 0.50)];
const p75 = sorted[Math.floor(sorted.length * 0.75)];
const p90 = sorted[Math.floor(sorted.length * 0.90)];
const p95 = sorted[Math.floor(sorted.length * 0.95)];

console.log({ samples: sorted.length, p50, p75, p90, p95 });
// 예: { samples: 12450, p50: 1850, p75: 3420, p90: 5780, p95: 8910 }
//
// Lab Lighthouse LCP: 2.1s
// 실제 RUM p50: 1.85s (Lab보다 약간 빠름)
// 실제 RUM p75: 3.42s (Lab보다 훨씬 느림)
// → 분포의 후반부가 매우 김
```

### 실험 3: Lab Good + Field Poor 시나리오 진단

```javascript
// 가설 1: 사용자 디바이스가 Lab보다 약함
//   RUM에 navigator.deviceMemory 같이 수집
//   p75를 deviceMemory별로 분할
//   deviceMemory <= 2GB 사용자만 p75 → 6.2s
//   deviceMemory >= 8GB 사용자만 p75 → 1.8s (Lab과 유사)
//   → 결론: 저사양 사용자 비율이 높음, 코드 최적화 + lite 버전 필요

// 가설 2: 네트워크 차이
//   p75를 connection.effectiveType별로 분할
//   4g: 2.1s, 3g: 5.8s, slow-2g: 14s
//   → 결론: 3G 사용자에게도 동작하도록 critical resource 줄이기

// 가설 3: 지역 차이 (RTT)
//   p75를 country별로 분할 (CrUX BigQuery 활용)
//   KR: 1.8s, US: 3.2s, ID: 8.4s
//   → 결론: CDN edge 추가 필요

// 가설 4: 3rd party
//   p75를 광고 SDK 로드 여부로 분할
//   광고 로드된 세션: 4.8s, 안 된 세션: 1.7s
//   → 결론: 광고 SDK가 LCP를 늦춤
```

---

## 📊 before/after 정량 비교

### Case: 전자상거래 상품 페이지

```
초기 진단:
─────────────────────────────────────────────────────────
측정 방식                      LCP         CLS    INP
Lighthouse Desktop             0.9s        0.02   N/A
Lighthouse Mobile (sim)        2.1s        0.05   TBT 240ms
WebPageTest Moto G4 Slow4G     4.2s        0.28   N/A
CrUX p50                       1.9s        0.04   180ms
CrUX p75                       4.8s        0.32   420ms  ← FAIL
CrUX p90                       8.1s        0.51   780ms
CrUX p95                       12.4s       0.74   1320ms

진단:
- Lab Mobile vs CrUX p75 차이 큼 → 사용자 디바이스/네트워크 분포가 가혹
- INP는 Lab에 없음, CrUX p75 = 420ms 명백한 문제
- CLS는 Lab 0.05 vs Field 0.32 → 페이지 로드 이후에 발생하는 shift 있음 (광고/lazy 컴포넌트)

수정 후:
─────────────────────────────────────────────────────────
측정 방식                      LCP         CLS    INP
Lighthouse Mobile (sim)        1.4s        0.02   TBT 80ms
CrUX p75                       2.2s        0.08   180ms   ← PASS
CrUX p95                       4.8s        0.18   340ms

개선:
- Lab 33% 개선 (2.1 → 1.4)
- Field p75 54% 개선 (4.8 → 2.2)
- Field가 Lab보다 더 크게 개선됨 — 저사양 사용자 임팩트가 큼
```

---

## 🤔 트레이드오프

```
Lab만 사용:
  ✅ CI 통합 쉬움, 회귀 즉시 감지
  ✅ 변경 전 사전 검증 가능
  ✅ 비용 거의 0
  ❌ 실사용자 경험과 괴리
  ❌ INP 정확 측정 불가
  ❌ 분포 정보 없음 (어떤 사용자가 얼마나 느린지)

Field만 사용:
  ✅ 진짜 사용자 경험
  ✅ 분포 + 차원 분할로 누가 느린지 파악
  ❌ 배포 후에만 확인 (사전 검증 불가)
  ❌ CrUX 28일 윈도우 → 변경 효과 희석
  ❌ 신규/저트래픽 사이트 불가
  ❌ 원인 진단 어려움 (waterfall 없음)

권장 조합:
  Field로 문제 발견 + 영향 측정
  Lab으로 원인 진단 + 사전 검증
  → 둘 다 필수, 역할 분리
```

---

## 📌 핵심 정리

```
Lab (Synthetic) 측정
  도구: Lighthouse, WebPageTest, PageSpeed Insights Lab
  환경: 통제됨 (Moto G4, Slow 4G 등 고정)
  결과: 단일 값 (1회 시행 또는 median of N)
  강점: 재현 가능, CI 통합, 사전 검증, 원인 진단
  약점: INP 측정 불가, 사용자 분포 무시

Field (RUM) 측정
  도구: CrUX, web-vitals + 자체 백엔드, Sentry/Datadog/SpeedCurve
  환경: 실사용자 (모든 디바이스/지역/네트워크)
  결과: 분포 (p50/p75/p90/p95)
  강점: 진실, 분포로 영향 분할 가능, INP 측정
  약점: 사전 검증 불가, 원인 진단 어려움

워크플로
  Field로 문제 발견 → Lab으로 진단 → 수정 → Lab으로 검증 → 배포 → Field로 임팩트 확인

Lab/Field 차이 진단
  Lab Good + Field Poor → 사용자 환경이 Lab보다 가혹
  Lab Poor + Field Good → Lab throttling 과함 (덜 빠른 디바이스로 재설정)
  Lab/Field 모두 Poor → 명백한 문제, Lab으로 진단

메트릭별 신뢰
  LCP/FCP/CLS: Lab + Field 모두 의미 있음
  INP: Field만 정확
  TTFB: 위치별 분할이 핵심
```

---

## 🤔 생각해볼 문제

**Q1.** Lighthouse 점수 95에 모든 메트릭이 Green인데 CrUX p75 LCP가 6.2s로 Red다. PM이 "데이터가 잘못된 것 같다, 우리 사이트는 빠르다"고 한다. 어떻게 설명하고 어떤 조사를 해야 하는가?

**Q2.** 신규 출시한 페이지가 트래픽이 적어 CrUX 데이터가 없다. Lab Lighthouse는 LCP 1.8s로 Good이다. 이 페이지의 실사용자 성능을 어떻게 검증할 수 있는가?

**Q3.** Lab Lighthouse는 simulated throttling으로 매번 같은 결과를 주고, devtools throttling은 매번 ±20% 편차가 있다. CI에 어떤 throttling을 써야 하며, 편차 문제는 어떻게 다뤄야 하는가?

> 💡 **해설**
>
> **Q1.** Lighthouse는 Moto G4 + Slow 4G simulated 환경 1회 측정이고, CrUX p75는 28일 동안 실사용자 75%가 경험한 값이다. 두 값이 다른 것은 데이터 오류가 아니라 측정 환경이 다른 것이다. 조사 단계: (a) RUM 자체 구축 또는 CrUX BigQuery로 분포를 디바이스/네트워크/지역별로 분할한다. (b) deviceMemory 2GB 이하 사용자 비율, 3G 사용자 비율, 한국 외 지역 사용자 비율을 확인한다. (c) 광고/추적 SDK 로드 여부에 따른 LCP 차이를 본다. 대부분 "실사용자 디바이스가 Lab Moto G4보다도 약하거나, RTT가 더 길거나, 3rd party 스크립트가 늦춘다"가 원인이다. PM 설명: "Lighthouse 95점은 통제된 환경 1회 측정. CrUX는 실사용자 분포 75%. 두 값이 다른 것이 정상이며, 우리가 신경 써야 할 것은 후자다."
>
> **Q2.** 두 가지 접근. 첫째, CrUX 대신 자체 RUM을 구축한다. web-vitals 라이브러리로 LCP/INP/CLS를 수집하고 `sendBeacon`으로 전송한다. 트래픽이 적어도 자체 RUM은 100% 샘플링 가능하다. p75를 계산하려면 최소 100+ 샘플이 권장(통계적 신뢰)되며, 트래픽 1000 PV면 충분하다. 둘째, Lab을 더 다양한 환경에서 측정한다. WebPageTest로 (a) Moto G4 + Slow 4G, (b) iPhone 8 + LTE, (c) 데스크톱 케이블, (d) 인도네시아 위치 등 여러 시나리오를 시뮬레이션해 분포를 추정한다. 두 방법을 병행하면 출시 직후부터 실사용자 경험을 추적 가능하다.
>
> **Q3.** CI에서는 simulated throttling이 권장된다. 이유: (a) 시뮬레이션은 결정적이라 같은 코드 같은 결과(낮은 false positive). (b) devtools throttling은 ±20% 편차로 PR마다 회귀 판정이 불안정. CI에서 회귀를 의심하는 룰은 보통 절대값 임계가 아니라 "median of N runs"로 안정화한다. 단, simulated는 실제와 차이가 있으므로 보완책으로: (i) 주기적(주 1회)으로 WebPageTest devtools 측정을 별도 잡으로 실행해 큰 추세 확인. (ii) Lighthouse CI의 `assertions`에 단일 임계가 아닌 `medianRun` 기반 임계 설정. (iii) 최종 검증은 Field RUM. CI에서는 빠른 회귀 감지(simulated)와 주기 검증(devtools/WPT)을 분리하고, 진짜 사용자 임팩트는 RUM에 맡긴다.

---

<div align="center">

**[⬅️ Chapter 6: 프리페칭](../caching-network/05-prefetching.md)** | **[Lighthouse 해석법 ➡️](./02-lighthouse-deep-dive.md)**

</div>
