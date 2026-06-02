# 왜 성능인가 — 비즈니스 지표와 사용자 인지의 교차점

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 100ms 지연은 *실제로* 매출에 얼마나 영향을 주는가 — Amazon·Walmart·Pinterest 사례가 보여주는 것은?
- "성능은 기능이다(Performance is a Feature)"라는 명제는 어떻게 측정 가능한 KPI로 환산되는가?
- Doherty Threshold(400ms)가 *생산성*과 묶이는 인지심리학적 근거는?
- Core Web Vitals가 Google 검색 랭킹에 들어간 후 SEO에 어떤 변화가 생겼는가?
- "빠르다"는 것은 누구의 관점인가 — p50인가 p75인가 p99인가, 그리고 왜 p75를 채택했는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 빠른 서버가 항상 빠른 제품을 만들지 않는다

```
서버 관점:
  API 응답 p99 = 80ms
  Throughput = 12,000 RPS
  Error rate = 0.01%
  → "우리 서비스는 빠르다"

같은 시점, 실제 사용자 관점:
  홈 → 상품 상세 → 결제 페이지 진입까지 8.4초
  결제 버튼 누르면 3.2초간 화면 멈춤
  검색 결과 클릭 시 레이아웃이 1.5초 뒤 흔들림
  → "이 사이트는 느리고 불안하다 → 이탈"

차이의 원인:
  서버 응답 ≠ 사용자 인지 시간
  대용량 JS 파싱, 메인 스레드 블로킹, 폰트 깜빡임,
  서드파티 스크립트, 캐시 미스, 리렌더링 폭포 등
  → "백엔드만 빨라서는 부족하다"
```

이 책의 첫 번째 전제는 "성능은 서버 메트릭이 아니라 사용자 경험 메트릭"이라는 것입니다. 그리고 이 사용자 경험 메트릭이 **돈으로 환산된 사례**가 이미 충분히 누적되어 있습니다.

```
대표 사례 (공개 발표 기준):
  Amazon  : 페이지 로드 +100ms → 매출 -1%
  Walmart : 페이지 로드 -1s    → 전환율 +2%p
  Pinterest: 인지 대기 시간 -40% → SEO 트래픽 +15%, 가입 전환 +15%
  BBC     : 페이지 로드 +1s    → 사용자 -10%
  Akamai  : 페이지 로드 +2s    → 이탈률 +103%
  Google  : 검색 결과 +400ms   → 일일 검색 -0.74%
```

성능이 "있으면 좋은 것"에서 "측정되고 책임지는 것"으로 넘어온 출발점이 이 데이터입니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "Lighthouse 점수 90점이면 충분히 빠르다"

```javascript
// ❌ 잘못된 이해
// CI에서 한 번 Lighthouse 돌려서 점수 확인
// performance: 92 → "통과"

// Lighthouse 점수의 한계:
// - Lab data (시뮬레이션) → 실제 사용자 네트워크/기기 반영 못 함
// - 단일 실행 → variance 큼 (네트워크 throttling 의존)
// - 가중치 기반 합산 점수 → 어떤 지표가 나쁜지 가려짐
// - 모바일 4G/Slow 3G 시뮬레이션이 실제 사용자 환경과 다름

// 실제 필요한 것:
// - Field data (실사용자 RUM, CrUX, web-vitals 라이브러리)
// - p75 분포 추적 (한 번 측정이 아닌 트래픽 가중)
// - 지표별 회귀 알림 (LCP만 0.3s 악화되어도 잡아야 함)
```

### Before: "p50(중앙값)이 빠르면 사용자 경험이 좋다"

```
❌ p50 기준 성능 관리

p50 LCP = 1.8s → "Good 등급, 문제 없음"

같은 시점 분포:
  p50 = 1.8s
  p75 = 3.6s  ← Needs Improvement
  p95 = 7.2s  ← Poor
  p99 = 11.5s ← Poor

  → 매 4번째 방문자가 "느리다" 경험
  → 매 20번째 방문자가 "이탈할 만큼 느림"

Google이 p75를 채택한 이유:
  - p50: 평균적인 사람만 보호 (절반은 더 나쁨)
  - p99: 너무 극단 케이스 (네트워크 불량 등으로 측정 노이즈 큼)
  - p75: 사용자의 4분의 3을 보호하는 합리적 균형
```

### Before: "성능 개선은 인프라(서버, CDN) 작업이다"

```
❌ "백엔드 팀 일이지, 프론트는 무관"

실제 LCP를 결정하는 요소 비율 (일반 SPA):
  TTFB (서버 응답)            : 15~25%
  리소스 로드 (이미지·폰트·JS): 30~40%
  렌더링 차단 (CSS·JS 파싱)   : 20~30%
  메인 스레드 블로킹          : 15~25%

  → 백엔드는 1/4, 나머지 3/4는 프론트엔드 영역
  → "서버는 80ms인데 LCP는 4.2초" 케이스가 흔함
```

---

## ✨ 올바른 이해와 사용

### After: "성능은 제품 KPI에 묶인 회귀 가능한 지표"

```
성능 개선 사이클:

  [측정]
    Field RUM (web-vitals + CrUX)
      ↓
  [회귀 알림]
    p75 LCP +200ms → Slack 알림
      ↓
  [원인 분석]
    Lab (Lighthouse / WebPageTest / DevTools Performance)
      ↓
  [수정 → 배포]
      ↓
  [A/B 측정]
    전환율·이탈률 변화 추적
      ↓
  [측정으로 회귀]


성능이 "기능"이 된다는 의미:
  - 제품 백로그에 성능 회귀 티켓이 들어감
  - 릴리즈 게이트(CI)에서 성능 예산(perf budget) 확인
  - 매출/전환에 미친 영향을 PR 단위로 추적
  - 디자인·기획 단계에서 perf budget을 사전 합의
```

핵심은 "성능을 개선해야 한다"가 아니라 **"성능을 측정하고, 회귀를 막고, 비즈니스 지표와 연결한다"**는 사이클을 가지는 것입니다.

---

## 🔬 내부 동작 원리 — 100ms가 매출이 되는 메커니즘

### 1. Doherty Threshold — 400ms와 인간의 생산성

```
IBM Doherty & Thadani, 1982:
  컴퓨터 응답이 400ms 미만일 때
  → 사용자는 "기계가 자신을 기다리지 않는다"고 느낌
  → 작업 흐름이 끊기지 않음
  → 시간당 처리량(transactions per hour)이 비약적으로 증가

400ms 미만:
  - 입력 → 즉시 반응 → 다음 입력으로 이어짐
  - 단기 기억(working memory)에 있는 문맥이 유지됨
  - "흐름 상태(flow state)" 유지

400ms 초과:
  - 사용자의 주의가 다른 곳으로 분산
  - "방금 뭘 하려고 했지?"라는 인지 부하
  - 작업 재진입 비용 (context switching) 발생
```

이것이 INP < 200ms (그리고 RAIL의 Response 100ms) 기준의 인지심리학적 뿌리입니다. 단순한 "사용자가 답답하지 않다"가 아니라 **"사용자의 작업 속도 자체가 빨라진다"**는 것이 핵심입니다.

### 2. 100ms 지연이 매출이 되는 변환 경로

```
페이지 로드 +100ms
  ↓
체감 응답 시간 +100ms (Doherty 임계점에 더 가까워짐)
  ↓
세션당 페이지 이탈 확률 증가
  ↓
퍼널 진입률 감소 (홈 → 상세 → 카트 → 결제)
  ↓
전환율 감소 → 매출 감소

이 사이클은 단일 페이지가 아닌
"전체 세션의 모든 페이지 + 모든 인터랙션"에 누적 적용됨
  → 100ms × 5 페이지 × N 사용자 = 큰 매출 영향

Amazon의 1% 규칙은 "단일 페이지에서 100ms 느려졌더니
전체 매출이 1% 감소"였음 → 누적 효과의 증거
```

### 3. Pinterest 케이스 — 대기 시간 -40%의 분해

```
Pinterest 2017 발표 사례 분해:

문제:
  - 모바일 웹 LCP p75 = 23s (지금 기준 끔찍한 수치)
  - 페이지 무게 = 650KB JS, 1.2MB total
  - JS 파싱이 메인 스레드 1.2s 점유 (저사양 안드로이드 기준)

개선 작업:
  - 서비스 워커로 핵심 자원 캐싱
  - 라우트별 코드 스플리팅 (650KB → 200KB initial)
  - 폰트 preload + font-display: swap
  - 결정적 효과: TTI(당시 지표) 5.6s → 5.0s, 인지 대기 -40%

결과:
  - SEO 트래픽 +15%
  - 가입 전환 +15%
  - 광고 매출 +44%
  - 검색 트래픽으로의 이탈 -25%

핵심 학습:
  하나의 거대 최적화가 아닌
  "여러 작은 최적화가 인지 대기 시간을 함께 줄였다"
  → 성능은 단일 결정이 아니라 시스템적 속성
```

### 4. Google Core Web Vitals → SEO 랭킹 통합

```
2020년 5월 발표 → 2021년 6월부터 단계 적용:

  Page Experience 시그널 = Core Web Vitals + HTTPS + Mobile-friendly
                          + Safe Browsing + No Intrusive Interstitials

  검색 랭킹 영향:
    - CWV "Good" 페이지가 같은 콘텐츠 품질 페이지 중 우선 노출
    - "단순 가산점"이 아니라 "동점일 때 결정 요인" (tiebreaker)
    - 하지만 콘텐츠 품질이 우선 (CWV가 콘텐츠를 이기지는 않음)

  실측 효과 (Searchmetrics, 2022):
    CWV "Good" → "Poor" 페이지 대비 평균 검색 순위 약 +3.4 포지션
    모바일 검색에서 효과가 데스크탑보다 큼

  추가 효과 (덜 알려진 것):
    - 광고 품질 점수(Quality Score)에 페이지 경험 반영
    → 같은 입찰가에서 CPC 감소 가능
```

### 5. p75 채택 근거 — 측정 가능한 사용자 보호선

```
// CrUX 데이터 분포 예시 (실제 사이트의 LCP)

p10 = 0.9s   ← 빠른 네트워크 + 캐시 히트 (소수의 행운아)
p50 = 1.8s   ← 평균적 경험
p75 = 3.6s   ← 4명 중 3명까지의 경험
p90 = 6.2s
p95 = 8.1s
p99 = 14.5s  ← 모바일 약전계, 저사양 기기 (이상치 다수)

Google의 p75 채택 근거:
  [1] p50은 "전체의 절반은 더 나쁨"을 의미 → 보호선 너무 낮음
  [2] p95~p99는 측정 노이즈(네트워크 불량) 비중이 큼
  [3] p75는 "정상 사용자 환경의 4분의 3"을 대표
  [4] Mobile + Desktop 모두 p75 기준 Good 달성 시
      "Origin level Good" 인정

실무 관점:
  p75 외 p95도 함께 추적 권장 (장기적 사용자 풀 보호)
  단, "릴리스 게이트"는 p75 기준이면 충분
```

### 6. RUM(실사용자 모니터링)과 Lab의 비대칭

```
Lab 측정 (Lighthouse, WebPageTest):
  통제된 환경
    - 고정 네트워크 (Simulated Slow 4G)
    - 고정 CPU throttling (4x slowdown)
    - 캐시 상태 통제 (cold/warm)
  장점: 회귀 탐지에 적합, 재현 가능
  한계: 실사용자 환경 다양성 반영 못 함

Field 측정 (RUM, CrUX):
  실제 사용자 환경
    - 실 네트워크 (4G/5G/WiFi 혼합)
    - 실 디바이스 (저가 안드로이드~고성능 데스크탑)
    - 실 사용 패턴 (재방문, 캐시 히트, 백그라운드 탭)
  장점: 진짜 사용자 경험을 반영
  한계: 변동성 크고 원인 분석은 별도 Lab 필요

이상적 워크플로우:
  Field → 회귀 감지 → Lab → 원인 분석 → 수정 → Field → 검증
```

---

## 💻 실험으로 확인하기

### 실험 1: 자신의 사이트 CrUX 데이터 확인

```bash
# PageSpeed Insights API (CrUX field data 포함)
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?\
url=https://example.com&strategy=mobile&key=YOUR_API_KEY"

# 응답 핵심 필드:
# loadingExperience.metrics:
#   LARGEST_CONTENTFUL_PAINT_MS: { percentile: 2400, category: "FAST" }
#   INTERACTION_TO_NEXT_PAINT:   { percentile: 180,  category: "FAST" }
#   CUMULATIVE_LAYOUT_SHIFT_SCORE:{ percentile: 5,   category: "FAST" }

# percentile = 해당 origin의 p75 값
# category = FAST(Good) / AVERAGE(Needs Improvement) / SLOW(Poor)
```

### 실험 2: 100ms 지연 주입 → 전환율 영향 측정

```javascript
// A/B 테스트로 실제 지연이 전환에 미치는 영향 측정
// (운영 트래픽에서 신중히 수행)

// Variant A: 정상
// Variant B: 모든 fetch에 100ms 인위적 지연

if (variant === 'B') {
  const originalFetch = window.fetch;
  window.fetch = async (...args) => {
    await new Promise(r => setTimeout(r, 100));
    return originalFetch(...args);
  };
}

// 측정 지표:
// - 세션당 페이지뷰
// - 카트 추가 비율
// - 결제 완료 비율
// - 이탈률 (single-page bounce)

// 일반적으로:
// 100ms 지연 → 전환율 0.5~1.5% 감소
// 단, 도메인/사이트 특성에 따라 0 ~ 3%까지 분포
```

### 실험 3: web-vitals 라이브러리로 실사용자 측정 시작

```javascript
// web-vitals v4+ — 모든 Core Web Vitals 측정
import { onLCP, onINP, onCLS, onTTFB, onFCP } from 'web-vitals';

function sendToAnalytics({ name, value, id, rating }) {
  // 자체 분석 시스템 또는 GA4로 전송
  navigator.sendBeacon('/rum', JSON.stringify({
    metric: name,
    value: Math.round(name === 'CLS' ? value * 1000 : value),
    rating, // 'good' | 'needs-improvement' | 'poor'
    id,     // 동일 페이지뷰 식별
    url: location.pathname,
    connection: navigator.connection?.effectiveType, // '4g' 등
    deviceMemory: navigator.deviceMemory, // GB
  }));
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
onTTFB(sendToAnalytics);
onFCP(sendToAnalytics);

// 핵심:
// - 모든 페이지뷰의 모든 지표를 보낼 것 (샘플링 X)
// - 페이지 가시성 변경(visibilitychange) 시 sendBeacon으로 전송
// - 라우트 변경(SPA)은 별도 추적 (soft navigation)
```

---

## 📊 before/after 정량 비교

```
케이스 1: 이커머스 카테고리 페이지 (실제 익명 사례)

지표           Before       After     변화
─────────────────────────────────────────────────
LCP p75        5.4s        2.1s      -61%
INP p75        420ms       170ms     -60%
CLS p75        0.28        0.05      -82%

전환율         2.1%        2.6%      +24%
이탈률         48%         39%       -19%
세션당 PV      3.2         4.1       +28%
일일 매출      $X          $X+18%    +18%

작업 내용:
  - 이미지 srcset + lazy loading (LCP)
  - 메인 스레드 작업 분할, 서드파티 deferred (INP)
  - 광고 슬롯 크기 예약, 폰트 preload (CLS)


케이스 2: 미디어 사이트 (BBC 발표 인용)

지표           Before       After
─────────────────────────────────────
페이지 로드    +1s          baseline
사용자 이탈    +10%         -

→ 1초 차이가 10% 이탈
→ 광고 노출(impression) 기준 매출 -10%
```

---

## 🤔 트레이드오프

```
"성능을 제품 KPI로 관리한다"의 비용:

이점:
  ✅ 회귀를 즉시 감지 (배포 → Slack 알림)
  ✅ 비즈니스 임팩트와 직접 연결 (전환·매출)
  ✅ 프론트엔드·백엔드·인프라가 공통 언어 보유
  ✅ 디자인 단계에서 perf budget 합의 가능

비용:
  ❌ RUM 인프라 구축·운영 비용 (수집·저장·시각화)
  ❌ 모든 변경의 perf 영향 측정 → 개발 속도 일시 둔화
  ❌ "기능 vs 성능" 우선순위 충돌 발생
  ❌ 측정 노이즈 해석 능력 필요 (p75 vs p95 vs 특정 라우트)

"성능 예산(perf budget)" 설정의 트레이드오프:
  타이트하게: 사용자 보호 → 기능 출시 지연
  느슨하게: 빠른 릴리스 → 점진적 성능 부채 누적

권장:
  - 신규 페이지: 출시 시 Good 등급 의무
  - 기존 페이지: 회귀 +10% 시 차단
  - 성능 부채는 분기별 회계
```

---

## 📌 핵심 정리

```
성능은 비즈니스 KPI다
  Amazon  +100ms → 매출 -1%
  Walmart -1s    → 전환 +2%p
  Pinterest 인지 대기 -40% → SEO +15%, 가입 +15%
  → "있으면 좋은 것"이 아니라 "측정되고 책임지는 것"

Doherty Threshold 400ms
  컴퓨터 응답 < 400ms → 사용자 작업 흐름 유지
  → RAIL Response 100ms, INP 200ms의 인지심리학적 뿌리

Google Core Web Vitals = SEO 시그널
  2021년 6월부터 검색 랭킹에 반영
  Good 페이지가 동점일 때 우선 노출
  광고 품질 점수에도 페이지 경험 반영

p75 채택 근거
  p50 = 절반은 더 나쁨 (보호선 낮음)
  p95~p99 = 측정 노이즈
  p75 = 사용자 4분의 3 보호하는 합리적 균형

Lab vs Field
  Lab(Lighthouse): 회귀 탐지, 재현 가능
  Field(RUM/CrUX): 진짜 사용자 경험
  → Field로 감지 → Lab으로 분석 → 수정 → Field로 검증

다음 챕터에서 다룰 것
  [Ch1-02 Core Web Vitals] LCP/INP/CLS의 정확한 정의와 임계값
  [Ch1-03 보조 지표] TTFB/FCP/TTI/TBT가 측정하는 것
  [Ch2 LCP의 정체] 로딩 워터폴과 LCP 결정 요인 분해
```

---

## 🤔 생각해볼 문제

**Q1.** Amazon의 "100ms = 매출 1%" 사례를 그대로 자사 서비스에 적용해 "100ms 개선 = 매출 1% 증가"를 약속할 수 있는가? 만약 그렇지 않다면, 어떤 변수가 이 관계를 무너뜨리는가?

**Q2.** Lighthouse 점수 95점인 페이지가 CrUX 데이터에서는 LCP p75 = 4.2s (Poor)로 측정될 수 있다. 어떻게 이런 일이 가능한가?

**Q3.** Google이 Core Web Vitals의 기준을 p75로 잡았기 때문에, p76 ~ p100에 해당하는 사용자(상위 25%의 가장 느린 사용자)는 사실상 "보호받지 못한다"고 볼 수 있다. 이 사용자들을 위해 추가로 어떤 측정·운영 전략이 필요한가?

> 💡 **해설**
>
> **Q1.** 그대로 약속할 수 없다. Amazon의 1% 규칙은 "Amazon의 사용자 풀, 카탈로그 규모, 가격 민감도, 결제 퍼널 구조"에 종속된 결과이며, 외부에 일반화할 수 없다. 변수: ① 도메인 특성 (이커머스 > 미디어 > B2B SaaS 순으로 민감) ② 사용자 의도 강도 (충성 사용자는 느려도 기다림, 검색 유입 신규는 즉시 이탈) ③ 경쟁 강도 (대안이 많을수록 이탈 민감) ④ 디바이스/네트워크 분포 (저사양 모바일 비율이 높을수록 100ms의 한계 효과 큼) ⑤ 퍼널 깊이 (홈만 빠르고 결제 직전이 느리면 효과 적음). 따라서 자사 데이터로 A/B 테스트해 실측해야 하며, 일반적으로 0~3% 범위에서 분포한다고 이해해야 한다.
>
> **Q2.** Lighthouse는 Lab 데이터(통제된 환경 시뮬레이션)이고, CrUX는 Field 데이터(실 사용자 측정)이다. 차이가 발생하는 원인: ① Lighthouse 기본값은 "Simulated Slow 4G" + "4x CPU slowdown"이지만, 실 사용자는 5G WiFi부터 약전계 LTE까지 분포 ② Lighthouse는 캐시 cold 상태 단일 측정이지만, 실 사용자는 재방문(warm cache) 포함 ③ Lighthouse는 데스크탑 또는 Moto G4 시뮬레이션이지만, 실 사용자 기기는 매우 다양 (저가 안드로이드 비율이 높으면 Lab 대비 크게 악화) ④ 서드파티 스크립트(광고, 분석)가 실제로는 더 많이 로드됨 ⑤ Lab은 단일 실행이라 variance 큼. 결론: Lighthouse 점수는 "회귀 감지용 lab proxy"로 쓰고, "사용자 보호 SLA"는 CrUX/RUM p75를 기준으로 한다.
>
> **Q3.** p75 너머의 사용자를 위해서는 별도 전략이 필요하다. ① p95·p99도 함께 RUM 대시보드에 추적하고 장기 트렌드 감시 ② 디바이스/네트워크별 세그먼트 분석 — 저사양 안드로이드 또는 약전계 LTE 사용자가 p95에 몰려 있는지 확인 ③ 이 세그먼트를 위한 별도 경량 경로 (예: AMP, 저용량 모드, JS 비활성화 fallback) ④ Save-Data 헤더 또는 Network Information API로 동적 품질 저하 (이미지 해상도, 비디오 자동재생 등 조정) ⑤ 지역별 CDN PoP 확장으로 네트워크 RTT 자체를 줄임 ⑥ Service Worker로 핵심 자원을 사전 캐시하여 재방문 시 p99도 끌어올림. 핵심은 "p75 통과 = 끝"이 아니라 "p75는 게이트, p95는 장기 개선 목표"로 운영하는 것이다.

---

<div align="center">

**[🏠 홈](../README.md)** | **[Core Web Vitals — LCP·INP·CLS ➡️](./02-core-web-vitals.md)**

</div>
