# 작업 분할 — yield, scheduler.postTask, isInputPending과 Web Worker

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `setTimeout(fn, 0)`, `Promise.resolve().then(fn)`, `queueMicrotask(fn)`은 같은가 다른가? 각각 어떤 큐에 들어가는가?
- `requestIdleCallback` vs `scheduler.postTask({priority: 'background'})` — 무엇이 더 안전한가?
- `await scheduler.yield()`는 `await new Promise(r => setTimeout(r, 0))`과 무엇이 다른가?
- `navigator.scheduling.isInputPending()`은 어떻게 동작하며, 왜 매번 호출이 무료(free)인가?
- Web Worker로 옮기면 INP가 좋아지는 작업과 오히려 나빠지는 작업의 경계는?

---

## 🔍 왜 이게 존재하는가

### 문제: 메인 스레드는 한 번에 하나의 task만 실행한다

```
긴 동기 작업이 있다면:
  메인 스레드: [━━━━━━ 100ms 작업 ━━━━━━]
                ↑ 그 동안 클릭 이벤트, 다음 frame paint 모두 대기

해결의 핵심 아이디어:
  100ms 작업을 10ms × 10조각으로 나눈다
  조각과 조각 사이에 "yield"하여 브라우저가 다른 task 처리 기회를 가짐
  메인 스레드: [10ms][10ms][10ms][10ms][...] ← 사이사이에 이벤트, paint 끼어듦

이걸 위한 다양한 API가 등장:
  - setTimeout (1968년부터 있던 가장 오래된 방법)
  - requestAnimationFrame (2011, 화면 동기화용)
  - requestIdleCallback (2016, idle 시간 활용)
  - scheduler.postTask (2022, 우선순위 명시)
  - scheduler.yield (2023+, 자기 작업 우선순위 유지)
  - navigator.scheduling.isInputPending (2020, 양보 시점 판단)
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Promise로 분할하면 메인 스레드를 양보한다

```javascript
// ❌ 잘못된 이해
async function processAll(items) {
  for (const item of items) {
    process(item);
    await Promise.resolve(); // 양보된다고 생각
  }
}

// ✅ 실제: Promise.resolve()는 마이크로태스크
// 마이크로태스크는 현재 task가 끝나기 전 모두 실행됨
// → 양보 효과 없음, 같은 task로 누적 (long task 그대로)

// 마이크로태스크가 한 task의 일부라는 점을 명심
// 양보하려면 매크로태스크로 가야 함
```

### Before: requestIdleCallback이면 항상 안전하다

```javascript
// ❌ 잘못된 이해: idle 시간만 쓰니까 INP에 영향 없음
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0) {
    process(nextItem());
  }
});

// ✅ 부분적으로 맞지만 한계:
// 1. 페이지가 계속 바쁘면 절대 실행 안 됨 (starvation)
// 2. timeout 설정 안 하면 무기한 미뤄질 수 있음
// 3. iframe이나 background tab에서는 실행 빈도 매우 낮음
// 4. Safari는 미지원 (대안 필요)

// 권장: scheduler.postTask({priority: 'background', signal: ...}) + AbortController
```

### Before: 모든 작업을 Web Worker로 옮기면 만능

```javascript
// ❌ 잘못된 적용
const worker = new Worker('worker.js');

button.addEventListener('click', () => {
  // 작은 작업도 worker로
  worker.postMessage({ items: [1, 2, 3] });
});

worker.onmessage = (e) => {
  setState(e.data);
};

// ✅ 실제 비용:
// - postMessage: 객체 직렬화(structured clone) → 큰 객체는 느림
// - 메시지 전달 자체에 ~1~5ms 오버헤드
// - DOM 접근 불가 → UI 업데이트는 메인으로 다시 돌아와야 함
// 작은 작업: worker가 오히려 더 느림
// 큰 순수 계산: worker가 효과적

// 경계: ~30ms 이상 순수 CPU 작업이면서 DOM 접근 불필요할 때 worker 적합
```

---

## ✨ 올바른 이해와 사용

### After: 양보 API 비교표

| API | 큐 종류 | 양보 효과 | 입력 우선순위 | 브라우저 지원 |
|-----|---------|-----------|--------------|-------------|
| `Promise.resolve().then(fn)` | 마이크로태스크 | ❌ 같은 task | 없음 | 모든 곳 |
| `queueMicrotask(fn)` | 마이크로태스크 | ❌ 같은 task | 없음 | 모든 곳 |
| `setTimeout(fn, 0)` | 매크로태스크 | ✅ 양보 | 낮음 (4ms 최소 지연) | 모든 곳 |
| `MessageChannel.postMessage` | 매크로태스크 | ✅ 양보 | 보통 | 모든 곳 |
| `requestAnimationFrame(fn)` | rAF phase | △ paint 직전 | paint 우선 | 모든 곳 |
| `requestIdleCallback(fn)` | idle phase | ✅ idle만 | 낮음 | Chrome/FF (Safari ❌) |
| `scheduler.postTask(fn, {priority})` | 우선순위별 큐 | ✅ 양보 | 명시 | Chrome 94+ |
| `scheduler.yield()` | 우선순위 큐 | ✅ 양보 | 자기 우선순위 유지 | Chrome 129+ |

### After: 우선순위 모델 (scheduler.postTask)

```
scheduler.postTask(fn, { priority: ... })

'user-blocking':
  사용자가 즉시 결과를 기다리는 작업
  예: 클릭 핸들러의 핵심 로직, 검색 입력 처리
  → 입력보다도 우선 (사용자가 이미 요청한 결과니까)

'user-visible' (기본값):
  사용자가 곧 볼 작업, 단 즉각적 응답은 아님
  예: 다음 화면 prefetch, 백그라운드 데이터 갱신
  → 입력에 양보

'background':
  사용자에게 보이지 않는 부수 작업
  예: 로그 전송, 분석 데이터 수집, 사전 계산
  → 입력에 양보 + idle 시간 위주
```

---

## 🔬 내부 동작 원리

### 1. setTimeout(fn, 0) — 가장 오래된 분할 방법

```javascript
// HTML spec: setTimeout 최소 지연 시간
// - HTML5: 4ms (중첩된 timer는 4ms 최소)
// - 일부 환경: 즉시 0ms (첫 번째 timer만)
// - 브라우저별로 다름

async function processWithSetTimeout(items) {
  for (const item of items) {
    process(item);
    await new Promise(resolve => setTimeout(resolve, 0));
    // → 매크로태스크 큐로 → 다음 이벤트 루프에 실행
    // → 사이에 사용자 입력, paint 들어갈 수 있음
  }
}

// 단점:
// - 4ms 최소 지연 → 1000개 항목 = 4000ms 추가
// - 다른 모든 task와 같은 우선순위 (입력보다 빠를 수 있음)
// - 부정확한 timing
```

### 2. MessageChannel — setTimeout보다 빠른 yield

```javascript
// MessageChannel은 0 지연 매크로태스크를 만들 수 있음
class Yielder {
  constructor() {
    this.channel = new MessageChannel();
    this.queue = [];
    this.channel.port1.onmessage = () => {
      const fn = this.queue.shift();
      fn?.();
    };
  }

  yield() {
    return new Promise(resolve => {
      this.queue.push(resolve);
      this.channel.port2.postMessage(null);
    });
  }
}

const yielder = new Yielder();

async function process(items) {
  for (const item of items) {
    doWork(item);
    await yielder.yield(); // setTimeout보다 빠름 (4ms 미니멈 없음)
  }
}

// React fiber scheduler가 내부적으로 이 패턴 사용
```

### 3. scheduler.postTask — 우선순위 명시

```javascript
// Chrome 94+
// 우선순위별로 분리된 큐를 가진 글로벌 스케줄러

// 사용 예시
scheduler.postTask(() => analyticsBatch(), {
  priority: 'background'
});

scheduler.postTask(() => prefetchNextPage(), {
  priority: 'user-visible'
});

scheduler.postTask(() => handleClick(), {
  priority: 'user-blocking'
});

// AbortController로 취소 가능
const controller = new AbortController();
scheduler.postTask(() => doWork(), {
  priority: 'background',
  signal: controller.signal,
});

// 작업 취소
button.addEventListener('click', () => {
  controller.abort(); // background task 즉시 취소
});

// 내부 동작:
// 브라우저가 task pickup 시 priority 순서로:
//   user-blocking 큐 비우기
//   → user-visible 큐
//   → background 큐
// 단, 입력 task는 항상 우선 (user-blocking과 비슷한 우선순위)
```

### 4. scheduler.yield() — 우선순위 유지 yield

```javascript
// Chrome 129+
// scheduler.postTask로 시작한 작업이 yield하면
// 같은 우선순위로 큐 재진입 (낮은 우선순위 task가 끼어들지 않음)

async function processWithYield(items) {
  for (let i = 0; i < items.length; i++) {
    doWork(items[i]);
    if (i % 100 === 0) {
      await scheduler.yield();
      // → 입력에는 양보 (입력이 더 우선)
      // → background task에는 양보 안 함 (자기 우선순위 유지)
    }
  }
}

// scheduler.postTask 안에서 사용 시:
scheduler.postTask(async () => {
  for (const item of items) {
    process(item);
    await scheduler.yield(); // user-visible 우선순위 유지
  }
}, { priority: 'user-visible' });

// vs setTimeout(0):
// setTimeout(0) → 매크로태스크 큐의 끝 (모든 task 뒤)
// scheduler.yield() → 자기 우선순위 큐의 앞 (입력만 우선)
```

### 5. navigator.scheduling.isInputPending() — 양보 시점 판단

```javascript
// Chrome 87+
// 현재 처리 대기 중인 입력이 있는지 즉시 확인 (~수 ns, free)

function processWithInputCheck(items) {
  const deadline = performance.now() + 50;

  for (let i = 0; i < items.length; i++) {
    process(items[i]);

    // 50ms 지나거나 입력 대기 중이면 양보
    if (performance.now() >= deadline ||
        navigator.scheduling.isInputPending()) {
      // 남은 작업을 다음 task로 미루기
      setTimeout(() => processWithInputCheck(items.slice(i + 1)), 0);
      return;
    }
  }
}

// 장점:
// - 입력이 없으면 양보 안 함 → 빠른 실행
// - 입력이 있으면 즉시 양보 → 응답성
// - 단순한 시간 기반보다 똑똑함

// 옵션:
navigator.scheduling.isInputPending({
  includeContinuous: false // mousemove 같은 연속 입력 제외 (기본)
});
navigator.scheduling.isInputPending({
  includeContinuous: true  // scroll, mousemove 포함
});

// 한계:
// - Chromium 한정 (Safari, Firefox 미지원)
// - polyfill 어려움 (브라우저 내부 정보 필요)
```

### 6. Web Worker — 메인 스레드와 격리

```javascript
// worker.js
self.onmessage = (e) => {
  const { items } = e.data;
  // CPU 집약 작업 (메인 스레드 안 막음)
  const result = items.map(item => heavyCompute(item));
  self.postMessage(result);
};

// 메인
const worker = new Worker('worker.js');

button.addEventListener('click', () => {
  const items = generateLargeData();
  worker.postMessage({ items }); // structured clone
});

worker.onmessage = (e) => {
  renderResult(e.data); // 결과만 메인에서 DOM 업데이트
};

// 비용 측정:
// postMessage 직렬화: 객체 크기에 비례
// - 작은 객체 (1KB): ~0.1ms
// - 중간 (100KB): ~5ms
// - 큰 (10MB): ~500ms
// → 직렬화 비용 자체가 long task가 될 수 있음

// 대안: Transferable Objects
const buffer = new ArrayBuffer(10_000_000);
worker.postMessage(buffer, [buffer]); // ownership 이전 (복사 없음)
// → 직렬화 비용 0

// SharedArrayBuffer (cross-origin isolated 필요):
const sab = new SharedArrayBuffer(1024 * 1024);
worker.postMessage(sab); // 공유 메모리 (복사 없음)
// → 메인과 worker가 동시 접근 가능
// 단, COOP/COEP 헤더 필수
```

### 7. 통합 패턴: yield 전략 선택

```javascript
// 환경에 따라 최적 yield 메서드 선택
async function smartYield() {
  // 1순위: scheduler.yield() (최신)
  if (typeof scheduler !== 'undefined' && scheduler.yield) {
    return scheduler.yield();
  }
  // 2순위: scheduler.postTask
  if (typeof scheduler !== 'undefined' && scheduler.postTask) {
    return new Promise(resolve => {
      scheduler.postTask(resolve, { priority: 'user-visible' });
    });
  }
  // 3순위: MessageChannel (빠른 macro task)
  if (typeof MessageChannel !== 'undefined') {
    return new Promise(resolve => {
      const ch = new MessageChannel();
      ch.port1.onmessage = () => resolve();
      ch.port2.postMessage(null);
    });
  }
  // 4순위: setTimeout
  return new Promise(resolve => setTimeout(resolve, 0));
}

// 사용
async function processLargeList(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);
    if (i % 100 === 0) await smartYield();
  }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 양보 메서드별 실제 timing 비교

```javascript
async function measureYield(name, yieldFn, iterations = 1000) {
  const start = performance.now();
  for (let i = 0; i < iterations; i++) {
    await yieldFn();
  }
  const elapsed = performance.now() - start;
  console.log(`${name}: ${elapsed.toFixed(1)}ms (${(elapsed/iterations).toFixed(3)}ms/yield)`);
}

await measureYield('setTimeout(0)',
  () => new Promise(r => setTimeout(r, 0)));
// 약 4000~5000ms (4~5ms/yield) — 4ms 미니멈 효과

await measureYield('MessageChannel',
  () => new Promise(r => {
    const ch = new MessageChannel();
    ch.port1.onmessage = r;
    ch.port2.postMessage(null);
  }));
// 약 50~100ms (0.05~0.1ms/yield) — 가장 빠름

await measureYield('scheduler.postTask',
  () => new Promise(r => scheduler.postTask(r)));
// 약 100~200ms

await measureYield('scheduler.yield',
  () => scheduler.yield());
// 약 80~150ms
```

### 실험 2: 입력 응답성 비교

```javascript
// 페이지에 버튼 + 처리 중 표시
let blocked = false;

// 무거운 작업
async function heavyTask(yieldFn) {
  blocked = true;
  for (let i = 0; i < 100; i++) {
    block(10); // 10ms × 100 = 1000ms 총 작업
    if (yieldFn) await yieldFn();
  }
  blocked = false;
}

document.getElementById('start-noyield').onclick = () => heavyTask(null);
document.getElementById('start-settimeout').onclick =
  () => heavyTask(() => new Promise(r => setTimeout(r, 0)));
document.getElementById('start-yield').onclick =
  () => heavyTask(() => scheduler.yield());

// 다른 버튼 클릭 → INP 측정
document.getElementById('test-click').onclick = () => {
  console.log('clicked at', performance.now());
};

// 결과:
// no-yield 진행 중 클릭: INP ~1000ms (block 끝까지 대기)
// setTimeout yield: INP ~30ms (각 chunk 사이에 처리)
// scheduler.yield: INP ~20ms (입력에 우선 양보)
```

### 실험 3: isInputPending 효과

```javascript
function runWithoutCheck(deadline = performance.now() + 50) {
  while (performance.now() < deadline) {
    doSmallWork();
  }
  setTimeout(runWithoutCheck, 0);
}

function runWithCheck() {
  const deadline = performance.now() + 50;
  while (performance.now() < deadline) {
    if (navigator.scheduling.isInputPending()) {
      console.log('Input detected, yielding early');
      break;
    }
    doSmallWork();
  }
  setTimeout(runWithCheck, 0);
}

// 비교:
// runWithoutCheck: 50ms 꽉 채워 작업 → 평균 input delay 25ms
// runWithCheck: 입력 감지 시 즉시 양보 → 평균 input delay ~1ms
// (단, 입력 없을 때는 같은 성능)
```

### 실험 4: Worker offloading 효과

```javascript
// worker.js
self.onmessage = (e) => {
  const result = e.data.numbers.map(n => Math.sqrt(n) * Math.sin(n));
  self.postMessage(result);
};

// 메인 - 동기 vs worker 비교
const numbers = Array(1_000_000).fill(0).map(() => Math.random() * 1000);

console.time('sync');
const syncResult = numbers.map(n => Math.sqrt(n) * Math.sin(n));
console.timeEnd('sync');
// ~80ms (Long Task — INP에 영향)

console.time('worker');
const worker = new Worker('worker.js');
const workerResult = await new Promise(resolve => {
  worker.onmessage = e => resolve(e.data);
  worker.postMessage({ numbers }); // 메시지 전달
});
console.timeEnd('worker');
// ~200ms (직렬화 비용 포함, 단 메인 스레드는 free)

// 결론:
// 메인 스레드 점유: sync 80ms vs worker ~5ms (메시지 처리만)
// 전체 시간: sync 80ms vs worker 200ms (직렬화 오버헤드)
// → INP 관점에서는 worker가 명백히 유리
```

---

## 📊 before/after 정량 비교

### 시나리오: 5만 행 테이블 정렬

```javascript
// Before: 동기 정렬
function sortSync(rows, key) {
  return rows.sort((a, b) => a[key] - b[key]);
}

button.onclick = () => {
  const sorted = sortSync(rows, 'price'); // ~180ms long task
  renderTable(sorted);                     // ~120ms long task
};

// 측정:
// INP: 320ms (Needs Improvement ~ Poor)
// Long Tasks: 2개 × ~150ms
```

```javascript
// After 1: chunk + setTimeout
async function sortChunked(rows, key) {
  // merge sort 변형 — 청크별로 정렬 후 병합
  const CHUNK = 5000;
  const chunks = [];
  for (let i = 0; i < rows.length; i += CHUNK) {
    chunks.push(rows.slice(i, i + CHUNK).sort((a, b) => a[key] - b[key]));
    await scheduler.yield();
  }
  return mergeAll(chunks);
}

// 측정:
// INP: ~25ms (Good)
// 전체 처리: ~250ms (조금 더 걸림, 하지만 응답성 좋음)
```

```javascript
// After 2: Worker
const sortWorker = new Worker('sort-worker.js');

button.onclick = () => {
  // Transferable로 ownership 이전
  const buffer = rowsToBuffer(rows); // ArrayBuffer
  sortWorker.postMessage(buffer, [buffer]);
};

sortWorker.onmessage = (e) => {
  const sorted = bufferToRows(e.data);
  renderTable(sorted);
};

// 측정:
// INP: ~15ms (Good)
// 전체 처리: ~200ms
// 메인 스레드 점유: ~10ms (메시지 처리 + render)
```

| 방법 | INP | Long Tasks | 메인 스레드 점유 | 코드 복잡도 |
|------|-----|-----------|----------------|------------|
| 동기 | 320ms | 2개 | 300ms | 낮음 |
| chunk + yield | 25ms | 0개 | 25ms × N (분산) | 중간 |
| Web Worker | 15ms | 0개 | 10ms | 높음 (직렬화 처리) |

---

## 🤔 트레이드오프

```
setTimeout(0):
  ✅ 보편적 지원
  ❌ 4ms 미니멈 → 많은 yield 시 누적 지연 큼
  ❌ 우선순위 없음

scheduler.postTask:
  ✅ 우선순위 명시 가능
  ✅ AbortController로 취소
  ❌ Chrome 한정 (94+)
  → fallback 필요

scheduler.yield:
  ✅ 가장 똑똑한 yield (자기 우선순위 유지)
  ❌ Chrome 129+ 한정
  → polyfill 어려움

requestIdleCallback:
  ✅ idle 시간만 활용
  ❌ Safari 미지원
  ❌ 페이지 바쁘면 starvation
  → 비핵심 작업(분석)에만 적합

isInputPending:
  ✅ 입력 우선 양보
  ❌ Chromium 한정
  → 비핵심 최적화 (있으면 좋고)

Web Worker:
  ✅ 진정한 병렬 (CPU core 활용)
  ❌ postMessage 직렬화 비용
  ❌ DOM 접근 불가 → render는 메인으로
  ❌ 디버깅 어려움
  → 큰 순수 계산(>30ms)이면서 결과만 메인으로 보낼 때

분할 자체의 비용:
  분할 = 전체 시간은 같거나 약간 길어짐 (스케줄링 오버헤드)
  분할의 가치 = "다른 작업이 끼어들 기회" 제공
  → 입력 없는데 무리해서 분할하면 사용자에게 보이는 결과만 늦어짐
  → isInputPending() 기반 적응적 분할이 이상적
```

---

## 📌 핵심 정리

```
양보의 핵심 원리
  마이크로태스크 = 같은 task 내 → 양보 X
  매크로태스크 = 새 task → 양보 O
  Promise.then은 양보 안 함, setTimeout은 양보 함

API 우선순위 (현대 권장)
  1순위: await scheduler.yield()                (Chrome 129+)
  2순위: scheduler.postTask(fn, {priority})    (Chrome 94+)
  3순위: MessageChannel postMessage              (모든 곳, 빠름)
  4순위: setTimeout(fn, 0)                       (모든 곳, 4ms 미니멈)
  보조: navigator.scheduling.isInputPending()  (적응적 양보)

scheduler.postTask 우선순위
  user-blocking: 입력보다 우선
  user-visible:  입력에 양보, 기본값
  background:    입력 + idle만

Web Worker 가이드
  적합: > 30ms CPU 작업 + DOM 접근 불필요
  부적합: 작은 작업, 빈번한 메인-worker 통신
  최적화: Transferable Objects, SharedArrayBuffer

기본 패턴
  for (let i = 0; i < items.length; i++) {
    process(items[i]);
    if (i % 100 === 0) await scheduler.yield();
  }

  또는:
  if (navigator.scheduling.isInputPending() || elapsed > 50) {
    setTimeout(continueLater, 0);
    return;
  }
```

---

## 🤔 생각해볼 문제

**Q1.** `for` 루프 안에서 `await scheduler.yield()` 호출과 `await new Promise(r => setTimeout(r, 0))`는 모두 양보하지만 INP에 미치는 영향이 다르다. 어떻게 다르며 왜인가?

**Q2.** Web Worker로 5MB JSON 객체를 메시지로 보냈다. 메시지가 도착한 worker에서는 즉시 처리가 시작되는데도 메인 스레드의 INP가 악화되는 이유는?

**Q3.** `scheduler.postTask(fn, { priority: 'user-blocking' })`로 등록된 작업과 사용자 click 이벤트가 거의 동시에 발생했다. 어떤 것이 먼저 실행되는가? 만약 'user-visible'이었다면?

> 💡 **해설**
>
> **Q1.** 두 가지 차이가 있다. 첫째, timing: `setTimeout(r, 0)`은 4ms 최소 지연이 있어 매 yield마다 ~4ms씩 소비되므로 1000번 yield면 4초가 추가된다. `scheduler.yield()`는 미니멈 지연 없이 다음 task slot에 등록되어 100배 가까이 빠르다. 둘째, 우선순위: `setTimeout`으로 등록된 task는 일반 우선순위의 매크로태스크 큐에 들어가 다른 setTimeout, 분석 스크립트, 광고 SDK 등과 같은 줄에서 대기한다. 그래서 다른 backgroun task가 자신보다 먼저 실행되어 자기 작업이 더 늦게 끝난다. `scheduler.yield()`는 호출한 컨텍스트의 우선순위(보통 'user-visible')를 유지한 채 큐에 재진입하므로, 입력에는 양보하되 background task에는 양보하지 않는다. 결과적으로 INP(입력 응답성)는 비슷하게 좋지만, "작업 완료 시간"이 `scheduler.yield()`가 훨씬 짧다.
>
> **Q2.** postMessage는 메시지를 보낼 때 메인 스레드에서 structured clone을 수행한다. 5MB JSON 객체의 structured clone은 ~50~200ms 걸리는 동기 작업이며, 메인 스레드를 점유한다. 즉 worker로 "옮기는" 행위 자체가 메인 스레드의 long task를 만들어 INP를 악화시킨다. 해결: (1) ArrayBuffer/TypedArray를 Transferable로 보내면 ownership 이전이라 직렬화 비용 0, (2) SharedArrayBuffer 사용(COOP/COEP 헤더 필요), (3) 메시지를 작게 쪼개서 여러 번 보내고 각 사이에 yield, (4) 처음부터 데이터를 worker에서 fetch/생성하여 메인이 큰 객체를 들고 있지 않게 설계. 핵심은 "worker로 보내기 위해 직렬화하는 것"이 worker 자체보다 비쌀 수 있다는 점이다.
>
> **Q3.** `user-blocking`은 사용자 입력보다 우선이라고 명세에 정의되어 있으므로 먼저 등록된 user-blocking task가 먼저 실행된다(거의 동시라면 큐 도착 순서). 단, 실제 브라우저 구현은 약간 보수적이어서 두 task 간 우선순위가 같다고 보고 도착 순서로 처리하기도 한다. 만약 `user-visible`이라면 사용자 click 이벤트가 먼저 실행된다 — input은 user-visible보다 우선순위가 높기 때문이다. 이것이 `user-blocking` 우선순위의 의미다: "내 작업이 input보다도 중요하다"고 선언하는 것. 잘못 사용하면 입력 응답성을 깨므로, 정말 사용자가 결과를 기다리는 작업(예: 사용자가 이미 클릭한 'Apply 버튼'의 후속 처리)에만 user-blocking을 사용해야 한다. 평소 작업은 user-visible(기본값) 또는 background를 사용한다.

---

<div align="center">

**[⬅️ 이전: 입력 지연 분해](./03-input-delay-breakdown.md)** | **[다음: INP 개선 — 실전 패턴 ➡️](./05-inp-optimization.md)**

</div>
