# 이미지 LCP 최적화 — srcset, fetchpriority, lazy의 올바른 조합

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- LCP 이미지에 `loading="lazy"`를 붙이면 왜 LCP가 늦어지는가?
- `<picture>` + `srcset` + `sizes`로 디바이스별 최적 이미지를 어떻게 선택하는가?
- `sizes` 속성이 잘못되면 모바일에서 데스크톱 이미지를 받는 이유는?
- AVIF / WebP / JPEG fallback 구성은 어떻게 작성하는가?
- `width`/`height` 속성이 LCP와 CLS를 동시에 도와주는 메커니즘은?

---

## 🔍 왜 이게 존재하는가

### 문제: 이미지는 LCP의 가장 흔한 주인공인데, 가장 무겁다

이커머스/뉴스/랜딩 페이지의 LCP는 대부분 히어로 이미지다. 그런데 이미지는:

```
원본 사진 (DSLR JPEG): 5MB, 6000×4000
모바일 화면: 360×640
→ 5MB를 다 받아서 360×270으로 축소 표시
→ 다운로드 시간만 4G에서 3~4초
→ LCP 4초+ 보장

올바른 접근:
  - 디바이스별 적절한 해상도 (srcset)
  - 효율적 포맷 (AVIF, WebP)
  - 우선순위 명시 (fetchpriority)
  - 캐시/CDN 변환 활용 (?w=800&format=avif)
```

### 이미지 4가지 변수의 곱

```
이미지 한 장에 영향을 미치는 결정 변수:
  1. 포맷 (JPEG, WebP, AVIF, SVG, GIF)
  2. 해상도 (1배, 2배, 3배 픽셀 밀도)
  3. 크기 (실제 표시될 px)
  4. 로딩 시점 (eager, lazy, preload)

같은 사진이라도:
  best case:  AVIF, 800w, fetchpriority=high → 80KB, LCP 600ms
  worst case: JPEG, 6000w, loading=lazy      → 5MB, LCP 5000ms
  → 같은 콘텐츠 다른 결과 60배 차이
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 히어로 이미지에 `loading="lazy"`

```html
<!-- ❌ 모든 이미지에 lazy 일괄 적용 -->
<img src="hero.jpg" loading="lazy" alt="히어로">
<!-- 동작:
  1. HTML 파싱 시 IntersectionObserver 등록
  2. layout 계산 → 뷰포트 진입 여부 평가
  3. 진입 확인 후 다운로드 시작
  → 일반 eager 대비 200-500ms 늦어짐
  → LCP가 직격탄
-->
```

### Before: srcset 없이 단일 이미지

```html
<!-- ❌ 모든 디바이스에 같은 이미지 -->
<img src="hero-2000.jpg" alt="히어로" style="width:100%">
<!-- 모바일(360px 화면): 2000px 이미지 받아 360px로 축소 -->
<!-- → 데이터 5배 낭비 -->
<!-- → 모바일 LCP 1초 이상 늦어짐 -->
```

### Before: sizes를 잘못 작성

```html
<!-- ❌ sizes 속성 없거나 잘못됨 -->
<img srcset="img-400.jpg 400w, img-800.jpg 800w, img-1600.jpg 1600w"
     src="img-800.jpg"
     alt="...">
<!-- sizes 미지정 → 브라우저 기본값 "100vw" 가정 -->
<!-- → 1200px 데스크톱이면 1600w 선택 -->
<!-- → 실제 표시 폭은 800px일 수도 있음 (불필요한 다운로드) -->
```

### Before: width/height 속성 생략

```html
<!-- ❌ 차원 정보 없음 -->
<img src="hero.jpg" alt="...">
<!-- 브라우저는 이미지 다운로드 전에 크기를 모름 -->
<!-- → layout이 이미지 도착 후 재계산 → CLS 발생 -->
<!-- → preload scanner 우선순위 결정에도 불리 -->
```

---

## ✨ 올바른 이해와 사용

### After: LCP 이미지 표준 패턴 (모든 베스트 프랙티스 적용)

```html
<head>
  <link rel="preconnect" href="https://cdn.example.com" crossorigin>
  <link rel="preload" as="image"
        href="https://cdn.example.com/hero-800.avif"
        imagesrcset="https://cdn.example.com/hero-400.avif 400w,
                     https://cdn.example.com/hero-800.avif 800w,
                     https://cdn.example.com/hero-1600.avif 1600w"
        imagesizes="(max-width: 600px) 100vw, 800px"
        fetchpriority="high">
</head>
<body>
  <picture>
    <!-- AVIF (최신 브라우저) -->
    <source type="image/avif"
            srcset="https://cdn.example.com/hero-400.avif 400w,
                    https://cdn.example.com/hero-800.avif 800w,
                    https://cdn.example.com/hero-1600.avif 1600w"
            sizes="(max-width: 600px) 100vw, 800px">
    <!-- WebP (fallback 1) -->
    <source type="image/webp"
            srcset="https://cdn.example.com/hero-400.webp 400w,
                    https://cdn.example.com/hero-800.webp 800w,
                    https://cdn.example.com/hero-1600.webp 1600w"
            sizes="(max-width: 600px) 100vw, 800px">
    <!-- JPEG (final fallback) -->
    <img src="https://cdn.example.com/hero-800.jpg"
         srcset="https://cdn.example.com/hero-400.jpg 400w,
                 https://cdn.example.com/hero-800.jpg 800w,
                 https://cdn.example.com/hero-1600.jpg 1600w"
         sizes="(max-width: 600px) 100vw, 800px"
         width="800"
         height="450"
         alt="히어로 이미지 설명"
         fetchpriority="high">
  </picture>
</body>
```

### After: 아래쪽 이미지엔 lazy + low priority

```html
<!-- 본문 내, 스크롤해야 보이는 이미지 -->
<img src="article-image.webp"
     srcset="article-image-400.webp 400w, article-image-800.webp 800w"
     sizes="(max-width: 768px) 100vw, 800px"
     loading="lazy"
     fetchpriority="low"
     width="800"
     height="600"
     alt="...">

<!-- 푸터 배너 -->
<img src="footer-bg.webp"
     loading="lazy"
     fetchpriority="low"
     width="1200"
     height="200"
     alt="">
```

---

## 🔬 내부 동작 원리

### 1. srcset + sizes 선택 알고리즘

```
브라우저가 어떤 이미지를 받을지 결정하는 단계:

[1] sizes 평가 — "표시될 폭"이 얼마인지 결정
    sizes="(max-width: 600px) 100vw, 800px"
    → 현재 뷰포트가 360px → 매칭: 100vw = 360px
    → 현재 뷰포트가 1200px → 매칭: 800px

[2] DPR(Device Pixel Ratio) 곱셈
    표시 폭 × DPR = "필요한 이미지 폭"
    예: 360px × 2 (Retina) = 720px 필요

[3] srcset 후보 중 매칭
    srcset="img-400.jpg 400w, img-800.jpg 800w, img-1600.jpg 1600w"
    720px 필요 → 800w 선택 (가장 가까운 ≥ 후보)

[4] 다운로드
    img-800.jpg

핵심:
  - sizes 정확해야 적합한 후보 선택
  - sizes 잘못되면 너무 큰 이미지 또는 흐릿한 이미지
```

### 2. picture 요소의 type 선택

```
<picture> 안의 <source>는 위에서 아래로 평가:

[1] <source type="image/avif"> 평가
    → 브라우저가 AVIF 디코더 보유? Yes → 이 source 선택, 종료
    → No → 다음 source

[2] <source type="image/webp"> 평가
    → WebP 지원? Yes → 선택
    → No → 다음

[3] <img> (final fallback)
    → JPEG/PNG 등 항상 지원하는 포맷

장점:
  - 브라우저가 type 보고 디코더 보유 여부만 체크 (다운 안 함)
  - User-Agent 체크 없이 자동 협상

주의:
  - <source>의 srcset과 sizes는 type별로 다르게 작성 가능
  - 보통은 같음 (URL만 확장자 다름)
```

### 3. loading="lazy"의 IntersectionObserver 메커니즘

```javascript
// 브라우저 내부 동작 (의사 코드)
class LazyImage {
  constructor(img) {
    this.img = img;
    this.observer = new IntersectionObserver((entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          // 뷰포트 진입 → 실제 src 적용해서 다운로드 시작
          this.img.src = this.img.dataset.src || this.img.src;
          this.observer.disconnect();
        }
      }
    }, {
      rootMargin: '0px',  // 뷰포트 진입 시점
      // Chrome 실제로는 ~1250px rootMargin (선행 로딩)
    });
    this.observer.observe(this.img);
  }
}

// 결과:
// 1. layout 계산 필요 (이미지가 어디 있는지)
// 2. layout 후 IntersectionObserver 평가
// 3. 진입 확인 후 다운로드
// → eager 대비 최소 200ms 지연
// → LCP 후보면 치명적
```

### 4. fetchpriority + Preload Scanner 상호작용

```
일반 <img> 발견 흐름:
  Preload Scanner: <img src="..."> 발견
  → 우선순위 결정 (in-viewport guess)
  → 다운로드 큐 추가

fetchpriority="high" 적용 시:
  Preload Scanner: <img fetchpriority="high"> 발견
  → 즉시 High 우선순위로 큐 최상단 추가
  → 다른 리소스보다 먼저 다운로드

핵심: fetchpriority는 in-viewport 판정을 우회
  → 페이지 위쪽 이미지(LCP 후보)에 신호
  → preload scanner가 in-viewport 판정 전에 우선순위 확정
```

### 5. width/height의 두 가지 효과

```html
<img src="hero.jpg" width="800" height="450" alt="...">
```

```
효과 1 — CLS 방지:
  브라우저가 이미지 도착 전에 자리(800×450) 미리 예약
  → 도착 후 layout shift 없음

효과 2 — LCP 후보 일찍 판정:
  Layout 계산에 이미지 크기 필요
  width/height 없으면 → 이미지 다운 후 layout
  width/height 있으면 → 즉시 layout 가능
  → LCP candidate size 즉시 계산
  → 더 정확한 우선순위 결정

  CSS로 다음과 같이 쓰면 aspect-ratio 유지:
    img { width: 100%; height: auto; }
  width="800" height="450" 속성이 aspect-ratio 정보 제공
```

### 6. CDN 이미지 변환 활용

```html
<!-- Cloudinary 예시 -->
<img srcset="https://res.cloudinary.com/demo/image/upload/w_400,f_auto/hero.jpg 400w,
             https://res.cloudinary.com/demo/image/upload/w_800,f_auto/hero.jpg 800w,
             https://res.cloudinary.com/demo/image/upload/w_1600,f_auto/hero.jpg 1600w"
     sizes="(max-width: 600px) 100vw, 800px"
     src="https://res.cloudinary.com/demo/image/upload/w_800,f_auto/hero.jpg"
     alt="..."
     width="800" height="450"
     fetchpriority="high">

<!--
  CDN URL 파라미터:
    w_800: 폭 800px
    f_auto: AVIF/WebP/JPEG 중 브라우저 지원에 맞춰 자동 선택 (Accept 헤더 기반)
  
  서버에 원본만 두고 CDN이 on-the-fly 변환
  → 30종 변환 자동 + 캐시
-->

<!-- Next.js Image -->
<!-- <Image src="/hero.jpg" width={800} height={450} priority alt="..." /> -->
<!-- 빌드 시 또는 요청 시 자동으로 AVIF/WebP + srcset 생성 -->
```

---

## 💻 실험으로 확인하기

### 실험 1: Lighthouse "Properly size images" 진단

```
Chrome Lighthouse:
  Performance 검사 → Opportunities 섹션
  - "Properly size images" — 표시 크기 대비 너무 큰 이미지 목록
  - "Serve images in next-gen formats" — JPEG/PNG를 WebP/AVIF로
  - "Efficiently encode images" — 압축 품질 개선 여지

각 항목별 potential savings (KB, sec) 표시
→ 가장 큰 savings부터 처리
```

### 실험 2: DevTools에서 실제 받은 이미지 크기 확인

```javascript
// 콘솔에서 실행
[...document.images].forEach(img => {
  const renderedWidth = img.getBoundingClientRect().width * window.devicePixelRatio;
  const actualWidth = img.naturalWidth;
  const wasteRatio = actualWidth / renderedWidth;

  if (wasteRatio > 1.5) {
    console.warn(
      `[oversized] ${img.currentSrc}`,
      `\n  rendered: ${renderedWidth.toFixed(0)}px (× DPR)`,
      `\n  actual:   ${actualWidth}px`,
      `\n  waste:    ${((wasteRatio - 1) * 100).toFixed(0)}% 더 큼`
    );
  }
});
```

### 실험 3: AVIF/WebP 압축률 측정

```bash
# ImageMagick or sharp로 변환 후 크기 비교
# 같은 사진을 세 포맷으로
$ sharp hero.png -o hero.jpg -q 80
$ cwebp hero.png -q 80 -o hero.webp
$ avifenc hero.png -q 60 hero.avif

$ ls -lh hero.*
-rw-r--r--  hero.jpg   285K
-rw-r--r--  hero.webp  180K  (37% 감소)
-rw-r--r--  hero.avif   95K  (67% 감소)
```

### 실험 4: 다양한 sizes 값으로 LCP 비교

```html
<!-- A: sizes 잘못 -->
<img srcset="img-400.jpg 400w, img-800.jpg 800w, img-1600.jpg 1600w"
     sizes="1600px"
     src="img-800.jpg" width="800" height="450" alt="...">
<!-- 360px 화면에서도 1600w 받음 → 모바일 LCP 1.5초 -->

<!-- B: sizes 정확 -->
<img srcset="img-400.jpg 400w, img-800.jpg 800w, img-1600.jpg 1600w"
     sizes="(max-width: 600px) 100vw, 800px"
     src="img-800.jpg" width="800" height="450" alt="...">
<!-- 360px 화면에서 400w 받음 → 모바일 LCP 600ms -->
```

---

## 📊 before/after 정량 비교

```
같은 히어로 이미지, 모바일 4G (Slow 4G 시뮬레이션)

[Before — 최악의 조합]
  - hero-2000.jpg (단일 크기, 800KB)
  - loading="lazy"
  - width/height 없음
  - JPEG 포맷

  타임라인:
  t=0     navigation
  t=250   HTML 도착
  t=300   CSS 도착 → layout 계산 시작
  t=400   layout 첫 결과 → IntersectionObserver 평가
  t=420   이미지 발견 (lazy 해제)
  t=420   hero-2000.jpg 다운 시작
  t=1620  다운로드 완료 (800KB / 0.5MB/s)
  t=1700  디코드 + 페인트
  → LCP = 1700ms

[After — 최적화]
  - srcset (400/800/1600w)
  - AVIF, 모바일 80KB
  - fetchpriority="high"
  - preload 적용
  - width/height 명시

  타임라인:
  t=0     navigation
  t=50    <link rel=preload as=image fetchpriority=high> 발견
  t=50    DNS+TCP+TLS 시작 (preconnect)
  t=250   HTML 도착
  t=280   연결 준비 완료
  t=280   hero-400.avif 다운 시작 (모바일 sizes 매칭)
  t=440   다운로드 완료 (80KB)
  t=470   디코드 + 페인트
  → LCP = 470ms

개선: 1700ms → 470ms (72% 단축)
```

```
포맷별 같은 품질 비교 (1200×800 사진):

포맷       크기      LCP 기여   품질 인지
─────────────────────────────────────────
JPEG q=80  280KB    1.0× 기준  baseline
WebP q=80  170KB    0.6×       동일
AVIF q=60   95KB    0.34×      약간 더 좋음 (q 낮아도)
AVIF q=80  150KB    0.54×      JPEG보다 명확히 좋음

→ AVIF 65% 작음 → 모바일 LCP 대폭 단축
→ CDN f_auto로 자동 협상하면 코드 변경 불필요
```

```
sizes 정확도가 LCP에 미치는 영향:

뷰포트 360px (모바일), DPR=2

sizes 값                     선택 이미지   다운 크기   LCP
─────────────────────────────────────────────────────────
없음 (기본 100vw)            800w (1.1×)  170KB     800ms
"100vw"                      800w         170KB     800ms
"(max:600) 100vw, 800px"     800w (~720) 170KB     800ms (모바일도 800w 받음, 화면 작으면 400w가 더 적합)
"(max:600) 50vw, 800px"      400w        50KB      400ms ← 모바일 표시 폭 50vw=180px×2=360px
"1600px"                     1600w       400KB     1500ms ← 잘못됨, 너무 큼

→ sizes는 "표시될 CSS px 폭"을 정확히 적어야 함
```

---

## 🤔 트레이드오프

```
loading="lazy":
  ✅ 뷰포트 밖 이미지 다운 절약 (대역폭, 배터리)
  ❌ LCP 후보(뷰포트 안 첫 화면) 적용 시 LCP 악화
  → 첫 화면 이미지는 eager (기본), 나머지는 lazy

fetchpriority="high":
  ✅ LCP 이미지 우선 다운
  ❌ 모든 이미지에 적용 시 효과 사라짐
  → 페이지 1-2개 이미지에만 (LCP 후보)

srcset + sizes:
  ✅ 디바이스별 최적 크기
  ✅ 데이터 절감
  ❌ sizes 잘못 작성 시 효과 없음 또는 역효과
  ❌ CDN 변환 없으면 빌드 시점에 모든 변형 생성 필요
  → 자동 도구 활용 (Next.js Image, sharp, CDN)

AVIF / WebP / JPEG:
  AVIF:  가장 작음 (~30% WebP보다 작음), 인코딩 느림, Safari 16+
  WebP:  중간, 거의 모든 브라우저 지원 (Safari 14+)
  JPEG:  100% 지원, 가장 큼
  → <picture> 또는 CDN f_auto로 다중 포맷 제공

preload 이미지:
  ✅ 발견 시점 앞당김 → LCP 단축
  ❌ 조건부로 보이는 이미지 preload → 낭비
  → "확실히 보일" LCP 이미지에만

CDN 변환 (Cloudinary, imgix, Vercel):
  ✅ 원본 1개로 30종 변환 자동 + 캐시
  ✅ f_auto로 브라우저 협상 자동
  ❌ 비용 (변환 횟수, 대역폭 과금)
  → 트래픽 많은 사이트는 비용 큼
  → 자체 CDN + 빌드 시 변환도 옵션
```

---

## 📌 핵심 정리

```
LCP 이미지 표준 패턴
  preconnect (다른 origin) → preload (with imagesrcset)
  → <picture> with AVIF/WebP/JPEG sources
  → <img> fetchpriority="high" + width/height + alt

srcset + sizes 동작
  sizes = 표시될 CSS px 폭 (브라우저 hint)
  brower: sizes × DPR = 필요 px → srcset에서 가까운 후보 선택
  잘못된 sizes → 데이터 낭비 또는 흐릿함

loading="lazy" 사용처
  뷰포트 밖 (스크롤해야 보임) 이미지에만
  LCP 후보(첫 화면)에는 절대 금지

fetchpriority
  LCP 이미지 1개에만 "high" — 희소 자원
  본문 일반 이미지: default
  푸터/장식: "low" + lazy

포맷 선택
  AVIF: 최신 브라우저 우선
  WebP: 광범위 지원
  JPEG: 항상 fallback
  → CDN f_auto 또는 <picture>로 다중 제공

width/height 속성
  CLS 방지 + LCP 후보 일찍 판정
  CSS와 함께: img { width:100%; height:auto } + 속성 유지

CDN 변환 (?w=800&format=avif)
  원본 1개 → 다양한 변형 자동
  Accept 헤더 협상으로 최적 포맷 전송
```

---

## 🤔 생각해볼 문제

**Q1.** `<img srcset="img-400.jpg 1x, img-800.jpg 2x" src="img-400.jpg">` 처럼 `w` 디스크립터 대신 `x` 디스크립터를 쓰는 경우와 `w` 디스크립터를 쓰는 경우는 어떻게 다른가? 어떤 경우에 무엇을 써야 하는가?

**Q2.** `<picture>` 안에 AVIF source가 있는데 사용자 브라우저가 AVIF 지원함에도 fallback `<img>`의 JPEG가 다운로드되는 현상이 있다. 가능한 원인은?

**Q3.** LCP 이미지를 preload했는데 Lighthouse가 여전히 "Largest Contentful Paint image was lazily loaded"라는 경고를 띄운다. 코드는 `<img src="hero.jpg" loading="eager" fetchpriority="high">`이다. 가능한 원인은?

> 💡 **해설**
>
> **Q1.** `x` 디스크립터는 **고정 크기 이미지**용 — 표시 크기가 항상 고정이고 DPR(픽셀 밀도)에 따라서만 다른 이미지를 줄 때. 예: 로고, 아이콘. `<img srcset="logo.png 1x, logo@2x.png 2x">` → DPR=1이면 logo, DPR=2이면 logo@2x. sizes 불필요. `w` 디스크립터는 **가변 크기 이미지**용 — CSS로 폭이 뷰포트나 컨테이너에 따라 달라질 때. 예: 히어로, 본문 이미지. `<img srcset="img-400.jpg 400w, img-800.jpg 800w" sizes="...">` → sizes 평가 후 가장 적합한 후보 선택. `w`는 sizes와 짝을 이뤄야 의미가 있다 — sizes 없으면 브라우저가 표시 폭을 모르므로 추정에 의존한다. 실무 가이드: 반응형 이미지(width:100%)는 `w` + sizes, 고정 아이콘은 `x`. 둘을 섞어 쓰면 안 된다 (srcset 내에서는 한 종류만).
>
> **Q2.** 주요 원인: **(1) `<source type="image/avif">`의 type 속성이 잘못됨** — `image/avif`가 아닌 다른 MIME (예: `application/avif`)이면 브라우저가 인식 못 함. **(2) `<source>` 순서가 잘못** — `<picture>`는 위에서 아래로 평가하므로 JPEG `<source>`가 AVIF보다 위에 있으면 JPEG 먼저 매칭. **(3) `<source>`에 `media` 쿼리가 있고 현재 환경이 매칭 안 됨** — 예: `media="(min-width: 1200px)"` 인데 모바일이면 건너뛰고 fallback `<img>`로. **(4) AVIF URL 서버가 404 반환** — 404면 fallback으로 폴백. **(5) 캐시 문제** — 이전에 AVIF 디코더 없던 시점의 캐시가 남아있을 수 있음 (드물지만). 디버깅: DevTools Network에서 어떤 URL이 다운로드됐는지 확인, `<source>`별로 `console.log(img.currentSrc)`로 실제 선택된 URL 확인. 가장 흔한 실수는 (2)와 (3).
>
> **Q3.** "lazy loaded"는 `loading="lazy"`만 의미하지 않는다. Lighthouse는 **"발견이 늦게 된 이미지"** 도 같은 경고로 분류한다. 가능한 원인: **(1) CSS background-image가 LCP인데 이미지는 `<img>` 형태로 또 있음** — 실제 LCP가 CSS의 background-image로 측정되고, 그 background-image는 CSS 파싱 후에야 발견됨. preload는 `<img>`에 적용됐지만 LCP는 다른 요소. **(2) JS로 동적 삽입된 `<img>`** — `document.createElement('img')`로 만들면 preload scanner가 발견 못 함. preload가 적용된 URL과 동적 img의 src가 일치해야 캐시 매칭. **(3) preload의 `imagesrcset`/`imagesizes`가 `<img>`의 srcset/sizes와 불일치** — 브라우저가 다른 후보 URL을 선택해서 preload된 것을 못 씀. **(4) preload가 `<head>` 늦은 위치에 있어서 다른 차단 리소스 뒤로 밀림** — preload는 `<head>` 최상단 권장. 가장 흔한 시나리오는 (1) — 히어로 영역이 `<div style="background-image: url(hero.jpg)">`이면 preload는 `<link rel="preload" as="image" href="hero.jpg">`로만 충분하지만 Lighthouse가 인식하기에는 미묘. 해결: 히어로를 `<img>`로 변경하거나, CSS도 같이 inline + preload.

---

<div align="center">

**[⬅️ 이전: 리소스 힌트](./04-resource-hints.md)** | **[TTFB와 서버 응답 ➡️](./06-ttfb-server.md)**

</div>
