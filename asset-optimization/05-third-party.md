# 서드파티 최적화 — facade·async/defer·partytown의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- GTM 컨테이너 1줄 추가가 실제로 얼마나 많은 외부 스크립트를 끌고 들어오는가?
- `<script async>`, `<script defer>`, `<script type="module">`는 파싱·실행 타이밍이 어떻게 다른가?
- facade 패턴(YouTube placeholder, lite-youtube-embed, Map static image)은 어떤 원리로 메인 스레드를 보호하는가?
- partytown은 어떻게 third-party 스크립트를 Web Worker로 이전하면서 DOM 접근 환상을 만드는가?
- 서드파티의 진짜 비용을 어떻게 측정하고 ROI를 평가하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 서드파티가 메인 스레드의 50%를 점유한다

```
HTTP Archive (2024) 평균:
  페이지당 서드파티 도메인:    ~30개
  서드파티 JS 전송량:           ~480KB
  서드파티 메인 스레드 점유:    ~890ms (모바일 P75)

상위 서드파티(third-party-web 데이터셋):
  Google Tag Manager:           ~50KB + 의존 스크립트들
  Google Analytics:             ~50KB
  Facebook Pixel:               ~70KB
  Hotjar:                       ~140KB + recording
  Intercom:                     ~200KB + chat widget
  YouTube embed:                ~580KB (썸네일 1장이라도 풀 player 로드)

이 모두가 메인 스레드에서 실행되어 INP를 악화시킨다.
```

```
서드파티 최적화 4가지 축:
  [1] 측정: 누가 얼마나 점유하는지 정량화
  [2] 지연: async/defer/모듈로 파싱 차단 회피
  [3] 위장: facade로 진짜 위젯은 사용자 의도가 있을 때만
  [4] 격리: Web Worker(partytown), iframe sandbox로 메인 스레드 보호
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: GTM "한 줄"이 가져오는 진짜 비용

```html
<!-- ❌ "GTM은 그냥 1개 스크립트인 줄" -->
<script>(function(w,d,s,l,i){...})(window,document,'script','dataLayer','GTM-XXXX');</script>

<!-- 실제 워터폴:
     [1] gtm.js (~80KB)
     [2] gtm.js가 컨테이너에 정의된 태그들을 로드
         - Google Analytics 4 (~50KB)
         - Facebook Pixel (~70KB)
         - Hotjar (~140KB)
         - Linkedin Insight (~30KB)
         - 광고 픽셀들 (~20KB × N)
         - Custom HTML 태그들 (어떤 코드든 실행 가능)
     [3] 각 태그가 또 다른 도메인의 스크립트 로드
     → 1줄이 실제로는 20+ 스크립트, ~600KB, ~1.5s 메인 스레드 -->
```

### Before: YouTube embed 그대로 사용

```html
<!-- ❌ YouTube embed iframe -->
<iframe
  width="560" height="315"
  src="https://www.youtube.com/embed/dQw4w9WgXcQ"
  frameborder="0" allowfullscreen></iframe>

<!-- 결과 (사용자가 재생 버튼을 누르기 전):
     [1] iframe 로드 → YouTube 도메인 fetch
     [2] YouTube player JS ~580KB
     [3] CSS, 광고 모듈, 트래킹 모듈
     [4] 메인 페이지의 LCP/INP에 직접 영향
     → 영상을 안 보는 사용자에게도 풀 비용 -->
```

### Before: 동기 스크립트로 추가

```html
<!-- ❌ <head>에 동기 스크립트 -->
<script src="https://cdn.example.com/widget.js"></script>
<!-- HTML 파싱이 widget.js 다운로드+실행이 끝날 때까지 차단
     → FCP/LCP 직접 지연 -->

<!-- ❌ async/defer 없는 third-party -->
<script src="https://www.googletagmanager.com/gtag/js?id=G-XXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXX');
</script>
```

### Before: chat widget이 첫 페인트에 로드

```html
<!-- ❌ Intercom: 페이지 로드 즉시 -->
<script>
(function(){var w=window;var ic=w.Intercom;...})()
</script>
<!-- Intercom 풀 위젯 ~200KB, ~400ms 메인 스레드
     사용자의 90%는 채팅을 안 쓰는데도 풀 로드 -->
```

---

## ✨ 올바른 이해와 사용

### After: async/defer/module의 정확한 선택

```html
<!-- async: 다운로드 비동기, 다운로드 끝나면 즉시 실행 (HTML 파싱 일시 중단) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXX"></script>
<!-- 적합: 다른 스크립트와 의존관계 없는 분석 스크립트
     주의: 실행 순서 보장 안 됨, DOMContentLoaded 차단 가능 -->

<!-- defer: 다운로드 비동기, HTML 파싱 끝난 후 DOMContentLoaded 직전에 실행 -->
<script defer src="/app.js"></script>
<script defer src="/widget.js"></script>
<!-- 적합: 앱 코드, DOM 의존 스크립트
     보장: 선언 순서대로 실행, 파싱 차단 X -->

<!-- type=module: 자동으로 defer 동작 + ESM -->
<script type="module" src="/app.js"></script>
<!-- 적합: 모던 ESM 앱
     자동 defer + CORS 강제 + 단일 실행 -->

<!-- nomodule: ESM 미지원 브라우저용 fallback -->
<script nomodule src="/app-legacy.js"></script>
```

```
실행 타이밍 비교:

기본(블로킹):
  HTML─────[fetch+exec]──────────────────────HTML
                                              parsing 재개

async:
  HTML─────────────[fetch]
                          [exec]─HTML─────────
                                              ←DOMContentLoaded
defer:
  HTML───────────────────────────────────HTML
        [fetch]                              [exec]─DOMContentLoaded

type=module: defer와 동일
```

### After: facade 패턴 (YouTube)

```html
<!-- ✅ lite-youtube-embed (Paul Irish) -->
<script type="module" src="/lite-yt-embed.js"></script>
<link rel="stylesheet" href="/lite-yt-embed.css">

<lite-youtube videoid="dQw4w9WgXcQ" playlabel="재생: 영상 제목"></lite-youtube>

<!-- 동작:
     [1] 페이지 로드 시: 썸네일 이미지(~30KB)만 표시 + 재생 버튼 오버레이
     [2] 사용자가 클릭 시: 실제 iframe 동적 생성
     [3] YouTube 풀 player가 그 시점에 로드

     절감:
     - 580KB → 30KB (초기, -95%)
     - 사용자가 재생 안 하면 영원히 풀 로드 안 됨
     - LCP/INP에 영향 0 -->
```

### After: 지도 facade

```html
<!-- ❌ Google Maps iframe 즉시 로드: ~1MB -->
<!-- ✅ static image로 시작, 클릭 시 인터랙티브 지도 -->

<div class="map-facade" onclick="loadInteractiveMap()">
  <img
    src="https://maps.googleapis.com/maps/api/staticmap?center=37.5665,126.9780&zoom=14&size=600x400&markers=color:red%7C37.5665,126.9780&key=API_KEY"
    alt="지도"
    width="600" height="400">
  <button class="map-cta">인터랙티브 지도 열기</button>
</div>

<script>
function loadInteractiveMap() {
  const div = document.querySelector('.map-facade');
  div.innerHTML = `<iframe src="https://www.google.com/maps/embed?..." ...></iframe>`;
}
</script>
```

### After: chat widget을 사용자 액션 시점에

```html
<!-- ✅ 채팅 버튼은 가벼운 자체 컴포넌트, 클릭 시 실제 위젯 로드 -->
<button id="chat-launcher" onclick="loadIntercom()">
  💬 도움이 필요하신가요?
</button>

<script>
function loadIntercom() {
  // 동적 로드
  const s = document.createElement('script');
  s.src = 'https://widget.intercom.io/widget/APP_ID';
  s.async = true;
  s.onload = () => window.Intercom('boot', { app_id: 'APP_ID' });
  document.head.appendChild(s);
  // 클릭 후 ~500ms 지연, 하지만 99% 사용자는 클릭 안 함
}
</script>
```

### After: iframe sandbox로 격리

```html
<!-- ✅ third-party 위젯을 sandbox iframe에 격리 -->
<iframe
  src="/widget-wrapper.html"
  sandbox="allow-scripts allow-same-origin"
  loading="lazy"
  width="300" height="500">
</iframe>

<!-- iframe 내부에서만 third-party 실행 → 메인 페이지의 메인 스레드 보호
     단점: 메인 페이지와의 통신은 postMessage로만 -->
```

### After: partytown으로 worker thread 이전

```html
<!-- ✅ Partytown: third-party를 Web Worker에서 실행 -->
<script type="module" src="/~partytown/partytown.js"></script>

<!-- 기존 GTM/GA 스크립트의 type만 변경 -->
<script type="text/partytown">
  /* gtag, GTM bootstrap */
</script>

<!-- 동작 원리:
     [1] partytown이 type="text/partytown" 스크립트를 가로챔
     [2] Web Worker 생성, 그 안에서 third-party 실행
     [3] Worker는 DOM에 접근 불가
     [4] partytown이 proxy로 DOM API 호출을 메인 스레드로 forward
         → service worker가 sync XHR로 메인 스레드의 DOM 상태 동기 응답
     [5] third-party 입장에선 일반 환경처럼 보임

     효과:
     - third-party의 JS 실행이 메인 스레드 점유 0
     - INP, LCP에 영향 없음

     트레이드오프:
     - 일부 third-party는 partytown 환경에서 깨짐 (직접 DOM 의존)
     - 디버깅 복잡 -->
```

---

## 🔬 내부 동작 원리

### 1. third-party-web 데이터셋

```
HTTP Archive 산하 third-party-web 프로젝트:
  실제 웹 페이지 크롤링 결과로 도메인별 메인 스레드 점유 통계
  https://www.thirdpartyweb.today/

상위 카테고리:
  Tag Manager:    GTM (avg 198ms main thread)
  Analytics:      GA, Adobe (avg 134ms)
  Ad Networks:    Doubleclick (avg 286ms)
  Customer Success: Intercom, Drift (avg 412ms)
  Video:          YouTube (avg 521ms)
  CDN/Other

리포트 확인:
  Lighthouse → "Third-party usage" 섹션
  PageSpeed Insights → "Reduce the impact of third-party code"
```

### 2. Request Map으로 의존성 시각화

```
도구: requestmap.webperf.tools
입력: URL
출력: 도메인 그래프 (각 노드 = 도메인, 엣지 = 호출 관계)

예: example.com 분석 결과
  example.com
    ├─ googletagmanager.com
    │    ├─ google-analytics.com
    │    ├─ facebook.net
    │    ├─ hotjar.com
    │    │    └─ script.hotjar.com
    │    └─ linkedin.com
    ├─ youtube.com
    │    ├─ ytimg.com
    │    └─ doubleclick.net
    └─ intercom.io
         ├─ intercomcdn.com
         └─ intercomassets.com

GTM 1줄 → 노드 20개, 도메인 15개
```

### 3. async vs defer 내부 동작

```
HTML 파서의 동작:
  <script src=…>: 파서가 다운로드 완료까지 대기 → 실행 → 파싱 재개 (블로킹)

  <script async src=…>:
    [1] 파서가 fetch 시작 (별도 스레드)
    [2] 파싱은 계속
    [3] fetch 완료되는 즉시 파싱을 *일시 중단*하고 실행
    [4] 실행 완료 후 파싱 재개
    → 실행 순서 비결정적, DOMContentLoaded 차단 가능

  <script defer src=…>:
    [1] 파서가 fetch 시작
    [2] 파싱 계속
    [3] HTML 파싱 완료 후 DOMContentLoaded 직전에 실행
    [4] 선언 순서대로 실행 보장
    → DOM 준비된 후 실행, DOMContentLoaded는 모든 defer 완료 후

  <script type="module">:
    자동으로 defer 동작
    + CORS 모드 (cross-origin은 명시적 CORS 헤더 필요)
    + 같은 URL은 한 번만 실행
    + 모듈 그래프 전체 fetch 후 실행
```

### 4. facade 패턴 메커니즘

```
lite-youtube-embed 동작:
  [1] HTML에 <lite-youtube videoid="..."> Custom Element
  [2] 페이지 로드 시 썸네일 표시: img.youtube.com/vi/{id}/hqdefault.jpg
      (단순 이미지 + CSS 재생 버튼)
  [3] 사용자가 클릭 → JS가 실행
  [4] iframe 동적 생성, src="https://www.youtube.com/embed/{id}?autoplay=1"
  [5] YouTube player가 그제야 로드되어 재생

핵심: "보이는 것"과 "실제 위젯"의 분리
     사용자 의도(클릭)가 비용 발생의 트리거
     안 누르면 영원히 비용 0
```

### 5. partytown 아키텍처

```
구성 요소:
  [1] Main Thread: 일반 페이지
  [2] Web Worker: third-party 스크립트 실행 환경
  [3] Service Worker: Worker ↔ Main 간 sync 통신 중계

DOM 접근 시뮬레이션:
  Worker 코드:
    document.title = "Hello"

  실제 동작:
    [1] partytown proxy가 호출을 가로챔
    [2] postMessage로 Main에 전송
    [3] Main이 실제 document.title = "Hello" 실행
    [4] 결과를 Worker에 응답

동기 API 처리:
    document.cookie 같은 동기 read는 sync XHR로 처리
    [1] Worker가 sync XHR 발사
    [2] Service Worker가 가로채서 Main에 요청
    [3] Main이 응답 → SW가 XHR 응답으로 반환
    → Worker 입장에선 동기 read처럼 보임

성능:
  third-party 코드 자체는 Worker에서 실행 → 메인 스레드 점유 0
  단, DOM 접근이 잦으면 postMessage 비용 누적
  → GTM/GA/Hotjar처럼 주로 이벤트 발사하는 스크립트에 효과적
```

---

## 💻 실험으로 확인하기

### 실험 1: 서드파티 영향 측정

```javascript
// PerformanceObserver로 long task 출처 측정
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('long task:', entry.duration, 'ms', entry);
    // attribution으로 어떤 스크립트인지 확인 (Chrome)
  }
}).observe({ type: 'longtask', buffered: true });

// Lighthouse → "Third-party usage" → 도메인별 점유 시간
// WebPageTest → "Domains" view
```

### 실험 2: YouTube embed → lite-youtube

```html
<!-- Before -->
<iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" width="560" height="315"></iframe>

<!-- After -->
<lite-youtube videoid="dQw4w9WgXcQ" style="background-image: url(...thumb.jpg)"></lite-youtube>
```

```
WebPageTest (Cable, Chrome):
  Before:
    초기 전송: 1.8MB, LCP 3.2s, TBT 850ms
  After:
    초기 전송: 80KB, LCP 1.4s, TBT 120ms
  → 영상을 안 보는 사용자에게는 풀 절감
```

### 실험 3: partytown 도입 효과

```html
<!-- Before: GTM이 메인 스레드 점유 -->
<script async src="https://www.googletagmanager.com/gtm.js?id=GTM-XXX"></script>

<!-- After: partytown으로 worker로 이전 -->
<script type="module" src="/~partytown/partytown.js"></script>
<script type="text/partytown" src="https://www.googletagmanager.com/gtm.js?id=GTM-XXX"></script>
```

```
INP 측정 (RUM):
  Before: P75 280ms
  After:  P75 95ms (-66%)
  TBT:    Before 920ms → After 110ms
```

### 실험 4: chat widget facade

```html
<!-- Before: 즉시 Intercom 풀 위젯 -->
<!-- After: 가벼운 버튼, 클릭 시 로드 -->

<button id="chat-fab" aria-label="채팅 열기">💬</button>
<script>
document.getElementById('chat-fab').addEventListener('click', () => {
  if (window.Intercom) return window.Intercom('show');
  const s = document.createElement('script');
  s.src = 'https://widget.intercom.io/widget/APP_ID';
  s.onload = () => {
    window.Intercom('boot', { app_id: 'APP_ID' });
    window.Intercom('show');
  };
  document.head.appendChild(s);
});
</script>
```

```
Before:
  페이지 로드 시 Intercom 200KB + ~400ms 메인 스레드
After:
  페이지 로드 시 0
  클릭 시: ~500ms 지연 후 채팅 열림
  채팅 안 쓰는 90% 사용자: 비용 0
```

---

## 📊 before/after 정량 비교

```
사례: 미디어/뉴스 사이트

Before:
  서드파티 도메인:    37개
  서드파티 전송량:    640KB
  서드파티 메인 스레드: 1850ms (P75)
  LCP:                4.1s
  INP P75:            340ms

After:
  Step 1: YouTube → lite-youtube (-580KB lazy)
  Step 2: Intercom → 클릭 시 로드
  Step 3: Hotjar → 30% 샘플링만
  Step 4: GTM → partytown (worker)
  Step 5: 광고 픽셀 → defer

  서드파티 도메인:    37개 (변동 없음, 단 lazy/worker)
  서드파티 전송량:    160KB initial (-75%)
  메인 스레드 점유:    280ms (-85%)
  LCP:                1.8s (-56%)
  INP P75:            105ms (-69%)
```

---

## 🤔 트레이드오프

```
facade 패턴:
  ✅ 사용자 의도 없이 비용 0
  ✅ 단순 구현 (HTML/JS 몇 줄)
  ❌ 클릭 후 ~수백 ms 지연
  ❌ 일부 위젯은 facade UI를 직접 구현해야
  → YouTube, Map, Chat 같이 클릭률 낮은 위젯에 적합

partytown:
  ✅ third-party 메인 스레드 점유 ~0
  ❌ DOM에 직접 접근하는 스크립트 깨질 수 있음
  ❌ 디버깅 복잡 (Worker 환경, sync XHR)
  ❌ 일부 third-party 공식 미지원
  → GTM, GA, Hotjar처럼 이벤트 위주 스크립트에 효과적

iframe sandbox:
  ✅ 완전한 격리 (메모리, 메인 스레드)
  ✅ 보안 (CSP, sandbox 속성)
  ❌ 메인 페이지와 통신은 postMessage만
  ❌ iframe 자체 로드 비용
  → 광고, 위젯, 제3자 콘텐츠에 적합

async/defer 선택:
  async: 독립 분석 스크립트 (GA, GTM)
  defer: 앱 코드, DOM 의존
  type=module: 모던 ESM
  → 기본은 defer, 분석은 async

GTM 자체 검토:
  ✅ 마케팅팀이 코드 배포 없이 태그 추가
  ❌ 무분별한 태그 추가로 페이지 무겁게 만들기 쉬움
  → 거버넌스 필요, 또는 server-side GTM(sGTM)으로 이전
```

---

## 📌 핵심 정리

```
서드파티 측정
  third-party-web 데이터셋
  Lighthouse "Third-party usage"
  WebPageTest "Domains" / Request Map
  PerformanceObserver longtask + attribution

스크립트 로딩
  async:    독립적, 빠른 실행 (분석)
  defer:    DOM 의존, 순서 보장 (앱 코드)
  module:   자동 defer + ESM
  blocking: <script src=…> 단독 → 금지

facade 패턴
  YouTube: lite-youtube-embed
  Map:     static image + 클릭 시 인터랙티브
  Chat:    버튼 + 클릭 시 위젯 로드
  → 사용자 의도가 비용의 트리거

partytown
  third-party를 Web Worker로 이전
  DOM 접근은 proxy로 메인 forward
  GTM, GA, Hotjar 등 이벤트 위주에 적합
  복잡한 third-party는 호환성 검증 필요

격리
  iframe sandbox로 위젯 격리
  Shadow DOM으로 CSS 격리
  CSP로 임의 스크립트 차단
```

---

## 🤔 생각해볼 문제

**Q1.** `<script async>`로 GA를 추가했더니 첫 로드 시 가끔 추적 이벤트가 누락된다. 원인과 해결 방법은?

**Q2.** partytown으로 GTM을 worker로 이전했더니 일부 커스텀 HTML 태그(직접 `document.write`)가 동작 안 한다. 어떻게 진단하고 어떤 대안이 있는가?

**Q3.** 마케팅팀이 GTM에 새 태그를 추가했더니 INP가 P75 120ms → 280ms로 악화됐다. 어떤 워크플로우로 거버넌스를 만들고, 측정·차단·롤백을 어떻게 자동화하겠는가?

> 💡 **해설**
>
> **Q1.** `async`는 실행 순서를 보장하지 않는다. GA 스크립트(`gtag.js`)가 로드되기 전에 페이지 안의 `gtag('event', ...)` 호출이 실행되면 `gtag is not defined` 또는 호출이 누락된다. 해결: (1) **gtag stub 선언**을 동기 inline script로 GA `<script async>` *앞에* 둔다. `window.dataLayer = window.dataLayer || []; function gtag(){dataLayer.push(arguments);}` — 이렇게 하면 gtag는 즉시 존재하고, 호출은 dataLayer에 쌓이며, async로 로드된 GA가 나중에 dataLayer를 소비한다. (2) `defer`로 바꾸면 순서가 보장되지만 실행이 DOMContentLoaded까지 지연된다. GA는 가능한 한 빨리 페이지뷰를 기록해야 하므로 보통 `async` + stub 패턴이 표준이다. (3) 가장 근본은 **dataLayer 기반 통신** — third-party 스크립트 로드 여부와 무관하게 이벤트는 dataLayer에 push하면 늦게 도착한 GA가 모두 처리한다.
>
> **Q2.** partytown은 Web Worker 환경이라 `document.write`, `window.alert`, 일부 동기 DOM 호출이 호환되지 않거나 매우 느리다. 진단: (1) 브라우저 콘솔에서 partytown 관련 경고/에러 확인 — partytown은 호환 안 되는 API 호출을 로깅한다. (2) `partytownConfig`의 `debug: true`로 모든 proxy 호출을 trace. (3) 깨진 태그를 비활성화하며 이진 탐색. 대안: (a) `document.write` 사용 태그는 partytown에서 제외 — 해당 스크립트는 `type="text/partytown"`을 빼고 일반 `async`로 로드. (b) `document.write` 자체를 동적 DOM API(`createElement` + `appendChild`)로 다시 작성하도록 GTM에서 커스텀 HTML 태그 수정. (c) **server-side GTM(sGTM)**으로 이전 — 마케팅 태그를 서버에서 처리하여 클라이언트 부담을 근본 제거. partytown은 silver bullet이 아니라 호환 가능한 third-party에만 적용해야 한다.
>
> **Q3.** 거버넌스 구조: (1) **GTM workspace + version 관리** — preview 모드와 staging 환경에서 모든 변경 검증. (2) **자동 측정 파이프라인** — 매일 Lighthouse CI 또는 WebPageTest API로 핵심 페이지의 LCP/INP/TBT 측정, 임계치(예: INP P75 > 200ms) 초과 시 Slack 알림. (3) **Performance budget 게이트** — sGTM 또는 CDN edge worker에서 페이지 무게(third-party JS 합계)가 budget 초과면 자동 차단. (4) **태그 카탈로그** — 모든 활성 태그의 비용(KB, ms)을 third-party-web 또는 자체 측정으로 카탈로그화. 새 태그 추가 PR(GTM 변경 ticket)에 예상 비용 명시 의무. (5) **롤백 자동화** — 배포 후 30분 RUM에서 INP P75가 baseline 대비 +20% 이상이면 GTM container의 이전 버전으로 자동 롤백(GTM API). (6) **샘플링** — Hotjar/세션 리코딩은 5~10% 샘플링으로 비용 감소. 근본 해결로 점진적으로 **server-side GTM**으로 이전 — 마케팅 태그를 서버에서 처리하면 클라이언트는 분석 페이로드 1개만 전송, third-party JS 대부분 제거 가능.

---

<div align="center">

**[⬅️ 이전: CSS](./04-css.md)** | **[다음: 우선순위 ➡️](./06-prioritization.md)**

</div>
