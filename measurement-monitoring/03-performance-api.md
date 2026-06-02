# Performance API — performance.mark, PerformanceObserver, web-vitals 내부 구현

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `performance.now()`와 `Date.now()`는 무엇이 다르며 왜 둘 다 필요한가?
- `PerformanceObserver`의 `buffered: true`가 없으면 어떤 메트릭을 놓치게 되는가?
- web-vitals 라이브러리는 INP를 어떻게 계산하는가 — 단일 이벤트인가 분포 통계인가?
- `event` entryType과 `first-input` entryType의 차이는 무엇인가?
- `performance.measure()`로 만든 커스텀 메트릭을 RUM 백엔드로 전송하는 표준 패턴은?

---

## 🔍 왜 이게 존재하는가

### 문제: 사용자 환경에서 정확한 시간 측정이 필요하다

```javascript
// 잘못된 방법: Date.now()로 측정
const t0 = Date.now();
doExpensiveWork();
const t1 = Date.now();
console.log('took:', t1 - t0, 'ms');

// 문제:
// 1. Date.now()는 wall clock 기반 → NTP 동기화 시 갑자기 점프 가능
// 2. ms 해상도(브라우저에 따라 5ms 이상 반올림)
// 3. user가 시스템 시간 바꾸면 음수 가능

// 올바른 방법: performance.now()
const t0 = performance.now();
doExpensiveWork();
const t1 = performance.now();
console.log('took:', t1 - t0, 'ms');

// 보장:
// 1. monotonic — 시간이 뒤로 가지 않음
// 2. 마이크로초 해상도 (브라우저별 정밀도 다름, 5μs ~ 100μs)
// 3. 페이지 시작 시점 기준 (navigationStart) → 같은 페이지 내 일관성
```

### Performance API의 두 축

```
1. Timing API (수동 측정)
   performance.now()          현재 시점 (페이지 시작 기준 ms)
   performance.mark()         라벨 찍기 (예: 'app-ready')
   performance.measure()      두 마크 사이 측정 (이름 + 시작/끝)

2. Observer API (자동 수집)
   PerformanceObserver        브라우저가 발행하는 timing 이벤트 구독
   entryTypes:
     'navigation'  페이지 navigation timing
     'resource'    리소스 로드 timing (모든 JS/CSS/이미지)
     'paint'       FP/FCP
     'largest-contentful-paint'  LCP
     'layout-shift'              CLS 후보
     'first-input'               FID (deprecated)
     'event'                     INP source
     'longtask'                  50ms 초과 task
     'measure'                   performance.measure로 만든 entry
     'mark'                      performance.mark로 만든 entry
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: PerformanceObserver를 늦게 등록해서 메트릭 놓침

```javascript
// ❌ 옵저버 등록 전에 발생한 entry는 사라짐
window.addEventListener('load', () => {
  // load 시점이면 FCP, LCP candidate 일부는 이미 발생함
  const po = new PerformanceObserver(list => {
    list.getEntries().forEach(e => console.log(e));
  });
  po.observe({ type: 'paint', /* buffered 없음 */ });
  // FCP entry 이미 발생 → 못 받음
});

// ✅ buffered: true → 옵저버 등록 전 발생한 entry도 수신
const po = new PerformanceObserver(list => {
  list.getEntries().forEach(e => console.log(e));
});
po.observe({ type: 'paint', buffered: true });
// 등록 시점 이전 entry까지 한 번에 받음
```

### Before: performance.measure()를 production에서 안 씀

```javascript
// ❌ "DevTools에서만 쓰는 거 아니야?" — 오해
//
// performance.measure는 production에서도 가치 있음:
//   - PerformanceObserver로 자동 수집 가능
//   - DevTools Performance 탭에 표시됨 (디버그)
//   - RUM 백엔드로 전송해 분포 추적

// ✅ 커스텀 비즈니스 메트릭으로 활용
performance.mark('product-list-fetch-start');
const products = await fetch('/api/products').then(r => r.json());
performance.mark('product-list-fetch-end');

performance.measure(
  'product-list-fetch',
  'product-list-fetch-start',
  'product-list-fetch-end'
);
// → measure entry 생성됨 → RUM이 수집
```

### Before: FID와 INP의 entryType을 혼동

```javascript
// ❌ 두 가지 옵저빙
po.observe({ type: 'first-input', buffered: true });
// → FID (Deprecated as CWV, 2024년 3월부터 INP가 대체)
// → 첫 번째 인터랙션 1건만 측정

// ✅ INP는 'event' entryType + durationThreshold
po.observe({ type: 'event', buffered: true, durationThreshold: 16 });
// → 모든 인터랙션 이벤트 entry 수신
// → 각 entry의 duration이 INP 후보 (모든 interaction의 worst 또는 p98 등)
//
// 'first-input'은 더 이상 핵심이 아니며, 호환을 위해 남아있을 뿐
```

---

## ✨ 올바른 이해와 사용

### After: PerformanceObserver 표준 패턴

```javascript
// 1. 가능한 한 일찍 등록 (head <script>)
// 2. buffered: true 사용 (등록 전 entry도 수신)
// 3. entryType마다 별도 옵저버 권장 (브라우저 호환성)

function observe(type, callback, options = {}) {
  try {
    const po = new PerformanceObserver(list => {
      list.getEntries().forEach(callback);
    });
    po.observe({ type, buffered: true, ...options });
    return po;
  } catch (e) {
    // 미지원 entryType은 throw → 조용히 무시
    return null;
  }
}

observe('largest-contentful-paint', entry => {
  // entry.startTime = LCP 시점(ms)
  // entry.element = 원인 element
  // entry.url = 이미지 URL (이미지가 LCP면)
  // entry.size = element 면적
  console.log('LCP candidate:', entry.startTime, entry.element);
});

observe('layout-shift', entry => {
  if (!entry.hadRecentInput) {
    // 사용자 입력 직후 500ms 내 shift는 제외
    console.log('CLS shift:', entry.value, entry.sources);
  }
});

observe('longtask', entry => {
  console.log('long task:', entry.duration, 'ms', entry.attribution);
});

observe('event', entry => {
  // INP 후보
  console.log('event:', entry.name, entry.duration);
}, { durationThreshold: 16 });
```

### After: web-vitals 라이브러리 사용

```javascript
// 표준은 web-vitals 라이브러리 (Google 제공)
// 직접 PerformanceObserver를 다루는 것보다 안전 (엣지 케이스 모두 처리)

import { onLCP, onINP, onCLS, onFCP, onTTFB } from 'web-vitals';

onLCP(metric => {
  // metric.value: LCP(ms)
  // metric.rating: 'good' | 'needs-improvement' | 'poor'
  // metric.delta: 이전 보고 대비 변화량
  // metric.id: 측정 ID (요청별 unique)
  // metric.entries: 원인 entry 배열
  sendToAnalytics(metric);
});

onINP(metric => {
  // metric.value: INP(ms) — 페이지 생애 동안 worst interaction
  // INP는 누적이라 페이지 종료 시까지 여러 번 보고됨
  sendToAnalytics(metric);
});

onCLS(metric => {
  // metric.value: CLS — 페이지 생애 누적
  // visibilitychange/pagehide 시점에 최종값
  sendToAnalytics(metric);
});

function sendToAnalytics(metric) {
  const body = JSON.stringify(metric);
  navigator.sendBeacon('/rum', body) ||
    fetch('/rum', { body, method: 'POST', keepalive: true });
}
```

---

## 🔬 내부 동작 원리

### 1. performance.now() 동작

```javascript
// performance.now() 반환값:
//   페이지의 timeOrigin(navigationStart) 이후 경과 시간 (ms, 소수점)
//
// 브라우저 구현:
//   monotonic clock (CLOCK_MONOTONIC) 사용 → 시계 동기화 영향 없음
//
// 보안 제한:
//   - 정밀도가 페이지 환경에 따라 다름
//   - Cross-Origin Isolated 페이지 (COOP+COEP): 5μs 정밀도
//   - 일반 페이지: ~100μs 정밀도 (Spectre 완화)
//
// timeOrigin:
//   performance.timeOrigin = 페이지 시작 절대시간 (Unix ms)
//   performance.now() + timeOrigin ≈ Date.now() (대략)

console.log(performance.now());      // 1234.567 (ms since page start)
console.log(performance.timeOrigin); // 1704067200000 (Unix ms)
console.log(performance.now() + performance.timeOrigin);
// → 절대 시점 (Date.now()와 거의 동일)
```

### 2. PerformanceObserver의 buffered 옵션 동작

```javascript
// 브라우저 내부:
//   각 entryType별로 entry buffer(최대 150개 등)를 유지
//   buffered: true → 옵저버가 buffer에 쌓인 entry 즉시 콜백
//   buffered: false (기본) → 옵저버 등록 후 발생한 entry만 콜백
//
// entry buffer 용량 초과:
//   `performance.setResourceTimingBufferSize(N)`로 resource 버퍼 크기 조정
//   초과 시 새 entry는 drop되며 `resourcetimingbufferfull` 이벤트 발생

performance.onresourcetimingbufferfull = () => {
  // buffer가 가득 참 — 처리 후 비움
  performance.clearResourceTimings();
};
```

### 3. web-vitals의 INP 계산 내부

```javascript
// web-vitals/onINP의 내부 로직 (간소화)
//
// INP = "사용자 인터랙션의 worst latency, 단 매우 긴 세션은 p98 변형"

const interactions = new Map();  // interactionId → entry 배열
const MAX_INTERACTIONS = 10;     // 메모리 한계

function processEntry(entry) {
  // entry.interactionId: 같은 인터랙션 그룹의 ID (브라우저가 부여)
  // 예: mousedown + mouseup + click이 같은 interactionId
  if (!entry.interactionId) return;  // INP 후보 아님

  const id = entry.interactionId;
  if (!interactions.has(id)) {
    interactions.set(id, { id, latency: 0, entries: [] });
  }
  const interaction = interactions.get(id);
  // 같은 interaction의 최대 duration 사용
  if (entry.duration > interaction.latency) {
    interaction.latency = entry.duration;
  }
  interaction.entries.push(entry);

  // 최대 MAX_INTERACTIONS 유지 (가장 긴 것들)
  if (interactions.size > MAX_INTERACTIONS) {
    // latency 작은 것부터 제거
    let smallest = null;
    interactions.forEach(i => {
      if (!smallest || i.latency < smallest.latency) smallest = i;
    });
    interactions.delete(smallest.id);
  }
}

function estimateINP() {
  if (interactions.size === 0) return null;
  const sorted = [...interactions.values()].sort((a, b) => b.latency - a.latency);

  // 50 인터랙션마다 worst 1개 제외 → 긴 세션의 outlier 보정
  // 짧은 세션(< 50 interactions): worst (가장 큰 latency)
  // 긴 세션: 더 보수적인 percentile
  const totalInteractions = getTotalInteractionCount();
  const index = Math.min(
    sorted.length - 1,
    Math.floor(totalInteractions / 50)
  );
  return sorted[index].latency;
}

// PerformanceObserver 등록
const po = new PerformanceObserver(list => {
  list.getEntries().forEach(processEntry);
  // 디바운스로 너무 자주 보고하지 않음
});
po.observe({ type: 'event', buffered: true, durationThreshold: 40 });
// 또한 first-input도 같이 관찰 (호환)
po.observe({ type: 'first-input', buffered: true });
```

### 4. 'event' entry의 구조

```javascript
po.observe({ type: 'event', buffered: true, durationThreshold: 16 });
//
// EventTiming entry 필드:
//   name              'click', 'keydown', 'pointerup' 등 이벤트 타입
//   startTime         이벤트가 큐에 들어간 시점 (ms)
//   processingStart   브라우저가 핸들러 실행 시작한 시점
//   processingEnd     핸들러 실행 끝난 시점
//   duration          startTime ~ presentationTime 까지 (16ms 단위로 반올림)
//   interactionId     같은 인터랙션의 식별자 (없으면 0)
//   target            이벤트 target element
//
// 분해:
//   Input Delay        = processingStart - startTime
//   Processing Time    = processingEnd - processingStart
//   Presentation Delay = duration - (processingEnd - startTime)
//
//   합 = duration = INP latency
//
// durationThreshold 의미:
//   해당 ms 이상인 event만 entry로 발행 (성능 위해)
//   기본 104ms, web-vitals는 40ms로 낮춤
//   16ms 이하 빠른 인터랙션은 INP에 영향 없음
```

### 5. CLS — layout-shift entry

```javascript
po.observe({ type: 'layout-shift', buffered: true });
//
// LayoutShift entry 필드:
//   value             impact fraction × distance fraction
//   hadRecentInput    사용자 입력 직후 500ms 내 발생한 shift (제외 대상)
//   sources           shift 원인 element 배열
//                     [{ node, currentRect, previousRect }, ...]
//   startTime         shift 발생 시점
//
// CLS 점수 = session window의 최대 shift 합
// session window:
//   - 최대 5초 동안의 shift들을 묶음
//   - shift 간 1초 이상 gap이면 새 window
//   - 모든 window의 최대값이 CLS

let cls = 0;
let sessionValue = 0;
let sessionEntries = [];

po.observe({ type: 'layout-shift', buffered: true });

const observer = new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (entry.hadRecentInput) return;
    const firstEntry = sessionEntries[0];
    const lastEntry = sessionEntries[sessionEntries.length - 1];

    if (sessionValue &&
        entry.startTime - lastEntry.startTime < 1000 &&
        entry.startTime - firstEntry.startTime < 5000) {
      sessionValue += entry.value;
      sessionEntries.push(entry);
    } else {
      sessionValue = entry.value;
      sessionEntries = [entry];
    }
    if (sessionValue > cls) cls = sessionValue;
  });
});
```

### 6. performance.mark/measure로 커스텀 메트릭

```javascript
// 사용 시나리오: SPA에서 라우트 전환 시간 측정

// route start
performance.mark(`route-start:${route}`);

// 라우트 진입 완료 시
performance.mark(`route-end:${route}`);
performance.measure(
  `route-transition:${route}`,
  `route-start:${route}`,
  `route-end:${route}`
);

// PerformanceObserver로 자동 수집
new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (entry.name.startsWith('route-transition:')) {
      sendToRUM({
        metric: 'route-transition',
        route: entry.name.split(':')[1],
        duration: entry.duration,
      });
    }
  });
}).observe({ type: 'measure', buffered: true });

// 메모리 관리 (오래된 mark/measure 정리)
performance.clearMarks(`route-start:${route}`);
performance.clearMarks(`route-end:${route}`);
performance.clearMeasures(`route-transition:${route}`);
```

---

## 💻 실험으로 확인하기

### 실험 1: buffered vs non-buffered 차이

```javascript
// HTML head에 즉시 실행
<script>
  // 1. buffered: false — 즉시 발생한 paint는 놓침
  const po1 = new PerformanceObserver(list => {
    console.log('non-buffered:', list.getEntries().map(e => e.name));
  });
  po1.observe({ type: 'paint' });  // buffered 없음
</script>

<!-- 페이지 로드 후 ... -->

<script>
  // 2. buffered: true — 등록 전 entry도 수신
  const po2 = new PerformanceObserver(list => {
    console.log('buffered:', list.getEntries().map(e => e.name));
  });
  po2.observe({ type: 'paint', buffered: true });
  // → 'first-paint', 'first-contentful-paint' 즉시 수신
</script>
```

### 실험 2: long task 자동 감지

```javascript
const lt = new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    console.log(`long task: ${entry.duration.toFixed(1)}ms`,
      'attribution:', entry.attribution);
  });
});
lt.observe({ type: 'longtask', buffered: true });

// 일부러 long task 생성
function blockMain(ms) {
  const start = performance.now();
  while (performance.now() - start < ms) { /* spin */ }
}
blockMain(120);
// 콘솔: "long task: 120.0ms"
//
// attribution은 보통 'unknown' 또는 cross-origin script일 때 정보 부족
// same-origin script만 자세한 정보(name, sourceURL) 제공
```

### 실험 3: INP 측정 — 인터랙션별 latency 분해

```javascript
new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (!entry.interactionId) return;
    const inputDelay = entry.processingStart - entry.startTime;
    const processing = entry.processingEnd - entry.processingStart;
    const presentation = (entry.startTime + entry.duration) - entry.processingEnd;

    console.table({
      event: entry.name,
      total: entry.duration.toFixed(0),
      inputDelay: inputDelay.toFixed(0),
      processing: processing.toFixed(0),
      presentation: presentation.toFixed(0),
    });
    // 분해를 보면 어느 단계가 느린지 파악:
    //   inputDelay 큼     → 메인 스레드 long task가 사용자 클릭 시점에 진행 중
    //   processing 큼     → 핸들러 코드 자체가 무거움
    //   presentation 큼   → 핸들러 후 paint까지 또 다른 task가 있음
  });
}).observe({ type: 'event', buffered: true, durationThreshold: 16 });
```

### 실험 4: 커스텀 measure를 RUM으로 전송

```javascript
// 라우트 시작 시
performance.mark('hero-image-load-start');

heroImg.addEventListener('load', () => {
  performance.mark('hero-image-loaded');
  performance.measure(
    'hero-image-load',
    'hero-image-load-start',
    'hero-image-loaded'
  );
});

// 자동 수집기
new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (entry.entryType === 'measure') {
      navigator.sendBeacon('/rum/measure', JSON.stringify({
        name: entry.name,
        duration: entry.duration,
        startTime: entry.startTime,
        ts: Date.now(),
      }));
    }
  });
}).observe({ type: 'measure', buffered: true });
```

---

## 📊 before/after 정량 비교

### Case: SPA 라우트 전환 진단

```
초기 — 측정 없음:
  사용자: "상품 페이지 클릭 후 화면 뜨기까지 한참 걸려요"
  개발자: "그래요? 제 환경에선 빠른데..."
  → 데이터 없음, 추측만

커스텀 measure 도입:
  performance.mark('route-click')
  performance.mark('route-rendered')
  performance.measure('route-transition', ...)

  RUM 수집 1주일:
  /product 라우트 transition:
    p50: 420ms
    p75: 980ms
    p95: 3,200ms  ← 일부 사용자 매우 느림

  차원 분할:
    연결 4g:   p75 540ms
    연결 3g:   p75 2,800ms  ← 원인
    deviceMemory <=2GB: p75 3,100ms

추가 측정 (단계 세분화):
  measure('route-fetch', click → 응답)
  measure('route-parse', 응답 → JSON parse 완료)
  measure('route-render', parse → DOM 그려짐)

  진단:
    route-fetch    p75 380ms  → API 호출 자체는 빠름
    route-parse    p75 120ms  → 정상
    route-render   p75 1,800ms  ← 원인: 큰 리스트 렌더
    → 가상 스크롤 도입 + 초기 50개만 렌더 → render p75 320ms
    → 전체 transition p75 980 → 320ms (67% 개선)
```

---

## 🤔 트레이드오프

```
Performance API 직접 사용:
  ✅ 가볍고 의존성 없음
  ✅ 정밀한 제어
  ❌ 엣지 케이스(visibility/bfcache) 직접 처리
  ❌ 브라우저 호환성 매트릭스 직접 관리

web-vitals 라이브러리:
  ✅ ~3KB gzip, 검증된 구현
  ✅ INP, CLS의 복잡한 로직 처리됨
  ✅ visibilitychange/pagehide 처리됨
  ❌ 외부 의존성 (CSP 영향)
  → CWV 측정은 web-vitals 권장, 커스텀 측정은 직접

mark/measure 남용:
  ✅ 정밀한 단계별 측정
  ❌ measure 너무 많으면 메모리 증가
  ❌ DevTools Performance 탭 어수선
  → 핵심 단계 몇 개만 (5~10개)

샘플링:
  CWV는 비싸지 않음 → 100% 수집 권장
  커스텀 measure는 페이지 종류별 결정
  매우 트래픽 큰 사이트는 1~10% 샘플링도 무방
```

---

## 📌 핵심 정리

```
시간 측정
  performance.now()    monotonic, 마이크로초 정밀도, 페이지 시작 기준
  performance.timeOrigin  Unix ms 기준점
  Date.now()  wall clock, ms, NTP 영향 받음

PerformanceObserver
  entryType:
    paint                FP/FCP
    largest-contentful-paint
    layout-shift         CLS 후보
    first-input          FID (deprecated)
    event                INP source
    longtask             50ms 초과 task
    navigation/resource  로드 timing
    mark/measure         커스텀
  buffered: true        등록 전 entry 수신 (필수)

INP 계산 (web-vitals)
  'event' entry의 interactionId별 worst latency
  세션 길이 따라 worst → 50개당 1개 outlier 제외 (p98 근사)
  pagehide/visibilitychange 시점에 최종 보고

EventTiming 분해
  Input Delay     processingStart - startTime
  Processing      processingEnd - processingStart
  Presentation    duration - (processingEnd - startTime)

커스텀 메트릭
  performance.mark/measure → measure entry → Observer 수집 → RUM 전송
  navigator.sendBeacon으로 unload 시 안전 전송
```

---

## 🤔 생각해볼 문제

**Q1.** `PerformanceObserver`를 페이지 로드 후 `setTimeout(..., 5000)`으로 등록하면서 `buffered: true`를 줬다. 5초 전에 발생한 LCP entry를 받을 수 있는가? CLS는?

**Q2.** `web-vitals.onINP` 콜백이 한 페이지에서 여러 번 호출된다. 같은 `metric.id`인데도 `metric.value`가 변한다. 어떻게 처리해야 RUM 백엔드가 중복 카운트하지 않는가?

**Q3.** `performance.measure('foo', 'start', 'end')`를 100,000번 호출하면 어떤 일이 생기는가? 메모리 영향과 측정 정밀도 영향은?

> 💡 **해설**
>
> **Q1.** LCP는 받을 수 있고, CLS는 일부만 받는다. LCP entry는 페이지 전체 생애 동안 buffer에 유지되며 `buffered: true`로 등록하면 5초 전이라도 모두 받는다. 단, LCP는 사용자 인터랙션이나 스크롤 시 새 entry가 더 이상 안 나온다 — 그 시점까지의 모든 candidate는 받음. CLS의 `layout-shift` entry는 buffer 크기 제한이 있어 매우 많은 shift가 발생했다면 일부가 drop될 수 있다. 또한 web-vitals처럼 세션 window 계산을 옵저버 콜백에서 누적해야 하는데, 5초 동안 누적할 기회를 놓치면 중간 계산값이 부정확할 수 있다. 결론: 모든 PerformanceObserver는 가능한 한 일찍(HTML head <script>) 등록해야 한다. 늦게 등록하면 buffered가 있어도 누락/오류가 발생할 수 있다.
>
> **Q2.** web-vitals의 INP는 누적적 메트릭이라 사용자가 더 느린 인터랙션을 일으킬 때마다 콜백이 재호출되며, `metric.id`는 같지만 `metric.value`(현재 worst INP)와 `metric.delta`(이전 보고 대비 증가량)가 업데이트된다. 백엔드 처리: (a) `metric.id`를 키로 사용하고 새 보고가 오면 덮어쓴다(upsert) — DB에 페이지뷰당 1행. (b) 또는 `metric.delta`만 누적 저장하고 최종은 합. (c) 더 안전한 방법: pagehide/visibilitychange 시점의 "최종" 값만 전송하도록 web-vitals의 `reportAllChanges: false`(기본)를 유지하고, 마지막 보고를 final로 처리. id를 무시하고 모두 새 record로 저장하면 한 페이지뷰가 여러 번 카운트되어 분포가 왜곡된다.
>
> **Q3.** 메모리 영향이 크고 측정 자체도 느려진다. (a) 메모리: 각 mark는 PerformanceMark entry로 buffer에 저장(name, startTime, detail 포함). 100,000개면 수십 MB 이상. measure entry도 동일. (b) 측정 정밀도: mark 자체는 ~수μs로 매우 빠르지만 100,000번 × μs = 수백 ms의 누적 시간이 측정 외 비용으로 소비. 게다가 measure는 mark 검색(name 기반)이 있어 O(n) 또는 O(log n)으로 mark 수가 많을수록 느려짐. (c) DevTools Performance 탭이 entry로 가득 차 분석 불가. 권장: 핵심 단계 5~10개만 사용. 반복 측정은 (i) `performance.clearMarks/clearMeasures`로 주기적 정리, (ii) 라벨에 동적 id를 붙이고 측정 완료 즉시 clear, (iii) 100% 측정 대신 샘플링(예: 1% 페이지뷰에서만 상세 measure).

---

<div align="center">

**[⬅️ Lighthouse 해석법](./02-lighthouse-deep-dive.md)** | **[RUM 구축 ➡️](./04-rum.md)**

</div>
