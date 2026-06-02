# 공간 예약 — 시프트를 원천 차단하는 박스 모델 기법

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<img width="800" height="600">` 속성은 왜 현대 브라우저에서 자동으로 `aspect-ratio` 를 만들어주는가?
- CSS `aspect-ratio` 속성은 어떤 시점에 적용되며, `width: 100%; height: auto` 와 어떻게 협력하는가?
- 광고 슬롯의 `min-height` 와 `height` 고정은 어떻게 다르며, 어느 상황에 어느 것을 써야 하는가?
- `content-visibility: auto` + `contain-intrinsic-size` 가 오프스크린 콘텐츠의 시프트를 막는 메커니즘은?
- YouTube/Twitter 등 외부 임베드의 종횡비를 어떻게 사전 예약하는가?

---

## 🔍 왜 이게 존재하는가

[02 시프트 원인](./02-shift-causes.md)에서 본 5가지 시프트는 모두 한 가지 공통 원인으로 귀결된다.

> **"콘텐츠가 로드되기 전까지 브라우저가 그 콘텐츠가 차지할 공간을 모른다"**

해결도 단순하다 — **콘텐츠가 도착하기 전에 브라우저에게 "이만큼의 공간을 미리 비워둬"라고 알리는 것**. 이를 **공간 예약(space reservation)** 이라 한다.

```
공간 예약의 핵심 원리:

콘텐츠 미도착 단계:
  ┌────────────┐
  │ [헤더]      │
  │ ┌────────┐ │  ← reserved area (placeholder)
  │ │  ???   │ │     높이: 사전 계산된 값
  │ └────────┘ │
  │ [본문]      │
  └────────────┘

콘텐츠 도착 단계:
  ┌────────────┐
  │ [헤더]      │
  │ ┌────────┐ │  ← 같은 영역에 콘텐츠가 채워짐
  │ │ image  │ │     시프트 없음 (영역 변화 0)
  │ └────────┘ │
  │ [본문]      │  ← 위치 변화 없음
  └────────────┘
```

이 챕터는 공간 예약을 구현하는 5가지 기법과 각각의 적용 시나리오를 다룬다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 이미지에 CSS만 주면 충분하다

```html
<!-- ❌ CSS 적용 전 박스 크기 0×0 단계 존재 -->
<style>
  .product-img { width: 100%; height: auto; max-width: 400px; }
</style>
<img class="product-img" src="product.jpg" alt="">

<!--
문제:
  1. CSS 외부 파일이 아직 파싱 안 됐다면 초기 박스 0×0
  2. CSS가 적용돼도 height:auto 는 이미지 로드되어야 결정됨
  3. → 두 번의 박스 크기 변화 가능
-->
```

### Before: 광고 슬롯을 그냥 빈 div 로 두기

```html
<!-- ❌ 광고 자리 0px -->
<div class="ad-slot"></div>
```

### Before: `aspect-ratio` 가 모든 박스에 자동으로 적용된다

```css
/* ❌ aspect-ratio 는 명시적으로 지정하거나
       <img>/<video>에 width/height 속성이 있어야 자동 적용됨 */

.video-wrapper {
  /* aspect-ratio 없음 → 16:9 자동 적용 안 됨 */
}

/* iframe 은 width/height 속성으로 16:9 자동 적용되지 않음
   → 명시적 aspect-ratio: 16/9 필요 */
```

---

## ✨ 올바른 이해와 사용

### 공간 예약 5대 기법 매트릭스

```
기법                          적용 대상                  지원도            예약 정확도
─────────────────────────────────────────────────────────────────────────────────
1. width/height 속성           <img>, <video>, <iframe*) 모든 모던 브라우저  완벽 (종횡비)
2. CSS aspect-ratio            모든 요소                  모든 모던 브라우저  완벽
3. min-height 고정             광고/임베드 슬롯           모든 브라우저       부분
4. skeleton/placeholder        async 콘텐츠               모든 브라우저       완벽 (디자인 필요)
5. content-visibility + size   오프스크린 콘텐츠          Chromium 계열      완벽

* iframe 의 width/height 속성은 aspect-ratio 자동 적용이 일관되지 않음 → CSS 필수
```

---

## 🔬 내부 동작 원리

### 1. `<img width="800" height="600">` — 브라우저의 자동 aspect-ratio

```html
<img src="hero.jpg" width="1600" height="900" alt="">
```

```
브라우저 처리 (Chrome 79+, Firefox 71+, Safari 14+):

[1] HTML 파싱
    <img> 발견 → width=1600, height=900 속성 인식
    → "이 이미지의 종횡비는 16:9 (1600/900)"

[2] User Agent CSS 자동 적용:
    img[width][height] { aspect-ratio: attr(width) / attr(height); }
    → aspect-ratio: 1600 / 900 (= 16/9) 자동 설정

[3] 사용자 CSS:
    img { max-width: 100%; height: auto; }
    → 폭은 부모에 맞춤 (예: 800px)
    → 높이는 aspect-ratio 비율로 계산 (800 × 9/16 = 450px)
    → 이미지 로드 전부터 박스: 800×450

[4] 이미지 로드 완료:
    실제 이미지를 같은 800×450 박스에 그림 → 시프트 0
```

```
주의: width/height 속성은 정확한 픽셀 값일 필요 없음
  중요한 것은 비율
  width="16" height="9" 도 같은 종횡비
  단, 디버깅 가독성과 fallback (CSS 미지원 환경) 위해 자연 크기 권장
```

### 2. CSS `aspect-ratio` — 모든 요소에 적용

```css
/* iframe, div, canvas 등 모든 요소에 종횡비 적용 */
.video-embed {
  width: 100%;
  aspect-ratio: 16 / 9;
}

/* iframe 임베드 (YouTube) */
.youtube-embed {
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}
```

```html
<iframe class="youtube-embed"
        src="https://www.youtube.com/embed/dQw4w9WgXcQ"
        allowfullscreen></iframe>
```

```
브라우저 처리:

[1] HTML 파싱 → <iframe> 박스 생성
    iframe 의 기본 width/height 속성은 300×150 (CSS 사양)
    하지만 .youtube-embed 클래스가 매치되면:

[2] CSS 적용:
    width: 100% → 부모 폭 (예: 800px)
    aspect-ratio: 16 / 9 → height = 800 × 9/16 = 450px
    → iframe 박스: 800×450 (콘텐츠 로드 전부터 확정)

[3] YouTube 콘텐츠 로드 후:
    iframe 안의 비디오가 같은 800×450 박스에 표시
    → 외부 레이아웃 시프트 0
```

### 3. `min-height` 광고 슬롯 — 가변 크기 대응

```css
.ad-slot {
  display: block;
  min-height: 250px;  /* 광고 평균 크기 기반 */
  background: #f5f5f5;  /* 빈 영역 시각화 */
}

/* 광고 크기 통계 (P95 기준) 적용:
   광고 75%는 250px 이하, 95%는 600px 이하 → min-height 250px 합리적
   더 큰 광고가 오면 시프트 발생하지만 빈도 낮음 */
```

```html
<div class="ad-slot" data-ad-position="top">
  <ins class="adsbygoogle" data-ad-slot="123"></ins>
</div>
```

```
시나리오 분석:

광고 크기 200px (min-height 이하):
  ┌────────────────┐
  │ ad-slot (250px) │ ← min-height 유지
  │  [광고 200px]   │ ← 그 안에 광고 표시
  │  (50px 여백)    │
  └────────────────┘
  시프트: 0

광고 크기 250px (정확히 min-height):
  ┌────────────────┐
  │ ad-slot (250px) │
  │  [광고 250px]   │
  └────────────────┘
  시프트: 0

광고 크기 400px (min-height 초과):
  ┌────────────────┐
  │ ad-slot (400px) │ ← min-height 무시되고 콘텐츠 크기로 늘어남
  │  [광고 400px]   │
  └────────────────┘
  시프트: 150px (250→400)  ← 발생!

→ min-height 는 "최소"만 보장, 더 큰 콘텐츠는 시프트 발생
→ 완전 차단하려면 height + overflow:hidden 또는 광고 통계 분석
```

### 4. skeleton/placeholder — async 콘텐츠 대응

```html
<style>
  .product-skeleton {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }
  .skeleton-card {
    height: 280px;  /* 실제 카드 높이와 동일 */
    background: linear-gradient(90deg, #eee 25%, #f5f5f5 50%, #eee 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
  }
  @keyframes shimmer { to { background-position: -200% 0; } }
</style>

<section id="products">
  <!-- 초기 렌더링 시점 — skeleton -->
  <div class="product-skeleton">
    <div class="skeleton-card"></div>
    <div class="skeleton-card"></div>
    <div class="skeleton-card"></div>
  </div>
</section>

<script>
  fetch('/api/products')
    .then(r => r.json())
    .then(products => {
      const section = document.getElementById('products');
      section.innerHTML = products.map(p => `
        <div class="product-card" style="height: 280px;">
          <img src="${p.img}" width="200" height="150">
          <h3>${p.name}</h3>
        </div>
      `).join('');
      // 카드 높이 280px 동일 → 시프트 0
    });
</script>
```

### 5. `content-visibility: auto` + `contain-intrinsic-size` — 오프스크린 최적화

```css
.long-article-section {
  content-visibility: auto;              /* 화면 밖이면 렌더링 스킵 */
  contain-intrinsic-size: auto 500px;    /* 화면 밖일 때 가정할 크기 */
}

/* contain-intrinsic-size 의 의미:
   화면 밖에서는 실제 렌더링 안 함 → 크기 모름
   기본값은 0×0 → 스크롤 시 갑자기 펼쳐지면서 시프트 발생
   contain-intrinsic-size 로 "이만큼이라고 가정해" 알려주면
   처음부터 그 크기로 공간 예약 → 시프트 없음
*/
```

```
content-visibility 동작:

화면 밖 (스크롤 멀리):
  [요소가 화면 밖]
  → contain-intrinsic-size: 500px 가정으로 박스만 차지
  → 자식 노드 렌더링/페인팅 스킵 (성능 향상)

화면 안 (스크롤 진입):
  [요소가 뷰포트 진입]
  → 자식 노드 실제 렌더링
  → 실제 크기 결정 (예: 450px)
  → 가정값 500px → 실제 450px 차이만큼 시프트 발생 (작지만 있음)

contain-intrinsic-size: auto 의 효과:
  한 번 렌더 후 실제 크기를 기억해두고 다음번 가정값으로 사용
  → 같은 요소가 다시 화면 밖으로 가도 시프트 없음

지원 (2026 기준):
  Chrome, Edge, Opera, Safari 18+
  Firefox: 점진 적용
  → 미지원 환경 fallback: 그냥 일반 렌더링 (시프트 발생 가능)
```

### 외부 임베드 — 종횡비 사전 예약

```css
/* YouTube 16:9 */
.youtube-embed { width: 100%; aspect-ratio: 16/9; border: 0; }

/* Vimeo */
.vimeo-embed { width: 100%; aspect-ratio: 16/9; border: 0; }

/* Twitter — 가변, wrapper 에 min-height */
.twitter-embed-wrapper { min-height: 400px; }

/* Instagram — 정사각형 가정 */
.instagram-embed { aspect-ratio: 1/1; }

/* CodePen */
.codepen-embed { width: 100%; aspect-ratio: 4/3; }

/* 일반 비디오 */
video { width: 100%; height: auto; aspect-ratio: 16/9; }
```

---

## 💻 실험으로 확인하기

### 실험 1: width/height 속성 효과 측정

```html
<!DOCTYPE html>
<html>
<body>
  <h1>이미지 시프트 비교</h1>

  <!-- 케이스 A: 속성 없음 -->
  <h2>A. width/height 속성 없음</h2>
  <div class="case-a">
    <img src="https://picsum.photos/1200/800" alt="">
    <p>아래 콘텐츠가 시프트됨</p>
  </div>

  <!-- 케이스 B: 속성 있음 -->
  <h2>B. width/height 속성 있음</h2>
  <div class="case-b">
    <img src="https://picsum.photos/1200/800?2" width="1200" height="800" alt="">
    <p>시프트 없음</p>
  </div>

  <style>
    img { max-width: 100%; height: auto; display: block; }
  </style>

  <script>
    new PerformanceObserver(list => {
      list.getEntries().forEach(e => {
        if (e.hadRecentInput) return;
        console.log(`시프트 ${e.value.toFixed(4)} —`,
          e.sources.map(s => s.node?.parentElement?.className).join(','));
      });
    }).observe({ type: 'layout-shift', buffered: true });
  </script>
</body>
</html>
```

```
예상 출력:
시프트 0.4521 — case-a, case-a   ← 케이스 A의 이미지 로드 시
(케이스 B는 시프트 없음)
```

### 실험 2: aspect-ratio vs 속성 비교

```html
<style>
  .css-aspect { width: 400px; aspect-ratio: 4/3; background: #fdd; }
  .attr-aspect img { max-width: 400px; height: auto; }
</style>

<!-- 케이스 1: CSS aspect-ratio 만 -->
<div class="css-aspect">
  <img src="https://picsum.photos/800/600" style="width:100%; height:100%; object-fit:cover;">
</div>

<!-- 케이스 2: width/height 속성만 -->
<div class="attr-aspect">
  <img src="https://picsum.photos/800/600?2" width="800" height="600">
</div>

<!-- 두 경우 모두 시프트 0이어야 함 -->
```

### 실험 3: content-visibility 효과 확인

```html
<style>
  .section-without { /* content-visibility 없음 */ }
  .section-with {
    content-visibility: auto;
    contain-intrinsic-size: auto 600px;
  }
  .item { height: 100px; padding: 20px; border-bottom: 1px solid #ddd; }
</style>

<script>
  // 100개의 긴 섹션 생성
  for (let i = 0; i < 100; i++) {
    const s = document.createElement('section');
    s.className = i % 2 ? 'section-with' : 'section-without';
    s.innerHTML = Array(6).fill('<div class="item">아이템</div>').join('');
    document.body.appendChild(s);
  }
</script>

<!--
관찰:
  Chrome DevTools Performance 탭에서 페이지 로드 측정
  section-with 가 있는 페이지: 초기 렌더 시간 짧음
  스크롤 시: 가정 크기(600px)와 실제 크기(640px) 차이로 작은 시프트
  contain-intrinsic-size: auto 600px (auto 키워드) → 두 번째 방문 시 시프트 없음
-->
```

---

## 📊 before/after 정량 비교

### Before/After — 종합 페이지

```
페이지: 뉴스 기사 (이미지 5개 + 광고 3개 + 임베드 2개)

Before — 모든 공간 예약 없음:
  Hero 이미지 (큼):       시프트 0.45
  본문 이미지 4개 (작음):  각 0.05, 총 0.20
  광고 슬롯 3개:           각 0.10, 총 0.30
  YouTube 임베드 2개:      각 0.15, 총 0.30

  실제 측정 (세션 윈도우): ~0.85 (Poor 한참 초과)

After — 공간 예약 적용:
  Hero 이미지 → width/height 속성:          0
  본문 이미지 → width/height + aspect-ratio: 0
  광고 슬롯 → min-height + 통계 기반 값:     0.02 (가끔 큰 광고)
  YouTube 임베드 → aspect-ratio: 16/9:        0
  대형 콘텐츠 → content-visibility:           0.01 (가정 크기 차이)

  실제 측정: ~0.03 (Good)

개선:
  CLS: 0.85 → 0.03 (96% 감소)
  사용자 잘못된 클릭 발생률: 추정 25% → < 1%
```

### 광고 슬롯 — min-height 선택의 영향

```
광고 크기 분포 (실제 광고 서버 통계):
  P50: 250px
  P75: 320px
  P95: 500px
  P99: 600px

min-height 선택별 CLS 기여:
  100px: 70% 광고에서 시프트, 평균 CLS 기여 0.15
  250px: 25% 광고에서 시프트, 평균 0.04
  320px: 5%  광고에서 시프트, 평균 0.008
  500px: 1%  광고에서 시프트, 평균 0.001
  600px: 0%  시프트, 하지만 빈 공간 낭비 큼

→ 일반적으로 P75 (320px) 가 균형점
```

---

## 🤔 트레이드오프

```
width/height 속성:
  ✅ 시프트 완전 제거
  ✅ HTML 단계에서 처리 (CSS 도착 전부터)
  ❌ 종횡비를 알아야 함 (CMS 사용자 업로드는 추가 처리)
  ❌ <img>, <video>, <iframe> 에만 적용 (<div> 는 불가)

CSS aspect-ratio:
  ✅ 모든 요소에 적용
  ✅ 가독성 좋음
  ❌ CSS 도착해야 적용 (속성 방식보다 약간 느림)
  ❌ IE 미지원 (실무에서 무시 가능)

min-height 광고 슬롯:
  ✅ 광고 크기 불확실성 대응
  ❌ 완전 차단 못 함 (큰 광고 시프트 발생)
  ❌ 빈 공간 낭비 가능
  → height 고정 + overflow:hidden 으로 완전 차단 가능 (광고 품질 저하)

skeleton:
  ✅ 디자인 일관성 (로딩 인식 개선)
  ✅ 실제 콘텐츠 높이 정확히 일치 시 시프트 0
  ❌ 디자인 작업 추가
  ❌ skeleton 과 실제 높이가 다르면 여전히 시프트

content-visibility:
  ✅ 초기 렌더 성능 + 시프트 예방 동시
  ❌ 브라우저 지원 제한 (Chromium 위주, Safari 18+)
  ❌ contain-intrinsic-size 가정값 부정확하면 작은 시프트
  → 페이지 하단의 무거운 섹션에 우선 적용
```

---

## 📌 핵심 정리

```
공간 예약 5대 기법

1. <img/video/iframe width="W" height="H">
   브라우저가 W/H 비율로 aspect-ratio 자동 설정
   CSS 도착 전부터 박스 크기 확정 → 시프트 0
   → CMS 이미지 업로드 시 자동 추출 권장

2. CSS aspect-ratio: 16/9
   모든 요소에 적용 가능
   width: 100% + aspect-ratio 조합으로 반응형 비율 박스
   → 외부 임베드(YouTube, Vimeo) 표준 패턴

3. min-height 고정 (광고/임베드)
   광고 크기 통계 기반 P75~P95 값 선택
   완전 차단 원하면 height + overflow:hidden

4. skeleton/placeholder
   async 콘텐츠와 같은 높이의 회색 박스
   실제 콘텐츠 도착 시 같은 영역에 표시 → 시프트 0

5. content-visibility: auto + contain-intrinsic-size
   오프스크린 렌더링 스킵 + 가정 크기로 박스 예약
   대형 페이지의 초기 렌더 성능 + CLS 동시 개선

선택 가이드:
  이미지/비디오/iframe → width/height 속성 + CSS aspect-ratio
  광고                  → min-height (통계 기반)
  비동기 컴포넌트       → skeleton
  긴 페이지 하단         → content-visibility
```

---

## 🤔 생각해볼 문제

**Q1.** `<img width="100" height="100">` 으로 속성을 줬는데 CSS로 `width: 300px` 를 적용하면 시프트가 발생하는가? `height` 속성은 무시되고 자동으로 계산되는가?

**Q2.** Next.js의 `<Image>` 컴포넌트는 자동으로 width/height 를 처리하는데, `fill` 속성을 쓰면 어떻게 시프트를 방지하는가? `fill`은 부모 컨테이너에서 어떤 조건을 요구하는가?

**Q3.** `content-visibility: auto` 를 적용한 섹션이 스크롤로 화면에 진입했을 때, 실제 콘텐츠 크기가 `contain-intrinsic-size` 가정과 크게 다르면(예: 가정 500px, 실제 1200px) 어떤 일이 일어나는가? 사용자가 위로 스크롤하면 추가 시프트가 발생하는가?

> 💡 **해설**
>
> **Q1.** 시프트는 발생하지 않는다. `width`/`height` HTML 속성은 브라우저가 `aspect-ratio: 100/100 = 1/1` 을 자동 설정하는 데 사용되며, CSS `width: 300px` 가 적용되면 그 비율을 유지한 채 `height: 300px` (1:1 비율)로 박스가 계산된다. 핵심은 비율이지 절대 크기가 아니다. 즉 CSS 도착 전 단계에서도 100×100 박스로 자리잡고 있다가, CSS 도착 후 300×300 박스로 재계산된다. 다만 이때 박스 크기 자체가 변했으므로(100→300) 그 변화로 인한 시프트는 발생할 수 있다 — 그래서 CSS는 `<head>` 안에 critical CSS 로 인라인 하거나 외부 CSS를 페이지 상단에 두는 것이 권장된다. 더 안전한 패턴: `<img>` 속성을 실제 표시 크기와 가까운 값으로 두거나, CSS에 처음부터 명시적 `width`/`height` 를 두기.
>
> **Q2.** Next.js `<Image fill>` 은 `position: absolute; inset: 0` 로 부모 컨테이너 전체를 채운다. 이를 위해 부모는 `position: relative`(또는 absolute, fixed) 이고 명시적인 크기(`width`/`height` 또는 `aspect-ratio`)를 가져야 한다. 즉 부모가 공간을 예약하고 `<Image fill>` 이 그 공간을 채우는 구조다. 부모의 크기가 사전에 확정되어 있으면 이미지 로드 전후로 박스 크기가 동일 → 시프트 0. 만약 부모가 `height: auto` 면 자식 absolute 요소는 부모 높이에 기여하지 않으므로 부모가 0px 로 줄어들 수 있어 위험하다. 실무 패턴: `<div style={{position:'relative', aspectRatio:'16/9'}}><Image fill src="..."/></div>`.
>
> **Q3.** 가정 500px와 실제 1200px 차이의 700px만큼 시프트가 발생한다. 화면에 진입한 시점에 실제 렌더링이 일어나고 실제 크기가 결정되며, 그 차이만큼 아래쪽 콘텐츠가 밀린다. 단, 시프트가 발생한 영역이 사용자가 보고 있는 뷰포트에 들어있어야 CLS에 집계된다 — 화면 밖에서 발생한 시프트는 영향이 적다. `contain-intrinsic-size: auto 500px` 의 `auto` 키워드는 첫 렌더 이후 실제 크기를 자동으로 기억해 다음번 가정값으로 사용하므로, 같은 요소가 다시 화면 밖으로 나갔다가 들어와도 시프트가 없다. 위로 스크롤해 다시 그 섹션을 지나면 이미 1200px로 가정되어 있으므로 추가 시프트는 없다. 다만 첫 진입의 700px 시프트가 한 번 카운트된다는 것은 변하지 않는다. 그래서 `contain-intrinsic-size` 의 가정값을 실제 평균에 가깝게 두는 것이 중요하다.

---

<div align="center">

**[⬅️ 이전: 시프트 원인](./02-shift-causes.md)** | **[폰트와 시프트 ➡️](./04-fonts-and-shifts.md)**

</div>
