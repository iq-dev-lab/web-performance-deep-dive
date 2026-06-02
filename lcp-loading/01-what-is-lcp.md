# LCP의 정체 — 후보 요소 선정과 갱신 시점

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- LCP(Largest Contentful Paint)의 "후보(candidate)"가 되는 요소의 정확한 종류는?
- 왜 페이지 로드 중에 LCP 값이 여러 번 바뀌고, 어느 시점에 "확정"되는가?
- 사용자 상호작용(클릭, 스크롤)이 발생하면 왜 LCP 측정이 멈추는가?
- `PerformanceObserver`로 LCP를 직접 측정할 때 마지막 entry만 사용해야 하는 이유는?
- `element` selector로 어떤 DOM 노드가 LCP였는지 어떻게 식별하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "체감 로딩 속도"는 단일 숫자로 표현하기 어렵다

웹 페이지의 로딩이 "끝났다"는 시점은 의외로 정의하기 까다롭다. 과거에는 다음과 같은 지표를 썼다.

```
load 이벤트:    모든 리소스 다운로드 완료
  → 페이지가 화면에 그려진 것과 무관
  → 광고/분석 스크립트 늦게 로딩되면 부풀려짐

DOMContentLoaded: HTML 파싱 완료
  → 이미지/CSS 로드 전이므로 시각적으로 비어있음

First Paint (FP):  첫 픽셀이 그려진 시점
  → 흰 배경 위에 작은 점 하나 그려도 트리거됨
  → 의미 없는 첫 그리기

First Contentful Paint (FCP): 첫 콘텐츠(텍스트/이미지)가 그려진 시점
  → 로딩 인디케이터 하나 그려도 트리거됨
  → 본문이 아직 안 보임
```

이 모든 지표는 "사용자가 페이지를 사용할 수 있다고 느끼는 시점"과 어긋났다. 그래서 Google이 2019년 Web Vitals 일환으로 제안한 것이 **LCP(Largest Contentful Paint)** 다.

```
LCP의 직관:
  사용자는 화면에서 "가장 큰 것"이 보이면
  "페이지가 로드됐다"고 느낀다.

  뉴스 기사: 큰 헤드라인 이미지가 보이면 "왔다"
  쇼핑몰: 상품 사진이 보이면 "왔다"
  블로그: 본문 텍스트 블록이 보이면 "왔다"

  → "가장 큰 콘텐츠 요소"가 페인트된 시점을 측정
```

### LCP가 측정하는 것

```
정의 (W3C Largest Contentful Paint API):
  뷰포트 내에서 가장 큰 콘텐츠 요소가
  처음으로 렌더링된 시점 (페이지 로드 시작 기준 ms)

좋은 LCP 기준 (Google Web Vitals):
  ≤ 2.5초 (75th percentile)     → Good
  2.5초 ~ 4.0초                 → Needs Improvement
  > 4.0초                       → Poor
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: LCP는 페이지 로드 끝나면 자동으로 확정된다

```javascript
// ❌ 잘못된 이해
window.addEventListener('load', () => {
  // load 시점에 LCP를 측정하면 된다?
  // → 아님!
  // LCP는 사용자 입력 또는 페이지 숨김 시점에 "확정"됨
  // load 이벤트 이후에도 더 큰 요소가 들어오면 LCP가 갱신됨
});

// LCP의 진짜 갱신 규칙:
// [1] 새 콘텐츠 요소가 뷰포트에 그려질 때마다 후보로 등록
// [2] 후보 중 가장 크기(width × height)가 큰 것이 현재 LCP
// [3] 사용자 입력(클릭/키 입력/스크롤) 또는 페이지 숨김 시 측정 중단
// [4] 마지막에 남은 가장 큰 요소가 최종 LCP
```

### Before: 모든 요소가 LCP 후보가 될 수 있다

```html
<!-- ❌ 잘못된 이해: 큰 <div> 영역도 LCP 후보다 -->
<div style="width: 1200px; height: 800px; background-color: red;">
  <!-- 단색 배경 div = LCP 후보 아님 -->
</div>

<!-- LCP 후보가 되는 요소는 한정적이다 (W3C 스펙) -->
<!-- ✅ LCP 후보 요소 5종 -->
<img src="hero.jpg">                              <!-- 1. <img> -->
<svg><image href="hero.png"/></svg>               <!-- 2. SVG <image> -->
<video poster="hero.jpg"></video>                 <!-- 3. <video>의 poster -->
<div style="background-image: url(hero.jpg)"></div> <!-- 4. CSS url() 배경 이미지 -->
<h1>이것은 큰 헤드라인입니다</h1>                  <!-- 5. 블록 레벨 텍스트 노드 -->

<!-- 단색/그라데이션 배경, 빈 div, border만 있는 박스 → 후보 아님 -->
```

### Before: `PerformanceObserver`의 첫 entry가 LCP다

```javascript
// ❌ 첫 entry를 LCP로 사용
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const lcp = entries[0];  // 첫 번째 = LCP? → 아님!
  console.log('LCP:', lcp.startTime);
}).observe({ type: 'largest-contentful-paint', buffered: true });

// 실제: 후보가 바뀔 때마다 새 entry가 발행됨
// → 마지막 entry가 진짜 LCP (또는 사용자 입력 직전 마지막)
// → entries[entries.length - 1] 사용해야 함
```

---

## ✨ 올바른 이해와 사용

### After: LCP 측정의 올바른 패턴

```javascript
// ✅ web-vitals 라이브러리 권장 패턴 (직접 구현 시)
let lcpValue = 0;
let lcpEntry = null;

const observer = new PerformanceObserver((list) => {
  // 새 entry 도착 시마다 최신 entry를 저장
  const entries = list.getEntries();
  const lastEntry = entries[entries.length - 1];
  lcpValue = lastEntry.startTime;
  lcpEntry = lastEntry;
});

observer.observe({ type: 'largest-contentful-paint', buffered: true });

// 측정 종료 시점: 사용자 입력 또는 페이지 숨김
['keydown', 'click'].forEach((type) => {
  addEventListener(type, () => {
    observer.takeRecords();  // 마지막 entry까지 수집
    observer.disconnect();
    reportLCP(lcpValue, lcpEntry);
  }, { once: true, capture: true });
});

document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    observer.takeRecords();
    observer.disconnect();
    reportLCP(lcpValue, lcpEntry);
  }
});
```

### After: web-vitals 라이브러리 사용 (실무 권장)

```javascript
import { onLCP } from 'web-vitals';

onLCP((metric) => {
  console.log('LCP:', metric.value);          // ms
  console.log('rating:', metric.rating);      // 'good' | 'needs-improvement' | 'poor'
  console.log('element:', metric.entries[metric.entries.length - 1].element);
  // ↑ 실제 LCP가 된 DOM 노드 참조

  // 분석 서버로 전송
  navigator.sendBeacon('/analytics', JSON.stringify(metric));
});
```

---

## 🔬 내부 동작 원리

### 1. LCP 후보 선정 알고리즘 (W3C 스펙)

```
브라우저가 페인트 단계에서 실행하는 로직:

for each painted element in viewport:
  if element is LCP-eligible (5종 중 하나):
    size = visible_width × visible_height  // 뷰포트 잘림 반영
    if element is image:
      // CSS로 확대된 이미지는 원본 크기로 캡 (불공정 방지)
      size = min(rendered_size, intrinsic_size)
    if size > current_largest:
      emit new LargestContentfulPaint entry {
        startTime: paint_time,
        size: size,
        element: <DOM node>,
        url: <image URL or null>,
        loadTime: <resource load time>,
        renderTime: <actual paint time>
      }
      current_largest = size

확정 트리거:
  - 사용자 입력 (keydown, click, scroll 등)
  - document.visibilityState === 'hidden'
  - 페이지 unload
```

### 2. 후보 요소의 크기 측정 방식

```javascript
// 이미지의 경우 — "잘림"과 "확대"가 모두 반영됨
//
// 실제 이미지: 2000×2000 (intrinsic)
// CSS 렌더링: 1500×1500 (style)
// 뷰포트:    800×600
// 이미지 위치: (100, 100), 크기 (1500, 1500)
//
// 뷰포트 내 가시 영역: (100, 100)~(800, 600) → 700×500
// LCP 크기 = min(렌더링 크기, 원본 크기) 적용 후 가시 영역과 교집합
//        = min(1500×1500, 2000×2000) 가시 영역 = 700×500 = 350,000 px²

// 텍스트의 경우 — 블록의 bounding rect
//
// <h1>긴 헤드라인</h1>
// 렌더링 영역: 1200×80 (한 줄)
// LCP 크기 = 1200 × 80 = 96,000 px²
```

### 3. LCP 갱신 시나리오 — 실제 페이지의 entry 흐름

```
페이지 로드 타임라인:

t=0ms     navigationStart
t=120ms   HTML 도착, 파싱 시작
t=180ms   <h1>헤더 페인트 → LCP 후보 #1 (크기 800×60 = 48,000)
            → emit entry { size: 48000, element: <h1>, startTime: 180 }

t=350ms   메뉴 이미지 도착 → LCP 후보 #2 (크기 200×200 = 40,000)
            → 더 작음, entry 발행 안 함

t=620ms   히어로 이미지 도착 → LCP 후보 #3 (크기 1200×600 = 720,000)
            → 가장 큼! emit entry { size: 720000, element: <img.hero>, startTime: 620 }

t=1200ms  사용자가 스크롤 시작
            → LCP 측정 중단
            → 최종 LCP = 620ms (히어로 이미지)
```

### 4. `loadTime` vs `renderTime` — 보안 차이

```javascript
const entry = lcpEntry;

console.log(entry.loadTime);    // 리소스 다운로드 완료 시점
console.log(entry.renderTime);  // 실제 화면에 그려진 시점
console.log(entry.startTime);   // max(loadTime, renderTime) 또는 둘 중 가능한 값

// 보안 이슈:
// renderTime은 cross-origin 이미지에 대해 0으로 마스킹됨 (privacy)
// → 해결: 서버에 Timing-Allow-Origin: * 헤더 추가
//
// 헤더 없으면 → startTime = loadTime (정확도 낮음)
// 헤더 있으면 → startTime = renderTime (정확)
```

```http
# CDN/이미지 서버에서 응답 시
HTTP/2 200
content-type: image/avif
timing-allow-origin: *
cache-control: public, max-age=31536000
```

### 5. element selector — 어떤 DOM 노드가 LCP였는지 식별

```javascript
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    const el = entry.element;  // DOM 노드 참조
    if (el) {
      // 식별 정보 추출
      console.log('tag:', el.tagName);                     // 'IMG'
      console.log('id:', el.id);                           // 'hero-banner'
      console.log('class:', el.className);                 // 'hero responsive'
      console.log('src:', el.currentSrc || el.src);        // 'https://.../hero.avif'

      // 고유 selector 생성 (디버깅용)
      const selector = generateSelector(el);
      console.log('selector:', selector);
      // → 'div#main > section.hero > img.banner'
    }
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });

function generateSelector(el) {
  const parts = [];
  while (el && el.nodeType === 1 && el !== document.body) {
    let part = el.tagName.toLowerCase();
    if (el.id) part += `#${el.id}`;
    else if (el.className) part += `.${el.className.split(' ').join('.')}`;
    parts.unshift(part);
    el = el.parentElement;
  }
  return parts.join(' > ');
}
```

### 6. 후보에서 제외되는 요소들

```
LCP 후보가 아닌 것 (주의):
  - 단색/그라데이션 배경 (background-color, linear-gradient)
  - <iframe> (자체 LCP가 따로 측정됨)
  - opacity:0 또는 visibility:hidden 요소
  - 뷰포트 밖에 있는 요소
  - "낮은 entropy" 이미지 (단색 위주의 작은 이미지) — Chrome 112+
    → 1×1 placeholder, 단색 정사각형 등 측정 노이즈 제거

특수 케이스:
  - 텍스트 요소의 크기 = 자식 텍스트 노드들의 bounding rect 합집합
  - 텍스트 요소는 폰트가 로드 완료된 시점에 측정됨 (FOIT 영향)
  - 배경 이미지 div: 이미지 URL이 있어야 후보 (background-color만은 X)
```

---

## 💻 실험으로 확인하기

### 실험 1: Chrome DevTools에서 LCP 요소 식별

```
Chrome DevTools 절차:
  1. F12 → Performance 탭
  2. 새로고침 아이콘 클릭 → 페이지 자동 로드 및 기록
  3. "Timings" 트랙에서 "LCP" 마커 확인
  4. 마커 클릭 → 하단 패널에 "Related Node" 표시
     → 해당 DOM 노드를 Elements 탭으로 점프

또는:
  Lighthouse → Performance 검사 → "Largest Contentful Paint element" 항목
  → 정확한 요소와 ms 값 표시
```

### 실험 2: 콘솔에서 직접 LCP entry 관찰

```javascript
// 브라우저 콘솔에 붙여넣기
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(
      `[LCP candidate]`,
      `time=${entry.startTime.toFixed(0)}ms`,
      `size=${entry.size}px²`,
      `el=`, entry.element,
      `url=`, entry.url
    );
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });

// 페이지 로드 중 여러 entry 발행되는 것 관찰 가능
// 예시 출력:
// [LCP candidate] time=180ms  size=48000   el=<h1>     url=
// [LCP candidate] time=620ms  size=720000  el=<img>    url="https://.../hero.avif"
```

### 실험 3: web-vitals로 정확한 최종 LCP 측정

```html
<!DOCTYPE html>
<html>
<head>
  <script type="module">
    import { onLCP } from 'https://unpkg.com/web-vitals@4?module';

    onLCP((metric) => {
      const overlay = document.createElement('div');
      overlay.style.cssText = `
        position: fixed; top: 10px; right: 10px;
        background: ${metric.rating === 'good' ? 'green' : 'red'};
        color: white; padding: 10px; font-family: monospace;
        z-index: 9999;
      `;
      overlay.textContent = `LCP: ${metric.value.toFixed(0)}ms (${metric.rating})`;
      document.body.appendChild(overlay);

      console.log('LCP element:', metric.entries.at(-1).element);
    });
  </script>
</head>
<body>
  <h1>실험 페이지</h1>
  <img src="hero.jpg" style="width:100%">
</body>
</html>
```

---

## 📊 before/after 정량 비교

```
같은 페이지의 LCP 갱신 추이 (실측 예시):

지표 / 시점          t=180ms   t=350ms   t=620ms   t=1200ms (스크롤)
─────────────────────────────────────────────────────────────────────
페인트된 요소         <h1>      메뉴img   히어로img  -
크기 (px²)           48,000    40,000    720,000   -
LCP 후보 갱신         O         X (작음)  O         확정 중단

브라우저 보고:
  performance.getEntriesByType('largest-contentful-paint').length
  = 2 (180ms entry, 620ms entry)

최종 LCP = 620ms ("Good" 구간)
```

```
페이지 유형별 일반적인 LCP 요소:

페이지 유형          일반적 LCP 요소           크기 영향
──────────────────────────────────────────────────────
뉴스 기사            <img> 헤드라인 사진        매우 큼 (~1000×600)
이커머스 상품 페이지  <img> 상품 메인 사진       큼 (~600×600)
랜딩 페이지          <div bg-image="hero">     매우 큼 (~viewport)
SaaS 대시보드        <h1> 또는 큰 텍스트 블록   중간 (~800×80)
블로그               <h1> 또는 본문 첫 단락     중간 (~700×100)
검색 결과 페이지      첫 결과의 <h3> 또는 썸네일 작음 (~300×80)
```

---

## 🤔 트레이드오프

```
LCP 지표 자체의 한계:
  ✅ 사용자 체감과 비교적 잘 맞음
  ✅ 자동 측정 가능 (RUM, Lab 둘 다)
  ❌ 단일 요소만 측정 — 복합 UI의 "준비됐다"감과 다를 수 있음
  ❌ SPA 라우팅 시 갱신 안 됨 (별도 처리 필요)
  ❌ "낮은 entropy" 필터링이 일관되지 않을 수 있음

LCP 최적화 우선순위 결정:
  ✅ 어떤 요소가 LCP인지 먼저 확인 (Lighthouse element selector)
  ✅ 그 요소의 시작 단계부터 페인트까지 시간 분해
     (TTFB → resource load start → load end → render)
  ❌ "이미지 압축"부터 시작하지 말 것 — LCP가 텍스트라면 의미 없음

CWV (Core Web Vitals) 평가 단위:
  ✅ 75th percentile 기준 — 일반 사용자 대다수 만족
  ❌ p50만 측정하면 long-tail 사용자 무시
  → RUM 데이터로 p75, p95 모두 모니터링
```

---

## 📌 핵심 정리

```
LCP 후보 요소 5종
  <img>, SVG <image>, <video poster>, CSS url() 배경, 블록 텍스트
  단색 div/iframe/opacity:0 제외

LCP 갱신 규칙
  뷰포트에서 페인트된 후보 중 가장 큰 것이 현재 LCP
  새 후보 발견 시마다 entry 발행 (여러 번)
  사용자 입력 또는 visibilitychange → 측정 중단, 마지막이 확정

측정 코드
  PerformanceObserver({ type: 'largest-contentful-paint', buffered: true })
  마지막 entry 사용 (entries[entries.length - 1])
  실무에선 web-vitals.onLCP() 권장

식별 정보
  entry.element → DOM 노드
  entry.url → 이미지 URL
  entry.size → px²
  entry.renderTime (Timing-Allow-Origin 필요) vs loadTime

좋은 LCP 기준
  ≤ 2.5s (p75) → Good
  > 4.0s (p75) → Poor
```

---

## 🤔 생각해볼 문제

**Q1.** 페이지 로드 중 `<img>` LCP 후보가 늦게 도착해 4초가 됐는데, 사용자가 1.5초 시점에 스크롤하면 보고되는 LCP는 무엇이 되는가?

**Q2.** `background-image: linear-gradient(red, blue)`로 채워진 1200×800 영역은 LCP 후보가 되는가? `background-image: url(hero.jpg)`는 되는가? 이 차이는 왜 존재하는가?

**Q3.** SPA(React Router)에서 라우트 전환 시 새 "페이지"가 보이지만 `largest-contentful-paint` entry는 더 이상 발행되지 않는다. 이를 해결하려면 어떤 지표를 사용해야 하며, 왜 LCP API는 SPA 전환을 감지하지 못하는가?

> 💡 **해설**
>
> **Q1.** 보고되는 LCP는 1.5초 직전까지의 후보 중 가장 큰 것이다. 사용자 입력(스크롤도 포함)이 발생하면 LCP 측정은 즉시 중단되며, 그 시점까지 발행된 entry 중 마지막(=가장 큰) 것이 확정된다. 만약 1.5초 시점에 가장 큰 후보가 헤더의 `<h1>`(180ms 발행)이었다면 LCP = 180ms로 보고된다. 4초에 도착했을 히어로 이미지는 "있었다면 LCP가 됐을" 요소지만 사용자가 이미 상호작용했으므로 측정 대상이 아니다. 이 동작은 의도된 것 — 사용자가 스크롤하기 시작했다면 "그때까지 본 것"이 사용자 경험을 정의한다는 가정이다. 단, RUM 데이터를 볼 때 비정상적으로 좋은 LCP가 보인다면 "사용자가 너무 빨리 스크롤해서 측정이 일찍 끝났을 수도 있다"고 의심해야 한다.
>
> **Q2.** `linear-gradient`는 LCP 후보가 아니지만, `url(hero.jpg)`는 후보다. W3C 스펙은 "이미지 리소스를 가진 background"만 후보로 인정한다. 이유는 LCP의 정의가 "콘텐츠 페인트"이기 때문 — 그라데이션이나 단색은 콘텐츠가 아니라 스타일링이다. 만약 그라데이션을 후보에 포함시키면 거대한 빈 영역에 그라데이션만 칠해놓고 "LCP=50ms" 같은 가짜 점수를 만들 수 있다. 단, Chrome 112+에서는 "낮은 entropy 이미지"(단색에 가까운 이미지)도 후보에서 제외하기 시작했다 — 동일한 동기다. 실무 시사점: 히어로 영역에 `background-image: url(...)`을 쓰면 LCP 측정에 잡히지만, 그 위에 텍스트가 더 크면 텍스트가 LCP가 될 수 있다.
>
> **Q3.** SPA 라우트 전환에는 **Soft Navigations** 또는 자체 측정이 필요하다. LCP API는 "페이지 로드"(=navigation)를 기준으로 설계되었고, History API의 `pushState`로 인한 URL 변경은 navigation으로 인식하지 않는다. 따라서 라우트 전환 후 새 콘텐츠가 페인트되어도 새 LCP entry는 발행되지 않는다. 해결책: (1) Chrome의 실험적 "Soft Navigations" API (`PerformanceObserver`로 `soft-navigation` 타입 관찰) — 라우트 전환 후의 LCP를 별도로 측정한다. (2) 자체 구현: `pushState` 후 다음 페인트 시간을 `performance.now()`로 기록하고 가장 큰 요소를 수동 식별. 근본 원인은 "페이지 로드"라는 개념이 SPA에서 더 이상 명확하지 않기 때문이며, 이를 정의하는 것 자체가 어렵다 — 라우트 전환은 컴포넌트 단위 교체이므로 "언제부터가 새 페이지인지" 결정이 모호하다.

---

<div align="center">

**[⬅️ 이전: Chapter 1: 성능 모델 — RAIL](../performance-fundamentals/05-rail-model.md)** | **[로딩 워터폴 ➡️](./02-loading-waterfall.md)**

</div>
