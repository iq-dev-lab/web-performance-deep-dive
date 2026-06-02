# 폰트 최적화 — 서브셋·preload·가변 폰트의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `unicode-range`로 폰트를 라틴/한글/숫자로 쪼개면 브라우저는 어떻게 필요한 서브셋만 다운로드하는가?
- `<link rel="preload" as="font">`에 `crossorigin` 속성이 왜 *필수*인가? 빠뜨리면 어떤 일이 일어나는가?
- 가변 폰트(Variable Fonts)는 어떤 원리로 여러 굵기를 하나의 파일로 합치는가?
- self-host와 Google Fonts CDN 중 무엇이 더 빠른가 — 그리고 그 답이 2020년 이후로 왜 바뀌었는가?
- subfont / glyphhanger 같은 도구가 자동으로 만드는 서브셋의 작동 원리는?

---

## 🔍 왜 이게 존재하는가

### 문제: 한글 웹폰트는 라틴 폰트의 10~50배 크다

```
폰트 파일 크기 비교 (Pretendard, woff2):
  Latin (A-Z, 0-9, 기본기호):     ~30KB
  Latin Ext (악센트):              ~40KB
  Korean (KS X 1001 한글 2350자): ~600KB
  Korean (KS X 1002 전체 11172자): ~1.2MB
  Korean (한자 포함):              ~2.5MB

Noto Sans CJK (한중일 통합):
  전체: ~5MB
  한국어 서브셋: ~1.4MB

한 페이지에 굵기 4종(300/400/600/700) × 한글 1.2MB = ~5MB
→ 폰트만으로 LCP 2초 추가
```

```
폰트 최적화 4가지 축:
  [1] 서브셋: unicode-range로 필요한 글리프만
  [2] 포맷:   woff2 (Brotli 압축, ~30% 추가 절감)
  [3] 우선순위: preload + crossorigin
  [4] 가변폰트: 4개 굵기 → 1개 파일
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 모든 한글 폰트 굵기를 통째로 로드

```css
/* ❌ 4개 굵기를 각각 풀 한글로 로드 */
@font-face {
  font-family: 'Pretendard';
  font-weight: 300;
  src: url('/fonts/Pretendard-Light.woff2') format('woff2');
  /* 1.2MB */
}
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  src: url('/fonts/Pretendard-Regular.woff2') format('woff2');
  /* 1.2MB */
}
@font-face {
  font-family: 'Pretendard';
  font-weight: 600;
  src: url('/fonts/Pretendard-SemiBold.woff2') format('woff2');
  /* 1.2MB */
}
@font-face {
  font-family: 'Pretendard';
  font-weight: 700;
  src: url('/fonts/Pretendard-Bold.woff2') format('woff2');
  /* 1.2MB */
}
/* 합계: 4.8MB - 한 페이지에 텍스트 ~300자만 보여줘도 모두 다운로드 */
```

### Before: preload만 쓰고 crossorigin 누락

```html
<!-- ❌ crossorigin 없음 -->
<link rel="preload" href="/fonts/Pretendard.woff2" as="font" type="font/woff2">

<!-- 결과:
     [1] preload가 익명(anonymous) 모드로 fetch
     [2] CSS가 파싱되고 @font-face가 발견됨
     [3] @font-face의 fetch는 CORS 모드(crossorigin)로 다시 요청
     [4] 두 요청은 캐시 키가 다름 → preload 무효, 폰트가 2번 다운로드!

     폰트는 항상 CORS 모드로 요청된다 (스펙).
     preload도 같은 모드여야 캐시 매칭됨.
     → crossorigin 속성 필수. -->
```

### Before: Google Fonts를 그냥 link로 (서브셋 미지정)

```html
<!-- ❌ -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR" rel="stylesheet">

<!-- 1. fonts.googleapis.com (CSS) → DNS, TCP, TLS, fetch
     2. CSS가 fonts.gstatic.com (폰트 파일) URL 반환
     3. fonts.gstatic.com → 다시 DNS, TCP, TLS, fetch
     4. 한국어 풀 셋 1.4MB 다운로드 (display=auto 기본값)
     5. font-display 명시 안 함 → FOIT (텍스트 안 보임) 가능

     문제:
     - 도메인 2회 핸드셰이크 (preconnect 없이)
     - 사용하지 않을 일본어/중국어/한자 글리프까지 포함
     - 페이지에 "안녕"만 있어도 1.4MB 다운로드 -->
```

---

## ✨ 올바른 이해와 사용

### After: unicode-range로 자동 서브셋 로드

```css
/* 라틴 서브셋 */
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  font-display: swap;
  src: url('/fonts/Pretendard-Regular.latin.woff2') format('woff2');
  unicode-range: U+0000-007F, U+0080-00FF;  /* Basic Latin + Latin-1 */
}

/* 한글 서브셋 */
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  font-display: swap;
  src: url('/fonts/Pretendard-Regular.korean.woff2') format('woff2');
  unicode-range: U+AC00-D7A3;  /* 한글 음절 영역 */
}

/* 숫자/기호 서브셋 (자주 변하지 않음 → 캐시 효율) */
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  font-display: swap;
  src: url('/fonts/Pretendard-Regular.symbols.woff2') format('woff2');
  unicode-range: U+0030-0039, U+002C-002E;  /* 0-9, 쉼표/마침표 */
}
```

```
브라우저 동작:
  [1] CSS 파싱 시점에는 폰트 파일을 다운로드하지 않음
  [2] 텍스트 노드가 렌더링되며 어떤 코드포인트가 사용되는지 확인
  [3] 사용된 코드포인트가 속한 unicode-range의 @font-face만 fetch
  [4] 즉, "안녕"만 있는 페이지는 한글 서브셋만 다운 (30~600KB)
      라틴, 숫자 서브셋은 다운로드 안 함
```

### After: preload + crossorigin (LCP 텍스트용)

```html
<!-- 핵심: as=font + type + crossorigin 모두 필요 -->
<link
  rel="preload"
  href="/fonts/Pretendard-Regular.korean.woff2"
  as="font"
  type="font/woff2"
  crossorigin>

<!-- LCP 텍스트가 사용하는 굵기만 preload (보통 1~2개)
     모든 굵기 preload하면 오히려 다른 리소스를 밀어냄 -->
```

### After: 가변 폰트로 굵기 통합

```css
@font-face {
  font-family: 'Pretendard';
  font-style: normal;
  font-weight: 100 900;  /* 가변 범위 */
  font-display: swap;
  src: url('/fonts/PretendardVariable.woff2') format('woff2-variations');
  unicode-range: U+AC00-D7A3;
}

/* 사용 측 */
.light  { font-weight: 300; }
.normal { font-weight: 400; }
.bold   { font-weight: 700; }
.title  { font-weight: 850; }  /* 비표준 굵기도 가능! */
/* → 모두 같은 파일에서 보간으로 생성 */
```

```
가변 폰트 효과:
  4개 굵기 개별 파일:  600KB × 4 = 2.4MB
  가변 폰트 1개 파일:  ~900KB
  → ~62% 절감, HTTP 요청 4 → 1
```

### After: 도구로 서브셋 자동 생성

```bash
# subfont — Hyperlinkable Subsets
$ npx subfont -i index.html --inline-fonts

# glyphhanger — HTML/JS에서 사용된 글리프 추출
$ glyphhanger https://example.com --subset=*.ttf --formats=woff2

# fontTools (Python) — 정밀 제어
$ pyftsubset Pretendard-Regular.ttf \
    --unicodes="U+AC00-D7A3" \
    --flavor=woff2 \
    --output-file=Pretendard-Regular.korean.woff2
```

---

## 🔬 내부 동작 원리

### 1. font-display 동작 흐름과 Chapter 4 교차 참조

```
font-display 값별 동작 (자세한 내용은 ../cls-visual-stability/04-font-loading.md):

  auto:     브라우저 기본 (대부분 block)
  block:    3초간 invisible, 이후 fallback (FOIT)
  swap:     즉시 fallback, 폰트 로드 후 교체 (CLS 위험)
  fallback: 100ms block + 3초 swap window
  optional: 100ms block, 폰트가 100ms 안에 안 오면 영원히 fallback

LCP 텍스트:
  swap: LCP는 빠르지만 폰트 교체 시 layout shift
  optional: 첫 방문은 fallback, 캐시된 재방문은 즉시 웹폰트
  → size-adjust / ascent-override로 fallback과 웹폰트의 메트릭 일치
    (CLS 0에 가깝게 만들 수 있음, Ch4-04 참조)
```

### 2. unicode-range가 동작하는 메커니즘

```
[1] HTML 파싱 → CSSOM 구성 → @font-face 규칙들 등록
    하지만 파일은 아직 fetch 안 함

[2] Layout이 진행되며 텍스트 노드의 코드포인트 수집
    예: "Hello 안녕" → U+0048, U+0065, ..., U+C548, U+B155

[3] 각 코드포인트에 대해 매칭되는 @font-face를 unicode-range로 검색
    "Hello" → 라틴 @font-face
    "안녕"  → 한글 @font-face

[4] 매칭된 @font-face의 src를 fetch (필요한 서브셋만)

[5] 폰트 로드 완료 → 해당 글리프 교체

핵심: unicode-range 매칭은 lazy.
     CSS만 적용한다고 폰트 다운로드되지 않음.
     실제로 그 글리프가 *사용*되어야 fetch.
```

### 3. preload + CORS 캐시 매칭

```
폰트 fetch의 CORS 모드 강제:
  [1] @font-face의 src에서 폰트를 가져올 때
  [2] CORB(Cross-Origin Read Blocking) 정책에 따라 폰트는 항상
      "credentials mode: anonymous" 또는 "same-origin"으로 fetch
  [3] 즉, 폰트는 항상 CORS 요청

preload의 매칭 규칙:
  Cache 키 = (URL, mode, credentials)
  - <link rel="preload" as="font"> (crossorigin 없음): mode=no-cors
  - <link rel="preload" as="font" crossorigin>:       mode=cors, credentials=anonymous
  - @font-face fetch:                                  mode=cors, credentials=anonymous

→ crossorigin 없는 preload는 폰트 fetch와 매칭 안 됨
→ 결과적으로 폰트가 두 번 다운로드 (preload 무효)

확인 방법:
  DevTools Network 탭에서 같은 폰트 URL이 2번 보임
  또는 콘솔에 "preload was found, but was not used" 경고
```

### 4. 가변 폰트의 내부 구조

```
OpenType 1.8+의 fvar(Font Variations) 테이블:
  axis: wght(weight), wdth(width), slnt(slant), opsz(optical size), ital(italic)
  각 axis는 (min, default, max) 정의

  예: Pretendard Variable
    wght: 100 ~ 900
    (다른 axis 없음)

원리:
  여러 마스터(예: 100, 400, 700, 900)의 글리프 윤곽선을 저장
  중간값(예: 350)은 마스터끼리 보간(interpolation)
  → 모든 굵기를 별도 저장하지 않아 파일 크기 효율

CSS 제어:
  font-weight: 450;                              /* 표준 속성 */
  font-variation-settings: "wght" 450, "wdth" 110; /* 비표준/세밀 제어 */

브라우저 동작:
  하나의 폰트 파일만 fetch
  렌더링 시 요청된 (wght, wdth, ...)으로 글리프 생성
```

### 5. self-host vs Google Fonts (2020 이후)

```
2020년 이전:
  ✅ Google Fonts CDN: 다른 사이트의 캐시 재활용 (방문자 90%가 이미 다운로드 완료)

2020년 10월~ (Chrome 86+):
  Cache Partitioning 도입 — 캐시를 origin별로 분리 (보안)
  → 다른 사이트의 Google Fonts 캐시 재활용 불가
  → 모든 방문자가 처음부터 다운로드

현재(self-host vs Google Fonts):
  Google Fonts:
    + Accept/User-Agent 기반 자동 포맷 선택 (woff2 등)
    + 빌드 단순
    - DNS+TCP+TLS 2개 도메인 (fonts.googleapis.com, fonts.gstatic.com)
    - CSS와 폰트 사이의 직렬 의존성
    - preload 어려움 (CSS 파싱 후에야 폰트 URL을 앎)

  self-host:
    + 동일 origin → DNS/TCP 절감, HTTP/2 multiplexing
    + preload + crossorigin으로 정밀 제어
    + 자체 서브셋·캐시 정책
    - 빌드 파이프라인에 폰트 자산 관리 필요
    → 현재는 self-host가 우세
```

```html
<!-- self-host 패턴 -->
<link rel="preload" as="font" type="font/woff2" crossorigin
      href="/fonts/pretendard-kr-400.woff2">
<style>
@font-face {
  font-family: 'Pretendard';
  font-weight: 400;
  font-display: swap;
  src: url('/fonts/pretendard-kr-400.woff2') format('woff2');
  unicode-range: U+AC00-D7A3;
}
</style>
```

---

## 💻 실험으로 확인하기

### 실험 1: unicode-range subsetting 확인

```html
<!doctype html>
<style>
@font-face {
  font-family: 'Test';
  src: url('/font-latin.woff2') format('woff2');
  unicode-range: U+0000-007F;
}
@font-face {
  font-family: 'Test';
  src: url('/font-korean.woff2') format('woff2');
  unicode-range: U+AC00-D7A3;
}
body { font-family: 'Test'; }
</style>
<body>
  <p>Hello</p>           <!-- 라틴만 -->
  <button id="show">한글 표시</button>
  <p id="kr" style="display:none">안녕</p>
</body>
<script>
document.getElementById('show').onclick = () => {
  document.getElementById('kr').style.display = 'block';
};
</script>
```

```
실험:
  [1] 페이지 로드 → DevTools Network → font-latin.woff2만 다운로드
  [2] 버튼 클릭 → 한글 표시 → font-korean.woff2 다운로드 시작
  → unicode-range가 lazy임을 확인
```

### 실험 2: crossorigin 누락 시 이중 다운로드

```html
<!-- 시나리오 A: crossorigin 누락 -->
<link rel="preload" href="/test.woff2" as="font" type="font/woff2">
<style>
@font-face { font-family: T; src: url(/test.woff2) format('woff2'); }
body { font-family: T; }
</style>

<!-- DevTools Network 결과:
     test.woff2: 2개 요청 (preload 1개, @font-face 1개)
     콘솔: "preload was found, but was not used"
-->

<!-- 시나리오 B: crossorigin 추가 -->
<link rel="preload" href="/test.woff2" as="font" type="font/woff2" crossorigin>
<!-- DevTools Network 결과:
     test.woff2: 1개 요청 (preload가 @font-face fetch로 사용됨)
-->
```

### 실험 3: 가변 폰트 vs 멀티 굵기

```bash
$ ls -lh fonts/
PretendardVariable.woff2          900K
Pretendard-Light.woff2            290K
Pretendard-Regular.woff2          295K
Pretendard-SemiBold.woff2         300K
Pretendard-Bold.woff2             305K

# 4개 굵기 사용 시:
# 개별:  290+295+300+305 = 1190KB (HTTP 요청 4)
# 가변:  900KB (HTTP 요청 1) → -24%, 그리고 임의 굵기 가능
```

### 실험 4: 폰트 로드가 LCP에 미치는 영향

```javascript
// FontFaceSet API로 폰트 로딩 측정
document.fonts.ready.then(() => {
  performance.mark('fonts-loaded');
  const lcp = performance.getEntriesByType('largest-contentful-paint').pop();
  console.log('LCP:', lcp?.startTime);
  console.log('Fonts loaded:', performance.now());
});
```

---

## 📊 before/after 정량 비교

```
사례: 한국어 SaaS 랜딩 페이지 (Pretendard 4종 굵기)

Before (Google Fonts, 풀셋):
  요청:    2 (CSS) + 4 (woff2)
  전송:    4.8MB
  LCP:     3.2s (4G)
  FOIT:    ~500ms (display=auto)

After (self-host + 서브셋 + 가변 + preload):
  요청:    1 (가변 woff2, 라틴+한글 분리)
  전송:    800KB (한글 600 + 라틴 30 + 가변 보간 분량)
  LCP:     1.5s
  CLS:     0.02 (size-adjust로 fallback 메트릭 맞춤)

차이:
  전송:    -83%
  LCP:     -53%
  HTTP req: 6 → 2
```

```
Lighthouse Performance 점수 (4G Slow):
  Before: 58
  After:  91
  → 33점 상승 (폰트만 최적화)
```

---

## 🤔 트레이드오프

```
unicode-range 서브셋:
  ✅ 사용된 글리프만 다운 — 한글 페이지에서 일본어 글리프 안 받음
  ✅ 자주 변하지 않는 부분(숫자, 기호)은 캐시 효율 ↑
  ❌ 동적 텍스트(사용자 입력)에 없는 글리프는 fallback 처리
  ❌ 서브셋 파일이 많아지면 캐시 entry 증가

가변 폰트:
  ✅ 4개 굵기 → 1개 파일 (~60% 절감)
  ✅ 임의 굵기/너비 가능 (디자인 자유도)
  ❌ 1~2개 굵기만 쓴다면 가변 폰트가 더 크다
  ❌ 일부 디자인 도구가 가변 폰트 미지원
  → 3개 이상 굵기 사용 시 도입 가치

self-host vs CDN:
  Cache Partitioning 이후 self-host가 우세
  CDN을 쓴다면 preconnect로 핸드셰이크 절감:
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  Vercel, Cloudflare 등은 자동으로 self-host로 변환

font-display 선택:
  swap: LCP는 빠르지만 폰트 교체 시 CLS
  optional: CLS 0에 가깝지만 첫 방문 fallback
  → size-adjust + swap이 균형 (Ch4-04)

preload 남용:
  4개 굵기 모두 preload하면 다른 리소스(CSS, JS)를 밀어냄
  → LCP 텍스트가 쓰는 굵기 1~2개만
```

---

## 📌 핵심 정리

```
서브셋
  unicode-range로 글리프 영역 분리
  라틴/한글/숫자/기호 등 자주 변하는 단위로 쪼개기
  도구: subfont, glyphhanger, pyftsubset

포맷
  woff2 only (Brotli 압축, 모든 모던 브라우저 지원)
  ttf/otf는 호환성용일 뿐 폰트 자산으로 배포 금지

우선순위
  <link rel="preload" as="font" type="font/woff2" crossorigin>
  crossorigin 누락 시 이중 다운로드
  LCP 텍스트가 쓰는 굵기만 preload

가변 폰트
  font-weight: 100 900으로 범위 선언
  3개 이상 굵기 사용 시 파일 크기 절감
  font-variation-settings로 세밀 제어

self-host
  Cache Partitioning(2020+) 이후 CDN 캐시 재활용 불가
  self-host + preload + crossorigin이 표준 패턴

font-display (Ch4-04 교차 참조)
  swap + size-adjust로 CLS 회피
  optional은 첫 방문 폰트 적용 포기
```

---

## 🤔 생각해볼 문제

**Q1.** `unicode-range: U+AC00-D7A3`로 한글 서브셋을 만들었는데, 페이지에 "안녕하세요 😊"가 있다. 이모지는 어떤 폰트로 렌더링되는가? 한글 서브셋 파일은 다운로드되는가?

**Q2.** 가변 폰트 1개(900KB)와 개별 굵기 2개(295+305=600KB) 중 어느 것이 더 빠른가? 어떤 기준으로 결정해야 하는가?

**Q3.** Google Fonts CDN을 쓸 때 `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>`은 도움이 되는데 `<link rel="preload" as="font" ...>`는 왜 어려운가?

> 💡 **해설**
>
> **Q1.** 이모지는 시스템 emoji 폰트(Apple Color Emoji, Segoe UI Emoji, Noto Color Emoji 등)로 자동 폴백된다. 브라우저는 각 코드포인트별로 폰트 매칭을 수행한다. `U+AC00-D7A3` 범위에 있는 "안녕하세요"는 한글 서브셋 폰트 파일을 다운로드하지만, 😊(U+1F60A)는 매칭되는 `@font-face`가 없으므로 OS의 기본 emoji 폰트가 사용된다. 한글 서브셋 파일은 한글 글자가 실제로 사용되므로 다운로드된다. 즉, unicode-range 매칭은 "코드포인트별"이며, 한 문자열에 여러 폰트가 섞일 수 있다. 이를 "font-fallback chain"이라 한다.
>
> **Q2.** 단순히 파일 크기만 보면 개별 굵기 2개(600KB)가 가변 폰트(900KB)보다 작아 더 빠를 것 같지만, 실제로는 (1) HTTP 요청 수, (2) HTTP/2 multiplexing 효율, (3) 디코딩/parsing 오버헤드, (4) 캐시 성공률을 모두 봐야 한다. 2개 굵기만 쓴다면 보통 개별 파일이 유리(요청 1개 추가는 HTTP/2에서 미미, 파일 크기 33% 작음). 3개 이상 굵기를 쓴다면 가변 폰트가 합계 크기에서도 우세. 또한 가변 폰트는 임의 굵기 사용이 가능해 디자인 시스템에서 `font-weight: 450` 같은 비표준 굵기도 무료. 결정 기준: (1) 사용 굵기 수 — 1~2개면 개별, 3개+면 가변, (2) 디자인 토큰의 굵기 다양성, (3) 다른 axis(wdth, opsz) 활용 여부.
>
> **Q3.** Google Fonts는 폰트 URL이 user-agent마다 다르고(woff2 vs woff vs ttf), 빌드 시점에 정확한 URL을 알 수 없다. `<link href="https://fonts.googleapis.com/css2?family=...">`가 반환하는 CSS의 `@font-face src`에 들어있는 URL은 브라우저별로 다르며, 자주 바뀐다. preload는 URL을 정확히 알아야 하므로 user-agent마다 다른 link 태그를 서버에서 분기 출력해야 한다(복잡). 또한 Google 서버가 URL을 변경하면 preload만 stale이 되어 이중 다운로드가 발생한다. 그래서 Google Fonts 환경에서는 `preconnect`로 핸드셰이크를 미리 끝내는 것이 현실적인 절충안이다. 더 근본 해결: self-host로 전환해 URL을 직접 제어한다(Next.js의 `next/font/google`, Vercel은 빌드 시 폰트를 self-host로 자동 변환한다).

---

<div align="center">

**[⬅️ 이전: 이미지](./01-images.md)** | **[다음: JavaScript ➡️](./03-javascript.md)**

</div>
