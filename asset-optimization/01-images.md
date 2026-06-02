# 이미지 최적화 — 포맷·반응형·art direction의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- AVIF / WebP / JPEG / PNG는 압축 방식이 어떻게 다르며, 왜 AVIF가 가장 작은가?
- `<picture>`와 `<source>`는 브라우저가 어떤 순서로 선택하는가?
- `srcset` width descriptor(`400w`)와 `sizes`는 어떻게 함께 동작해 DPR(Device Pixel Ratio)별 다른 이미지를 고르는가?
- art direction(모바일/데스크탑 다른 이미지)과 단순 resolution switching의 차이는?
- 디코딩 비용(decode hint)이 LCP에 영향을 주는 메커니즘은 무엇이며, 언제 `lazy` 로딩을 쓰지 말아야 하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 이미지가 평균 페이지 무게의 50%를 차지한다

```
HTTP Archive (2024) 평균 페이지 통계:
  총 전송량 ~2.5MB
    └ 이미지       ~1.2MB (48%)
    └ JavaScript   ~0.6MB (24%)
    └ 폰트         ~0.15MB (6%)
    └ CSS          ~0.08MB (3%)
    └ HTML / 기타  ~0.47MB

LCP element 분포:
  62% — <img> 또는 background-image
  28% — 텍스트 블록
  10% — <video>, <canvas>, SVG 등

→ "이미지만 잘 줄여도 LCP가 절반은 빨라진다"
```

```
이미지 최적화의 4가지 축:
  [1] 포맷:    AVIF > WebP > JPEG > PNG (압축률 순)
  [2] 해상도: 디스플레이가 요구하는 픽셀만 전송 (srcset)
  [3] 시점:   뷰포트 진입 직전에만 로드 (lazy / priority)
  [4] 디코드: 메인 스레드 점유를 피해 비동기 디코딩
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: `<img src="hero.png">`로 모든 화면에 같은 4000px 원본을 내려준다

```html
<!-- ❌ 모바일(360px)에도 4000×3000 PNG 전송 -->
<img src="/hero.png" alt="히어로 배너">
<!-- 파일 크기: 3.8MB
     모바일 디바이스에서 실제로 렌더링되는 크기: 360×270
     → 전송된 3.8MB 중 ~95%는 버려지는 픽셀
     → LCP 3500ms (4G 모바일) -->
```

```html
<!-- ❌ srcset만 쓰고 sizes를 빠뜨림 -->
<img
  src="/hero-800.jpg"
  srcset="/hero-400.jpg 400w, /hero-800.jpg 800w, /hero-1600.jpg 1600w"
  alt="히어로">
<!-- sizes가 없으면 브라우저는 sizes="100vw"로 가정
     → 데스크탑(1920px viewport)에서는 1600w가 부족하다 판단할 수 있음
     → 1600w를 선택하지만 의도는 600px 슬롯이었을 수 있음 -->
```

### Before: lazy loading을 모든 이미지에 일괄 적용

```html
<!-- ❌ LCP 이미지에도 loading="lazy" -->
<img src="/hero.jpg" loading="lazy" alt="히어로">
<!-- 결과:
     [1] 브라우저가 lazy 이미지를 preload scanner에서 제외
     [2] HTML 파싱 → layout → IntersectionObserver 등록 → 비로소 fetch 시작
     [3] LCP가 ~500~1000ms 지연

     loading="lazy"는 첫 뷰포트(above-the-fold)에 절대 쓰지 말 것
     반대로 푸터의 SNS 아이콘에 priority="high"도 낭비 -->
```

### Before: PNG로 사진을 저장 (alpha 채널 필요 없음에도)

```html
<!-- ❌ 사진을 PNG로 -->
<img src="/landscape.png" alt="풍경">  <!-- 4.2MB -->
<!-- 같은 사진을 다른 포맷으로 -->
<!-- JPEG q=80:  420KB  (10×)
     WebP q=80:  280KB  (15×)
     AVIF q=63:  140KB  (30×) -->
```

---

## ✨ 올바른 이해와 사용

### After: `<picture>` + AVIF/WebP fallback + responsive srcset

```html
<picture>
  <!-- 최신 포맷부터 -->
  <source
    type="image/avif"
    srcset="
      /img/hero-400.avif 400w,
      /img/hero-800.avif 800w,
      /img/hero-1600.avif 1600w"
    sizes="(max-width: 768px) 100vw, 50vw">

  <source
    type="image/webp"
    srcset="
      /img/hero-400.webp 400w,
      /img/hero-800.webp 800w,
      /img/hero-1600.webp 1600w"
    sizes="(max-width: 768px) 100vw, 50vw">

  <!-- 최종 fallback (모든 브라우저 지원) -->
  <img
    src="/img/hero-800.jpg"
    srcset="
      /img/hero-400.jpg 400w,
      /img/hero-800.jpg 800w,
      /img/hero-1600.jpg 1600w"
    sizes="(max-width: 768px) 100vw, 50vw"
    width="800" height="600"
    alt="히어로 배너"
    fetchpriority="high"
    decoding="async">
</picture>
```

```
브라우저 선택 알고리즘:
  [1] <source>를 위에서 아래로 순회
  [2] type을 지원하지 않으면 다음 source로
  [3] srcset의 candidate들 중 (밀도 × sizes 슬롯 폭)에 가장 가까운 것 선택
  [4] 모든 source가 매치 실패하면 <img>의 src/srcset 사용

핵심: <source> 순서가 곧 우선순위.
     AVIF를 맨 위, JPEG fallback을 <img>에.
```

### After: srcset width descriptor와 sizes의 협력

```html
<!-- 이미지 슬롯이 데스크탑 50vw, 모바일 100vw -->
<img
  srcset="
    /photo-400.jpg 400w,
    /photo-800.jpg 800w,
    /photo-1200.jpg 1200w,
    /photo-1600.jpg 1600w"
  sizes="(max-width: 768px) 100vw, 50vw"
  src="/photo-800.jpg"
  alt="...">
```

```
브라우저 계산 (1920×1080 데스크탑, DPR=1):
  [1] sizes 평가: "(max-width:768px) 100vw" → 거짓, "50vw" 적용
  [2] 슬롯 폭 = 50vw = 960px
  [3] 필요한 해상도 = 960 × 1 (DPR) = 960px
  [4] candidate 중 ≥ 960에 가장 가까운 것 → 1200w 선택

같은 페이지를 모바일(390×844, DPR=3):
  [1] sizes → "100vw" → 390px
  [2] 필요 해상도 = 390 × 3 = 1170px
  [3] candidate → 1200w 선택

같은 페이지를 iPad mini(768×1024, DPR=2):
  [1] sizes → "(max-width:768px) 100vw" → 768px
  [2] 필요 해상도 = 768 × 2 = 1536px
  [3] candidate → 1600w 선택

sizes를 잘못 쓰면 항상 가장 큰 이미지가 선택될 수 있다.
```

### After: art direction — 화면별로 다른 구도의 이미지

```html
<!-- resolution switching (같은 이미지, 다른 해상도)와 구분 -->
<picture>
  <!-- 모바일: 세로 크롭 -->
  <source
    media="(max-width: 768px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    type="image/avif">

  <!-- 데스크탑: 가로 와이드 -->
  <source
    media="(min-width: 769px)"
    srcset="/hero-desktop-1200.avif 1200w, /hero-desktop-2400.avif 2400w"
    sizes="100vw"
    type="image/avif">

  <img src="/hero-desktop-1200.jpg" alt="...">
</picture>
```

```
resolution switching: 같은 이미지를 여러 해상도로 (srcset width)
art direction:        구도/크롭/방향이 다른 이미지 (<source media>)
                      → 모바일은 인물 클로즈업, 데스크탑은 풍경 와이드
```

---

## 🔬 내부 동작 원리

### 1. 포맷별 압축 방식

```
JPEG (1992):
  DCT(Discrete Cosine Transform) → 주파수 도메인 변환
  고주파(디테일) 양자화로 손실 압축
  YUV 4:2:0 서브샘플링 (밝기는 풀, 색은 1/4)
  → 사진에 강점, alpha 없음

PNG (1996):
  DEFLATE 무손실 압축 + 필터(predict 후 잔차 압축)
  alpha 채널 지원
  → 로고/아이콘/스크린샷에 강점, 사진은 거대

WebP (2010, Google):
  VP8 비디오 코덱 기반 (인트라 프레임 압축)
  손실 + 무손실 모두 지원, alpha 지원
  → JPEG 대비 ~25~35% 작음

AVIF (2019, AOMedia):
  AV1 비디오 코덱 기반 (HEVC와 유사한 효율)
  CTU(Coding Tree Unit) 가변 블록, 인트라 예측
  HDR / 10-bit / wide color gamut 지원
  → JPEG 대비 ~50%, WebP 대비 ~20% 추가 절감
  ⚠ 디코딩 시간이 JPEG 대비 2~5배 (모바일 CPU)
```

```
같은 사진(1920×1080) 압축 결과:
  PNG:        4.2MB
  JPEG q=80:  420KB   디코드 ~15ms
  WebP q=80:  280KB   디코드 ~25ms
  AVIF q=63:  140KB   디코드 ~55ms

→ AVIF는 전송 시간을 줄이지만 디코드 시간이 늘어남
→ LCP 임팩트 = 전송시간 + 디코드시간 + 페인트시간
→ 저사양 안드로이드에서는 WebP가 더 빠른 경우도 있음
```

### 2. preload scanner와 srcset

```
HTML 파싱 단계의 preload scanner 동작:
  [1] HTML 토큰을 메인 파서보다 먼저 훑음
  [2] <img srcset>, <link rel="preload">, <script src> 발견
  [3] 즉시 fetch 큐에 등록 (CSSOM 완성 전이라도)

srcset/sizes의 해석:
  [a] viewport 크기는 알 수 있음 (HTML 파싱 시점)
  [b] DPR도 알 수 있음
  [c] sizes의 media query 평가 가능
  → preload scanner도 srcset에서 최적 이미지 선택 가능

⚠ 단, sizes에 컨테이너 의존 단위(em, %)를 쓰면 CSS 파싱이
   끝나야 알 수 있어서 preload가 늦어진다. vw, px 권장.
```

### 3. fetchpriority와 우선순위

```html
<!-- LCP 이미지 -->
<img src="/hero.jpg" fetchpriority="high" decoding="async">

<!-- 푸터 장식 -->
<img src="/decoration.svg" fetchpriority="low" loading="lazy">
```

```
브라우저의 리소스 우선순위 (Chromium 기본):
  CSS:                    Highest
  Font:                   High
  Script (head):          High
  Image (in viewport):    Medium (LCP 후보면 자동 승격)
  Image (out of viewport):Low
  Script (async/defer):   Low

fetchpriority="high" → 우선순위 1단계 승격
fetchpriority="low"  → 우선순위 1단계 강등

LCP 이미지가 background-image이면 CSS 파싱이 끝나야 발견되므로
fetchpriority를 줄 수 없다 → <link rel="preload" as="image" fetchpriority="high"> 필요.
```

### 4. decoding hint

```html
<img src="/photo.avif" decoding="async">
```

```
decoding 옵션:
  sync (기본):  메인 스레드에서 디코드 → 페인트 전에 차단
  async:        디코더 스레드로 위임 → 페인트는 빈 박스, 디코드 완료 시 교체
  auto:         브라우저 휴리스틱

AVIF처럼 디코드가 무거운 포맷에서 async는 INP를 보호한다.
LCP 이미지에 async를 쓰면 LCP가 살짝 늦어질 수 있으나(빈 박스 표시)
큰 viewport에서 메인 스레드 차단이 더 위험할 때 합리적.

img.decode() (JS):
  await img.decode(); // 디코드 완료까지 대기
  document.body.appendChild(img); // 이후 DOM 삽입 → 깜빡임 없음
```

### 5. CDN 변환 파이프라인 (Cloudinary 예시)

```
URL 변환 문법:
  https://res.cloudinary.com/demo/image/upload/
    f_auto,q_auto,w_800/
    sample.jpg

  f_auto: User-Agent의 Accept 헤더를 보고 AVIF/WebP/JPEG 자동 선택
  q_auto: 시각적 품질 유지하면서 파일 크기 최소화 (perceptual)
  w_800:  너비 800px로 리사이즈

요청 흐름:
  [1] 브라우저 → CDN edge
  [2] CDN: 캐시 확인 (변환 결과 캐시)
  [3] miss이면 origin에서 원본 fetch → 변환 → edge 캐시 → 응답
  [4] hit이면 즉시 응답 (~20ms TTFB)

같은 원본을 모든 해상도/포맷으로 사전 생성할 필요 없음.
요청 들어오는 variant만 lazy하게 생성·캐시.
```

```html
<!-- Cloudinary 통합 -->
<img
  srcset="
    https://res.cloudinary.com/x/f_auto,q_auto,w_400/hero 400w,
    https://res.cloudinary.com/x/f_auto,q_auto,w_800/hero 800w,
    https://res.cloudinary.com/x/f_auto,q_auto,w_1600/hero 1600w"
  sizes="(max-width: 768px) 100vw, 50vw"
  src="https://res.cloudinary.com/x/f_auto,q_auto,w_800/hero"
  alt="...">

<!-- imgix, ImageKit, Akamai Image Manager, Vercel Image도 동일 패턴 -->
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 이미지 포맷별 크기 비교

```bash
# ImageMagick / cwebp / avifenc 설치 후
$ convert original.png -quality 80 output.jpg
$ cwebp -q 80 original.png -o output.webp
$ avifenc --min 0 --max 63 -s 6 original.png output.avif

$ ls -lh
original.png  4.2M
output.jpg    420K   (10× 절감)
output.webp   280K   (15× 절감)
output.avif   140K   (30× 절감)
```

### 실험 2: 브라우저가 실제 선택한 이미지 확인

```javascript
// 페이지 로드 후 콘솔
const img = document.querySelector('img.hero');
console.log('current src:', img.currentSrc);
// → 실제 다운로드된 URL (srcset 결과)
console.log('natural size:', img.naturalWidth, img.naturalHeight);
console.log('display size:', img.width, img.height);
console.log('DPR:', window.devicePixelRatio);
```

### 실험 3: fetchpriority 효과 측정

```javascript
// PerformanceObserver로 LCP 측정
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('LCP:', entry.startTime, entry.element);
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });

// Network 탭에서 hero.jpg의 priority 컬럼 확인
// fetchpriority="high" → "Highest"로 표시
```

### 실험 4: lazy loading의 LCP 영향 측정

```html
<!-- 시나리오 A: lazy 없음 -->
<img src="/hero.jpg" alt="...">

<!-- 시나리오 B: lazy 적용 (잘못된 사용) -->
<img src="/hero.jpg" loading="lazy" alt="...">

<!-- 시나리오 C: priority 명시 -->
<img src="/hero.jpg" fetchpriority="high" alt="...">
```

```
WebPageTest 측정 (4G Slow, Moto G4):
  A (기본):           LCP 2.4s
  B (lazy 잘못):      LCP 3.1s  (+700ms)
  C (priority high):  LCP 1.9s  (-500ms)
```

---

## 📊 before/after 정량 비교

```
사례: 이커머스 상품 목록 (24개 카드, 카드당 이미지 1개)

Before:
  포맷: PNG 원본 (평균 800KB)
  반응형: 없음 (모든 디바이스 동일)
  loading: 없음
  → 총 전송: 19.2MB
  → LCP: 4.8s (4G)
  → 데이터 비용 (모바일): ~$0.05/방문

After:
  포맷: AVIF + WebP fallback (평균 60KB)
  srcset: 400w/800w/1600w
  loading="lazy" (첫 4개 제외)
  fetchpriority="high" (LCP 카드)
  → 총 전송: 1.4MB (-93%)
  → LCP: 1.6s (-67%)
  → 데이터 비용: ~$0.004/방문 (-92%)
```

```
HTTP Archive 상위 1만 사이트 평균 (이미지만):
  최적화 미적용:  ~2.1MB
  CDN + AVIF:    ~0.7MB (-67%)
  + responsive:  ~0.4MB (-81%)
  + lazy + priority hint: 위와 동일 KB지만 LCP -40%
```

---

## 🤔 트레이드오프

```
AVIF 도입:
  ✅ 가장 작은 파일 크기
  ✅ HDR / wide gamut
  ❌ 디코드 시간이 JPEG의 2~5배 → 저사양 기기 LCP 악화 가능
  ❌ Safari 16+ 부터 지원 (이전 버전 다수 fallback 필요)
  ❌ 인코딩 시간이 매우 김 (정적 빌드 시 분 단위)
  → CDN(Cloudinary, imgix)의 on-demand 변환 권장

CDN 이미지 변환 서비스:
  ✅ 빌드 산출물 폭증 없음 (variant를 미리 만들 필요 없음)
  ✅ Accept 헤더 기반 자동 포맷 협상
  ❌ 비용 (월 1만 변환당 ~$X)
  ❌ 외부 의존성 (CDN 장애 시 이미지 전체 다운)
  → 자체 호스팅 vs SaaS는 트래픽 규모로 결정

`<picture>` vs srcset:
  resolution switching만 필요 → <img srcset sizes> 만으로 충분
  포맷 fallback + art direction → <picture> 필요
  단, <picture>는 마크업이 장황 → 자동 생성 도구 권장

lazy loading 정책:
  ✅ 데이터 절약, 첫 페인트 가속
  ❌ above-the-fold에 잘못 적용하면 LCP 악화
  → 첫 뷰포트 이미지(특히 LCP 후보)는 lazy 금지
  → IntersectionObserver의 rootMargin도 고려 (스크롤 직전 미리 fetch)
```

---

## 📌 핵심 정리

```
포맷 선택
  사진:       AVIF → WebP → JPEG fallback
  로고/아이콘: SVG (벡터)
  스크린샷:   PNG 또는 WebP 무손실
  애니메이션: WebP / AVIF (GIF 금지)

반응형
  <img srcset sizes>로 해상도 스위칭
  <picture> + <source>로 포맷 fallback / art direction
  sizes에는 vw/px만 (em/%는 preload 지연)

우선순위
  LCP 후보: fetchpriority="high", loading="eager"(기본)
  배경 이미지 LCP: <link rel="preload" as="image" fetchpriority="high">
  뷰포트 밖: loading="lazy"

디코딩
  decoding="async": INP 보호 (메인 스레드 차단 회피)
  await img.decode() 후 DOM 삽입으로 깜빡임 방지

CDN 변환
  Cloudinary / imgix / ImageKit / Vercel Image
  f_auto, q_auto, w_*로 자동화
  Accept 헤더 기반 포맷 협상
```

---

## 🤔 생각해볼 문제

**Q1.** 데스크탑(1920px, DPR=1)에서 `srcset="a.jpg 800w, b.jpg 1600w"`, `sizes="50vw"`인 이미지를 본다. 브라우저는 a와 b 중 무엇을 선택하는가? DPR=2인 노트북에서는?

**Q2.** LCP가 `<div>`의 `background-image: url(/hero.jpg)`이다. `<img fetchpriority="high">`를 쓸 수 없는 상황에서 어떻게 우선순위를 끌어올리는가?

**Q3.** AVIF 디코드 시간이 모바일에서 LCP를 악화시켰다. 어떤 측정 지표로 "AVIF가 오히려 손해"임을 입증하고, 어떤 fallback 전략을 쓰겠는가?

> 💡 **해설**
>
> **Q1.** DPR=1, 1920px에서 슬롯 폭은 50vw = 960px. 필요 해상도 = 960 × 1 = 960px. candidate 중 960 이상에서 가장 가까운 것은 1600w(b.jpg). 800w는 960보다 작아서 화질 부족. → b.jpg 선택. DPR=2이면 필요 해상도 = 960 × 2 = 1920px. candidate 중 1920에 가장 가까운(또는 큰) 것이 b.jpg(1600w)뿐이므로 b.jpg 선택. 단 1920px이 필요한데 1600w밖에 없어 살짝 흐릿할 수 있다. 정밀하게 하려면 `2000w` 또는 `2400w` candidate를 추가해야 한다.
>
> **Q2.** `<head>`에 `<link rel="preload" as="image" href="/hero.jpg" fetchpriority="high" imagesrcset="..." imagesizes="...">`를 삽입한다. preload는 HTML 파싱 즉시 fetch를 시작하므로 CSSOM 완성을 기다리지 않는다. `imagesrcset`과 `imagesizes` 속성으로 `<img srcset sizes>`와 동일한 반응형 선택이 가능하다. 가능하면 더 근본적으로는 LCP 이미지를 `background-image`가 아닌 `<img>`로 마크업을 바꾸는 것이 권장된다 — preload는 추가 HTTP 요청 외에도 CSS 파서와 이미지 fetch가 별도 경로로 동작해 디버깅이 어렵다.
>
> **Q3.** 측정 방법: (1) RUM에서 사용자 에이전트별 LCP P75 비교 — AVIF가 적용된 그룹 vs WebP fallback 그룹. (2) `PerformanceObserver`의 `element` 타입으로 LCP 이미지의 `loadTime` vs `renderTime` 분리 — `renderTime - loadTime`이 디코드 시간이다. (3) Chrome DevTools Performance 패널에서 "Decode Image" 이벤트의 duration. 만약 모바일 디코드가 200ms 이상이면 AVIF가 손해다. fallback 전략: User-Agent Client Hints의 `Sec-CH-UA-Mobile` 또는 `Save-Data` 헤더로 모바일/저사양에는 WebP 또는 JPEG를 내려보내고, 데스크탑·고사양에만 AVIF를 제공한다. CDN(Cloudinary, Vercel Image)에서 `dpr_auto` + `f_auto`가 이 협상을 자동으로 처리한다.

---

<div align="center">

**[⬅️ 이전: Chapter 4 측정·디버깅](../cls-visual-stability/05-debugging-cls.md)** | **[다음: 폰트 ➡️](./02-fonts.md)**

</div>
