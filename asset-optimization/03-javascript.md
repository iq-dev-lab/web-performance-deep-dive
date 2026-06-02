# JavaScript 최적화 — 번들 크기·tree-shaking·코드 스플리팅의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 번들 크기 1MB가 모바일에서 LCP를 몇 ms 늘리는가 — 다운로드와 파싱·컴파일을 분리하면?
- tree-shaking이 작동하려면 어떤 조건(ES module, sideEffects, pure 함수)이 필요한가?
- `React.lazy` + `Suspense`로 라우트 단위 코드 스플리팅이 동작하는 메커니즘은?
- dynamic `import()`를 인터랙션 시점에 호출하면 어떤 워터폴 변화가 생기는가?
- moment.js 같은 무거운 라이브러리를 측정·교체하는 워크플로는?

---

## 🔍 왜 이게 존재하는가

### 문제: JS는 전송 후 파싱·컴파일·실행 단계가 더 길다

```
모바일 미드레인지(Moto G4, 4G):
  100KB JS 다운로드:    ~300ms (4G 대역폭)
  100KB JS 파싱:        ~200ms
  100KB JS 컴파일:      ~150ms
  100KB JS 실행:        가변 (수십 ms ~ 수 초)
  → 총 메인 스레드 점유: ~650ms+

데스크탑(M1 Mac, WiFi):
  100KB JS:             ~50ms 전체
  → ~13배 빠름

핵심: JS는 다운로드 시간보다 파싱·컴파일·실행이 더 길다.
     크기 1MB → 모바일에서 LCP +2~3초.
     인터랙티브 지연 → INP P75 악화.
```

```
JS 최적화 4가지 축:
  [1] 줄이기: tree-shaking, 가벼운 대안
  [2] 쪼개기: 라우트/컴포넌트 단위 코드 스플리팅
  [3] 미루기: dynamic import, prefetch
  [4] 분산:   Web Worker, partytown (자세히는 ../inp-interaction/04-task-splitting.md)
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: lodash 전체를 import

```javascript
// ❌ 전체 import (70KB+)
import _ from 'lodash';
_.debounce(fn, 200);

// ❌ "named import"지만 tree-shaking 안 되는 패키지
import { debounce } from 'lodash';  // 여전히 70KB
// lodash는 CommonJS 빌드 → bundler가 dead code elimination 불가
```

### Before: 모든 컴포넌트를 초기 번들에 포함

```javascript
// ❌ 초기 번들에 모든 라우트 포함
import HomePage from './pages/Home';
import DashboardPage from './pages/Dashboard';
import SettingsPage from './pages/Settings';
import ChartPage from './pages/Chart';   // chart.js 200KB 포함
import EditorPage from './pages/Editor'; // CodeMirror 500KB 포함

// 초기 JS: ~1.2MB
// 사용자가 Home에만 들어와도 모든 페이지 코드 다운로드
```

### Before: third-party를 무지성으로 추가

```javascript
// ❌ 작은 기능을 위해 거대 라이브러리
import moment from 'moment';  // 290KB
const formatted = moment(date).format('YYYY-MM-DD');

// 더 가벼운 대안:
// date-fns:  format 함수만 ~6KB
// dayjs:     ~7KB
// Intl.DateTimeFormat (브라우저 네이티브): 0KB
```

### Before: dynamic import를 페이지 로드 시점에 호출

```javascript
// ❌ dynamic import의 의미 없음 — 페이지 로드 시 즉시 호출
useEffect(() => {
  import('./HeavyChart').then(({ HeavyChart }) => {
    setChartLib(HeavyChart);
  });
}, []);

// → 코드 스플리팅은 됐지만 초기 로드 시점에 다운로드
// → 사용자가 차트를 안 봐도 이미 다운로드 완료
```

---

## ✨ 올바른 이해와 사용

### After: tree-shakable한 named import

```javascript
// ✅ ES module + named import + sideEffects: false
import { debounce } from 'lodash-es';  // ESM 빌드만 가능
// bundler가 debounce 함수만 추출 (~2KB)

// 또는 sub-path import
import debounce from 'lodash/debounce';  // 단일 모듈 (~3KB)
```

### After: 라우트 단위 코드 스플리팅 (React)

```javascript
// ✅ React.lazy + Suspense
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const HomePage      = lazy(() => import('./pages/Home'));
const DashboardPage = lazy(() => import('./pages/Dashboard'));
const ChartPage     = lazy(() => import('./pages/Chart'));
const EditorPage    = lazy(() => import('./pages/Editor'));

export function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/"          element={<HomePage />} />
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/chart"     element={<ChartPage />} />
        <Route path="/editor"    element={<EditorPage />} />
      </Routes>
    </Suspense>
  );
}

// 빌드 결과:
//   main.[hash].js          120KB (App + Router)
//   home.[hash].js           30KB (필요 시 fetch)
//   dashboard.[hash].js     180KB
//   chart.[hash].js         220KB
//   editor.[hash].js        520KB
// → 첫 방문 시 main + home만 다운, 다른 라우트는 lazy
```

### After: Next.js 자동 코드 스플리팅

```jsx
// pages/dashboard.tsx — Pages Router
// App Router(app/dashboard/page.tsx)도 동일 원리

// Next.js는 페이지별로 자동 코드 스플리팅
// pages/index.tsx       → /         (chunk-home.js)
// pages/dashboard.tsx   → /dashboard (chunk-dashboard.js)

// 동적 컴포넌트는 next/dynamic
import dynamic from 'next/dynamic';

const HeavyChart = dynamic(() => import('@/components/HeavyChart'), {
  loading: () => <Spinner />,
  ssr: false,  // 클라이언트에서만 로드 (window 의존 라이브러리)
});

export default function Page() {
  return (
    <>
      <h1>대시보드</h1>
      <HeavyChart />  {/* 페이지 진입 시 fetch */}
    </>
  );
}
```

### After: 인터랙션 시점 dynamic import

```javascript
// ✅ 사용자 액션 시점에 다운로드 시작
function OpenChartButton() {
  const [Chart, setChart] = useState(null);

  async function handleClick() {
    if (!Chart) {
      // 첫 클릭 시점에 chunk 다운로드 시작
      const { Chart: C } = await import('./HeavyChart');
      setChart(() => C);
    }
  }

  return (
    <>
      <button onClick={handleClick}>차트 보기</button>
      {Chart && <Chart />}
    </>
  );
}

// 사용자가 버튼을 누르지 않으면 chart 코드는 영원히 다운로드 안 됨
// 누른 후에는 chunk fetch 시간만큼 지연 → prefetch로 보완 가능
```

```javascript
// 사용자가 누를 "가능성이 있을 때" 미리 prefetch
<button
  onMouseEnter={() => import(/* webpackPrefetch: true */ './HeavyChart')}
  onClick={handleClick}>
  차트 보기
</button>
```

---

## 🔬 내부 동작 원리

### 1. tree-shaking이 작동하는 조건

```javascript
// 조건 1: ES Module 문법 (import/export)
// ESM은 정적 분석 가능 — 어떤 export가 import되었는지 빌드 시점에 확정

// utils.js (ESM)
export function add(a, b) { return a + b; }
export function multiply(a, b) { return a * b; }

// app.js
import { add } from './utils.js';
console.log(add(1, 2));

// bundler가 multiply를 제거 → 번들에서 사라짐


// 조건 2: package.json의 sideEffects: false
{
  "name": "my-lib",
  "sideEffects": false  // "이 패키지의 모듈을 import만 하고 안 써도 안전"
}

// sideEffects가 true이거나 미지정이면 bundler가 보수적으로 동작:
// import './polyfill.js'; ← 부수 효과 가능성으로 제거 안 함

// 일부 파일만 사이드이펙트 있는 경우
{
  "sideEffects": ["*.css", "./src/polyfills.js"]
}
```

```javascript
// 조건 3: pure call annotation
// 함수 호출의 결과를 변수에 할당했지만 그 변수를 안 쓰면
// bundler는 함수에 부수효과가 없다고 *보장*해야 제거 가능

// /*#__PURE__*/ 주석으로 표시 가능
const result = /*#__PURE__*/ heavyCalculation();  // 미사용 시 제거 가능

// React, Redux 등이 라이브러리 빌드 시 자동 삽입
```

### 2. CommonJS가 tree-shaking을 못 하는 이유

```javascript
// CommonJS는 동적 import
const utils = require('./utils.js');  // 객체 반환
utils.add(1, 2);

// require는 함수 호출 — 런타임에 어떤 키가 접근될지 모름
// bundler가 정적 분석 불가 → 전체 모듈 포함

// 해결:
// - lodash → lodash-es (ESM 빌드 사용)
// - moment → date-fns / dayjs (ESM 네이티브)
// - 라이브러리 선택 시 "exports" 필드와 ESM 빌드 확인
```

### 3. React.lazy + Suspense의 동작

```javascript
// React.lazy 내부 구현 개념
function lazy(loader) {
  let status = 'pending';
  let result;
  let promise = loader().then(
    (mod) => { status = 'resolved'; result = mod.default; },
    (err) => { status = 'rejected'; result = err; }
  );

  return function LazyComponent(props) {
    if (status === 'pending') throw promise;  // ← Suspense가 catch
    if (status === 'rejected') throw result;
    return React.createElement(result, props);
  };
}

// Suspense는 children render 중 throw된 Promise를 catch
// → fallback 렌더링 → Promise resolve 시 다시 render
```

```
워터폴:
  [1] /dashboard 라우트 진입
  [2] React가 <DashboardPage /> 렌더 시도
  [3] lazy()가 promise throw → Suspense가 catch
  [4] <Spinner /> 렌더
  [5] 백그라운드에서 dashboard.[hash].js fetch
  [6] fetch 완료 → React re-render → DashboardPage 표시
```

### 4. webpack/Vite의 코드 스플리팅 메커니즘

```javascript
// dynamic import는 bundler에게 "여기서 chunk 분리" 신호
const Module = await import('./feature');

// webpack 동작:
// 1. dependency graph에서 './feature'와 그 의존성을 별도 chunk로 분리
// 2. main bundle에는 chunk URL만 포함
// 3. import() 실행 시 <script> 태그 동적 삽입 → fetch
//    또는 fetch() + new Function(text) (CSP 환경)

// 빌드 결과
// main.js:
//   var feature = () => __webpack_require__.e('feature-abc123')
//     .then(__webpack_require__.bind(__webpack_require__, './src/feature.js'));
// feature-abc123.js: 실제 모듈 코드

// magic comments로 chunk 이름/prefetch 제어
import(
  /* webpackChunkName: "chart" */
  /* webpackPrefetch: true */
  /* webpackPreload: true */
  './HeavyChart'
);

// webpackPrefetch: 브라우저 idle 시 fetch (link rel=prefetch)
// webpackPreload: 즉시 병렬 fetch (link rel=preload)
```

### 5. 라이브러리 크기 분석

```bash
# 빌드 산출물 시각화 — webpack-bundle-analyzer
$ npm install -D webpack-bundle-analyzer
# webpack.config.js
plugins: [new BundleAnalyzerPlugin()]
$ npm run build
# → http://localhost:8888 treemap 시각화

# Vite는 rollup-plugin-visualizer
$ npm install -D rollup-plugin-visualizer
# vite.config.ts
plugins: [visualizer({ open: true })]

# 패키지 단위 크기 사전 확인
$ npx bundlephobia moment
# moment: 71.5KB minified, 17.4KB gzipped

# CLI로 트리 탐색
$ npx source-map-explorer dist/main.js
```

### 6. 모바일 CPU의 파싱·컴파일 비용

```
V8 엔진의 JS 처리 단계:
  [1] Parse:    소스 → AST (~수십 ms / 100KB)
  [2] Compile:  AST → bytecode (Ignition interpreter)
  [3] Execute:  bytecode 실행
  [4] Optimize: hot path를 TurboFan으로 최적화 컴파일 (백그라운드)

Lighthouse "JavaScript execution time" 지표:
  파싱 + 컴파일 + 실행 합계
  모바일에서 1초 이상이면 INP 위험

스크립트 streaming compilation:
  네트워크에서 받으며 동시에 파싱 (Chrome)
  → 다운로드와 파싱이 부분 병렬화
  → 그래도 큰 번들은 메인 스레드 점유

scheduler.yield()로 작업 분할은 ../inp-interaction/04-task-splitting.md 참조
```

---

## 💻 실험으로 확인하기

### 실험 1: tree-shaking 효과 측정

```javascript
// case A: 잘못된 import
// app.js
import _ from 'lodash';
console.log(_.debounce);

// case B: ESM named import
// app.js
import { debounce } from 'lodash-es';
console.log(debounce);

// case C: sub-path
// app.js
import debounce from 'lodash/debounce';
console.log(debounce);
```

```bash
$ npm run build && ls -lh dist/main.js
# A: 73KB  (lodash 전체 포함)
# B:  3KB  (debounce만)
# C:  3KB  (debounce만)
```

### 실험 2: 라우트 코드 스플리팅 확인

```javascript
// Before: 정적 import
import DashboardPage from './pages/Dashboard';

// After: lazy
const DashboardPage = lazy(() => import('./pages/Dashboard'));
```

```bash
$ npm run build
# Before: main.js 1.2MB
# After:  main.js 320KB + dashboard.[hash].js 880KB (라우트 진입 시만 fetch)

# Lighthouse "Total Blocking Time"
# Before: 1820ms
# After:  240ms
```

### 실험 3: dynamic import의 워터폴 관찰

```javascript
// DevTools Performance 패널 + Network 탭
// 페이지 로드 직후: main.js만 다운로드
// 버튼 클릭: chart.[hash].js fetch 시작
// fetch 완료: 차트 렌더링

// 측정 코드
async function handleClick() {
  performance.mark('chunk-start');
  const { Chart } = await import('./HeavyChart');
  performance.mark('chunk-end');
  performance.measure('chunk-fetch', 'chunk-start', 'chunk-end');
  console.log(performance.getEntriesByName('chunk-fetch')[0].duration);
}
```

### 실험 4: 라이브러리 교체 효과

```javascript
// Before
import moment from 'moment';
import 'moment/locale/ko';
const s = moment(date).locale('ko').format('YYYY-MM-DD HH:mm');
// 번들: +345KB

// After (date-fns)
import { format } from 'date-fns';
import { ko } from 'date-fns/locale';
const s = format(date, 'yyyy-MM-dd HH:mm', { locale: ko });
// 번들: +18KB (-95%)

// After (네이티브)
const s = new Intl.DateTimeFormat('ko-KR', {
  year: 'numeric', month: '2-digit', day: '2-digit',
  hour: '2-digit', minute: '2-digit',
}).format(date);
// 번들: +0KB
```

---

## 📊 before/after 정량 비교

```
사례: React SPA (10개 라우트, 평균 5KB 페이지 + 무거운 라이브러리)

Before:
  main.js:           1.4MB (모든 페이지 + lodash + moment + chart.js + editor)
  파싱·컴파일(M G4): ~2.8s
  LCP:               4.6s
  TBT:               1820ms
  INP P75:           340ms

After (단계별):
  Step 1: lodash → lodash-es + named import   → 1.4MB → 1.32MB
  Step 2: moment → date-fns                   → 1.32MB → 1.0MB
  Step 3: 라우트 splitting (React.lazy)        → 1.0MB → 280KB initial
  Step 4: chart/editor을 dynamic import        → 280KB initial 유지
  Step 5: prefetch hover로 체감 지연 제거

  initial.js:        280KB (-80%)
  파싱·컴파일:       ~560ms
  LCP:               1.8s (-61%)
  TBT:               180ms (-90%)
  INP P75:           120ms (-65%)
```

```
빌드 도구 비교 — 자세한 내용은 frontend-build-tools 레포 참조:
  https://github.com/dev-book-lab/frontend-build-tools-deep-dive

  Webpack:  성숙, 풍부한 ecosystem, 느린 빌드
  Vite:     ESM dev server, esbuild + Rollup, 빠른 HMR
  esbuild:  Go 기반, 매우 빠름, plugin 생태계 작음
  Rollup:   라이브러리 빌드에 최적, tree-shaking 우수
  Turbopack: Rust 기반, Next.js 통합

  코드 스플리팅·tree-shaking 메커니즘은 본질적으로 유사
```

---

## 🤔 트레이드오프

```
라우트 코드 스플리팅:
  ✅ 초기 번들 대폭 축소
  ❌ 라우트 전환 시 chunk fetch 지연
  → prefetch (link rel=prefetch, hover, viewport)로 보완

dynamic import:
  ✅ 사용하지 않는 코드는 전송 안 됨
  ❌ 사용 시점 지연 (fetch + parse)
  → preload/prefetch와 조합

가벼운 대안 도입:
  ✅ 즉각적인 KB 절감
  ❌ API 변경, 기능 누락 가능 (moment → date-fns: timezone 별도)
  → 사용 사례를 정확히 매핑 후 교체

Web Worker로 이전:
  ✅ 메인 스레드 보호 (INP)
  ❌ 메시지 전송 직렬화 비용
  ❌ DOM 접근 불가
  → 무거운 계산(파싱, 이미지 처리)에만

partytown (서드파티 → worker):
  ✅ GA/GTM/Hotjar을 메인 스레드 밖으로
  ❌ 일부 스크립트 비호환 (직접 DOM 접근)
  ❌ 디버깅 복잡
  → 자세히는 ../05-third-party.md
```

---

## 📌 핵심 정리

```
번들 크기 영향
  모바일: 100KB ≈ 다운로드 300ms + 파싱·컴파일 350ms
  데스크탑보다 10배 무거운 비용
  LCP, TBT, INP 모두에 영향

tree-shaking 조건
  ES Module (import/export)
  package.json sideEffects: false
  /*#__PURE__*/ 어노테이션
  lodash → lodash-es, moment → date-fns

코드 스플리팅
  라우트 단위: React.lazy + Suspense, Next.js 자동
  컴포넌트 단위: next/dynamic, React.lazy
  인터랙션 단위: dynamic import() at event handler
  prefetch / preload로 체감 지연 최소화

라이브러리 분석
  bundlephobia로 사전 확인
  webpack-bundle-analyzer / rollup-plugin-visualizer
  대안: date-fns, dayjs, preact, valtio 등 경량 라이브러리

연관 문서
  메인 스레드 분할: ../inp-interaction/04-task-splitting.md
  빌드 도구 상세:   frontend-build-tools-deep-dive 레포
  서드파티 격리:    ./05-third-party.md
```

---

## 🤔 생각해볼 문제

**Q1.** `lodash` 대신 `lodash-es`를 쓰면 tree-shaking이 자동으로 되는가? 그런데 빌드 결과가 여전히 큰 이유는 무엇이며 어떻게 진단하는가?

**Q2.** `React.lazy(() => import('./Page'))`로 라우트를 분리했더니 라우트 전환 시 1초 white screen이 생긴다. CSR 환경에서 어떤 두 가지 기법으로 해소할 수 있는가?

**Q3.** 차트 라이브러리(220KB)를 dynamic import로 분리했는데, 일부 사용자는 "차트 클릭 후 표시되기까지 3초 걸린다"고 한다. 네트워크 워터폴을 어떻게 분석하고 무엇을 개선하겠는가?

> 💡 **해설**
>
> **Q1.** `lodash-es`는 ESM 빌드이므로 named import 시 tree-shaking이 작동한다. 하지만 (1) `babel-preset-env`이 ESM을 CJS로 변환하도록 설정되어 있거나(`targets`에 오래된 브라우저 포함), (2) `tsconfig.json`의 `module: "commonjs"`로 TypeScript가 ESM을 CJS로 컴파일하거나, (3) `sideEffects` 필드가 누락된 의존성이 트리 위에 있으면 tree-shaking이 실패한다. 진단: `webpack-bundle-analyzer`로 treemap을 보면 lodash가 큰 덩어리로 잡힌다. webpack의 `optimization.usedExports: true`와 `sideEffects: true`를 활성화하고, output에 `// unused harmony export ...` 주석이 보이는지 확인. Vite에서는 `vite build --mode production`에서 자동 처리되지만 transitive dependency가 CJS면 여전히 안 된다. `npx are-the-types-wrong`이나 `publint`로 패키지의 export 형태 점검 가능.
>
> **Q2.** 두 가지 기법: **(1) Prefetch / Preload**: 라우트 링크의 hover 또는 IntersectionObserver로 viewport 진입 시점에 미리 chunk fetch. `<Link onMouseEnter={() => import('./Page')}>` 또는 Next.js의 `<Link prefetch>` 자동. webpack magic comment `/* webpackPrefetch: true */`도 동일 역할. **(2) Skeleton/Suspense fallback**: white screen 대신 의미 있는 fallback UI(스켈레톤, 이전 페이지 페이드아웃)로 체감 지연 감소. React 18의 `useTransition`을 함께 쓰면 fetch 동안 이전 페이지를 유지하고 새 페이지가 준비되면 교체할 수 있어 깜빡임 최소화. 근본적으로는 SSR/SSG(Next.js, Remix)로 첫 페인트를 HTML에서 제공하면 client navigation도 자연스럽게 가속된다.
>
> **Q3.** 분석 단계: DevTools Performance 패널 녹화 후 (a) 클릭 이벤트 시점, (b) chunk fetch 시작/종료, (c) 파싱·컴파일, (d) 첫 렌더까지의 워터폴을 본다. 3초 중 어느 단계가 큰지에 따라 처방이 다르다. 만약 fetch가 길다면: (1) CDN에 chunk 배포(Vercel/Netlify edge), (2) `webpackPreload` 또는 `<link rel="modulepreload">`로 클릭 전에 미리 다운, (3) chunk gzip/Brotli 압축 확인. 만약 파싱·컴파일이 길다면: (1) 차트 라이브러리를 더 가벼운 것(`uPlot`, `Chart.js` 대신 `recharts → visx`)으로 교체, (2) 차트 컴포넌트 자체를 `React.memo` + 데이터 변환을 Web Worker로 이전. 만약 첫 렌더가 길다면: (1) 데이터가 도착하기 전에 skeleton, (2) `Suspense`로 데이터 fetch와 코드 fetch 병렬화. 가장 흔한 원인은 (1) 모바일 CPU의 파싱 시간 — 220KB는 모바일에서 ~500ms 파싱.

---

<div align="center">

**[⬅️ 이전: 폰트](./02-fonts.md)** | **[다음: CSS ➡️](./04-css.md)**

</div>
