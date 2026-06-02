# Prefetching — link prefetch, Speculation Rules API, 예측 기반 로딩

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<link rel="prefetch">`와 `<link rel="preload">`는 어떻게 다른가? (→ Ch 5에서 다룬 preload와 비교)
- 사라진 `<link rel="prerender">`를 대체한 Speculation Rules API의 핵심은 무엇인가?
- `eagerness: immediate / eager / moderate / conservative`는 어떤 시그널에 따라 prefetch/prerender를 트리거하는가?
- hover/viewport 기반 예측 라이브러리(Quicklink, instant.page)는 어떤 휴리스틱을 사용하는가?
- 모바일 사용자에게 prefetch가 데이터 비용·CPU 부담이 되는 시나리오와 `Save-Data` 헤더 존중 패턴은?
- prerender된 페이지의 JS는 언제 실행되며, analytics를 어떻게 처리해야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "다음에 갈 페이지"를 알면 RTT를 0으로 만들 수 있다

```
사용자 시나리오:
  메인 페이지 → 상세 페이지 클릭 → 상세 페이지 로드 (3 RTT)

총 체감 시간:
  메인에 머무는 시간: 5초 (읽고, 고르고)
  클릭 후 상세 로드: 800ms
  → 5초 동안 네트워크는 idle, 클릭 후 800ms 대기

prefetch 적용:
  메인 로드 후 idle 시 상세 페이지의 HTML/JS/CSS를 미리 받음 (background)
  클릭 시 → 이미 캐시에 있음 → 즉시 표시 (RTT 0)
  
prerender 적용:
  HTML만이 아니라 페이지 자체를 미리 렌더링 (JS 실행, layout, paint)
  클릭 시 → 백그라운드 탭을 foreground로 전환 → 즉시 보임 (< 50ms)
```

```
3단계 예측 강도:
  preload  — 현재 페이지에서 곧 필요한 자원 (Ch 5에서 다룸)
  prefetch — 다음 페이지에 필요할 가능성 있는 자원
  prerender — 다음 페이지 자체를 백그라운드에서 미리 렌더링

뒤로 갈수록:
  - 적중 시 효과 ↑ (RTT 0 → 페이지 자체 즉시 표시)
  - 빗나갔을 때 낭비 ↑ (HTML 한 줄 → 페이지 전체 렌더링 낭비)
  - 정확한 예측이 더 중요
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 모든 링크에 prefetch를 건다

```html
<!-- ❌ 무차별 prefetch -->
<link rel="prefetch" href="/page1">
<link rel="prefetch" href="/page2">
<link rel="prefetch" href="/page3">
<!-- ...모든 내부 링크에 적용 -->

<!-- 문제:
     - 사용자가 1개만 클릭 → 나머지 N-1개는 낭비된 트래픽
     - 모바일 사용자: 데이터 요금 부담
     - 저전력 디바이스: CPU/메모리 부담
     - 서버: prefetch 요청이 진짜 요청을 밀어냄
-->
```

### Before: prerender를 무거운 페이지에 적용

```html
<!-- ❌ 결제 페이지를 prerender -->
<script type="speculationrules">
{
  "prerender": [{"urls": ["/checkout"]}]
}
</script>

<!-- 문제:
     - /checkout 페이지의 JS가 백그라운드에서 실행됨
     - analytics 호출 → "체크아웃 페이지 진입"으로 잘못 기록
     - DB 락, API 호출, 결제 세션 초기화 등 부작용
     - 사용자가 안 가도 백엔드 부담 발생
-->
```

### Before: Save-Data 헤더를 무시한다

```javascript
// ❌ 모든 사용자에게 동일하게 prefetch
prefetchNextPages();

// 사용자 환경 무시:
//   - 데이터 절약 모드 켠 사용자
//   - 저속 네트워크 (slow-2g, 2g)
//   - 종량제 요금
//   → 데이터 낭비, 사용자 불만
```

### Before: prefetch와 preload를 혼동한다

```html
<!-- ❌ "곧 필요한 자원에 prefetch" -->
<link rel="prefetch" href="/critical.css">

<!-- prefetch는 우선순위 lowest, idle 시에만 다운로드 -->
<!-- critical 자원이 늦게 도착 → FCP/LCP 악화 -->

<!-- ✅ 현재 페이지에 필요하면 preload -->
<link rel="preload" href="/critical.css" as="style">
```

---

## ✨ 올바른 이해와 사용

### After: prefetch 종류별 비교

```
지시문                  | 대상           | 우선순위 | 용도
─────────────────────────────────────────────────────────────────────────────
<link rel="preload">    | 현재 페이지 자원 | 높음     | LCP 자원, critical CSS, 폰트
<link rel="prefetch">   | 다음 페이지 자원 | 낮음     | 다음 페이지의 HTML/JS
<link rel="prerender">  | 다음 페이지     | (deprecated) → Speculation Rules로 대체
<link rel="dns-prefetch">| 도메인 DNS    | 낮음     | cross-origin 도메인
<link rel="preconnect"> | 도메인 연결    | 높음     | DNS + TCP + TLS 핸드셰이크

Speculation Rules API (현대):
  type: "prefetch"   — HTML과 자원만 미리 받음
  type: "prerender"  — 페이지 자체를 백그라운드 렌더링
  eagerness:
    immediate     — 즉시 (페이지 로드 직후)
    eager         — 살짝 늦게 (hover만 해도)
    moderate      — 어느 정도 시그널 (200ms hover 등)
    conservative  — 강한 시그널 (mousedown 등)
```

### After: Speculation Rules API로 안전한 예측

```html
<!-- 정적 규칙 — 명시적 URL -->
<script type="speculationrules">
{
  "prerender": [
    {
      "urls": ["/product/popular-1", "/product/popular-2"],
      "eagerness": "moderate"
    }
  ],
  "prefetch": [
    {
      "urls": ["/about", "/contact"],
      "eagerness": "conservative"
    }
  ]
}
</script>

<!-- 동적 규칙 — selector 기반 -->
<script type="speculationrules">
{
  "prerender": [
    {
      "where": {
        "and": [
          { "href_matches": "/product/*" },
          { "not": { "href_matches": "/product/checkout" } }
        ]
      },
      "eagerness": "moderate"
    }
  ],
  "prefetch": [
    {
      "where": {
        "selector_matches": ".article-link"
      },
      "eagerness": "moderate"
    }
  ]
}
</script>
```

### After: Save-Data 및 네트워크 인지 prefetch

```javascript
// JavaScript에서 환경 체크 후 prefetch
function shouldPrefetch() {
  const conn = navigator.connection;
  if (!conn) return true;  // API 미지원 시 기본 prefetch
  
  if (conn.saveData) return false;                    // 데이터 절약 모드
  if (conn.effectiveType === 'slow-2g') return false; // 매우 느림
  if (conn.effectiveType === '2g') return false;
  if (conn.downlink < 1.5) return false;              // 1.5 Mbps 미만
  
  return true;
}

if (shouldPrefetch()) {
  // Speculation Rules 주입 또는 link 요소 추가
  injectSpeculationRules();
}

// 서버 측 (Express)
app.use((req, res, next) => {
  if (req.get('Save-Data') === 'on') {
    res.locals.skipPrefetch = true;  // 템플릿에서 prefetch 마크업 생략
  }
  next();
});
```

### After: Quicklink로 viewport-based prefetch

```javascript
import { listen } from 'quicklink';

listen({
  // viewport에 들어온 링크만 prefetch
  origins: ['example.com'],  // 외부 도메인 제외
  ignores: [
    /\/api\//,
    /\/checkout/,
    uri => uri.includes('logout')
  ],
  timeout: 2000,           // idle 2초 후 시작
  throttle: 3,             // 동시 3개까지만
  limit: 10,               // 최대 10개 prefetch
  prerender: false,        // prefetch만 (prerender X)
  
  // Save-Data 체크는 자동
});
```

---

## 🔬 내부 동작 원리

### 1. `<link rel="prefetch">`의 처리 흐름

```
HTML 파싱 중 <link rel="prefetch" href="/next.html"> 발견
  → fetch priority: Lowest
  → idle 시간에 다운로드 (현재 페이지 자원 다 받은 후)
  → HTTP cache에 저장 (Cache-Control 헤더 존중)
  
사용자가 /next.html 클릭:
  → HTTP cache 조회 → HIT → 즉시 응답
  → 네트워크 RTT 0
  
중요: prefetch는 단순히 HTTP cache를 미리 채우는 것
  → 일반 캐시 정책 적용
  → no-store 응답은 prefetch해도 캐시 안 됨 → 효과 0
```

### 2. Speculation Rules의 prerender 동작

```
[Discovery]
  파서가 <script type="speculationrules"> 발견
  규칙 파싱 → eagerness별 트리거 등록

[Trigger — eagerness별]
  immediate:    페이지 로드 직후 즉시
  eager:        hover 50ms 정도
  moderate:     mouseover 200ms 또는 pointerdown
  conservative: pointerdown 또는 click

[Prerender 실행]
  백그라운드에서 별도 렌더 프로세스
  → HTML 다운로드 → 파싱 → JS 실행 → layout → paint
  → 별도 BrowsingContext (메모리/CPU 부담)
  → analytics, Service Worker fetch 등도 모두 실행됨

[Activation]
  사용자가 prerender된 URL 클릭
  → 백그라운드 페이지를 foreground로 즉시 전환
  → pageshow 이벤트, prerenderchange 이벤트 발생
  → 사실상 0 RTT, 거의 즉시 표시 (< 100ms)

[Cancellation]
  사용자가 다른 페이지로 가면 prerender 폐기
  → 작업 낭비
```

### 3. prerender 페이지의 JS 동작 — `document.prerendering`

```javascript
// prerender 중인지 확인
if (document.prerendering) {
  // 백그라운드 렌더링 중
  // analytics, autoplay video, 결제 API 등 부수효과 작업 보류
  document.addEventListener('prerenderingchange', () => {
    // 사용자가 실제로 이 페이지에 도착
    // 이제 안전하게 부수효과 실행
    sendAnalytics('page_view');
    startVideoAutoplay();
  });
} else {
  // 일반 로드
  sendAnalytics('page_view');
}

// 또는 visibility API와 결합
if (document.visibilityState === 'hidden') {
  // prerender 또는 백그라운드 탭
  // 동일 패턴: visible이 될 때까지 보류
}
```

### 4. eagerness가 결정하는 시그널 - 휴리스틱

```
브라우저 내부 휴리스틱(Chrome 기준, 변경 가능):

immediate:
  → 등록 즉시 시작
  → "확실히 갈 것" 페이지만 (전환율 80%+ 같은)

eager:
  → 링크 viewport 진입 후 200ms
  → 또는 hover 100ms
  → 비교적 자주 트리거 → 적중 안 하면 낭비

moderate:
  → hover 200ms 지속
  → 또는 touchstart (모바일)
  → Chrome 기본값, 균형 잘 잡힘

conservative:
  → mousedown / pointerdown 발생
  → 사용자가 실제 누르기 시작한 순간
  → 거의 100% 적중, 단 절약 효과는 작음 (200~500ms)
```

### 5. instant.page / Quicklink의 휴리스틱

```javascript
// instant.page 동작 (~1KB script)
document.addEventListener('mouseover', e => {
  const link = e.target.closest('a');
  if (!link) return;
  
  const timer = setTimeout(() => {
    // 65ms 이상 hover하면 사용자가 진짜 가려는 것
    prefetch(link.href);
  }, 65);
  
  link.addEventListener('mouseleave', () => clearTimeout(timer));
});

// touchstart도 트리거 (모바일)
document.addEventListener('touchstart', e => {
  const link = e.target.closest('a');
  if (link) prefetch(link.href);  // tap 직후, navigation 전에
});

// 실측: mouseover 65ms 임계값은
//   - 너무 짧음(20ms): 마우스가 그냥 지나가도 트리거 → 낭비
//   - 너무 김(300ms): 사용자가 이미 클릭함 → 효과 없음
//   - 65ms: 평균 click 의도 시작 시점에 가장 가까움
```

### 6. Quicklink의 viewport 기반 동작

```javascript
// IntersectionObserver로 viewport 진입 감지
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const link = entry.target;
      // idle 시 prefetch
      requestIdleCallback(() => {
        if (shouldPrefetch()) {  // Save-Data, network 체크
          prefetchUrl(link.href);
        }
      });
    }
  });
});

// 모든 a 태그 관찰
document.querySelectorAll('a[href]').forEach(a => observer.observe(a));

// 사용자가 스크롤하면 viewport에 들어온 링크만 점진적 prefetch
// 보지도 않은 페이지는 prefetch 안 함 → 낭비 최소
```

---

## 💻 실험으로 확인하기

### 실험 1: 기본 prefetch 적용

```html
<!-- 메인 페이지 -->
<head>
  <link rel="prefetch" href="/article/popular-1" as="document">
  <link rel="prefetch" href="/assets/popular-1.js" as="script">
  <link rel="prefetch" href="/assets/popular-1.css" as="style">
</head>

<!-- DevTools → Network 탭:
     - Priority 컬럼: "Lowest"
     - Initiator: "prefetch"
     - 사용자가 popular-1 클릭 시 from prefetch cache 표시
-->
```

### 실험 2: Speculation Rules로 prerender

```html
<script type="speculationrules">
{
  "prerender": [
    {
      "where": { "href_matches": "/products/*" },
      "eagerness": "moderate"
    }
  ]
}
</script>

<a href="/products/42">Product 42</a>
<a href="/products/43">Product 43</a>

<!-- DevTools → Application → Speculative loads:
     - 어떤 URL이 prerender 시도/성공/실패했는지 확인
     - 활성화(activation) 시 즉시 표시 확인
-->
```

### 실험 3: Quicklink 적용

```html
<script type="module">
  import { listen } from 'https://cdn.skypack.dev/quicklink';
  
  listen({
    origins: [location.host],
    ignores: [/\/api\//, /\/admin\//]
  });
</script>

<!-- 스크롤하면서 viewport에 들어오는 링크만 prefetch -->
<!-- DevTools에서 prefetch 요청 발생 패턴 관찰 -->
```

### 실험 4: prerender 페이지의 JS 동작 검사

```javascript
// 다음 페이지의 entry script
console.log('document.prerendering:', document.prerendering);
// true면 백그라운드 렌더링 중

if (document.prerendering) {
  console.log('[prerender] 부수효과 보류');
  document.addEventListener('prerenderingchange', () => {
    console.log('[activated] 실제 사용자 도착');
    // analytics, autoplay 등 시작
    initAnalytics();
  });
} else {
  initAnalytics();
}

// 측정:
//   prerender된 페이지의 LCP: < 50ms (이미 paint 완료)
//   prerender 없는 페이지의 LCP: ~800ms
//   차이가 곧 prerender의 효과
```

### 실험 5: Save-Data 시뮬레이션

```javascript
// Chrome DevTools → Network → 'Slow 3G' + 'Save data'
// 또는 chrome://settings/data 에서 Data Saver 활성화

// 서버에서 헤더 확인
app.get('*', (req, res, next) => {
  console.log('Save-Data:', req.get('Save-Data'));
  // 'on'이면 prefetch/prerender 마크업 생략
  res.locals.lowData = req.get('Save-Data') === 'on';
  next();
});
```

---

## 📊 before/after 정량 비교

```
시나리오: 뉴스 사이트 메인 → 기사 상세 페이지 이동

[Before — prefetch 없음]
  메인 머무는 시간: 평균 8초
  기사 클릭 → 로드:
    HTML: 200ms (TTFB)
    CSS/JS: 300ms
    LCP 이미지: 400ms
    총 LCP: 900ms
  체감: "느림", 클릭 후 흰 화면

[After A — link rel=prefetch (메인 페이지 상위 5개 기사)]
  메인 idle 시 5개 기사 HTML+자산 prefetch (~150KB × 5)
  클릭 시 from prefetch cache → 200ms
  LCP: 350ms
  → 60% 단축
  
  적중률 (사용자가 prefetch된 기사 중 하나 클릭): 평균 40%
  헛수고 prefetch 트래픽: 60% × 5 × 150KB = 450KB

[After B — Speculation Rules prerender (moderate eagerness)]
  hover 200ms → 백그라운드 렌더링 시작
  클릭 시 → 백그라운드 페이지 activation
  LCP: < 100ms (이미 paint)
  → 90% 단축
  
  헛수고 prerender (hover만 하고 클릭 안 함): 50% 정도
  → 메모리/CPU 더 많이 소비

[After C — B + Save-Data 체크 + Quicklink viewport]
  모바일/저속 환경: prefetch 비활성
  데스크탑/고속: viewport 진입 + hover 시 prerender
  적중률: 70%+ (사용자가 본 링크만)
  헛수고: 30%
  최적 균형

Chrome 실측 데이터 (Google):
  Speculation Rules 적용 사이트 평균 LCP 30~80% 단축
  bounce rate 5~15% 감소 (사용자 이탈 줄어듦)
```

---

## 🤔 트레이드오프

```
prefetch:
  ✅ 적중 시 RTT 0
  ✅ 우선순위 낮아 현재 페이지 방해 안 함
  ❌ 적중 안 하면 낭비된 트래픽
  ❌ no-store 자원에는 효과 없음
  → 다음 페이지 예측이 어느 정도 확실할 때

prerender:
  ✅ 적중 시 거의 즉시 표시 (LCP < 100ms)
  ✅ JS, layout, paint 다 끝나있음
  ❌ 적중 안 하면 백그라운드 페이지 풀 렌더링 낭비
  ❌ analytics 등 부수효과 처리 복잡 (document.prerendering 체크)
  ❌ 메모리/CPU 부담 큼
  → 확실히 갈 페이지만 (eagerness: conservative 권장)

Speculation Rules API:
  ✅ 명시적 규칙, 동적 매칭(selector_matches)
  ✅ eagerness로 시그널 강도 제어
  ✅ Chrome/Edge 적극 지원
  ❌ Safari/Firefox 미지원 (2026 기준)
  → 점진적 향상 (모든 브라우저에 적용 안 됨)

Quicklink / instant.page:
  ✅ 모든 브라우저 호환
  ✅ Save-Data, network 자동 체크
  ❌ JS 실행 비용
  ❌ prerender 수준의 즉시성은 안 됨 (prefetch 한계)
  → Safari/Firefox 폴백 또는 prefetch 전략

데이터 비용:
  데스크탑 광대역: 비용 무시 가능
  모바일 셀룰러: Save-Data 존중 필수
  종량제 사용자: prefetch가 적개심으로 받아들여질 수 있음
  → 항상 Save-Data + effectiveType 체크
```

---

## 📌 핵심 정리

```
3단계 예측
  preload    — 현재 페이지 자원 (Ch 5)
  prefetch   — 다음 페이지 자원 (HTTP cache 채움)
  prerender  — 다음 페이지 자체 (백그라운드 렌더링)

뒤로 갈수록 적중 시 효과 ↑, 빗나가면 낭비 ↑

Speculation Rules API
  <script type="speculationrules"> JSON으로 규칙 선언
  type: prefetch / prerender
  eagerness: immediate / eager / moderate / conservative
  where: href_matches, selector_matches로 동적 매칭

eagerness 트리거(대략)
  immediate     즉시
  eager         hover 100ms
  moderate      hover 200ms 또는 touchstart
  conservative  pointerdown / click 직전

prerender 페이지의 JS
  document.prerendering === true 동안 부수효과 보류
  prerenderingchange 이벤트로 활성화 시점 감지
  analytics, autoplay 등은 활성화 후 실행

휴리스틱 라이브러리
  Quicklink     — viewport 기반, 점진적
  instant.page  — hover 65ms 임계
  둘 다 Save-Data 자동 존중

모바일/데이터 인지
  navigator.connection.saveData
  navigator.connection.effectiveType
  prefetch는 데스크탑/고속에 더 적합
  서버는 Save-Data 헤더 보고 prefetch 마크업 생략
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 페이지에서 상위 인기 기사 10개에 `<link rel="prefetch">`를 걸었다. 사용자 평균 클릭률(CTR)이 15%다. 효과적인가? 어떤 지표를 봐야 하며, 어떻게 개선할 수 있는가?

**Q2.** Speculation Rules의 prerender를 적용했더니 Google Analytics의 페이지뷰 수가 평소보다 30% 증가했다. 무엇이 잘못됐고, 어떻게 수정해야 하는가?

**Q3.** Quicklink로 viewport prefetch를 적용한 뉴스 사이트가 모바일 사용자에게서 데이터 사용량 증가 항의를 받았다. 문제 원인은 무엇이며, 모바일 사용자의 prefetch 적용률을 어떻게 측정·제어할 수 있는가?

> 💡 **해설**
>
> **Q1.** CTR 15%는 prefetch 비용 대비 효과를 보면 결정된다. 평균적인 다음 페이지 자원 200KB라 가정 시, 10개 prefetch = 2MB 다운로드 비용. 1.5명이 적중(15%×10) → 평균 1.5×LCP 단축 효과. 효과: 사용자당 데이터 비용 2MB vs 평균 500ms LCP 단축. 데스크탑이라면 좋은 거래, 모바일이면 의문. 개선 방향: (1) **prefetch 범위 축소** — 상위 3개로 줄이면 CTR이 보통 더 높음(상위 노출 효과). 60KB × 3 = 180KB로 비용 1/10. (2) **Speculation Rules의 moderate eagerness** — hover만 한 링크에 prefetch → 적중률 50%+로 상승. (3) 측정 지표: prefetch hit rate(navigationTiming의 nextHopProtocol/serverTiming 활용), 사용자 LCP 분포(p75/p95), 데이터 사용량(전체 트래픽 대비 prefetch 비율). (4) hit rate가 30% 미만이면 prefetch 대상 줄이거나 휴리스틱(hover, viewport)으로 전환.
>
> **Q2.** prerender된 페이지에서 GA 스크립트가 자동 실행되어 페이지뷰가 잘못 집계된 것이 원인이다. 사용자가 실제로 방문하지 않은 페이지도 prerender만 됐어도 pageview로 카운트된다. 수정: prerender 페이지의 GA 초기화 코드를 `document.prerendering` 가드로 보호해야 한다. ```javascript
> if (document.prerendering) {
>   document.addEventListener('prerenderingchange', sendGAPageView);
> } else {
>   sendGAPageView();
> }
> ```
> GA4의 경우 자동 페이지뷰 측정을 비활성화하고 수동으로 `gtag('event', 'page_view')`를 prerenderingchange 후에 호출하는 것이 안전하다. 또는 GA의 enhanced measurement에서 prerender 인식 옵션을 활성화한다. 추가로 autoplay video, AB 테스트 노출 기록, ad impression 등 부수효과가 있는 모든 스크립트에 같은 가드 적용 필요.
>
> **Q3.** Quicklink는 기본적으로 `Save-Data` 헤더와 `effectiveType` 체크가 포함되어 있지만, 두 가지 한계가 있다. (1) **사용자가 Data Saver를 켜지 않으면** Save-Data가 'on'이 아니다 — 한국/일본 모바일 사용자 대부분은 이 옵션을 모른다. (2) **effectiveType은 RTT/대역폭 추정치**라 4G 셀룰러는 '4g'로 분류되어 prefetch가 활성화되지만 종량제 요금에서는 부담이다. 측정·제어: (a) **사용자 에이전트로 모바일 식별** → 모바일은 prefetch 임계 더 엄격(예: viewport만, hover는 비활성). (b) **prefetch 트래픽을 별도 헤더로 표시** (`Sec-Purpose: prefetch`) → 서버 로그에서 비율 측정. (c) Quicklink 옵션: `throttle: 1`, `limit: 3`으로 동시/총 prefetch 수 제한. (d) **사용자 설정 제공** — "데이터 절약 모드" 토글로 명시적 opt-out. (e) **measurement**: Real User Monitoring으로 `transferSize`와 `decodedBodySize` 차이, `Sec-Purpose` 헤더 비율을 집계해 prefetch가 차지하는 트래픽 % 파악. 일반적으로 prefetch가 전체 트래픽의 10~20%를 넘으면 과한 것으로 본다.

---

<div align="center">

**[⬅️ 이전: Service Worker 캐싱](./04-service-worker.md)** | **[다음: Chapter 7 — Lab vs Field ➡️](../measurement-monitoring/01-lab-vs-field.md)**

</div>
