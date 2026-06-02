# 폰트와 시프트 — FOIT/FOUT 와 size-adjust 폰트 메트릭 매칭

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- FOIT(Flash of Invisible Text)와 FOUT(Flash of Unstyled Text)는 어떤 메커니즘으로 발생하며 각각 어떤 트레이드오프를 만드는가?
- `font-display: auto/block/swap/fallback/optional` 5가지 값은 정확히 어떤 동작 차이를 만드는가?
- 폰트 메트릭(em height, ascent, descent, x-height, advance width) 차이가 어떻게 텍스트 시프트로 이어지는가?
- `size-adjust`, `ascent-override`, `descent-override`, `line-gap-override` 4가지 fallback 매칭 속성의 역할은?
- Next.js의 `next/font` 가 자동으로 fallback 매칭을 생성하는 원리는?

---

## 🔍 왜 이게 존재하는가

웹폰트는 보통 100~500KB 의 별도 리소스로 다운로드된다. 다운로드 완료 전까지 텍스트를 어떻게 처리할지가 곧 사용자 경험을 좌우한다.

```
가능한 선택지:

선택 A: 웹폰트가 올 때까지 텍스트를 안 보임
  → FOIT — 페이지 비어 보임 (사용자: "안 떴나?")
  → LCP 악화 (텍스트가 LCP 후보면 큰 영향)

선택 B: fallback 폰트로 먼저 그리고, 웹폰트가 오면 교체
  → FOUT — 텍스트 보이지만 폰트 바뀜
  → 폰트 메트릭 차이로 텍스트 시프트 (CLS 악화)

선택 C: fallback 폰트로 먼저 그리고, 폰트가 늦으면 fallback 유지
  → 시프트 없음, 하지만 매번 다른 폰트가 보일 수 있음

선택 D: fallback 폰트의 메트릭을 웹폰트와 똑같이 조정
  → fallback ↔ 웹폰트 교체해도 시프트 없음 (현대적 해법)
```

이 챕터는 4가지 선택지의 메커니즘과 각각의 구현 방법을 다룬다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: `font-display: swap` 만 쓰면 폰트 문제 해결

```css
/* ❌ 시프트는 그대로 남음 */
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/pretendard.woff2') format('woff2');
  font-display: swap;
}
body { font-family: 'Pretendard', sans-serif; }

/*
swap의 동작:
  1. fallback (sans-serif) 으로 즉시 텍스트 표시
  2. Pretendard 도착 → 즉시 스왑
  3. fallback과 Pretendard의 메트릭 차이 → 본문 줄 높이/길이 변화 → CLS

→ 시각적 차이가 크지 않아도, 줄 수가 1줄 바뀌면 큰 시프트
→ size-adjust 없는 swap 은 CLS 측면에서는 최악일 수 있음
*/
```

### Before: 폰트만 똑같이 보이면 메트릭 차이는 무시 가능

```css
/* ❌ 시각적 유사성과 메트릭 동일성은 다름 */
font-family: 'Pretendard', 'Apple SD Gothic Neo', sans-serif;

/*
Pretendard 와 Apple SD Gothic Neo:
  - 글자 모양 비슷
  - 하지만 x-height, ascent, line-height 가 미세하게 다름
  - 1000자 본문에서 줄바꿈 위치 다름 → 본문 총 높이 50px 차이
  - → 하위 콘텐츠 시프트
*/
```

### Before: 폰트 preload 만으로 CLS 0 만들 수 있다

```html
<!-- ❌ preload 는 다운로드 우선순위 올릴 뿐 -->
<link rel="preload" href="/fonts/pretendard.woff2" as="font" type="font/woff2" crossorigin>

<!--
preload 효과:
  - 폰트 다운로드 시작 시점 앞당김 (예: 200ms → 50ms)
  - 하지만 0ms 가 아니므로 여전히 fallback → 웹폰트 스왑 시점 존재
  - 그 사이에 페인트가 일어나면 시프트 발생

→ preload 는 도움되지만 완전 해결은 아님
→ size-adjust 매칭과 함께 써야 시프트 0 가능
-->
```

---

## ✨ 올바른 이해와 사용

### `font-display` 5가지 값 비교

```
값          fallback 보이는 기간    웹폰트 교체    시프트   LCP    추천 사용처
─────────────────────────────────────────────────────────────────────────
auto       브라우저 기본 (대부분 block)               변동                       비권장
block      3초간 invisible, 이후 fallback → 교체     적음     나쁨   거의 안 씀
swap       즉시 fallback, 즉시 교체                  큼       좋음   가장 흔함 (위험)
fallback   100ms invisible, 3초까지 교체, 이후 유지  중간     중간   본문
optional   100ms invisible, 사용 가능한 폰트 유지     0        좋음   본문 (시프트 0)
```

#### 각 값의 타임라인

```
font-display: swap
  T=0      웹폰트 다운로드 시작 + fallback 으로 즉시 렌더
  T=200ms  웹폰트 도착 → 즉시 교체  ← 여기서 시프트 발생
  → 시프트 큼, FCP/LCP 빠름

font-display: block (= optional 의 반대)
  T=0      웹폰트 다운로드 시작, 텍스트 invisible
  T=200ms  웹폰트 도착 → 렌더
  T=3000ms 폰트 못 받으면 fallback 으로 렌더 (블록 기간 종료)
  → 시프트 없음 (대부분), LCP/FCP 매우 나쁨

font-display: fallback
  T=0      웹폰트 다운로드 시작, 텍스트 invisible
  T=100ms  fallback 으로 렌더 시작 (block 기간 종료)
  T=200ms  웹폰트 도착 → 교체 (swap 기간 — 100ms~3000ms 동안)
  T=3000ms 못 받으면 fallback 영구 유지
  → 시프트 중간, LCP 중간

font-display: optional
  T=0      웹폰트 다운로드 시작, 텍스트 invisible
  T=100ms  block 기간 종료 → 폰트 도착 여부 확인
           도착했으면 웹폰트 사용, 아니면 fallback 사용 (교체 안 함)
  → 시프트 0, 페이지 진입마다 다른 폰트 가능 (캐시 후엔 일관)
```

### 폰트 메트릭과 시프트

```
폰트 메트릭 구성요소:

  ┌─ ascent (글자 상단 ~ 베이스라인) ─┐
  │                                  │
  │  ┌──── 글자 ────┐                │  ← em box
  │  │              │                │
  │  ├─ x-height ─┤  ← 소문자 x 높이  │
  │  │              │                │
  ├──┴── baseline ─┴────────────────┤  ← 글자 기준선
  │                                  │
  │   descent (베이스라인 ~ 글자 하단)│
  └──────────────────────────────────┘

  line-height = ascent + descent + line-gap

advance width: 글자 폭 (자간 포함)
  → 같은 텍스트도 advance 가 다르면 줄바꿈 위치 다름
```

```
fallback (예: -apple-system)  vs  웹폰트 (예: Pretendard):

  ascent:        14.2    ≠ 15.8
  descent:       3.4     ≠ 3.9
  x-height:      8.6     ≠ 9.4
  평균 advance:  8.5     ≠ 8.9

결과:
  같은 문장이 fallback 에서 5줄 → 웹폰트에서 6줄
  본문 총 높이 100px 차이
  → 본문 아래 콘텐츠가 100px 시프트
```

---

## 🔬 내부 동작 원리 — size-adjust 매칭

### 1. `size-adjust` — 폰트 전체 크기 조정

```css
@font-face {
  font-family: 'Pretendard-Fallback';
  src: local('Arial');               /* OS에 있는 fallback 폰트 */
  size-adjust: 109%;                 /* Arial을 109% 크기로 표시 */
  ascent-override: 90%;              /* ascent를 em의 90%로 강제 */
  descent-override: 22%;             /* descent를 em의 22%로 강제 */
  line-gap-override: 0%;             /* line-gap을 0으로 강제 */
}

/* 사용 */
body {
  font-family: 'Pretendard', 'Pretendard-Fallback', sans-serif;
  /*
    [1] Pretendard 미로드 → 'Pretendard-Fallback' 사용
        → 실제로는 Arial 인데 메트릭이 Pretendard 와 동일
    [2] Pretendard 로드 → 교체
        → 메트릭이 같으므로 텍스트 위치/줄바꿈 변화 없음 → 시프트 0
  */
}
```

```
size-adjust 메커니즘:

원본 Arial:
  em = 1000 units
  ascent = 1854, descent = 434 (단위는 폰트 내부 단위)
  → font-size: 16px 일 때 실제 라인 박스 36.6px

size-adjust: 109% 적용:
  → Arial을 109% 크기로 처리
  → font-size: 16px 지정해도 내부적으로 17.44px 크기로 렌더
  → 결과적으로 x-height 등 모든 메트릭이 9% 커짐
  → Pretendard 의 x-height 와 일치하도록 미세 조정 가능

ascent/descent/line-gap-override:
  → 폰트 내부의 메트릭을 강제로 override
  → 모든 폰트가 같은 ascent/descent를 갖게 됨
  → line-height 계산 동일 → 줄 높이 동일
```

### 2. 메트릭 매칭값 계산 방법

```javascript
// 매칭 값 계산 의사 코드

function calculateMatchingMetrics(webFont, fallbackFont) {
  // 1. 두 폰트의 x-height ratio 계산
  // x-height = 소문자 x 의 높이 / em-square 의 높이
  const webXHeight = webFont.xHeight / webFont.unitsPerEm;
  const fallbackXHeight = fallbackFont.xHeight / fallbackFont.unitsPerEm;

  // 2. size-adjust: fallback x-height 를 web x-height 와 일치시키기
  const sizeAdjust = (webXHeight / fallbackXHeight) * 100;

  // 3. ascent/descent override: web 폰트의 비율을 fallback 에 강제 적용
  const adjustedEm = fallbackFont.unitsPerEm * (sizeAdjust / 100);
  const ascentOverride = (webFont.ascent / webFont.unitsPerEm) * 100;
  const descentOverride = (webFont.descent / webFont.unitsPerEm) * 100;
  const lineGapOverride = (webFont.lineGap / webFont.unitsPerEm) * 100;

  return {
    sizeAdjust: sizeAdjust.toFixed(2) + '%',
    ascentOverride: ascentOverride.toFixed(2) + '%',
    descentOverride: descentOverride.toFixed(2) + '%',
    lineGapOverride: lineGapOverride.toFixed(2) + '%'
  };
}

// 실제 도구:
// - Capsize (https://seek-oss.github.io/capsize/) — 메트릭 계산
// - Fontaine — Vite 플러그인으로 자동 생성
// - Next.js next/font — 자동 적용 (아래 참조)
```

### 3. Next.js `next/font` 자동 매칭 원리

```javascript
// app/layout.tsx
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  adjustFontFallback: true,  // 기본값 true — fallback 자동 매칭
});

export default function RootLayout({ children }) {
  return <html className={inter.className}>{children}</html>;
}
```

```
next/font 가 빌드 시점에 하는 일:

[1] Inter 폰트 파일 다운로드 (Google Fonts 또는 로컬)
[2] 폰트 메트릭 추출
    - unitsPerEm, ascent, descent, lineGap, xHeightRatio
[3] fallback 메트릭 매칭값 자동 계산
    - sizeAdjust, ascent-override, descent-override, line-gap-override
[4] @font-face 두 개 자동 생성:
    ┌─ 메인 ─────────────────────────────────┐
    │ @font-face {                           │
    │   font-family: '__Inter';              │
    │   src: url('/fonts/Inter.woff2');      │
    │   font-display: swap;                  │
    │ }                                      │
    └────────────────────────────────────────┘
    ┌─ fallback ─────────────────────────────┐
    │ @font-face {                           │
    │   font-family: '__Inter_Fallback';     │
    │   src: local('Arial');                 │
    │   ascent-override: 90.20%;             │
    │   descent-override: 22.48%;            │
    │   line-gap-override: 0%;               │
    │   size-adjust: 107.40%;                │
    │ }                                      │
    └────────────────────────────────────────┘
[5] 클래스 자동 생성:
    .className { font-family: '__Inter', '__Inter_Fallback'; }
```

```
효과:
  - fallback (Arial) 으로 첫 paint → 같은 메트릭이므로 시프트 없는 텍스트
  - Inter 로드 완료 → 자연스럽게 swap → 글자 모양만 바뀌고 위치 변화 없음
  - 결과: FOUT 의 LCP 이점 + 시프트 0

수동 작업과 차이:
  Capsize 같은 도구로 직접 계산 가능하지만,
  폰트 업데이트마다 재계산 필요 → next/font 자동화가 큰 가치
```

### 4. CSS Engine 의 텍스트 메트릭 적용

> 텍스트 메트릭이 어떻게 라인 박스를 계산해 실제 픽셀 위치를 결정하는지는
> [css-engine-layout-deep-dive 레포의 텍스트 메트릭 챕터](../../css-engine-layout-deep-dive/text-metrics/01-line-box.md) 참조

```
브라우저 라인 박스 계산:

font-size: 16px, line-height: 1.5 인 경우:

1. 폰트의 unitsPerEm (1000) 와 ascent/descent (예: 1854/434) 추출
2. font-size 비율 적용:
   ascent_px = 16 × 1854 / (1854 + 434) = 13.0px
   descent_px = 16 × 434 / 2288 = 3.0px
3. line-height: 1.5 → 라인 박스 24px
4. 텍스트 베이스라인 위치 = (24 - 3.0) = 21px (상단으로부터)

→ ascent/descent override 시:
   ascent-override: 90% → ascent를 em 의 90% = 0.9 * 16 = 14.4px
   descent-override: 22% → descent = 0.22 * 16 = 3.52px
   → 라인 박스/베이스라인 위치 강제 변경
```

---

## 💻 실험으로 확인하기

### 실험 1: font-display 별 시프트 측정

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    @font-face {
      font-family: 'SlowFont';
      src: url('/api/slow-font?delay=2000') format('woff2');
      font-display: swap;  /* 값 변경하며 비교 */
    }
    body { font-family: 'SlowFont', sans-serif; font-size: 18px; }
  </style>
</head>
<body>
  <article id="text">
    이 텍스트는 fallback (sans-serif) 으로 먼저 그려진 후 SlowFont 로 교체됩니다.
    폰트 메트릭 차이로 인해 줄바꿈 위치가 달라지고 본문 총 높이가 변할 수 있습니다.
    아래 콘텐츠가 시프트되는지 관찰하세요.
    (... 충분히 긴 본문 ...)
  </article>
  <div id="below" style="background:#fdd; padding:20px;">하위 콘텐츠 — 시프트 관찰</div>

  <script>
    let totalShift = 0;
    new PerformanceObserver(list => {
      list.getEntries().forEach(e => {
        if (e.hadRecentInput) return;
        totalShift += e.value;
        console.log(`[${e.startTime.toFixed(0)}ms] +${e.value.toFixed(4)} → 누적 ${totalShift.toFixed(4)}`);
      });
    }).observe({ type: 'layout-shift', buffered: true });

    document.fonts.ready.then(() => {
      console.log('폰트 로드 완료 — 시점:', performance.now().toFixed(0) + 'ms');
    });
  </script>
</body>
</html>
```

```
예상 결과:
  font-display: swap     → CLS 약 0.04~0.15 (메트릭 차이에 따라)
  font-display: optional → CLS 0 (fallback 영구 유지)
  font-display: block    → CLS 0 (3초 안에 로드되면), 단 LCP 매우 나쁨
```

### 실험 2: size-adjust 매칭 효과 비교

```html
<style>
  /* 케이스 A: 매칭 없음 */
  @font-face {
    font-family: 'WebFont-NoMatch';
    src: url('/fonts/pretendard.woff2');
    font-display: swap;
  }
  .no-match { font-family: 'WebFont-NoMatch', sans-serif; }

  /* 케이스 B: size-adjust 매칭 */
  @font-face {
    font-family: 'Pretendard-Fallback';
    src: local('Arial');
    size-adjust: 107%;
    ascent-override: 90%;
    descent-override: 22%;
    line-gap-override: 0%;
  }
  @font-face {
    font-family: 'WebFont-Match';
    src: url('/fonts/pretendard.woff2');
    font-display: swap;
  }
  .matched { font-family: 'WebFont-Match', 'Pretendard-Fallback', sans-serif; }
</style>

<!-- 같은 텍스트 두 번 렌더 -->
<article class="no-match">긴 본문...</article>
<div class="below-no-match" style="background:red;height:50px;"></div>

<article class="matched">긴 본문...</article>
<div class="below-matched" style="background:green;height:50px;"></div>
```

```
예상 결과:
  케이스 A (.no-match): 폰트 로드 시점에 시프트 0.05~0.10
  케이스 B (.matched):  폰트 로드 시점에 시프트 ~0 (매칭이 정확하다면)
```

### 실험 3: Next.js next/font 동작 확인

```bash
# Next.js 앱 빌드 후 생성된 CSS 확인
grep -A 10 "@font-face" .next/static/css/*.css

# 출력 예시:
# @font-face {
#   font-family: '__Inter_Fallback_abc123';
#   src: local('Arial');
#   ascent-override: 90.20%;
#   descent-override: 22.48%;
#   line-gap-override: 0.00%;
#   size-adjust: 107.40%;
# }
```

```jsx
// 실제 사용
import { Pretendard } from 'next/font/local';

const pretendard = Pretendard({
  src: './fonts/Pretendard.woff2',
  display: 'swap',
  adjustFontFallback: 'Arial',  // 매칭 기준 폰트
});

// CLS 측정:
import { onCLS } from 'web-vitals';
onCLS(metric => console.log('CLS:', metric.value));
// → 폰트 관련 시프트 거의 0
```

---

## 📊 before/after 정량 비교

### 본문 텍스트 — 폰트 매칭 전후

```
페이지: 블로그 글 (한국어 본문 5000자, 모바일 뷰포트)

Before — font-display: swap, fallback 매칭 없음:
  T=0      sans-serif 로 본문 렌더 (28줄)
  T=600ms  Pretendard 도착 → 스왑
           Pretendard 메트릭으로 재렌더 (30줄)
           본문 총 높이 +60px → 하위 콘텐츠 60px 시프트
  CLS 기여: 0.06

After — size-adjust 매칭:
  T=0      Pretendard-Fallback (= Arial + 조정 메트릭) 으로 렌더 (30줄)
  T=600ms  Pretendard 도착 → 스왑
           메트릭 동일 → 같은 위치에 같은 줄 수
  CLS 기여: 0

추가 옵션 — font-display: optional:
  T=0      block 기간 (100ms invisible)
  T=100ms  폰트 미도착 → fallback 사용 (영구)
  T=600ms  폰트 도착 → 무시
  CLS: 0 / 하지만 매번 다른 폰트 보일 수 있음
```

### 페이지 종합 — Next.js next/font 적용 사례

```
실제 측정 예시 (Next.js 13 블로그):

Before (font-display: swap 만):
  웹폰트 관련 CLS: 0.07
  전체 CLS: 0.12 (Needs Improvement)
  LCP: 1.8s (좋음)

After (next/font + adjustFontFallback):
  웹폰트 관련 CLS: 0.001
  전체 CLS: 0.05 (Good)
  LCP: 1.8s (동일)

→ LCP는 그대로, CLS만 개선
```

---

## 🤔 트레이드오프

```
font-display: swap (매칭 없음):
  ✅ LCP 빠름, 텍스트 즉시 보임
  ❌ 스왑 시 시프트 발생
  → 매칭과 함께 써야 의미 있음

font-display: optional:
  ✅ 시프트 0, LCP 빠름
  ❌ 폰트가 늦게 오면 영구 fallback (브랜드 일관성 ↓)
  → 본문에 적합, 헤더/로고에는 부적합

font-display: block:
  ✅ 시프트 적음
  ❌ LCP/FCP 매우 나쁨 (텍스트 안 보임)
  → 아이콘 폰트(invisible 텍스트라 LCP 영향 없음) 에만 권장

size-adjust 매칭:
  ✅ 시프트 0 + LCP 빠름 (FOUT 의 단점 제거)
  ❌ 폰트마다 메트릭 계산 필요 (도구 의존)
  ❌ 완벽한 매칭 어려움 (작은 시각 차이는 남음)
  → next/font, Fontaine 등 자동화 도구로 해결

폰트 preload:
  ✅ 다운로드 시점 앞당김 → swap 빨라짐
  ❌ HTML 파싱 차단 가능 (잘못 사용 시)
  ❌ 다른 리소스와 대역폭 경쟁
  → critical 폰트 1~2개만 preload, 매칭과 병행
```

---

## 📌 핵심 정리

```
폰트와 CLS — 핵심 흐름

1. 웹폰트 다운로드 중 텍스트 처리 전략
   FOIT: invisible → LCP 나쁨, 시프트 적음
   FOUT: fallback → 웹폰트 교체 → LCP 좋음, 시프트 큼

2. font-display 값
   swap: FOUT 명시 (가장 흔함, 위험)
   optional: 시프트 0 보장 (본문 권장)
   block: 아이콘 폰트 한정
   fallback: 중간

3. 시프트의 근원 — 폰트 메트릭 차이
   ascent, descent, line-gap, x-height, advance width
   → 줄 높이, 줄바꿈 위치, 본문 총 높이 변경

4. 해결 — size-adjust 매칭
   @font-face 의 size-adjust, ascent-override, descent-override, line-gap-override
   fallback 폰트의 메트릭을 웹폰트와 일치시킴
   → swap 시점에 시프트 0

5. 자동화
   next/font (Next.js) — adjustFontFallback: true
   Fontaine (Vite/Nuxt) — Capsize 기반 자동 계산
   → 폰트마다 수동 계산 불필요

선택 가이드:
  Next.js 사용 → next/font 사용 (자동 매칭)
  수동 환경 → Capsize 로 매칭값 생성 + @font-face 추가
  엄격한 시프트 0 필요 → font-display: optional
```

---

## 🤔 생각해볼 문제

**Q1.** `font-display: optional` 을 본문에 적용하면 시프트는 0 인데, 사용자가 페이지에 처음 진입할 때마다 폰트가 다르게 보일 수 있다고 한다. 왜 그런가? 두 번째 방문부터는 어떻게 되는가?

**Q2.** `ascent-override: 90%` 와 `descent-override: 22%` 를 설정하면 line-height 가 어떻게 계산되는가? `line-height: 1.5` 를 함께 지정하면 override 가 무시되는가?

**Q3.** Next.js `next/font` 의 `adjustFontFallback` 이 자동 생성하는 fallback 메트릭은 Arial 또는 Times New Roman 기준이다. macOS의 한국어 시스템 폰트 "Apple SD Gothic Neo" 와 메트릭이 다른데, 한국어 페이지에서 이 매칭이 효과적인가?

> 💡 **해설**
>
> **Q1.** `font-display: optional` 의 동작은 "100ms block 기간 안에 폰트가 도착하면 사용, 그 안에 안 오면 fallback 영구 유지(이 페이지 로드 내에서)"다. 첫 진입 시 네트워크 상태에 따라 폰트가 100ms 안에 올 수도 있고 못 올 수도 있다 → 운에 따라 다른 폰트 표시. 두 번째 방문부터는 폰트가 HTTP 캐시에 있어 즉시 로드되므로 100ms 안에 폰트가 도착 → 웹폰트 사용. 즉 첫 방문은 운, 두 번째부터는 일관된 웹폰트. 이를 개선하려면 `<link rel="preload">` 와 함께 써서 첫 방문에서도 100ms 안에 도착 확률을 높일 수 있다. 또는 Service Worker로 폰트를 미리 캐싱.
>
> **Q2.** `ascent-override` 와 `descent-override` 는 폰트 내부의 메트릭을 강제 override 하므로, 라인 박스의 ascent/descent 비율이 변경된다. `font-size: 16px` + `ascent-override: 90%` → ascent = 16 * 0.90 = 14.4px, `descent-override: 22%` → descent = 3.52px. line-gap-override: 0% 라면 line-gap = 0. 폰트 내부 메트릭만으로 계산된 라인 박스 높이는 ascent + descent + lineGap = 14.4 + 3.52 + 0 = 17.92px. 여기에 `line-height: 1.5` 를 지정하면 line-height 가 우선 적용된다 → 라인 박스 = 16 * 1.5 = 24px. 단 베이스라인 위치 계산은 여전히 override 된 ascent/descent 비율을 사용한다. 즉 line-height 는 라인 박스 총 높이만 결정하고, override 는 그 안에서 텍스트의 수직 배치를 결정한다 — 둘은 무시되지 않고 함께 작동한다.
>
> **Q3.** 부분적으로 효과적이지만 완벽하지 않다. `next/font` 의 `adjustFontFallback` 은 라틴 문자 메트릭 기준으로 매칭을 생성하므로, 한국어 글자에는 정확도가 떨어진다. 한국어와 영어는 글자 폭 비율이 다르고, "Apple SD Gothic Neo" / "맑은 고딕" 같은 한글 폰트와 Arial 의 메트릭 차이는 폰트마다 큼. 효과적인 대안: (1) Pretendard 같은 한글 폰트의 매칭값을 Capsize로 직접 계산해 수동 `@font-face` 작성, (2) `adjustFontFallback: 'Times New Roman'` 또는 'Arial' 대신 한글 시스템 폰트와 가까운 폰트 지정 (next/font 가 지원한다면), (3) 한국어 본문에는 `font-display: optional` 사용으로 시프트 자체를 없앰. 실무 권장: 영문 위주 사이트는 next/font 기본값, 한글 위주 사이트는 Capsize + 수동 메트릭 + Pretendard 같은 시프트 친화적 폰트 선택.

---

<div align="center">

**[⬅️ 이전: 공간 예약](./03-space-reservation.md)** | **[측정·디버깅 ➡️](./05-debugging-cls.md)**

</div>
