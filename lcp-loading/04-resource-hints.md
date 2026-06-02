# 리소스 힌트 — preload, preconnect, fetchpriority의 정확한 사용

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<link rel="preload">`, `preconnect`, `dns-prefetch`, `prefetch`, `modulepreload`의 기능 차이는?
- `fetchpriority="high"`가 같은 우선순위 그룹 안에서 어떻게 동작하는가?
- LCP 이미지에 preload를 잘못 적용하면 왜 오히려 느려질 수 있는가?
- `preconnect`로 절약되는 정확한 시간 — DNS, TCP, TLS의 비용은 각각 얼마인가?
- `modulepreload`가 일반 `preload as="script"`와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 브라우저의 리소스 발견은 항상 "늦다"

```html
<head>
  <link rel="stylesheet" href="main.css">
</head>
<body>
  <div class="hero">
    <!-- 이 CSS가 다운/파싱돼야 발견됨 -->
  </div>
</body>
```

```css
/* main.css */
.hero {
  background-image: url('hero.jpg');  /* 여기 도달해서야 hero.jpg 발견 */
}
```

```
워터폴 (개입 없음):
  HTML       │████│
  main.css   │    │█████████│        ← HTML 끝나야 발견
  hero.jpg   │    │         │████████│ ← CSS 끝나야 발견

  LCP가 hero.jpg면 → 발견이 너무 늦음 → LCP 1.5s+
```

리소스 힌트는 **브라우저보다 개발자가 더 일찍 알고 있는 정보**를 명시적으로 알려주는 메커니즘이다.

### 리소스 힌트의 종류 (Resource Hints W3C)

```
즉시 다운로드 시작:
  rel="preload"       — 이 페이지에서 곧 쓸 리소스 (확정)
  rel="modulepreload" — ES module + 의존성 그래프 미리 로드

연결만 미리 준비 (다운로드 X):
  rel="preconnect"    — DNS + TCP + TLS까지 미리 (가장 비싼 부분)
  rel="dns-prefetch"  — DNS만 미리 (HTTP/1.1 시대 유물)

미래에 쓸 가능성:
  rel="prefetch"      — 다음 페이지에서 쓸 리소스
  rel="prerender"     — 다음 페이지 자체를 미리 렌더 (Speculation Rules로 대체됨)
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 일단 모든 리소스에 preload를 붙이면 빠르다

```html
<!-- ❌ preload 남용 -->
<head>
  <link rel="preload" href="logo.svg" as="image">
  <link rel="preload" href="hero.jpg" as="image">
  <link rel="preload" href="menu-icon.svg" as="image">
  <link rel="preload" href="footer-bg.jpg" as="image">
  <link rel="preload" href="ad-banner.jpg" as="image">
  <!-- ... 30개 더 -->
</head>
<!-- 결과:
  - 대역폭이 30개 리소스에 분산
  - LCP 이미지가 footer-bg와 경쟁
  - 첫 페인트 더 느려짐!
  - "모두가 우선순위면 아무도 우선순위가 아니다"
-->
```

### Before: `as="image"` 없이 preload

```html
<!-- ❌ as 속성 없음 -->
<link rel="preload" href="hero.jpg">
<!-- 브라우저: 어떤 우선순위로 다운로드해야 할지 모름 -->
<!-- → "low" 또는 기본값으로 처리 -->
<!-- → 또는 캐시 정책 불일치로 두 번 다운로드 발생 -->
```

### Before: `preconnect`를 사용 안 하는 origin에도 다는 것

```html
<!-- ❌ 안 쓰는 origin도 connect -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://cdn.example.com">
<link rel="preconnect" href="https://analytics.example.com">
<link rel="preconnect" href="https://ads.example.com">
<link rel="preconnect" href="https://images.example.com">
<!-- 5개 origin = 5번 DNS + 5번 TCP + 5번 TLS -->
<!-- 모바일 네트워크에서 ~1500ms 낭비 가능 -->
<!-- 실제 첫 렌더에 쓰는 origin만 3-4개로 제한 -->
```

### Before: LCP 이미지에 `loading="lazy"`

```html
<!-- ❌ 히어로 이미지 lazy loading -->
<img src="hero.jpg" loading="lazy" alt="...">
<!-- IntersectionObserver 평가 → 뷰포트 진입 확인 후 다운로드 -->
<!-- → 첫 렌더에 뜨는 이미지인데 일부러 늦춤 -->
<!-- → LCP 대폭 악화 -->
```

---

## ✨ 올바른 이해와 사용

### After: LCP 이미지 우선 로딩 패턴

```html
<head>
  <!-- 1. LCP 이미지 도메인 preconnect (다른 origin이면 필수) -->
  <link rel="preconnect" href="https://cdn.example.com" crossorigin>

  <!-- 2. LCP 이미지 preload + 최고 우선순위 -->
  <link rel="preload"
        as="image"
        href="https://cdn.example.com/hero.avif"
        fetchpriority="high"
        imagesrcset="https://cdn.example.com/hero-800.avif 800w,
                     https://cdn.example.com/hero-1200.avif 1200w"
        imagesizes="100vw">

  <!-- 3. critical CSS는 인라인 -->
  <style>/* ... */</style>

  <!-- 4. 폰트 preload (자체 호스팅 시) -->
  <link rel="preload" href="/fonts/brand.woff2" as="font" type="font/woff2" crossorigin>
</head>
<body>
  <img src="https://cdn.example.com/hero.avif"
       srcset="..."
       sizes="100vw"
       fetchpriority="high"
       width="1200" height="675"
       alt="...">
</body>
```

### After: fetchpriority로 워터폴 안 우선순위 재조정

```html
<!-- 히어로 이미지 — 최고 우선순위 -->
<img src="hero.avif" fetchpriority="high" alt="..." width="1200" height="675">

<!-- 본문 중간 이미지 — 기본 -->
<img src="article-1.jpg" alt="..." width="800" height="600">

<!-- 푸터 이미지 — 낮은 우선순위 -->
<img src="footer-bg.jpg" fetchpriority="low" alt="..." loading="lazy">

<!-- 분석 스크립트 — 낮춤 -->
<script src="analytics.js" async fetchpriority="low"></script>
```

---

## 🔬 내부 동작 원리

### 1. preload의 동작 — 우선순위 격상 + 미리 발견

```
일반 흐름:
  HTML 파싱 → CSS 파싱 → 이미지 발견 → 다운로드

preload 흐름:
  HTML <head> 파싱 → <link rel="preload"> 발견
  → 즉시 다운로드 시작 (Preload Scanner 또는 메인 파서)
  → 캐시에 저장
  → 나중에 실제 <img>/CSS가 발견되면 캐시에서 즉시 사용

핵심 메커니즘:
  preload는 리소스의 "발견 시점"을 앞당김
  CRP에서 가장 늦게 발견되는 리소스에 효과 큼
  (특히 CSS 안의 background-image, @import한 폰트)
```

### 2. preconnect — DNS + TCP + TLS 동시 처리

```
preconnect 없이 새 origin 첫 요청:

  t=0    fetch 시작
  t=20   DNS resolve 시작
  t=80   DNS 응답 (60ms)
  t=80   TCP SYN 전송
  t=180  TCP 확립 (100ms RTT)
  t=180  TLS ClientHello
  t=280  TLS 핸드셰이크 완료 (TLS 1.3, 1-RTT)
  t=280  HTTP 요청 전송
  t=380  서버 응답 시작 (TTFB)
  → 총 380ms (실제 다운로드 시작은 380ms)

preconnect로 미리 처리:

  t=0    <link rel="preconnect"> 발견 → 백그라운드에서 DNS+TCP+TLS
  t=280  연결 준비 완료
  ...
  t=500  실제 fetch 시작 → 즉시 HTTP 요청 (연결 재사용)
  t=600  응답 시작 (TTFB만)
  → 절약: 280ms (DNS+TCP+TLS 비용)
```

### 3. preconnect + crossorigin 속성

```html
<!-- 폰트는 crossorigin이 필수 -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<!--
  이유: 폰트 요청은 CORS 모드 (anonymous credentials)
  crossorigin 없으면 → preconnect는 credentialed 모드로 연결
  → 실제 폰트 요청은 anonymous → 다른 커넥션 사용
  → preconnect 효과 0!
-->

<!-- 일반 이미지/스크립트는 crossorigin 불필요 -->
<link rel="preconnect" href="https://cdn.example.com">
```

### 4. fetchpriority 동작 — 우선순위 그룹

```
Chrome 내부 리소스 우선순위 (PriorityHint):

VeryHigh:  HTML 메인 도큐먼트
High:      CSS, 동기 script, font (이전엔 preload as=image High도)
Medium:    XHR/fetch (in flight)
Low:       이미지 (in viewport), async script
VeryLow:   이미지 (out of viewport), prefetch

fetchpriority 효과:
  "high" → 한 단계 격상 (예: Low Image → High Image)
  "low"  → 한 단계 강등
  "auto" → 기본값 그대로

핵심: fetchpriority는 "같은 종류 안에서" 순서를 바꾸는 힌트
  → 모든 이미지에 high 붙이면 모든 이미지가 same priority → 효과 X
  → LCP 이미지 하나에만 high → 나머지 이미지보다 먼저
```

### 5. modulepreload — ES module 트리 미리 로드

```html
<!-- 일반 preload는 단일 파일만 -->
<link rel="preload" as="script" href="/app.js">
<!-- app.js만 다운로드, import한 모듈은 별도 발견 후 다운 -->

<!-- modulepreload는 import 그래프까지 -->
<link rel="modulepreload" href="/app.js">
<!--
  브라우저 동작:
  1. /app.js 다운로드
  2. 파싱해서 import 구문 추출
  3. 의존 모듈들도 미리 다운로드
  4. 모듈 그래프 완성
  → import resolution이 즉시 동작
-->

<!-- 또는 의존 모듈을 명시적으로 -->
<link rel="modulepreload" href="/app.js">
<link rel="modulepreload" href="/lib/react.js">
<link rel="modulepreload" href="/lib/utils.js">
```

### 6. prefetch — 다음 페이지 리소스

```html
<!-- 현재 페이지에선 사용 안 함, 다음 페이지에서 사용 -->
<link rel="prefetch" href="/next-page.html" as="document">
<link rel="prefetch" href="/next-page.css" as="style">
<link rel="prefetch" href="/next-page-hero.jpg" as="image">

<!--
  brower 동작:
  - "Lowest" 우선순위로 다운로드 (브라우저 idle 시점에)
  - HTTP 캐시에 저장 (또는 prefetch cache)
  - 사용자가 next-page로 이동 시 즉시 사용
-->
```

### 7. dns-prefetch — HTTP/1.1 시대 유물

```html
<!-- 현재는 거의 사용 안 함 -->
<link rel="dns-prefetch" href="//cdn.example.com">

<!--
  preconnect의 부분 기능 (DNS만)
  preconnect 미지원 브라우저 fallback으로만 의미
  현재는 preconnect로 통합
-->
```

---

## 💻 실험으로 확인하기

### 실험 1: preload 적용 전후 LCP 측정

```html
<!-- A.html: preload 없음 -->
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="style.css">
  <script type="module">
    import { onLCP } from 'https://unpkg.com/web-vitals@4?module';
    onLCP((m) => console.log('A LCP:', m.value));
  </script>
</head>
<body>
  <div class="hero"></div>  <!-- background-image: url(hero.jpg) -->
</body>
</html>

<!-- B.html: hero.jpg preload -->
<!DOCTYPE html>
<html>
<head>
  <link rel="preload" as="image" href="hero.jpg" fetchpriority="high">
  <link rel="stylesheet" href="style.css">
  <script type="module">
    import { onLCP } from 'https://unpkg.com/web-vitals@4?module';
    onLCP((m) => console.log('B LCP:', m.value));
  </script>
</head>
<body>
  <div class="hero"></div>
</body>
</html>
```

```
DevTools Network 탭 확인:
  A: hero.jpg 시작 시간 = 600ms (CSS 파싱 후)
  B: hero.jpg 시작 시간 = 30ms (HTML 파싱 직후)
  → LCP 차이: ~500ms
```

### 실험 2: DevTools Network에서 priority 컬럼 확인

```
Chrome DevTools:
  1. Network 탭 → 우클릭 → "Priority" 컬럼 추가
  2. 각 리소스의 priority 확인:
     - Highest (VeryHigh): document
     - High: CSS, sync script, fetchpriority=high 이미지
     - Medium: fetch in-flight
     - Low: viewport-in 이미지
     - Lowest: prefetch, viewport-out 이미지

  3. fetchpriority="high" 적용 전후 비교
     - 이미지의 priority가 Low → High로 변경되는지 확인
```

### 실험 3: preconnect 효과 측정

```javascript
// 연결 시간 측정
performance.getEntriesByType('resource')
  .filter(e => e.name.includes('cdn.example.com'))
  .forEach(e => {
    console.log(
      'DNS:',     (e.domainLookupEnd - e.domainLookupStart).toFixed(0), 'ms',
      'TCP:',     (e.connectEnd - e.connectStart).toFixed(0), 'ms',
      'TLS:',     (e.connectEnd - e.secureConnectionStart).toFixed(0), 'ms',
      'TTFB:',    (e.responseStart - e.requestStart).toFixed(0), 'ms',
    );
  });

// preconnect 적용 시:
//   DNS: 0ms (이미 처리)
//   TCP: 0ms (이미 연결)
//   TLS: 0ms (이미 핸드셰이크)
//   TTFB: 80ms (서버 응답만)
//
// preconnect 없음:
//   DNS: 60ms
//   TCP: 100ms
//   TLS: 100ms
//   TTFB: 80ms
//   총: 340ms
```

---

## 📊 before/after 정량 비교

```
LCP 이미지 다른 origin (cdn.example.com), 모바일 4G

[Before — 힌트 없음]
t=0     navigation, document 도착 시작
t=200   document 완료, parse
t=250   CSS 발견 (메인 origin)
t=250   CSS 다운로드 시작 (메인 origin, 연결 재사용)
t=650   CSS 파싱 완료, hero.jpg 발견 (cdn.example.com)
t=650   cdn DNS lookup 시작
t=710   DNS 완료, TCP 시작
t=810   TCP 완료, TLS 시작
t=910   TLS 완료
t=910   hero.jpg HTTP 요청
t=1100  hero.jpg 첫 바이트 (TTFB 190ms)
t=1400  hero.jpg 다운로드 완료
t=1450  LCP 페인트
→ LCP = 1450ms

[After — preconnect + preload + fetchpriority]
t=0     navigation
t=50    <link rel=preconnect cdn.example.com> 발견
t=50    <link rel=preload hero.jpg fetchpriority=high> 발견
t=50    cdn DNS+TCP+TLS 시작 (백그라운드)
t=200   document 완료
t=310   cdn 연결 준비 완료
t=310   hero.jpg HTTP 요청 (preload 활성)
t=500   hero.jpg 첫 바이트
t=800   hero.jpg 다운로드 완료
t=850   LCP 페인트
→ LCP = 850ms

개선: 1450 → 850 = 600ms (41% 단축)
```

```
fetchpriority="high" 단독 효과 (HTTP/2, 같은 origin):

10개 이미지 + 1개 LCP 이미지 동시 요청:

without fetchpriority:
  모두 "Low" priority → HTTP/2 round-robin
  LCP 이미지 도착: 1200ms

with fetchpriority="high" (LCP만):
  LCP 이미지 "High" → 우선 대역폭 할당
  LCP 이미지 도착: 700ms
  나머지 이미지는 약간 늦어짐 (안 보임)
  → 체감 LCP 500ms 단축
```

---

## 🤔 트레이드오프

```
preload 사용:
  ✅ LCP 단축 효과 큼 (특히 CSS 안 background-image)
  ❌ 과다 사용 시 대역폭 분산 → 역효과
  ❌ 잘못된 as 속성 → 두 번 다운로드
  ❌ 사용 안 하는 리소스 preload → 낭비 + Lighthouse 경고
  → 페이지당 1-3개 권장 (LCP, critical font, hero asset)

preconnect:
  ✅ 새 origin 첫 요청 시 200-400ms 절약
  ❌ origin당 TLS 연결 메모리 비용 (~1-2KB)
  ❌ 너무 많이 사용 시 모바일에서 배터리 영향
  → 메인 페이지에서 실제 쓰는 origin 3-4개로 제한

fetchpriority:
  ✅ 같은 종류 안에서 명확한 우선순위 지정
  ✅ 거의 모든 모던 브라우저 지원 (Chrome 102+, Safari 17.2+, Firefox 119+)
  ❌ 사파리/파폭에서 약간 다르게 처리 (구현 차이)
  → 명시적 의도 표현 권장

prefetch:
  ✅ SPA 라우터에서 다음 페이지 미리 준비
  ❌ 사용자가 그 페이지로 안 가면 100% 낭비 (배터리, 데이터)
  → 호버/스크롤 기반 prefetch (Next.js의 <Link prefetch> 등)

modulepreload:
  ✅ ESM 의존성 그래프를 평탄화 (waterfall 단축)
  ❌ HTTP/2 server push의 대안이지만 명시적으로 작성 필요
  → 빌드 도구가 자동 생성 (Vite의 modulepreload polyfill)
```

---

## 📌 핵심 정리

```
힌트 종류와 용도
  preload         — 이 페이지에서 곧 쓸 리소스 발견 앞당김
  modulepreload   — ESM + 의존성 트리
  preconnect      — DNS+TCP+TLS 미리 (300ms 절약)
  dns-prefetch    — DNS만 (HTTP/1.1 시대 유물)
  prefetch        — 다음 페이지 리소스 (idle 시 다운)

LCP 이미지 표준 패턴
  <link rel="preconnect" href="https://cdn..." crossorigin>
  <link rel="preload" as="image" href="hero.avif"
        fetchpriority="high"
        imagesrcset="..." imagesizes="100vw">
  <img src="hero.avif" srcset="..." sizes="100vw"
       fetchpriority="high" width="..." height="...">

fetchpriority 사용
  같은 우선순위 그룹 안에서 격상/강등
  모든 이미지에 high → 효과 없음
  LCP 이미지 하나에만 high → 효과 큼

preconnect crossorigin
  폰트, CORS 리소스는 crossorigin 필수 (안 그러면 효과 0)

힌트 남용 안티패턴
  preload 30개 → 대역폭 분산 → LCP 악화
  preconnect 10개 → DNS/TLS 비용으로 첫 페인트 늦어짐
  적정: page당 preload 1-3개, preconnect 3-4개
```

---

## 🤔 생각해볼 문제

**Q1.** `<link rel="preload" as="image" href="hero.jpg">`를 적용했는데 DevTools에서 hero.jpg가 두 번 다운로드되는 것이 보인다. 가능한 원인 3가지와 해결책은?

**Q2.** `fetchpriority="high"`를 적용한 LCP 이미지가 있고, 그 옆 `<img>` 100개에도 모두 `fetchpriority="high"`를 붙였다. LCP 이미지의 다운로드 시간은 어떻게 변하는가?

**Q3.** 메인 도메인은 `example.com`이고 이미지 CDN은 `images.example.com`이다. `<link rel="preconnect" href="https://images.example.com">`만 설정하고 폰트는 `https://fonts.gstatic.com`에서 가져오는데, 폰트에 대한 preconnect는 효과가 있는가? 효과가 있다면 어떤 추가 옵션이 필요한가?

> 💡 **해설**
>
> **Q1.** 주요 원인: **(1) `as` 속성 누락 또는 잘못된 값** — `<link rel="preload" href="hero.jpg">`처럼 `as`가 없으면 브라우저가 이를 일반 fetch로 처리해 캐시 키가 실제 `<img>` 요청과 달라진다. 해결: `as="image"` 명시. **(2) `crossorigin` 속성 불일치** — preload는 `crossorigin` 없이, `<img>`는 `crossorigin="anonymous"`로 선언하면 두 개의 다른 캐시 항목 생성. 두 곳에서 일치시켜야 함. **(3) `imagesrcset`/`imagesizes` 불일치** — preload에 `imagesrcset` 없이 단일 URL을 명시했는데 `<img>`에 `srcset`이 있으면 브라우저가 다른 후보 URL을 선택해 preload된 URL을 못 씀. 해결: preload에도 `imagesrcset`과 `imagesizes`를 `<img>`와 동일하게 작성. 검증: Lighthouse가 "preload not used"라는 경고를 띄우면 위 셋 중 하나가 문제. DevTools Network에서 두 요청의 Priority/Initiator/URL을 비교해 어느 속성이 다른지 확인하면 정확한 원인이 보인다.
>
> **Q2.** LCP 이미지의 다운로드 시간이 거의 개선되지 않거나 오히려 약간 늦어진다. `fetchpriority="high"`는 **같은 종류 안에서의 상대적** 우선순위 격상이므로, 모든 이미지가 "high"면 결국 모두 같은 우선순위 그룹에 속해 HTTP/2 round-robin으로 대역폭이 분산된다. 100개 이미지가 같은 가중치를 받으면 LCP 이미지는 단독 fetchpriority="high" 적용 대비 더 적은 대역폭을 받게 된다. 추가로 100개 이미지 모두를 우선 처리하려고 하면 사실상 다른 critical 리소스(CSS, 폰트)와도 대역폭 경쟁이 심해진다. 핵심 원칙: **fetchpriority는 희소 자원** — 페이지당 1-2개에만 부여해야 효과적이다. 100개에 다 붙이면 "모두가 1등이면 1등이 없다"는 결과. 권장: LCP 후보 1개 + 즉시 보이는 핵심 폰트 1개에만 high, 나머지는 default 또는 low.
>
> **Q3.** 효과가 거의 없다. 폰트는 항상 **CORS 모드(anonymous credentials)**로 요청되는데, `preconnect`에 `crossorigin` 속성이 없으면 브라우저는 credentialed 커넥션(쿠키 포함)을 준비한다. 실제 폰트 요청은 anonymous 커넥션을 필요로 하므로 브라우저는 **새로운 별도 커넥션**을 다시 만들어야 한다 — preconnect로 준비한 커넥션은 무용지물이 된다. 해결: `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` 처럼 `crossorigin` 속성을 추가한다 (값 없이 `crossorigin`만 써도 anonymous로 해석됨). 이미지는 기본적으로 CORS 모드가 아니므로 `crossorigin` 불필요하지만, `<img crossorigin="anonymous">`처럼 명시했다면 동일하게 preconnect에도 crossorigin이 필요하다. 검증: DevTools Network 탭의 "Connection ID" 컬럼을 보면 preconnect와 실제 요청이 같은 커넥션을 쓰는지 확인 가능 — ID가 다르면 preconnect 실패.

---

<div align="center">

**[⬅️ 이전: 렌더 차단 리소스](./03-render-blocking.md)** | **[이미지 LCP 최적화 ➡️](./05-image-lcp.md)**

</div>
