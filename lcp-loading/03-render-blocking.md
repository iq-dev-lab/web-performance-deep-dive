# 렌더 차단 리소스 — CSS와 JS가 첫 페인트를 막는 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<head>`의 외부 CSS와 동기 `<script>`가 첫 페인트를 차단하는 정확한 단계는?
- "Critical CSS 인라인화"가 왜 첫 페인트를 가장 크게 단축시키는가?
- `<link rel="stylesheet" media="print" onload="this.media='all'">` 트릭의 원리는?
- `async` vs `defer` vs `type="module"`의 다운로드/실행/파싱 차단 양상 차이는?
- 웹폰트 로딩 시 FOIT(Flash of Invisible Text)는 왜 LCP를 늦추며 어떻게 방어하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 안전한 paint를 위해 브라우저는 일부러 기다린다

브라우저는 화면이 "올바른" 모습으로 그려지길 원한다. 그래서 다음 조건이 충족되기 전엔 첫 페인트를 미룬다.

```
첫 페인트(FCP) 전제 조건:
  [1] DOM이 일정 부분 빌드됨 (text/element 노드 있음)
  [2] CSSOM이 완전히 빌드됨 (모든 CSS 규칙 알고 있음)
  [3] head 안의 모든 동기 <script>가 실행 완료
      (스크립트가 DOM이나 CSS를 바꿀 수 있으므로)

위 조건 하나라도 미충족 → 페인트 보류
→ "화이트 스크린" 시간 증가
→ FCP/LCP 둘 다 지연
```

### 실제 영향 — `<head>`에 무엇이 있느냐가 LCP를 결정한다

```html
<!-- 시나리오 A: 차단 리소스 가득 -->
<head>
  <link rel="stylesheet" href="bootstrap.css">    <!-- 200KB -->
  <link rel="stylesheet" href="theme.css">        <!-- 80KB -->
  <link rel="stylesheet" href="custom.css">       <!-- 30KB -->
  <script src="jquery.min.js"></script>           <!-- 90KB, 동기 -->
  <script src="analytics.js"></script>            <!-- 120KB, 동기 -->
</head>
<!-- → CSSOM 빌드 대기 ~600ms + 두 JS 다운/실행 ~400ms -->
<!-- → 첫 페인트는 빨라야 1초 후, 보통 1.5초 -->

<!-- 시나리오 B: critical만 inline, 나머지는 비차단 -->
<head>
  <style>/* 인라인 critical CSS, 14KB */</style>
  <link rel="stylesheet" href="full.css" media="print" onload="this.media='all'">
  <script async src="analytics.js"></script>
</head>
<!-- → 인라인 CSS만으로 CSSOM 완성 → 200-300ms 만에 첫 페인트 가능 -->
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: `defer`를 붙이면 모든 차단이 사라진다

```html
<!-- ❌ 잘못된 이해 -->
<head>
  <script defer src="huge-bundle.js"></script>  <!-- 안전? -->
  <link rel="stylesheet" href="main.css">       <!-- 이건 그대로 -->
</head>
<!-- defer는 JS의 "HTML 파싱 차단"을 없애지만 -->
<!-- 1. 다운로드 대역폭은 그대로 소비 → LCP 이미지와 경쟁 -->
<!-- 2. CSS는 여전히 render-blocking → 외부 CSS 자체가 병목 -->
<!-- 3. defer 스크립트가 DOMContentLoaded 전에 실행 → main thread 점유 -->
```

### Before: 외부 CSS는 항상 `<head>`에 둬야 한다

```html
<!-- ❌ 모두 head에 두면 모두 차단 -->
<head>
  <link rel="stylesheet" href="below-the-fold.css">  <!-- 푸터용 CSS -->
  <link rel="stylesheet" href="modal.css">           <!-- 클릭 후 모달 -->
  <link rel="stylesheet" href="dashboard.css">       <!-- 로그인 후 페이지 -->
</head>
<!-- 첫 페인트와 무관한 CSS도 차단에 가담 -->
```

### Before: CSS 압축만 잘 하면 차단 시간이 줄어든다

```
❌ CSS 압축 → 다운로드 시간만 줄어듦
  → 다운로드 100ms → 60ms (40ms 절감)
  
✅ critical 분리 + 인라인
  → 첫 페인트 차단 시간 600ms → 0ms (즉시 시작 가능)
  → 효과가 10배 차이
```

---

## ✨ 올바른 이해와 사용

### After: critical CSS 인라인 + 나머지 비차단 로딩

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>최적화된 페이지</title>

  <!-- 1. critical CSS 인라인 (above-the-fold 스타일만) -->
  <style>
    /* 14KB 미만 권장 (TCP 첫 패킷에 들어감) */
    body { margin: 0; font-family: system-ui, sans-serif; }
    .hero { width: 100%; aspect-ratio: 16/9; background: #f0f0f0; }
    .hero img { width: 100%; height: 100%; object-fit: cover; }
    h1 { font-size: 2rem; margin: 1rem; }
  </style>

  <!-- 2. 나머지 CSS는 비차단으로 로딩 -->
  <link rel="preload" href="full.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="full.css"></noscript>

  <!-- 3. JS는 defer (HTML 파싱 비차단 + 순서 보장) -->
  <script defer src="app.js"></script>

  <!-- 4. 분석/광고는 async -->
  <script async src="analytics.js"></script>

  <!-- 5. LCP 이미지 preload -->
  <link rel="preload" as="image" href="hero.avif" fetchpriority="high">
</head>
<body>
  <div class="hero">
    <img src="hero.avif" alt="..." fetchpriority="high" width="1200" height="675">
  </div>
  <h1>제목</h1>
</body>
</html>
```

### After: media trick — 가장 안전한 비차단 CSS

```html
<!-- 트릭의 원리:
  media="print" → 인쇄용 스타일시트로 분류
  → 화면 페인트에 영향 없음 → render-blocking 아님
  → 다운로드는 진행됨
  onload → 다운로드 완료 시 media를 'all'로 변경
  → 이제 화면에 적용됨
-->
<link rel="stylesheet" href="theme.css"
      media="print"
      onload="this.media='all'">

<!-- noscript fallback (JS 차단된 사용자) -->
<noscript><link rel="stylesheet" href="theme.css"></noscript>
```

---

## 🔬 내부 동작 원리

### 1. CSSOM이 차단하는 정확한 단계

```
브라우저 내부 상태 머신:

[State 1] HTML 파싱 중
  → DOM 노드 생성, render-blocking 리소스 목록 갱신
  → "render-blocking" 카운트 > 0 이면 paint 보류

[State 2] <link rel="stylesheet">  발견
  → render-blocking 카운트 +1
  → 다운로드 시작 (preload scanner)

[State 3] CSS 다운로드 완료
  → 파싱 → CSSOM 빌드
  → 빌드 완료 시 render-blocking 카운트 -1

[State 4] DOM 일정 부분 + render-blocking == 0
  → Render Tree 빌드
  → Layout
  → 첫 페인트 (FCP)

→ 모든 외부 CSS가 처리되어야 카운트 0
→ 가장 느린 CSS가 FCP를 결정
```

### 2. CSSOM과 JS의 의존 관계

```javascript
// 동기 <script>가 실행되기 전에 브라우저가 하는 일:

// 1. 이 script 앞에 있는 모든 CSS의 CSSOM 빌드 대기
//    왜? script가 getComputedStyle() 호출할 수 있으므로
//    예:
//    const style = window.getComputedStyle(document.body);
//    // → CSS 규칙 다 알아야 정확한 값 반환 가능

// 2. CSSOM 완성 → script 실행
// 3. script 실행 중 DOM 변경 가능 → 다시 layout/style 재계산
// 4. script 실행 완료 → HTML 파싱 재개

// 결과: head에 동기 script가 있으면:
//   "CSS 다운로드 + CSSOM 빌드 + script 다운로드 + script 실행"
//   이 모두 직렬화되어 첫 페인트 차단
```

### 3. async vs defer vs module — 정확한 차이

```
다운로드 시작:    async ≈ defer ≈ module (Preload Scanner가 즉시)
HTML 파싱 차단:   동기 = O, async = 실행시 O, defer = X, module = X
실행 순서 보장:   동기 = O, async = X (도착 순서), defer = O, module = O
DOMContentLoaded 전 실행: 동기 = O, async = 가능, defer = O, module = O
CSSOM 대기:      동기 = O, async = 인라인 module 외 X, defer = O 권장

[동기]
  ▓ HTML파싱 ─── [stop] ─── script 다운 ─── script 실행 ─── HTML 재개

[async]
  ▓ HTML파싱 ──────────────────────────────────────────▶
                  └─ 다운로드 ─── [stop] script 실행 ─── HTML 재개

[defer]
  ▓ HTML파싱 ────────────────────── HTML 끝 ── script 실행
                  └─ 다운로드 ──────┘

[module (=defer 기본)]
  ▓ HTML파싱 ────────────────────── HTML 끝 ── module 실행 (의존성 그래프 따라)
                  └─ import 그래프 다운로드 ──┘
```

### 4. media trick의 내부 동작

```javascript
// 브라우저가 <link media="print"> 처리하는 로직 (의사 코드):

function processLinkElement(link) {
  if (link.rel === 'stylesheet') {
    // [핵심] media 쿼리 평가
    const matches = window.matchMedia(link.media).matches;
    // matches === false (print이므로 화면 환경 불일치)

    if (matches) {
      addToRenderBlocking(link);  // render-blocking 목록 추가
    } else {
      // render-blocking 아님 → 화면에 영향 없는 CSS로 분류
      // 단, 다운로드는 시작 (Preload Scanner)
      startDownload(link, /* render-blocking */ false);
    }

    link.addEventListener('load', () => {
      // 다운로드 완료 → CSSOM에는 들어가지만 print 미디어에만 적용
      // → 화면 paint에 영향 없음
    });
  }
}

// onload="this.media='all'" 시점:
// → media 속성 변경 → 다시 matchMedia 평가
// → matches === true → CSSOM의 규칙이 화면에도 적용
// → 스타일 재계산 → 페인트
```

### 5. 폰트 로딩 — FOIT vs FOUT

```css
/* 기본 동작: font-display: auto (FOIT) */
@font-face {
  font-family: 'MyFont';
  src: url('myfont.woff2') format('woff2');
  /* font-display: auto (기본) → 폰트 도착까지 텍스트 invisible */
  /* → 텍스트 LCP 후보가 폰트 도착까지 페인트 안 됨 */
}

/* 개선: font-display: swap (FOUT) */
@font-face {
  font-family: 'MyFont';
  src: url('myfont.woff2') format('woff2');
  font-display: swap;
  /* → 즉시 fallback 폰트로 텍스트 페인트 */
  /* → 폰트 도착하면 교체 */
  /* → LCP가 텍스트면 LCP 빠르게 달성 */
}

/* 더 안전: font-display: optional (CLS도 줄임) */
@font-face {
  src: url('myfont.woff2') format('woff2');
  font-display: optional;
  /* → 100ms 안에 도착 안 하면 그냥 fallback으로 페인트 끝 */
  /* → 늦게 도착해도 교체 안 함 (CLS 방지) */
}
```

### 6. critical CSS 추출 자동화

```javascript
// critical 라이브러리 사용 예 (Node.js 빌드 시점)
import critical from 'critical';

await critical.generate({
  base: 'dist/',
  src: 'index.html',
  target: { html: 'index-critical.html' },
  width: 1300,    // 데스크톱 above-the-fold
  height: 900,
  inline: true,   // critical CSS를 HTML에 인라인
  extract: true,  // 원본 CSS에서 critical 제거
});

// 결과 HTML:
// <head>
//   <style>/* above-the-fold 스타일 자동 추출 */</style>
//   <link rel="preload" href="main.css" as="style"
//         onload="this.onload=null; this.rel='stylesheet'">
// </head>
```

---

## 💻 실험으로 확인하기

### 실험 1: Lighthouse — Render-Blocking Resources 진단

```
Chrome DevTools 절차:
  1. F12 → Lighthouse 탭
  2. Performance 체크 → Analyze
  3. "Opportunities" 섹션
     - "Eliminate render-blocking resources"
     - "Reduce unused CSS"
     - "Defer offscreen images"

각 리소스 옆 "potential savings" ms 값 확인
→ 가장 큰 savings 리소스부터 처리
```

### 실험 2: DevTools Coverage 탭 — 사용 안 되는 CSS 식별

```
Chrome DevTools 절차:
  1. F12 → Cmd+Shift+P → "Show Coverage"
  2. 새로고침 아이콘 클릭
  3. 표시되는 각 CSS 파일의 "Unused %" 확인
  4. 파일 클릭 → 빨강(사용 안 함) / 녹색(사용) 라인 확인

활용:
  - Unused 80% 넘는 CSS → critical 분리 후보
  - 모달/대시보드 등 페이지별로 다른 CSS → 코드 분할
```

### 실험 3: media trick 적용 전후 LCP 측정

```html
<!-- before.html -->
<head>
  <link rel="stylesheet" href="main.css">  <!-- 100KB, 다운로드 600ms -->
  <script type="module">
    import { onLCP } from 'https://unpkg.com/web-vitals@4?module';
    onLCP((m) => console.log('LCP:', m.value));
  </script>
</head>
```

```html
<!-- after.html -->
<head>
  <style>/* 인라인 critical 14KB */</style>
  <link rel="preload" href="main.css" as="style"
        onload="this.onload=null;this.rel='stylesheet'">
  <script type="module">
    import { onLCP } from 'https://unpkg.com/web-vitals@4?module';
    onLCP((m) => console.log('LCP:', m.value));
  </script>
</head>
```

```
실측 (Slow 4G 시뮬레이션):
  before.html: LCP ≈ 2200ms
  after.html:  LCP ≈ 850ms
  차이: ~1350ms (60% 단축)
```

---

## 📊 before/after 정량 비교

```
시나리오: 100KB CSS + 200KB JS가 모두 차단인 경우

[Before — 모두 차단]
t=0     navigation
t=200   HTML 첫 바이트
t=250   HTML 다운 완료, Preload Scanner CSS/JS 발견
t=250-650   CSS 다운 (400ms)
t=250-1050  JS 다운 (800ms)
t=680   CSSOM 빌드 완료, but JS 대기
t=1100  JS 실행 완료
t=1150  첫 페인트 (FCP)
t=1200  LCP

[After — critical inline + defer JS]
t=0     navigation
t=200   HTML 첫 바이트
t=250   HTML 다운 완료
        (인라인 CSS는 HTML 안에 있으므로 즉시 사용 가능)
t=260   CSSOM 빌드 완료 (인라인 14KB만)
t=270   첫 페인트 (FCP)  ← 880ms 단축!
t=300   LCP (히어로 이미지 preload 동시 진행)
        JS는 백그라운드 다운, 사용자 상호작용 전에 준비

FCP: 1150ms → 270ms (76% 단축)
LCP: 1200ms → 300ms (75% 단축)
```

```
폰트 로딩 영향 (LCP가 텍스트인 경우):

font-display: auto (default, FOIT):
  텍스트 LCP 후보 페인트가 폰트 도착까지 보류
  → 폰트가 800ms에 도착하면 LCP = 800ms+

font-display: swap (FOUT):
  fallback 폰트로 즉시 페인트
  → LCP = 300ms (CSSOM 완성 직후)
  → 폰트 도착 시 layout shift 가능성 (CLS는 별도 처리)

font-display: optional:
  100ms 내 도착 안 하면 fallback 고정
  → LCP = 300ms, CLS = 0
```

---

## 🤔 트레이드오프

```
critical CSS 인라인:
  ✅ 첫 페인트 즉시 가능
  ✅ 추가 왕복 없음
  ❌ HTML 크기 증가 (압축 후 14KB 권장)
  ❌ 캐시 재활용 불가 (페이지마다 동일 critical도 반복 전송)
  ❌ 빌드 파이프라인 복잡 (critical, penthouse 같은 도구)
  → SSR 환경에서 자동 추출 + 라우트별 critical 권장

media trick (media="print" onload="this.media='all'"):
  ✅ 가장 호환성 높음 (모든 브라우저)
  ✅ 추가 JS 없음
  ❌ HTML에 onload 인라인 JS → CSP 정책 위반 가능
  → CSP에 'unsafe-inline' 허용 또는 nonce 사용

defer vs async (스크립트):
  defer: 순서 보장 필요한 앱 코드, 라이브러리
  async: 분석, 광고 등 독립적인 third-party
  module: 기본 defer + ES modules 사용 시
  → 잘못 선택 시 race condition (async로 의존성 있는 코드 → 깨짐)

폰트 전략:
  swap: LCP 우선, CLS 일부 감수
  optional: LCP + CLS 모두 안전, 폰트 적용률 떨어질 수 있음
  → 본문 폰트는 optional, 브랜드 폰트는 swap + size-adjust
```

---

## 📌 핵심 정리

```
render-blocking의 정체
  외부 CSS → CSSOM 빌드 차단 → 첫 페인트 차단
  head 동기 script → CSSOM 대기 → HTML 파싱 차단

차단 제거 우선순위 (효과 큰 순)
  1. critical CSS 인라인 + media trick으로 나머지 CSS 비차단
  2. 동기 script → defer 또는 async
  3. 사용 안 하는 CSS 분할
  4. 폰트 font-display: swap 또는 optional

media trick 원리
  media="print" → render-blocking 아님 (다운만 진행)
  onload로 media='all' → CSSOM 적용

JS 로딩 모드 선택
  defer: 일반 앱 코드, 순서 중요
  async: 독립적인 3rd party
  module: ES modules (기본 defer)
  동기: 거의 사용 안 함 (legacy)

폰트 최적화
  font-display: swap → LCP 우선
  font-display: optional → CLS 우선
  preload + crossorigin (자체 호스팅 시)
```

---

## 🤔 생각해볼 문제

**Q1.** `<head>`에 `<link rel="stylesheet" href="a.css" media="print" onload="this.media='all'">`을 두고, `<body>` 안에서 a.css에 정의된 클래스를 사용했다. 사용자에게 "스타일이 입혀지지 않은 텍스트가 깜빡이는" 현상(FOUC)이 보이는가? 보인다면 어떻게 방어하는가?

**Q2.** `<script defer src="app.js">` 두 개가 순서대로 있고 두 번째 스크립트가 첫 번째에 의존한다. 만약 첫 번째 스크립트가 매우 크고 두 번째는 작아서 다운로드는 두 번째가 먼저 끝났다. 실행 순서는?

**Q3.** 브랜드 본문 폰트를 `font-display: swap`으로 설정했다. LCP는 좋은데 CLS가 0.15가 나왔다. 원인과 완화 방법을 단계별로 설명하라.

> 💡 **해설**
>
> **Q1.** 보인다. media trick은 본질적으로 비차단이므로 CSS 적용 전에 페인트가 일어난다 — 인라인 critical CSS에 없는 클래스는 스타일 없이 그려졌다가 a.css 도착 후 재페인트된다. 이게 FOUC다. 방어 방법: (a) **critical CSS에 above-the-fold에 등장하는 모든 클래스를 포함**시켜 첫 페인트 시점에 이미 스타일 적용. critical 라이브러리는 1300×900 뷰포트를 시뮬레이션해 자동 추출하므로 below-the-fold 컴포넌트가 above에 잘못 들어가지 않도록 검증해야 한다. (b) below-the-fold 컴포넌트에는 클래스를 지연 적용(IntersectionObserver). (c) noscript fallback으로 차단 로딩 옵션 유지 — JS 비활성 환경에선 깜빡임 대신 차단을 선택. 핵심: media trick은 "above-the-fold 스타일은 인라인에 다 있다"는 전제 위에서 안전하다.
>
> **Q2.** 첫 번째가 먼저 실행되고 그 다음 두 번째가 실행된다. `defer` 스크립트는 **선언 순서** 보장이 명세에 있어 다운로드 순서와 무관하게 HTML에 등장한 순서대로 실행된다. 두 번째가 일찍 다운로드 완료되더라도 첫 번째 실행 완료까지 큐에 보류된다. 이것이 `async`(도착 순서 실행)와의 결정적 차이다. 의존성 있는 라이브러리 묶음에는 `defer`를 쓰면 안전하고, 독립적 스크립트들에 `async`를 쓰면 빠르다. 실수 사례: jQuery + jQuery plugin을 둘 다 `async`로 설정하면 plugin이 jQuery보다 먼저 실행되어 `$ is not defined` 에러가 발생한다 — 이 조합은 반드시 `defer`로.
>
> **Q3.** 원인: `font-display: swap`은 fallback 폰트로 먼저 페인트한 후 웹폰트 도착 시 교체한다. fallback과 웹폰트의 글리프 폭(metrics)이 다르면 텍스트 박스 크기가 변하면서 주변 콘텐츠가 밀리고 CLS가 발생한다. 완화: **(1) `size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`** CSS 디스크립터로 fallback 폰트의 metrics를 웹폰트와 일치시킴 — Fontaine, Capsize 같은 도구로 자동 계산 가능. **(2) `font-display: optional`** — 100ms 안에 도착 안 하면 그냥 fallback 고정 (재방문 시 캐시로 도착하면 교체). LCP가 텍스트 위주가 아니면 optional이 안전. **(3) `<link rel="preload" as="font" crossorigin>`**으로 폰트를 첫 라운드에 도착시켜 swap이 거의 발생하지 않게 함 — preload 없으면 폰트는 CSS 파싱 후에야 발견되므로 늦게 도착하기 쉽다. 실무 권장 순서: preload + size-adjust로 swap을 거의 안 보이게 만든 후, optional로 안전망 확보. CLS는 [Ch4 — CLS 챕터]에서 자세히.

---

<div align="center">

**[⬅️ 이전: 로딩 워터폴](./02-loading-waterfall.md)** | **[리소스 힌트 ➡️](./04-resource-hints.md)**

</div>
