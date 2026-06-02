# Long Task — 메인 스레드를 묶는 50ms 규칙

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 하필 50ms인가? 16.67ms(60fps)와 50ms 사이에는 어떤 관계가 있는가?
- Long Task API의 `entryTypes: ['longtask']`는 무엇을 잡고 무엇을 놓치는가? `long-animation-frame`과 어떻게 다른가?
- attribution(culprit script)은 어떤 정보를 주며, 왜 third-party 스크립트는 종종 "unknown"으로 보이는가?
- 메인 스레드를 점유하는 4가지 주요 원인은 무엇이며 각각 어떻게 식별하는가?
- 매크로태스크(macrotask)가 어떻게 long task가 되는가 — 이벤트 루프 관점에서.

---

## 🔍 왜 이게 존재하는가

### 문제: 메인 스레드를 점유한 사람이 곧 응답성을 파괴한 사람이다

```
브라우저 메인 스레드의 역할:
  - JavaScript 실행
  - DOM 조작, 이벤트 처리
  - style 계산, layout, paint
  - GC (가비지 컬렉션)
  - rAF 콜백, setTimeout 콜백
  → 하나의 스레드가 순차적으로 처리

문제 시나리오:
  사용자 클릭 직전, JS 실행이 200ms짜리 작업을 시작
  → 클릭 이벤트가 큐에 들어가도 200ms 동안 대기
  → input delay 200ms 발생
  → INP Poor

핵심: "긴 작업"은 그 작업 자체가 문제가 아니라
      "그 동안 다른 모든 일이 멈춘다"는 점이 문제
```

### 50ms 규칙의 등장

```
60fps 환경:
  1초 / 60프레임 = 16.67ms per frame
  매 16.67ms마다 한 번씩 페인트 기회

그런데 왜 50ms?
  50ms = 약 3 프레임 분량
  사용자가 한 번의 작업을 시작한 시점부터
  "응답이 시작되었다고 느끼는" 인지 한계가 약 50ms
  → 50ms 넘으면 "끊김"으로 인지될 가능성 발생
  → W3C가 이 기준으로 Long Task API 정의 (2017)

비교:
  16.67ms: 부드러운 60fps 한계 (이상적)
  50ms: 사용자가 지각하는 응답 한계 (Long Task 기준)
  100ms: "즉각적"이라고 느끼는 한계
  200ms: INP Good 임계값
  500ms: INP Poor 임계값
  1000ms: 사고 흐름 단절
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 함수 1개만 빠르면 long task가 없다

```javascript
// ❌ 잘못된 이해
function quickFn() {
  // 5ms
}

for (let i = 0; i < 20; i++) {
  quickFn(); // 각각 5ms이니까 괜찮다?
}

// ✅ 실제:
// 같은 task 안에서 동기 실행되면 누적
// 5ms × 20 = 100ms long task
// 메인 스레드는 "한 task 안의 모든 코드"가 끝날 때까지 양보 불가

// 핵심: long task의 기준은 "task의 총 실행 시간"이지 함수 단위가 아님
//       하나의 task = 이벤트 핸들러 1회, setTimeout 콜백 1회, rAF 콜백 1회 등
```

### Before: requestAnimationFrame은 long task에서 자유롭다

```javascript
// ❌ 잘못된 이해: rAF로 호출하면 long task 안 생긴다
function heavyDraw() {
  // 100ms 짜리 캔버스 그리기
  for (let i = 0; i < 1e7; i++) {
    ctx.fillRect(Math.random() * 1000, Math.random() * 1000, 1, 1);
  }
  requestAnimationFrame(heavyDraw);
}
requestAnimationFrame(heavyDraw);

// ✅ 실제:
// rAF 콜백 자체도 메인 스레드의 task로 실행됨
// 100ms 동안 다른 이벤트(클릭)는 대기
// → long task 발생 + INP 악화
//
// 게다가 rAF는 매 프레임마다 호출되므로
// 매 프레임이 long task → 거의 모든 클릭이 input delay 100ms
```

### Before: long-task만 보면 충분하다

```javascript
// ❌ longtask entry만 관찰
const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry); // 50ms 넘는 것만
  }
});
obs.observe({ entryTypes: ['longtask'] });

// 빠뜨리는 것:
// 1. 49ms task가 연속 5개 = 245ms 사용자 체감 지연, longtask는 0개
// 2. layout/paint 비용은 task 시간에 일부만 포함
// 3. rendering pipeline 전체 시간은 long-animation-frame이 더 정확

// ✅ 대안: long-animation-frame (LoAF) API (Chrome 123+)
const loafObs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log({
      duration: entry.duration,           // 전체 프레임 시간
      blockingDuration: entry.blockingDuration, // 50ms 초과 분
      renderStart: entry.renderStart,     // rendering 시작
      styleAndLayoutStart: entry.styleAndLayoutStart,
      scripts: entry.scripts,             // attribution: 어떤 스크립트?
    });
  }
});
loafObs.observe({ type: 'long-animation-frame', buffered: true });
```

---

## ✨ 올바른 이해와 사용

### After: task와 long task의 정의

```
Task(작업) =
  이벤트 루프가 1회 pickup하여 처리하는 작업 단위
  - 이벤트 핸들러 실행 1회
  - setTimeout/setInterval 콜백 1회
  - rAF 콜백 1회 (사실 task 안의 phase)
  - 스크립트 파싱/실행 1회
  → task가 시작되면 끝까지 동기 실행

Long Task =
  duration > 50ms 인 task
  → PerformanceObserver({type: 'longtask'})로 관찰 가능
  → "이 시간 동안 메인 스레드는 다른 일을 못함"

Long Animation Frame (LoAF, Chrome 123+) =
  하나의 animation frame이 50ms 넘게 걸린 경우
  → rendering pipeline 전체(JS + style + layout + paint 시작)를 봄
  → Long Task보다 더 정밀한 진단 가능
```

### After: 메인 스레드 점유의 4가지 주요 원인

```
[1] 무거운 JS 실행
  - 큰 JSON 파싱 (1MB+)
  - 동기 정렬/필터링 (10만+ 항목)
  - 정규식 catastrophic backtracking
  - 동기 hashing/encryption

[2] 큰 DOM 업데이트
  - 1000개 이상 노드 한꺼번에 추가
  - 큰 테이블 일괄 렌더
  - React reconciliation + commit 단계

[3] Forced Synchronous Layout (FSL)
  - DOM 변경 직후 offsetTop, getBoundingClientRect 읽기
  - 브라우저가 layout 강제로 즉시 계산
  - 반복 시 layout thrashing

[4] 외부(third-party) 스크립트
  - Analytics, A/B 테스트, 광고 SDK
  - 종종 큰 sync script 또는 frequent timer
  - attribution이 잘 안 잡힘 (CORS 이슈)
```

---

## 🔬 내부 동작 원리

### 1. Event Loop과 task

```
브라우저 이벤트 루프 (HTML spec):

while (true) {
  // [1] Task Queue에서 가장 오래된 task 1개 선택
  task = oldestTask(taskQueues);

  // [2] task 실행 (동기, 끝까지 — 중간 양보 없음)
  start = now();
  run(task);
  duration = now() - start;

  if (duration > 50) {
    // → PerformanceLongTaskTiming entry 생성
    emitLongTask(task, duration);
  }

  // [3] 마이크로태스크 큐 비우기 (Promise.then 등)
  while (microtaskQueue.length > 0) {
    run(microtaskQueue.shift());
  }

  // [4] rendering phase (필요할 때만)
  if (shouldRender()) {
    runAnimationFrameCallbacks();  // rAF
    updateStyle();
    updateLayout();
    paint();
  }
}
```

### 2. Long Task entry의 구조

```javascript
// PerformanceLongTaskTiming
{
  entryType: 'longtask',
  name: 'self' | 'same-origin' | 'cross-origin' | 'unknown',
  startTime: 1234.56,
  duration: 87.34,
  attribution: [
    {
      name: 'unknown',
      containerType: 'iframe' | 'embed' | 'object' | 'window',
      containerSrc: '...',
      containerId: '...',
      containerName: '...',
    }
  ]
}

// name 값의 의미:
// 'self': 현재 페이지의 task
// 'same-origin': 같은 origin의 iframe task
// 'cross-origin': 다른 origin의 iframe task (제한적 정보)
// 'cross-origin-ancestor': 부모/조상 frame이 cross-origin
// 'unknown': 식별 불가

// attribution.containerType:
// task를 발생시킨 컨테이너 (어느 iframe인지)
// 단, 어떤 함수가 호출되었는지는 알려주지 않음
// → 더 정밀한 attribution이 필요하면 long-animation-frame 사용
```

### 3. Long Animation Frame (LoAF) — 더 정밀한 진단

```javascript
// PerformanceLongAnimationFrameTiming (Chrome 123+)
{
  entryType: 'long-animation-frame',
  startTime: 1000.0,
  duration: 120.0,             // 전체 프레임 시간
  renderStart: 1080.0,          // rendering phase 시작 시점
  styleAndLayoutStart: 1100.0,  // style/layout 시작 시점
  blockingDuration: 70.0,       // 50ms를 초과한 누적 시간

  // 핵심: 어떤 스크립트들이 실행되었는가
  scripts: [
    {
      name: 'user-callback',           // event handler, rAF callback 등
      entryType: 'script',
      startTime: 1010.0,
      duration: 60.0,
      executionStart: 1015.0,
      invoker: 'BUTTON#submit.onclick',  // 호출 컨텍스트!
      invokerType: 'event-listener',
      sourceURL: 'https://example.com/app.js',
      sourceFunctionName: 'handleSubmit',
      sourceCharPosition: 12345,
      forcedStyleAndLayoutDuration: 15.0, // FSL 시간
    },
    {
      name: 'classic-script',
      duration: 40.0,
      sourceURL: 'https://third-party.com/analytics.js',
      // ...
    }
  ]
}
```

### 4. attribution이 'unknown'이 되는 이유

```
Cross-Origin script가 culprit인 경우:
  CORS 헤더가 없으면 브라우저는 보안상 정보를 숨김
  → name: 'unknown', sourceURL 없음
  → 외부 광고/분석 스크립트가 long task의 주범인데도 어떤 스크립트인지 알 수 없음

해결책:
  <script crossorigin="anonymous"> 추가
  + 서버에서 Access-Control-Allow-Origin: * 응답
  → attribution 정보 노출

  또는 self-hosting:
  third-party 스크립트를 자신의 도메인에서 서빙
  → same-origin으로 분류 → 항상 attribution 가능
```

### 5. Long Task가 발생하는 전형적 코드 패턴

```javascript
// 패턴 1: 큰 배열 동기 처리
function patternBigArray() {
  const data = Array(100000).fill(0).map(() => Math.random());
  data.sort((a, b) => a - b); // 100ms+
  return data;
}

// 패턴 2: 큰 JSON 파싱
function patternBigJson(jsonString) {
  return JSON.parse(jsonString); // 2MB JSON ~80ms
}

// 패턴 3: Layout thrashing
function patternThrash(items) {
  items.forEach(item => {
    item.style.width = '100px';      // write
    const h = item.offsetHeight;     // read → forced layout!
    item.style.height = h + 'px';    // write
    const w = item.offsetWidth;      // read → forced layout!
  });
  // 매 iteration마다 강제 layout → N개 항목 = N번 layout
}

// 패턴 4: 큰 컴포넌트 트리 한 번에 렌더 (React)
function patternBigRender() {
  setState({ items: tenThousandItems }); // commit phase 200ms+
}

// 패턴 5: 동기 정규식 backtracking
function patternRegex() {
  const re = /^(a+)+b$/;          // catastrophic
  return re.test('a'.repeat(30)); // 수 초~
}
```

### 6. event-loop-async-deep-dive와의 연결

```
이전 챕터(가상의 Ch1 deep dive)에서 정리한 매크로태스크 = 1 task:
  - setTimeout / setInterval 콜백
  - 이벤트 핸들러 (click 등)
  - I/O 콜백
  - 메시지 채널, postMessage
  - rAF (사실 rendering phase에 속하지만 task처럼 동작)

마이크로태스크 = task 안에서 큐가 빌 때까지 실행:
  - Promise.then / catch / finally
  - queueMicrotask
  - MutationObserver

→ 같은 task에서 모든 마이크로태스크가 끝날 때까지
  메인 스레드는 다른 task로 넘어가지 않음
→ Promise chain이 동기적으로 무거운 작업을 하면
  같은 task에 누적되어 long task로 측정됨

핵심: Long Task 측정 단위 = "task + 그 task에서 파생된 모든 마이크로태스크"
```

---

## 💻 실험으로 확인하기

### 실험 1: Long Task 관찰

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log({
      type: 'longtask',
      duration: entry.duration.toFixed(1) + 'ms',
      name: entry.name,
      startTime: entry.startTime.toFixed(0),
      attribution: entry.attribution,
    });
  }
});

observer.observe({ entryTypes: ['longtask'], buffered: true });

// long task 인위적으로 만들기
function block(ms) {
  const end = performance.now() + ms;
  while (performance.now() < end) {}
}

setTimeout(() => block(100), 0);   // 'longtask' 100ms
setTimeout(() => block(40), 100);  // 출력 안 됨 (50ms 미만)
setTimeout(() => block(200), 200); // 'longtask' 200ms
```

### 실험 2: Long Animation Frame으로 정밀 진단

```javascript
const loafObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.group(`LoAF ${entry.duration.toFixed(0)}ms`);
    console.log('Blocking:', entry.blockingDuration.toFixed(0) + 'ms');
    console.log('Render start delay:', (entry.renderStart - entry.startTime).toFixed(0) + 'ms');

    entry.scripts.forEach(script => {
      console.log({
        invoker: script.invoker,
        sourceURL: script.sourceURL,
        sourceFunctionName: script.sourceFunctionName,
        duration: script.duration.toFixed(0) + 'ms',
        forcedLayout: script.forcedStyleAndLayoutDuration.toFixed(0) + 'ms',
      });
    });
    console.groupEnd();
  }
});

loafObserver.observe({ type: 'long-animation-frame', buffered: true });

// 결과 예시:
// LoAF 120ms
//   Blocking: 70ms
//   Render start delay: 80ms
//   { invoker: 'BUTTON#search.onclick', duration: 80ms, ... }
//   { invoker: 'requestAnimationFrame', duration: 30ms, ... }
```

### 실험 3: Layout thrashing 측정

```javascript
const items = document.querySelectorAll('.item');

console.time('thrash');
items.forEach(item => {
  item.style.width = '200px';
  const h = item.offsetHeight; // forced sync layout
  item.style.height = h * 2 + 'px';
});
console.timeEnd('thrash');
// 1000개 item ~ 300ms (Long Task)

// 개선: 읽기/쓰기 분리
console.time('batched');
const heights = Array.from(items, item => item.offsetHeight); // read all
items.forEach((item, i) => {
  item.style.width = '200px';
  item.style.height = heights[i] * 2 + 'px';
});
console.timeEnd('batched');
// 1000개 item ~ 20ms (No Long Task)
```

### 실험 4: DevTools Performance에서 Long Task 식별

```
1. DevTools > Performance > 녹화
2. 페이지 인터랙션 수행
3. 녹화 종료
4. Main 트랙에서 빨간 삼각형(▲)이 표시된 박스 = Long Task
5. 박스 위에 마우스 호버 → "Task" duration 확인
6. Bottom-Up 탭에서 "Self Time" 기준 정렬
   → 어떤 함수가 실제로 메인 스레드를 점유했는지 식별
7. Call Tree 탭에서 호출 경로 확인
```

---

## 📊 before/after 정량 비교

### 시나리오: 1만 개 항목 데이터 처리

```javascript
// Before: 동기 처리
function processAllSync(data) {
  return data
    .filter(item => item.active)
    .map(item => ({ ...item, score: complexCalc(item) }))
    .sort((a, b) => b.score - a.score);
}

const t = performance.now();
const result = processAllSync(tenThousandItems);
console.log(performance.now() - t); // ~250ms (Long Task)

// 측정:
// Long Tasks: 1개 × 250ms
// 사용자가 처리 중 클릭 시: input delay ~125ms 평균
// INP: ~270ms (Needs Improvement ~ Poor)
```

```javascript
// After: 청크 분할 + scheduler.yield
async function processAllChunked(data, chunkSize = 500) {
  const filtered = [];
  for (let i = 0; i < data.length; i += chunkSize) {
    const chunk = data.slice(i, i + chunkSize);
    filtered.push(...chunk.filter(item => item.active));
    if (i + chunkSize < data.length) await scheduler.yield();
  }

  const mapped = [];
  for (let i = 0; i < filtered.length; i += chunkSize) {
    const chunk = filtered.slice(i, i + chunkSize);
    mapped.push(...chunk.map(item => ({ ...item, score: complexCalc(item) })));
    if (i + chunkSize < filtered.length) await scheduler.yield();
  }

  return mapped.sort((a, b) => b.score - a.score);
}

// 측정:
// Long Tasks: 0개 (각 청크 ~12ms)
// 사용자가 처리 중 클릭 시: input delay ~8ms
// INP: ~24ms (Good)
```

### Long Task 시간이 input delay에 미치는 영향

| Long Task duration | 입력이 도착할 평균 시점 | 평균 input delay |
|-------------------|----------------------|-----------------|
| 50ms | 0~50ms 중 random | ~25ms |
| 100ms | 0~100ms 중 random | ~50ms |
| 200ms | 0~200ms 중 random | ~100ms |
| 500ms | 0~500ms 중 random | ~250ms |

(균등 분포 가정. 입력이 long task 시작 직후 도착하면 거의 task 전체를 기다림)

---

## 🤔 트레이드오프

```
Long Task API 만 사용:
  ✅ 광범위한 브라우저 지원
  ✅ 단순 (duration 50ms 초과만 알면 됨)
  ❌ attribution이 빈약 (어떤 함수인지 모름)
  ❌ third-party가 cross-origin이면 'unknown'

Long Animation Frame 사용:
  ✅ script 단위 attribution (sourceURL, functionName, invoker)
  ✅ FSL(forced style/layout) 시간 별도 측정
  ✅ rendering phase 시간 분리
  ❌ Chrome 123+ 한정
  ❌ entry 크기가 큼 (메모리/전송 비용)

50ms 기준의 한계:
  ✅ 사용자 인지 지연의 합리적 근사
  ❌ 40ms 짜리가 5번 연속 = 사용자 체감은 long task
  → 누적 시간(Total Blocking Time) 같은 보조 지표 필요
  → INP가 결국 종합적 응답성 지표

third-party 측정 한계:
  CORS 없는 외부 스크립트는 attribution 안 잡힘
  → Self-hosting 또는 crossorigin 속성 + CORS 헤더 필요
  → 외부 스크립트는 어차피 제거가 가장 효과적
```

---

## 📌 핵심 정리

```
Long Task = duration > 50ms 인 메인 스레드 task
  근거: 60fps의 ~3프레임, 사용자 인지 지연 한계

Task 단위
  이벤트 핸들러, setTimeout 콜백, rAF 콜백 등
  task 시작 → 모든 마이크로태스크 비울 때까지 동기 실행
  → 함수 단위가 아니라 task 단위로 누적 측정

4가지 주요 원인
  1. 무거운 JS (큰 정렬/파싱/정규식)
  2. 큰 DOM 업데이트 (React commit 등)
  3. Forced Synchronous Layout (layout thrashing)
  4. third-party 스크립트

PerformanceObserver
  longtask: 단순, 광범위 지원, attribution 빈약
  long-animation-frame: 정밀 (script invoker), Chrome 123+

Long Task → INP 영향
  task 실행 중 입력이 큐에 들어오면 → input delay
  평균 input delay ≈ long task duration / 2
  → INP 개선의 핵심은 Long Task 제거
```

---

## 🤔 생각해볼 문제

**Q1.** `Promise.resolve().then(() => heavyWork())` 를 호출하면 `heavyWork`가 새로운 task에서 실행되므로 long task가 분산된다 — 맞는 설명인가?

**Q2.** rAF 콜백에서 캔버스에 무거운 그림을 그린다. 매 프레임 30ms씩 걸린다고 하자. Long Task entry는 발생하는가? LoAF entry는?

**Q3.** third-party 광고 스크립트가 명백히 long task를 만들고 있는데 PerformanceObserver에서 `name: 'unknown'`만 나온다. 어떤 조건을 갖추면 attribution을 받아낼 수 있는가? 광고 스크립트 측이 협조하지 않는다면 어떻게 우회할 수 있는가?

> 💡 **해설**
>
> **Q1.** 틀린 설명이다. `Promise.resolve().then(...)`은 마이크로태스크 큐에 등록되며, 마이크로태스크는 현재 task가 끝나기 전에 모두 실행된다. 즉 `then` 콜백은 새로운 task가 아니라 현재 task의 연장으로 실행되어 동일한 long task로 누적된다. 진짜로 task를 분할하려면 `setTimeout(fn, 0)`, `MessageChannel` postMessage, `scheduler.postTask`, `scheduler.yield()` 같은 매크로태스크 분할 메커니즘을 사용해야 한다. 다음 문서(04-task-splitting)에서 자세히 다룬다.
>
> **Q2.** Long Task entry는 발생하지 않는다. 30ms < 50ms이므로 임계값 미달. 하지만 LoAF entry는 발생할 수 있다 — LoAF는 "animation frame 1회의 총 시간"이 50ms 넘으면 잡힌다. 30ms rAF + style/layout/paint 비용 + 다른 작업이 합쳐져 50ms를 넘기면 LoAF entry가 만들어진다. 또한 `blockingDuration`은 LoAF 내부에서 "50ms 임계값을 초과한 만큼"만 계산되며, scripts 배열에는 30ms짜리 rAF 콜백이 invoker: 'requestAnimationFrame'으로 attribution된다. 즉 frame 자체는 long task로 안 잡혀도 사용자 체감 지연(낮은 fps, input delay)은 명확히 발생하므로 LoAF가 더 적합한 진단 도구다.
>
> **Q3.** Long Task attribution을 받으려면 두 가지 조건이 모두 필요하다: (1) `<script src="..." crossorigin="anonymous">` 속성, (2) 스크립트 서버가 `Access-Control-Allow-Origin: *` (또는 자신의 origin) 응답 헤더를 줘야 한다. 두 조건이 모두 만족되면 cross-origin 스크립트의 sourceURL과 functionName이 attribution에 노출된다. 광고 스크립트 측이 협조하지 않을 때의 우회: (a) 스크립트를 자기 서버로 프록시하여 self-hosting → same-origin으로 분류, (b) `<iframe>`으로 격리 → 부모 페이지의 메인 스레드와 분리(단, ad SDK는 보통 sync script로 페이지에 직접 주입되므로 어려움), (c) 광고 로드를 지연하거나 첫 인터랙션 후로 미루기(facade pattern), (d) 가장 근본적인 해결은 해당 광고 SDK 제거 또는 더 가벼운 대안으로 교체. 실무에서는 (a) self-hosting + (c) lazy loading 조합이 효과적이다.

---

<div align="center">

**[⬅️ 이전: INP의 정체](./01-what-is-inp.md)** | **[다음: 입력 지연 분해 — input delay / processing / presentation ➡️](./03-input-delay-breakdown.md)**

</div>
