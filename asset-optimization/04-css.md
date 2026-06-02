# CSS 최적화 — critical CSS·PurgeCSS·@layer의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "Critical CSS"는 무엇이며, 인라인하면 LCP가 얼마나 빨라지는가?
- PurgeCSS는 어떻게 사용된 selector만 남기는가 — 동적 클래스명은 어떻게 처리되는가?
- `@import`가 CSS 워터폴을 직렬화하는 메커니즘과 그 대안은?
- CSS-in-JS의 런타임 비용은 어디에서 발생하며, zero-runtime 솔루션은 어떻게 다른가?
- `@layer`로 cascade를 제어하면 무엇이 해결되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: CSS는 렌더링 차단 리소스다

```
브라우저의 렌더링 차단 규칙:
  HTML 파싱은 진행되지만
  CSSOM 완성 전에는 첫 페인트(FCP)가 발생하지 않음
  → CSS 파일이 클수록, 많을수록 FCP/LCP 지연

  <link rel="stylesheet" href="main.css">
    ↓
  CSS 다운로드 (네트워크)
  CSS 파싱 (메인 스레드)
  CSSOM 구축
    ↓
  Render Tree (DOM + CSSOM)
    ↓
  Layout → Paint → Composite
```

```
CSS 최적화 4가지 축:
  [1] 줄이기:  PurgeCSS, 미사용 selector 제거
  [2] 우선:    critical CSS 인라인 (above-the-fold)
  [3] 분할:    라우트/컴포넌트별 CSS, media query 분리
  [4] 정렬:    @layer로 specificity 전쟁 회피
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 모든 CSS를 하나의 거대한 파일로

```html
<!-- ❌ 1.2MB의 main.css (Bootstrap + Tailwind + 디자인 시스템 + 페이지별 스타일) -->
<link rel="stylesheet" href="/main.css">

<!-- 렌더링 차단:
     [1] HTML 파싱 → preload scanner가 main.css 발견
     [2] main.css fetch (~400ms 4G)
     [3] CSSOM 구축 (~200ms 모바일)
     [4] 비로소 FCP
     → FCP 600ms 이상 지연 -->
```

### Before: `@import`로 CSS 모듈 합치기

```css
/* ❌ main.css */
@import url('reset.css');
@import url('typography.css');
@import url('components.css');
@import url('layout.css');
@import url('utilities.css');

/* 워터폴:
   [1] main.css fetch (10KB)
   [2] 파싱 중 @import 발견 → reset.css fetch
   [3] reset.css 파싱 중 @import 있으면 또 직렬
   [4] ... 마지막까지 직렬 fetch
   → 5개 파일 = 5번의 네트워크 RTT (병렬 X) */
```

### Before: Tailwind 풀 빌드 사용

```css
/* ❌ Tailwind v2 이전 또는 PurgeCSS 미적용 */
/* 모든 클래스 (~3.7MB unminified, ~290KB gzip) */
.bg-red-50 { ... }
.bg-red-100 { ... }
.bg-red-200 { ... }
/* ... 수만 개의 클래스 */

/* 실제 사용 클래스 ~50개 */
```

### Before: CSS-in-JS의 런타임 비용 무시

```javascript
// ❌ styled-components / emotion (런타임 모드)
import styled from 'styled-components';

const Button = styled.button`
  background: ${p => p.primary ? '#3b82f6' : '#fff'};
  padding: 8px 16px;
`;

// 매 렌더마다:
// [1] template literal 파싱
// [2] dynamic props 평가
// [3] hash 생성 (안정적 클래스명)
// [4] CSSOM에 동적으로 <style> 삽입
// [5] 스타일 재계산
// → 컴포넌트 100개 렌더 시 메인 스레드 ~100ms 차단
```

---

## ✨ 올바른 이해와 사용

### After: critical CSS 인라인 + rest를 비동기 로드

```html
<head>
  <!-- 1. above-the-fold용 critical CSS를 <style>로 인라인 -->
  <style>
    /* Critters/Penthouse가 자동 추출한 ~10KB */
    body { margin: 0; font-family: 'Pretendard', sans-serif; }
    .header { height: 64px; ... }
    .hero { min-height: 600px; ... }
    /* ... 첫 화면에 필요한 selector만 */
  </style>

  <!-- 2. 나머지 CSS는 비동기 로드 (렌더 차단 X) -->
  <link
    rel="preload"
    href="/css/main.css"
    as="style"
    onload="this.onload=null;this.rel='stylesheet'">
  <noscript>
    <link rel="stylesheet" href="/css/main.css">
  </noscript>
</head>
```

```
효과:
  [1] HTML 파싱 시점에 critical CSS는 이미 인라인 → 추가 fetch X
  [2] FCP는 critical CSS만으로 가능 → 즉시 페인트
  [3] 나머지 CSS는 백그라운드 fetch → 적용 후 점진적 스타일 보강
  → FCP 400ms → 150ms
```

### After: 자동 critical CSS 추출 도구

```bash
# Critters (Google) — webpack/Vite 플러그인
$ npm install -D critters
```

```javascript
// vite.config.js
import critters from 'critters';

export default {
  plugins: [
    // SSR/SSG 결과물의 <head>에 critical CSS 자동 인라인
    critters({
      preload: 'swap',
      inlineFonts: true,
    }),
  ],
};

// Beasties: Critters의 community fork (active maintenance)
// Penthouse: Node API 기반, headless browser로 정확
```

### After: PurgeCSS로 미사용 selector 제거

```javascript
// postcss.config.js
import purgecss from '@fullhuman/postcss-purgecss';

export default {
  plugins: [
    purgecss({
      content: [
        './src/**/*.{html,jsx,tsx,vue}',
        './public/**/*.html',
      ],
      // 동적 클래스명 보존
      safelist: [
        /^bg-/, /^text-/,           // 정규식
        'btn-primary',              // 정확 매칭
        { deep: [/^dark:/] },       // 자식까지
      ],
    }),
  ],
};

// 동작 원리:
// [1] content 파일에서 사용된 클래스명/ID/태그 추출 (정규식 + AST 파싱)
// [2] CSS의 모든 selector를 순회
// [3] selector의 클래스가 추출된 목록에 없으면 제거
// [4] @keyframes, @font-face 중 참조 안 된 것도 제거
```

```javascript
// Tailwind v3+ JIT는 PurgeCSS 내장
// tailwind.config.js
export default {
  content: [
    './src/**/*.{html,jsx,tsx,vue}',
  ],
  // → 빌드 시 사용된 클래스만 CSS 생성
  // → 보통 ~10KB gzip
};
```

### After: `@import` 대신 빌드 시 합치기

```css
/* ❌ 런타임 @import — 직렬 fetch */
@import 'reset.css';
@import 'components.css';

/* ✅ 빌드 시 PostCSS @import 플러그인이 인라인 */
/* main.css (소스) */
@import 'reset.css';        /* postcss-import가 빌드 시 내용 삽입 */
@import 'components.css';

/* 빌드 결과 main.css: 모든 내용이 하나의 파일에 */
/* 런타임 @import 없음 → 1번의 fetch */
```

```html
<!-- ✅ 또는 컴포넌트별 분리 + 병렬 fetch -->
<link rel="stylesheet" href="/css/main.css">
<link rel="stylesheet" href="/css/components.css">
<!-- HTTP/2 multiplexing으로 병렬 -->
```

### After: `@layer`로 cascade 순서 제어

```css
/* 우선순위를 명시적으로 정의 */
@layer reset, base, components, utilities;

@layer reset {
  * { margin: 0; padding: 0; }
}

@layer base {
  body { font-family: system-ui; }
}

@layer components {
  .btn { padding: 8px 16px; background: #3b82f6; }
}

@layer utilities {
  .p-0 { padding: 0; }  /* utilities가 components보다 위 → 이김 */
}
```

```
@layer 동작:
  layer 선언 순서 = cascade 우선순위
  같은 specificity여도 뒤에 선언된 layer가 우선
  → !important 남발 회피
  → Tailwind utility가 컴포넌트 스타일을 자연스럽게 덮어씀

기존:
  .btn { padding: 16px; }
  .p-0 { padding: 0; }  ← 같은 specificity, 선언 순서에 의존
  사용자가 .btn 뒤에 .p-0을 두지 않으면 안 먹힘

@layer:
  utilities가 components보다 위 → 마크업 순서 무관하게 utilities 우선
```

### After: zero-runtime CSS-in-JS

```javascript
// vanilla-extract / Linaria / Panda CSS / StyleX
// 빌드 시점에 CSS 파일로 추출 — 런타임 비용 0

// vanilla-extract 예시
// button.css.ts
import { style } from '@vanilla-extract/css';

export const button = style({
  padding: '8px 16px',
  background: '#3b82f6',
  ':hover': {
    background: '#2563eb',
  },
});

// Button.tsx
import { button } from './button.css';
<button className={button}>...</button>;

// 빌드 결과:
// button.css 파일 생성
// .button_abc123 { padding: 8px 16px; background: #3b82f6; }
// → 런타임에 <style> 삽입 없음, 일반 CSS 파일처럼 로드
```

---

## 🔬 내부 동작 원리

### 1. critical CSS 추출 알고리즘

```
Penthouse / Critters 동작:
  [1] headless browser(Puppeteer)로 페이지 로드
  [2] above-the-fold viewport(예: 1300×900) 결정
  [3] 모든 CSS rule을 순회
  [4] 각 rule의 selector가 매칭하는 DOM element를 찾음
  [5] 그 element가 above-the-fold 영역에 있는지 확인
  [6] 있으면 critical CSS에 포함

Critters (정적):
  HTML과 CSS를 직접 파싱
  HTML에 존재하는 selector만 critical로
  (스크롤 위치까지는 분석 안 함, 더 보수적)

빌드 통합:
  Next.js: experimental.optimizeCss
  Astro:   기본 활성화
  Vite:    vite-plugin-critters
  SSR/SSG 출력물에 자동 인라인
```

### 2. PurgeCSS의 selector 추출

```javascript
// PurgeCSS 내부 동작 (단순화)
function extract(content) {
  // 기본 extractor: /[A-Za-z0-9_-]+/g
  return content.match(/[\w-]+/g);
}

// HTML
// <button class="btn btn-primary">버튼</button>
// 추출: ['button', 'class', 'btn', 'btn-primary', '버튼']

// React TSX
// <div className={isActive ? 'active' : 'inactive'}>
// 추출: ['div', 'className', 'isActive', 'active', 'inactive']

// 한계:
// 동적으로 생성된 클래스명은 추출 불가
// const cls = `bg-${color}-500`;  // 'bg-' 'color' '500'만 추출
// → safelist로 보존 필요: [/^bg-/]

// JIT 모드 (Tailwind v3+):
// 동적 클래스명도 사용 시점 정적 추출 (AST 파싱)
// `bg-${color}-500`은 여전히 안 되지만
// `bg-red-500` `bg-blue-500` 직접 작성 시 모두 인식
```

### 3. `@import`의 직렬 fetch 문제

```
브라우저의 CSS 로딩 알고리즘:
  [1] <link rel="stylesheet"> 발견 → CSS 파일 fetch
  [2] CSS 파일 수신 시작 (chunk 단위)
  [3] @import 발견 시점에 import된 파일 fetch 시작
      ⚠ @import는 CSS 파일의 *맨 앞*에 와야 함 → 파일 앞부분 수신 후 발견
      ⚠ 즉, 첫 chunk 다운로드 후에야 @import 발견 가능
  [4] @import 파일 다운로드 → 그 안에 또 @import → 직렬 연쇄

워터폴 예:
  main.css     ████ (200ms)
  reset.css         ████ (200ms)
  layout.css             ████ (200ms)
  components.css              ████ (200ms)
  → 총 800ms

vs <link> 병렬:
  main.css       ████
  reset.css      ████
  layout.css     ████
  components.css ████
  → 총 200ms (HTTP/2)
```

### 4. CSS-in-JS 런타임 비용 측정

```
styled-components / emotion (런타임):
  컴포넌트 마운트:
    [1] tagged template literal 파싱
    [2] interpolation 평가 (props 의존)
    [3] CSS 문자열 → hash → 클래스명 생성
    [4] <head>에 <style> 동적 삽입
    [5] insertRule()로 CSSOM 수정
    → 컴포넌트당 ~0.1~0.5ms

  100개 컴포넌트 렌더:
    ~50ms 메인 스레드 점유
    SSR에서는 모든 스타일을 collect → HTML에 인라인 → 첫 페인트는 OK
    하지만 hydration 시 재계산 비용

zero-runtime (vanilla-extract, Linaria, Panda):
  빌드 시 CSS 파일 추출
  → 런타임 비용 0
  → 단, 동적 prop별 스타일은 CSS 변수(--bg)로 처리
```

### 5. DevTools Coverage로 미사용 CSS 측정

```
Chrome DevTools → Coverage 패널:
  [1] 페이지 새로고침
  [2] CSS 파일별 "Unused Bytes" 확인
  [3] 빨강 = 미사용, 초록 = 사용

  예: main.css 320KB 중 unused 280KB (87%)
  → PurgeCSS로 87% 절감 가능

주의:
  Coverage는 페이지 로드 직후의 스냅샷
  hover, focus, 라우트 전환 후 사용되는 스타일도 미사용으로 표시
  → 페이지를 충분히 조작 후 측정
  → 또는 :hover, :focus 등 pseudo-class는 safelist
```

### 6. `@layer`의 cascade 우선순위 규칙

```
CSS cascade 우선순위 (낮은 → 높은):
  [1] 출처(origin): user-agent < user < author
  [2] @layer 순서: 선언 순서대로
  [3] specificity
  [4] 선언 순서 (같은 specificity 내)
  [5] !important: 우선순위 역전

@layer 효과:
  같은 author origin 내에서도 명시적 우선순위 부여
  layer 내부의 specificity는 layer 비교에 영향 X
    @layer base { #id { } }         /* specificity 높지만 base layer */
    @layer utilities { .cls { } }   /* specificity 낮지만 utilities layer가 위 */
    → .cls가 이김
```

---

## 💻 실험으로 확인하기

### 실험 1: critical CSS 인라인 효과

```html
<!-- Before -->
<link rel="stylesheet" href="/main.css">  <!-- 320KB -->

<!-- After -->
<style>/* critical 12KB inlined */</style>
<link rel="preload" href="/main.css" as="style"
      onload="this.rel='stylesheet'">
```

```
Lighthouse (4G Slow, Moto G4):
  Before:
    FCP: 2.1s, LCP: 3.4s
  After:
    FCP: 0.9s, LCP: 1.8s
  → FCP -57%, LCP -47%
```

### 실험 2: PurgeCSS 효과

```bash
# Before — Tailwind 풀 빌드
$ ls -lh dist/main.css
3.7M  main.css (290K gzip)

# After — Tailwind JIT (사용 클래스만)
$ ls -lh dist/main.css
14K   main.css (4K gzip)

# 압축률 -98%
```

### 실험 3: `@import` 워터폴 시각화

```
DevTools Network 탭 → Waterfall 컬럼

@import 사용 시:
  main.css        |█▓██        (start at 0ms, end at 250ms)
  reset.css       |    █▓██    (start at 250ms, end at 500ms)
  components.css  |        █▓██ (start at 500ms, end at 750ms)
  → 직렬, 총 750ms

<link> 병렬 사용 시:
  main.css       |█▓██
  reset.css      |█▓██
  components.css |█▓██
  → 병렬, 총 ~250ms
```

### 실험 4: CSS-in-JS vs zero-runtime

```javascript
// 측정 코드
performance.mark('render-start');
// 1000개 컴포넌트 렌더 (각각 styled.div)
performance.mark('render-end');
performance.measure('render', 'render-start', 'render-end');
```

```
1000개 컴포넌트 렌더 시간:
  styled-components:    ~85ms
  emotion:              ~62ms
  vanilla-extract:      ~4ms (일반 className과 동일)
  Tailwind:             ~3ms
```

---

## 📊 before/after 정량 비교

```
사례: B2B SaaS 대시보드

Before:
  CSS 파일 수:       6 (@import 4단계 직렬)
  총 전송:           420KB
  미사용:            87%
  CSS-in-JS:         styled-components (런타임)
  FCP:               2.3s
  LCP:               3.6s

After:
  Step 1: @import 제거 (postcss-import 빌드 시 인라인)
  Step 2: PurgeCSS 적용 → 420KB → 28KB
  Step 3: critical CSS 인라인 (~10KB)
  Step 4: styled-components → vanilla-extract

  CSS 파일 수:       1 (+ 인라인)
  총 전송:           18KB (CSS) + 10KB (인라인)
  미사용:            8%
  런타임 비용:       0
  FCP:               0.8s (-65%)
  LCP:               1.7s (-53%)
```

```
Lighthouse "Eliminate render-blocking resources":
  Before: 1.2s 잠재 절감
  After:  0.05s
```

---

## 🤔 트레이드오프

```
critical CSS 인라인:
  ✅ FCP 대폭 가속 (네트워크 1RTT 제거)
  ❌ HTML 크기 증가 → 모든 페이지에 중복 전송
  ❌ 캐시 효율 ↓ (HTML 자체는 자주 캐시 안 함)
  → 12KB 이하로 유지, gzip 후 검토

PurgeCSS:
  ✅ 90%+ CSS 크기 절감
  ❌ 동적 클래스명 누락 위험 (safelist 필요)
  ❌ 빌드 시간 증가
  → Tailwind JIT은 사실상 표준

zero-runtime CSS-in-JS:
  ✅ 런타임 비용 0
  ❌ 동적 스타일 표현이 제한 (CSS 변수로 회피)
  ❌ 마이그레이션 비용
  → 신규 프로젝트 권장

CSS Modules:
  ✅ 클래스명 스코프 (충돌 없음)
  ✅ 런타임 비용 거의 없음 (빌드 시 해시화)
  ❌ 컴포넌트 외부에서 스타일 합성 어려움
  → 가장 균형 잡힌 선택

@layer:
  ✅ specificity 전쟁 해결
  ✅ third-party CSS 우선순위 관리
  ❌ 디버깅 시 layer 순서 추적 필요
  ❌ Safari 15.4+ / Chrome 99+ 필요
  → 모던 프로젝트 권장
```

---

## 📌 핵심 정리

```
critical CSS
  above-the-fold 스타일을 <style>로 인라인
  Critters / Penthouse / Beasties로 자동 추출
  나머지 CSS는 rel=preload onload로 비동기

미사용 selector 제거
  PurgeCSS / Tailwind JIT / cssnano
  content 경로 정확히, 동적 클래스는 safelist
  DevTools Coverage로 사전 측정

@import 금지
  CSS 파일에서의 @import는 직렬 fetch
  PostCSS @import 플러그인으로 빌드 시 인라인
  여러 CSS는 <link>로 병렬 (HTTP/2 multiplexing)

CSS-in-JS
  런타임 모드(styled-components, emotion): 100개 컴포넌트 ~50ms
  zero-runtime(vanilla-extract, Linaria, Panda): ~0ms
  CSS Modules: 스코프 + 런타임 비용 없음

@layer
  reset → base → components → utilities 순서 선언
  specificity 전쟁 회피, !important 의존 감소
  third-party CSS 우선순위 관리
```

---

## 🤔 생각해볼 문제

**Q1.** critical CSS를 인라인했더니 HTML 크기가 페이지당 20KB 늘어났다. 캐시 효율이 떨어지는 이유와 어떤 기준으로 인라인 vs 외부 파일을 결정하겠는가?

**Q2.** PurgeCSS를 적용했더니 `class={dynamicColor && \`bg-${dynamicColor}-500\`}`로 생성되는 클래스가 누락됐다. 두 가지 해결 방법은 무엇이며 각각의 트레이드오프는?

**Q3.** `@layer`를 도입한 후 third-party 라이브러리(예: 차트의 기본 CSS)가 우리 utility 클래스에 의해 덮어쓰여 시각이 깨졌다. 어떤 layer 구조로 third-party CSS를 격리하면서 우리 utility는 유지할 수 있는가?

> 💡 **해설**
>
> **Q1.** HTML은 일반적으로 캐시되지 않는다(매 요청마다 동적 생성). 인라인된 critical CSS는 같은 사용자가 다른 페이지로 이동할 때마다 중복 다운로드된다. 반면 외부 CSS 파일은 한 번 다운로드 후 브라우저 캐시에 보관되어 재방문/타페이지에서 재사용된다. 결정 기준: (1) **사이트 유형** — 첫 방문이 많은 랜딩페이지/뉴스는 인라인 유리, 재방문이 많은 SaaS/대시보드는 외부 파일 + preload 유리. (2) **크기** — gzip 후 ~14KB(초기 TCP 패킷 1~2개) 이하면 인라인 가성비 우수. 그 이상이면 외부 파일을 `<link rel="preload">`로 가속. (3) **페이지 다양성** — 페이지마다 critical CSS가 크게 다르면 인라인이 합리적, 거의 같으면 공통 외부 파일이 효율적. 실무 절충: 공통 critical(reset, layout)은 외부, 페이지 고유 critical(hero 이미지 위치 등)만 인라인.
>
> **Q2.** **방법 1: safelist 정규식 추가** — `safelist: [{ pattern: /^bg-(red|blue|green)-(100|500|900)/ }]`. 장점: 단순. 단점: 가능한 모든 조합을 명시해야 하고, 미리 알지 못하는 동적 값은 처리 불가. CSS 크기가 조금 증가. **방법 2: 동적 클래스명을 인라인 스타일로 대체** — `style={{ backgroundColor: dynamicColor }}` 또는 CSS 변수 활용 `style={{ '--bg-color': dynamicColor }}` + `.dynamic-bg { background: var(--bg-color); }`. 장점: PurgeCSS의 모든 동적 클래스 문제 회피. 단점: Tailwind의 시각적 일관성 부분 손실(arbitrary value), CSS 변수 학습 비용. 실무에선 Tailwind v3 JIT의 arbitrary value `bg-[${dynamicColor}]`도 제한적이라(빌드 시 정적 분석 필요), 진짜 동적 값은 CSS 변수가 정석이다. 또한 safelist 정규식이 너무 광범위하면 PurgeCSS의 이점이 사라지므로 가능한 색상/사이즈 enum을 좁힌다.
>
> **Q3.** 권장 layer 구조: `@layer reset, third-party, base, components, utilities;`. third-party를 utilities보다 *아래* 두면 우리 utility가 third-party를 덮어쓴다(현재 문제). 격리가 필요하면 third-party를 utilities 위로 — `@layer reset, base, components, utilities, third-party;`. 또는 `@layer reset, base, third-party, components, utilities;` 처럼 third-party가 우리 컴포넌트 위, utility 아래에 위치하도록 한다. 더 정밀한 격리: third-party CSS 자체를 `@import url('chart.css') layer(third-party);`로 import 시 layer 지정. 또는 CSS Cascade Layer를 nested로 `@layer third-party { @import url('chart.css'); }`. 마지막 수단: third-party를 Shadow DOM이나 iframe으로 완전 격리 — 우리 CSS와 cascade 자체가 분리됨. 일반적으로는 layer 순서 재배치가 가장 적은 비용이다.

---

<div align="center">

**[⬅️ 이전: JavaScript](./03-javascript.md)** | **[다음: 서드파티 ➡️](./05-third-party.md)**

</div>
