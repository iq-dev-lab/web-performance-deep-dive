# 종합 — 느린 페이지를 끝까지 고치기 (LCP 3.8→1.4s, INP 420→180ms, CLS 0.32→0.02)

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 실제 성능 작업의 전체 흐름(측정 → 진단 → 수정 → 재측정)은 어떻게 돌아가는가?
- LCP 3.8초의 원인을 워터폴 어느 단계로 환원하고, 어떤 수정으로 1.4초까지 줄였는가?
- INP 420ms를 만든 long task의 culprit을 어떻게 식별하고, scheduler.yield와 facade로 어떻게 180ms로 줄였는가?
- CLS 0.32의 source attribution이 광고 슬롯과 폰트 스왑이라는 걸 어떻게 증명하고, 무엇으로 0.02까지 잡았는가?
- 같은 사이트의 Lab vs Field 차이를 어떻게 해석하고, 어느 쪽 신호를 더 신뢰했는가?

---

## 🔍 왜 이게 존재하는가

### 가상의 사이트 — bookmart.example (서점 e-commerce)

```
사이트 프로파일:
  유형:     e-commerce (책 판매)
  트래픽:   월 250만 PV (모바일 70%)
  핵심 페이지:
    /              홈
    /category/:c   카테고리 (전체 PV의 35%)  ← 가장 느림
    /book/:isbn    상품 상세
    /cart          장바구니
    /search        검색

Baseline (4월 1일 CrUX + 자체 RUM):
              LCP p75    INP p75    CLS p75    상태
  홈           2.1s       190ms      0.08       Good
  카테고리     3.8s       420ms      0.32       Poor (모두)
  상품 상세    2.6s       280ms      0.14       Mixed
  장바구니     1.9s       210ms      0.05       Good
  검색         2.4s       360ms      0.18       NI

→ 카테고리 페이지의 LCP·INP·CLS 모두 Poor.
  트래픽 비중도 가장 높음 → 분기 우선순위 1번.

비즈니스 임팩트 가설:
  카테고리 페이지에서 상품 상세로 이동 전환율 18%
  (사이트 평균 24% 대비 낮음)
  → 성능이 원인 의심
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "Lighthouse 점수 90 만들면 끝"

```
❌ Lab 점수 사냥
  /category 페이지만 Lighthouse 90 만들기 → 다른 페이지 회귀
  simulated throttling 점수 90이지만 Field LCP P75는 여전히 3.8s
  실제 사용자 환경은 더 다양 (저사양 모바일, 약한 셀룰러)
  점수와 사용자 경험은 다른 차원
```

### Before: 한 번에 모든 항목을 같이 고치기

```
❌ Lighthouse Opportunities 10개를 한 PR에 모두 반영
  - render-blocking 제거
  - 이미지 AVIF 전환
  - GTM partytown
  - 광고 슬롯 min-height
  - 폰트 size-adjust
  → 어떤 변경이 실제 LCP/INP/CLS 어디에 기여했는지 분리 불가
  → 한 변경에서 회귀가 나면 전체 롤백
  → 측정-진단-수정-검증 사이클이 깨짐
```

### Before: 측정 없이 직감으로 수정

```
❌ "이미지가 느려 보이니 lazy loading 추가"
  → LCP 후보 이미지에 lazy = 발견 지연 → LCP 악화
❌ "JS가 많아 보이니 minify만 더 강하게"
  → 이미 minify 되어있어 1% 효과 → 시간 낭비
❌ "사용자가 클릭 후 답답하다고 하니 React.memo 추가"
  → 실제 long task culprit은 GTM이었음 → memo는 무관
```

---

## ✨ 올바른 이해 — 사이클로 끝까지 고치기

### After: 측정 → 진단 → 우선순위 → 수정 → 검증 사이클

```
[1] 측정 (Lab + Field 동시)
    Lab으로 결정적 진단, Field로 진짜 사용자 영향 확인
    
[2] 진단 (지표 → 메커니즘 환원)
    LCP 3.8s → 워터폴 어느 단계?
    INP 420ms → 어떤 인터랙션의 어떤 long task?
    CLS 0.32 → 어떤 element의 어떤 시점 시프트?
    
[3] 우선순위 (Ch5-06 ROI 매트릭스)
    트래픽 × 임팩트 × 작업량 ÷ 위험도
    Quick win 먼저, 큰 프로젝트는 분기 단위
    
[4] 수정 (PR 단위로 분리)
    한 변경 = 한 가설 = 한 PR
    각 PR마다 baseline 비교
    
[5] 검증 (Lab CI + Field RUM)
    Lab CI: 회귀 차단 게이트
    Field RUM: 28일 p75 변화로 실제 임팩트 측정
    비즈니스 지표(전환·이탈)와 상관 분석

이 케이스는 이 사이클을 정확히 한 바퀴 돌린 기록이다.
```

---

## 🔬 STEP 1 — Lab + Field 측정

### Lab(Lighthouse) 결과 (모바일, Slow 4G)

```
$ lighthouse https://bookmart.example/category/fiction \
    --preset=mobile --output=json --output-path=baseline.json

Performance score: 38

지표:
  FCP:    2.1s  Needs Improvement
  LCP:    4.2s  Poor          ← Field 3.8 보다 더 나쁨 (throttle 강도)
  TBT:    680ms Poor          ← INP의 Lab 대용
  CLS:    0.34  Poor
  Speed Index: 3.9s

상위 Opportunities (Estimated Savings):
  1. Eliminate render-blocking resources (1.2s)
  2. Properly size images               (0.9s)
  3. Defer offscreen images             (0.8s)
  4. Serve images in next-gen formats   (0.7s)
  5. Reduce unused JavaScript           (0.5s)

Diagnostics:
  - Avoid large layout shifts (4 elements)
  - Avoid long main-thread tasks (8 long tasks)
  - Minimize main-thread work (5.2s total)
```

### Field(CrUX + 자체 RUM)

```javascript
// 자체 RUM(web-vitals + sendBeacon)으로 수집한 28일 분포
{
  page: '/category/:c',
  samples: 184_530,
  lcp: {
    p50: 2400, p75: 3800, p95: 7200,    // ms
    sources_top: [
      { selector: 'img.hero-banner', share: 0.62 },
      { selector: 'h1.category-title', share: 0.28 },
      { selector: 'img.book-cover[0]', share: 0.10 },
    ]
  },
  inp: {
    p50: 180, p75: 420, p95: 1100,
    interactions_top: [
      { type: 'click', target: 'button.filter-toggle', count: 38_120 },
      { type: 'click', target: 'button.add-cart',     count: 24_890 },
      { type: 'pointerup', target: '.sort-dropdown',  count: 18_440 },
    ]
  },
  cls: {
    p75: 0.32,
    sources_top: [
      { selector: 'div.ad-slot-top',    share: 0.51 },
      { selector: 'div.promo-banner',   share: 0.27 },
      { selector: 'span.price',         share: 0.14 },  // 폰트 스왑
      { selector: 'div.review-summary', share: 0.08 },
    ]
  }
}
```

```
요약:
  LCP 원인:  히어로 배너 이미지 (62%)
  INP 원인:  필터 토글 클릭 (가장 잦음, P75 ~420ms)
  CLS 원인:  상단 광고 슬롯 (51%) + 프로모션 배너 (27%) + 폰트 스왑 (14%)
```

---

## 🔬 STEP 2 — LCP 진단: 워터폴 분석

### WebPageTest Connection View + Waterfall

```
URL: https://bookmart.example/category/fiction
Test: WebPageTest, Moto G4, Cable connection

Waterfall (요약):

Time   Resource                            Initiator     Priority  Size
─────────────────────────────────────────────────────────────────────────
0.0s   GET /category/fiction (HTML)        navigation    Highest   45KB  ← TTFB 850ms (느림!)
0.85s  GET /assets/app.css                 HTML          Highest   180KB
0.85s  GET /assets/vendor.js               HTML          Low       420KB ← async
1.15s  CSS 파싱 완료, 렌더 가능
1.20s  GET /assets/hero-fiction.jpg        CSS bg-url    Low       380KB ← 발견 늦음!
1.20s  GET /fonts/Inter-Regular.woff2      CSS @font     Highest   84KB
2.00s  GET /assets/book-cover-1.jpg        DOM           Low       110KB
2.00s  GET /assets/book-cover-2.jpg        DOM           Low       115KB
2.10s  GET /gtm.js (analytics)             HTML          Low       82KB
2.50s  GA, FB Pixel, Hotjar 로드           gtm.js        Low       각 50~140KB
3.20s  hero-fiction.jpg 다운로드 완료
3.80s  hero-fiction.jpg 페인트 → LCP

Filmstrip:
  0.0s: 빈
  0.9s: 빈 (CSS 차단)
  1.2s: 헤더 보임
  2.0s: 카테고리 제목 + 책 표지 일부
  3.8s: 히어로 배너 페인트 ← LCP

진단:
  [1] TTFB 850ms (서버 + CDN miss)         → ~400ms 단축 가능
  [2] 히어로 이미지가 CSS background-url    → Preload Scanner가 미리 못 봄
  [3] Priority "Low" — fetchpriority 없음    → 다른 리소스에 양보
  [4] 380KB JPEG — AVIF면 ~110KB           → 다운로드 시간 ~70% 단축
  [5] vendor.js가 같은 connection 경쟁
```

### LCP 수정안

```html
<!-- ❌ Before: CSS background, no hint -->
<style>
  .hero-banner {
    background: url('/assets/hero-fiction.jpg') center/cover;
    aspect-ratio: 16 / 9;
  }
</style>
<div class="hero-banner"></div>

<!-- ✅ After: <img> + preload + fetchpriority + AVIF -->
<head>
  <link rel="preconnect" href="https://cdn.bookmart.example">
  <link rel="preload"
        href="https://cdn.bookmart.example/hero-fiction.avif"
        as="image"
        type="image/avif"
        fetchpriority="high"
        imagesrcset="https://cdn.bookmart.example/hero-fiction-800.avif 800w,
                     https://cdn.bookmart.example/hero-fiction-1200.avif 1200w,
                     https://cdn.bookmart.example/hero-fiction-1800.avif 1800w"
        imagesizes="100vw">
</head>
<body>
  <picture>
    <source type="image/avif" srcset="
      https://cdn.bookmart.example/hero-fiction-800.avif 800w,
      https://cdn.bookmart.example/hero-fiction-1200.avif 1200w,
      https://cdn.bookmart.example/hero-fiction-1800.avif 1800w
    " sizes="100vw">
    <img src="https://cdn.bookmart.example/hero-fiction-1200.jpg"
         alt="Fiction Books"
         width="1800" height="1012"
         fetchpriority="high"
         decoding="async">
  </picture>
</body>
```

```nginx
# TTFB 단축: nginx에서 origin shield + edge cache
location /category/ {
  proxy_pass http://app_upstream;
  proxy_cache cat_cache;
  proxy_cache_valid 200 60s;
  proxy_cache_lock on;          # thundering herd 방지
  add_header X-Cache $upstream_cache_status;
}

# 또는 Cloudflare Worker에서 edge cache (TTL 60s + SWR 5m)
```

```
효과 (재측정, Lighthouse + WPT):
  TTFB:    850 → 320ms (edge cache + origin shield)
  LCP:     3.8 → 1.6s
  bytes:   380KB → 110KB (AVIF)
  발견:    1.2s → 0.1s (preload)
  Priority: Low → Highest (fetchpriority)
```

---

## 🔬 STEP 3 — INP 진단: long task 식별

### web-vitals attribution + DevTools Performance

```javascript
// 자체 RUM에 attribution 데이터 추가
import { onINP } from 'web-vitals/attribution';

onINP(({ value, attribution }) => {
  navigator.sendBeacon('/rum/inp', JSON.stringify({
    value,
    interactionTarget: attribution.interactionTarget,
    interactionType: attribution.interactionType,
    inputDelay: attribution.inputDelay,
    processingDuration: attribution.processingDuration,
    presentationDelay: attribution.presentationDelay,
    loafScripts: attribution.longAnimationFrameEntries?.flatMap(
      e => e.scripts.map(s => ({
        invoker: s.invoker,
        sourceURL: s.sourceURL,
        duration: s.duration,
      }))
    ),
  }));
});

// 한 주 수집 결과 (필터 토글 클릭 P75 ~420ms):
//   inputDelay:          ~80ms
//   processingDuration:  ~290ms  ← 가장 큼
//   presentationDelay:   ~50ms
//
// processingDuration culprit (LoAF scripts):
//   1. /gtm.js (Google Tag Manager)         ~110ms
//   2. /vendor.js (filter library + lodash)  ~90ms
//   3. application onClick handler           ~70ms
//   4. layout/paint                          ~20ms
```

### DevTools Performance로 같은 인터랙션 record

```
필터 토글 click → next paint:

Main thread timeline:

  pointerdown (16ms)  ← 입력
    │
    ├─ [Long task #1] ────────────── 90ms ──┐
    │  ▸ Function call: filterReducer        │ (vendor.js)
    │  ▸ Function call: deepClone (lodash)   │
    │
    ├─ [Long task #2] ────── 110ms ──────────┤
    │  ▸ Function call: gtm.push             │ (gtm.js)
    │  ▸ XHR send                            │
    │
    ├─ [Long task #3] ─── 70ms ──────────────┤
    │  ▸ React commit                        │ (application)
    │  ▸ setState({ filters })               │
    │  ▸ render() — 120 filter options       │
    │
    └─ next paint (50ms)
```

### INP 수정안

```javascript
// 수정 1: filterReducer를 scheduler.yield로 분할
async function handleFilterToggle(filterId) {
  // 입력 즉시 시각 피드백
  setActiveFilterUI(filterId);

  // 무거운 reduce를 yield와 함께
  if ('scheduler' in window && 'yield' in scheduler) {
    await scheduler.yield();
  }

  const updated = await computeFilteredResultsChunked(filterId);

  startTransition(() => {
    setFilters(updated);
  });
}

// computeFilteredResultsChunked: 500ms 작업을 50ms 청크로
async function computeFilteredResultsChunked(filterId) {
  const all = books.length;
  const chunk = 100;
  let result = [];
  for (let i = 0; i < all; i += chunk) {
    const slice = books.slice(i, i + chunk);
    result.push(...slice.filter(b => matchesFilter(b, filterId)));
    await scheduler.yield();  // 청크마다 양보
  }
  return result;
}
```

```html
<!-- 수정 2: GTM을 partytown으로 worker 이전 -->
<script>
  // partytown config
  window.partytown = {
    forward: ['dataLayer.push', 'gtag'],
    debug: false,
  };
</script>
<script src="/~partytown/partytown.js"></script>
<script type="text/partytown"
        src="https://www.googletagmanager.com/gtm.js?id=GTM-XXXXX"></script>
```

```javascript
// 수정 3: 필터 옵션 가상화 (120개 → 표시 영역만 렌더)
import { useVirtualizer } from '@tanstack/react-virtual';

function FilterList({ filters }) {
  const parentRef = useRef(null);
  const virtualizer = useVirtualizer({
    count: filters.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 32,
  });

  return (
    <div ref={parentRef} className="filter-list">
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map(v => (
          <FilterRow key={v.key} filter={filters[v.index]} style={{ transform: `translateY(${v.start}px)` }} />
        ))}
      </div>
    </div>
  );
}
```

```
효과 (RUM 재측정, 2주 후):
  INP P75:    420 → 180ms ← Good
  inputDelay:  80 →  20ms (GTM partytown 이전)
  processing: 290 → 110ms (yield + chunking + virtualization)
  presentation: 50 → 50ms
```

---

## 🔬 STEP 4 — CLS 진단: source attribution

### PerformanceObserver로 layout-shift sources 수집

```javascript
// 자체 RUM에 CLS sources 수집
import { onCLS } from 'web-vitals/attribution';

onCLS(({ value, attribution }) => {
  navigator.sendBeacon('/rum/cls', JSON.stringify({
    value,
    largestShiftTarget: attribution.largestShiftTarget,
    largestShiftTime: attribution.largestShiftTime,
    largestShiftValue: attribution.largestShiftValue,
    loadState: attribution.loadState,  // 'loading' / 'domContentLoaded' / 'load'
  }));
});

// 1주 수집 결과 (카테고리 페이지 CLS P75 0.32):
//   상위 attribution targets:
//   1. div.ad-slot-top        51%  (loadState: load)        → 광고 슬롯 늦은 삽입
//   2. div.promo-banner       27%  (loadState: dcl)         → 동적 배너
//   3. span.price             14%  (loadState: load)        → 폰트 스왑 (Inter swap)
//   4. div.review-summary      8%  (loadState: load)        → async 리뷰 요약 fetch
```

### DevTools Rendering → Layout Shift Regions

```
모바일 emulation으로 재현:
  0.0s: 페이지 진입
  0.9s: 헤더 렌더 (안정)
  1.6s: 히어로 페인트 (LCP)
  2.0s: 광고 슬롯 영역 비어있음 (placeholder 없음)
  2.4s: 광고 로드 완료 → ad-slot-top 영역 320px 확장
        → 아래 콘텐츠 전체 320px 아래로 시프트  ◀ impact 0.45 × distance 0.18 = 0.081
  2.5s: 프로모션 배너 비동기 삽입 → 시프트 0.04
  3.2s: 웹폰트 Inter swap 완료 → 가격 텍스트 좁아져 시프트 0.02
  3.5s: 리뷰 요약 fetch 완료 → 푸터 위로 시프트 0.015

총 CLS (단일 세션 윈도우): ~0.16 (실제 P75는 다른 시나리오 누적)
```

### CLS 수정안

```html
<!-- 수정 1: 광고 슬롯 min-height 예약 -->
<div class="ad-slot-top" style="min-height: 320px; contain: layout">
  <!-- 광고 스크립트가 여기에 삽입 -->
</div>

<!-- 수정 2: 프로모션 배너 — 서버 렌더 또는 placeholder -->
<!-- ❌ Before -->
<script>
  fetch('/api/promo').then(r => r.json()).then(p => {
    document.querySelector('.promo-banner').innerHTML = render(p);
  });
</script>

<!-- ✅ After: SSR로 처음부터 포함, 또는 skeleton 예약 -->
<div class="promo-banner" style="aspect-ratio: 8/1; min-height: 80px">
  {{ initialPromoHtml }}
</div>
```

```css
/* 수정 3: 폰트 size-adjust로 fallback과 메트릭 매칭 */
@font-face {
  font-family: 'Inter';
  src: url('/fonts/Inter.woff2') format('woff2');
  font-display: optional;
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

/* fallback도 Inter와 같은 메트릭 ratio를 갖도록 */
body {
  font-family: 'Inter', 'Inter Fallback', system-ui, sans-serif;
}
@font-face {
  font-family: 'Inter Fallback';
  src: local('Arial');
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

```html
<!-- 수정 4: 리뷰 요약은 SSR에 포함 또는 footer 위에 안 두기 -->
<!-- 또는 <details>/popover로 사용자 클릭 시 -->
<details class="review-summary">
  <summary>리뷰 요약 보기</summary>
  <div id="review-summary-content"><!-- async fetch --></div>
</details>
```

```
효과 (RUM 재측정, 2주 후):
  CLS P75:    0.32 → 0.02
  광고 슬롯:    0.16 → 0.00   (min-height)
  프로모션:     0.08 → 0.00   (SSR)
  폰트 스왑:    0.03 → 0.01   (size-adjust + font-display: optional)
  리뷰 요약:    0.02 → 0.00   (details로 사용자 트리거)
```

---

## 💻 STEP 5 — 검증과 모니터링

### Lighthouse CI 게이트로 회귀 방지

```js
// lighthouserc.js
module.exports = {
  ci: {
    collect: {
      url: [
        'https://bookmart.example/category/fiction',
        'https://bookmart.example/category/comics',
      ],
      numberOfRuns: 3,
    },
    assert: {
      assertions: {
        'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
        'total-blocking-time':      ['error', { maxNumericValue: 300  }],
        'cumulative-layout-shift':  ['error', { maxNumericValue: 0.1  }],
        'categories:performance':   ['warn',  { minScore: 0.85 }],
      },
    },
    upload: { target: 'temporary-public-storage' },
  },
};
```

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on:
  pull_request:
  push:
    branches: [main]
jobs:
  lhci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run build
      - run: npx start-server-and-test 'npm run preview' http://localhost:4173 'npx lhci autorun'
```

### RUM 알람 — INP/CLS p75 회귀 감지

```javascript
// 데이터 파이프라인 (scheduled job, 1시간마다)
const baseline = {
  '/category/:c': { lcp_p75: 1600, inp_p75: 180, cls_p75: 0.02 },
};
const REGRESSION = 0.20;  // 20% 악화 시 알람

async function checkRegressions() {
  const groups = await fetchLastHourP75();  // RUM 집계
  for (const g of groups) {
    const base = baseline[g.page];
    if (!base) continue;
    const lcpReg = (g.lcp_p75 - base.lcp_p75) / base.lcp_p75;
    const inpReg = (g.inp_p75 - base.inp_p75) / base.inp_p75;
    if (lcpReg > REGRESSION || inpReg > REGRESSION) {
      sendSlackAlert({
        page: g.page,
        baseline: base,
        current: g,
        deploymentsLast1h: await recentDeployments(),
      });
    }
  }
}
```

---

## 📊 before/after 정량 비교

```
카테고리 페이지 (bookmart.example/category/:c)

지표          Before(4월)   After(5월)   변화        상태
─────────────────────────────────────────────────────────────────
LCP P75       3.8s          1.4s         -63%        Poor → Good
  - TTFB      850ms         320ms        -62%
  - 발견      1.2s          0.1s         -92%
  - bytes     380KB         110KB        -71%

INP P75       420ms         180ms        -57%        Poor → Good
  - inputDelay 80ms          20ms        -75%        (partytown)
  - processing 290ms        110ms        -62%        (yield + chunking)
  - presentation 50ms        50ms         0%

CLS P75       0.32          0.02         -94%        Poor → Good
  - ad slot    0.16          0.00       (min-height)
  - promo      0.08          0.00       (SSR)
  - font       0.03          0.01       (size-adjust)
  - review     0.02          0.00       (details)

Lighthouse 점수  38           94          +56pts
Performance budget bytes:   2.4MB → 1.2MB (-50%)

비즈니스 영향 (5월 1개월):
  카테고리 → 상품 상세 전환:    18% → 23%        (+27.7%)
  카테고리 페이지 이탈률:        52% → 41%        (-11pp)
  모바일 검색 임프레션:          baseline 대비    +18%   (CWV 가산점)
  카테고리 페이지 매출 기여도:                    +14.2%

총 공수:
  엔지니어 시간:   ~3주 (1명)
  관련 팀 협업:    마케팅(GTM 정리 협의 1주), 디자인(스켈레톤 0.5주)
  ROI:           5월 매출 증가로 약 2주 만에 회수
```

---

## 🤔 트레이드오프

```
이번 케이스에서 의도적으로 받아들인 트레이드오프:

partytown(GTM worker 이전)
  ✅ INP inputDelay 75% 단축
  ⚠️ 일부 마케팅 태그 호환성 검증 필요했음
  ⚠️ 디버깅 학습 곡선 (worker 환경)

SSR 프로모션 배너
  ✅ CLS 0.08 제거
  ⚠️ TTFB 100ms 증가 (HTML 더 큼)
  → 캐시 TTL 60s + SWR로 흡수

font-display: optional
  ✅ CLS 폰트 시프트 거의 완전 제거
  ⚠️ 폰트 다운로드 ~3% 사용자에게 보이지 않음(network 너무 느림)
  → 디자인팀 OK (fallback 폰트 size-adjust로 유사 모양)

scheduler.yield()
  ✅ INP 처리 시간 분할
  ⚠️ Chrome 115+ 만 지원, 다른 브라우저 fallback 코드 필요
  → setTimeout(0) fallback 작성

엣지 캐시 60s
  ✅ TTFB 62% 단축
  ⚠️ 신규 상품 추가 후 최대 60s 지연
  → 운영팀 합의(60s 허용)

이 케이스에서 의도적으로 안 한 것:
  - 카테고리 페이지 SPA 전환  — 분기 외 범위
  - HTTP/3 도입               — CDN이 이미 지원
  - service worker 캐싱       — 카테고리 페이지에 비효율
```

---

## 📌 핵심 정리

```
전체 흐름 — 5단계 사이클
  [1] 측정:    Lab(Lighthouse) + Field(CrUX/RUM) 동시
  [2] 진단:    워터폴 + long task + layout shift sources
  [3] 우선순위: 트래픽 × 임팩트 × 작업량 (Ch5-06)
  [4] 수정:    PR 단위로 분리, CI 게이트
  [5] 검증:    RUM에서 28일 p75 변화 + 비즈니스 지표

이번 케이스 핵심 수정 정리
  LCP (3.8 → 1.4s)
    - <img> + preload + fetchpriority="high"
    - AVIF + responsive srcset
    - 엣지 캐시로 TTFB 단축

  INP (420 → 180ms)
    - partytown으로 GTM worker 이전
    - scheduler.yield로 reducer 청킹
    - 필터 옵션 가상화
    - startTransition으로 리렌더 우선순위

  CLS (0.32 → 0.02)
    - 광고 슬롯 min-height 예약
    - 프로모션 배너 SSR
    - 폰트 size-adjust + font-display: optional
    - async 콘텐츠는 사용자 트리거(details)로

검증 자동화
  Lighthouse CI: PR마다 회귀 차단
  RUM 알람: 배포 후 p75 +20% 시 Slack
  분기 OKR: Lab 점수 아닌 Field p75 + 비즈니스 지표

지표를 점수가 아닌 메커니즘으로
  LCP는 워터폴의 결과
  INP는 메인 스레드 점유의 결과
  CLS는 레이아웃 변경의 결과
  → 점수가 아니라 원인을 고친다
```

---

## 🤔 생각해볼 문제

**Q1.** 이 케이스에서 Lab(Lighthouse) LCP는 4.2초였고 Field LCP P75는 3.8초였다. 둘이 다른 이유는 무엇이며, 만약 둘이 반대(Lab Good, Field Poor)였다면 무엇을 의심하겠는가?

**Q2.** AVIF로 전환했더니 모바일 사용자 일부 기기에서 디코딩이 오히려 더 오래 걸려 LCP가 악화됐다는 보고가 있다. 어떻게 진단하고 어떤 fallback 전략을 쓰는가?

**Q3.** 분기 종료 후 카테고리 페이지는 Good이 됐는데 검색 페이지가 NI로 회귀했다. 카테고리 작업의 어떤 부산물이 검색 페이지에 영향을 줄 수 있는가? 어떻게 회귀를 막을 시스템을 설계하는가?

> 💡 **해설**
>
> **Q1.** Lab과 Field 차이의 원인: Lab은 통제된 1회 측정(Moto G4 + Slow 4G simulated), Field는 실제 사용자 28일 분포의 p75. 보통 Lab이 더 나쁘게 나오는 경우(이번 케이스): (a) Lab의 throttling이 실제 사용자 평균보다 더 가혹 — 많은 사용자가 더 좋은 네트워크/디바이스를 가짐. (b) Lab은 첫 방문 — 실제 사용자는 일부 캐시 hit. (c) Lab의 Moto G4 emulation은 CPU 4x slowdown인데 실제 사용자 P75 디바이스는 약간 더 빠를 수 있음. 반대 경우(Lab Good, Field Poor) 의심점: (a) **실제 사용자 환경 다양성** — Lab은 평균적 mobile이지만 Field는 저사양 long tail 포함, 특히 일부 지역에 느린 네트워크 집중. (b) **상호작용 후 발생하는 동적 동작** — Lab은 onload까지만, Field는 사용자가 클릭/스크롤 후 발생하는 LCP 변경(SPA 라우팅 등). (c) **third-party가 사용자 환경에서만 활성화** — 일부 마케팅 태그가 특정 cookie/지역에서만 발화. (d) **A/B 테스트** — Lab은 control 변형, Field는 treatment 포함. 진단: Field RUM을 디바이스/지역/연결 타입별로 segment해서 어느 cohort가 Poor인지 확인 → 해당 cohort 재현 환경에서 Lab 측정.
>
> **Q2.** AVIF 디코딩 비용 진단: (1) DevTools Performance에서 LCP 직전 "Decode Image" 영역의 시간 확인 — JPEG는 빠른 디코더로 ~10ms, AVIF는 동일 해상도에서 50~150ms 걸릴 수 있음(특히 구형 안드로이드). (2) 사용자 cohort별 RUM — Android 9 이하, 저가형 CPU에서 LCP가 오히려 악화. fallback 전략: (a) **picture sources로 우선순위**: source `type="image/avif"` 다음에 `type="image/webp"`, fallback `<img>` JPEG. 브라우저가 디코딩 못하면 자동으로 다음으로. (b) **decoding="async"** hint로 메인 스레드 차단 회피 — 단, LCP 후보엔 적용 시 LCP가 늦어질 수 있으니 신중. (c) **WebP를 기본, AVIF는 capability 검출 후**: User-Agent Client Hints 또는 Accept 헤더 기반 CDN 서빙. WebP가 호환성 좋고 디코딩도 빠르며 AVIF 대비 ~20%만 큰 정도라 대부분 페이지에서 sweet spot. (d) **이미지 해상도 조정**: AVIF 1800w가 디코딩 부담이면 1200w로 낮춰 srcset 제공. (e) **LCP 후보엔 AVIF 안 쓰기**: 압축 효율 조금 포기하더라도 디코딩 빠른 JPEG/WebP를 LCP 후보에만 사용, 나머지(아래쪽 이미지)는 AVIF로 데이터 절감. 측정해서 사이트별 sweet spot 찾는 게 핵심.
>
> **Q3.** 카테고리 작업의 검색 페이지 회귀 원인 후보: (1) **공유 번들 변경** — 카테고리에서 추가한 가상화 라이브러리·새 컴포넌트가 vendor.js에 들어가 모든 페이지의 vendor.js가 커짐 → 검색도 영향. (2) **GTM partytown 부작용** — partytown은 site-wide 적용이라 검색 페이지의 일부 동적 GTM 태그가 호환성 문제로 깨지거나 추가 fetch 발생. (3) **공유 CSS 변경** — size-adjust 폰트 메트릭이 검색 결과 카드 레이아웃에 미세한 변화 → CLS 회귀. (4) **엣지 캐시 정책 변경** — 카테고리 캐시 TTL 추가하면서 다른 라우트 cache key가 의도치 않게 변경. (5) **A/B 테스트 또는 feature flag 충돌**. 시스템 설계: (a) **Lighthouse CI에 검색 페이지 포함** — 카테고리만 게이트하면 다른 페이지 회귀 못 잡음. 트래픽 상위 N개 페이지 그룹 모두 CI에 포함. (b) **RUM 회귀 감지 — 페이지 그룹 단위**: 배포 후 1시간/24시간/7일 시점에 모든 페이지 그룹의 p75 변화 비교, +20% 회귀 시 자동 알람. (c) **번들 분석 CI 게이트** — webpack-bundle-analyzer + size-limit으로 vendor.js 크기 budget 초과 시 PR fail. 새 의존성이 vendor.js에 들어가지 않게 dynamic import 강제. (d) **성능 PR 템플릿**: "이 PR이 영향 줄 수 있는 페이지 그룹" 체크리스트 + Lighthouse 결과 첨부 의무. (e) **분기 리뷰**: 각 페이지 그룹의 Good/NI/Poor 분포를 트래킹하는 분기 대시보드. 회귀 발견 시 즉시 hotfix 또는 롤백 SOP. 근본 원칙: "한 페이지 최적화"는 잘못된 framing이고 "사이트 수준 성능"이 KPI여야 한다.

---

<div align="center">

**[⬅️ 이전: WebPageTest](./05-webpagetest.md)** | **[🏠 홈으로 돌아가기](../README.md)**

</div>
