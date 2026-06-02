# 입력 지연 분해 — Input Delay / Processing / Presentation Delay

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- INP latency 100ms는 input delay 90ms + processing 5ms + presentation 5ms일 수도, 5+90+5 일 수도, 5+5+90일 수도 있다. 어떻게 구분하며 각각의 처방은 어떻게 다른가?
- Event Timing API의 `processingStart` / `processingEnd`는 정확히 어떤 시점인가? 왜 `duration`은 8ms로 반올림되는데 이 둘은 정확한가?
- "핸들러는 5ms인데 input delay가 300ms"인 케이스 — 누가 메인 스레드를 점유했는가?
- "핸들러도 5ms, 점유도 없는데 presentation delay 300ms"인 케이스 — 무엇이 page를 다시 그리고 있는가?
- React/Vue 같은 프레임워크에서 "processing time"의 실제 구성 요소는?

---

## 🔍 왜 이게 존재하는가

### 문제: INP 숫자 하나만 봐서는 어디를 고쳐야 할지 모른다

```
시나리오:
  사이트 A: INP 600ms
  사이트 B: INP 600ms
  → 똑같이 Poor

그런데 분해하면:
  사이트 A: input delay 580ms + processing 10ms + presentation 10ms
            → 다른 long task(분석 SDK 등)가 메인 스레드 점유
            → 처방: long task 제거, SDK 지연 로드

  사이트 B: input delay 10ms + processing 580ms + presentation 10ms
            → 핸들러 자체가 무거움 (큰 state 업데이트, 무거운 정규식)
            → 처방: 핸들러 분할, useTransition, 메모이제이션

  사이트 C: input delay 10ms + processing 10ms + presentation 580ms
            → 핸들러 후 거대한 reflow / paint
            → 처방: layout 최소화, contain CSS, virtualization

세 사이트 모두 INP 600ms지만 처방은 완전히 다르다.
→ 분해하지 않으면 잘못된 곳을 고친다.
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: INP가 나쁘면 핸들러부터 의심

```javascript
// ❌ 잘못된 접근: 핸들러를 최적화하기만 하면 된다
button.addEventListener('click', () => {
  setState({ open: true }); // 5ms 정도, 이미 빠름
});

// INP 측정: 350ms (Poor)
// 무작정 useMemo, useCallback 추가...
// → 효과 없음. 왜?

// 알고 보니 페이지에 광고 SDK가 매 200ms마다 100ms long task 실행 중
// → 클릭 시 input delay 300ms가 평균 발생
// → 처방: 광고 SDK 지연 로드 또는 제거
```

### Before: "느린 페이지"는 모두 presentation 문제

```javascript
// ❌ 잘못된 접근: 느리면 CSS animation으로 가리자
button.addEventListener('click', () => {
  // CSS transition으로 button 누른 효과 즉시 표시
  button.classList.add('pressed');

  // 그 다음 무거운 작업
  doExpensiveWork(); // 400ms
});

// INP는 여전히 400ms+
// 이유: INP는 "다음 페인트"까지의 시간 — pressed 클래스의 페인트는 첫 페인트지만
// 만약 doExpensiveWork()가 핸들러 안에 동기로 있으면 다음 페인트 자체가 400ms 후
// → CSS 효과는 보이지도 않음 (paint가 시작 못함)

// ✅ 올바른 접근:
button.addEventListener('click', () => {
  button.classList.add('pressed');
  // 다음 frame에서 작업 시작
  requestAnimationFrame(() => {
    setTimeout(() => doExpensiveWork(), 0); // 또는 yield
  });
});
```

---

## ✨ 올바른 이해와 사용

### After: 3단계의 정확한 정의

```
                                        ┌── (paint) ──┐
사용자 입력 ─── 큐 대기 ─── 핸들러 ─── 후속 작업 ─── 화면 표시
   t0          t1            t2        t3            t4

  Input Delay     Processing      Presentation Delay
  = t1 - t0       = t2 - t1       = t4 - t2

t0: 사용자가 손가락을 떼거나 키를 누른 시점 (event.timeStamp ≈ startTime)
t1: 이벤트 핸들러가 메인 스레드에서 실행 시작 (processingStart)
t2: 모든 동기 핸들러 실행 종료 (processingEnd)
t3: layout/paint/composite 시작
t4: 화면에 픽셀이 반영된 시점 (next paint)
```

| 단계 | 측정값 | 원인 | 처방 카테고리 |
|------|--------|------|--------------|
| Input Delay | processingStart - startTime | 메인 스레드 점유 | Long task 제거, third-party 지연 |
| Processing | processingEnd - processingStart | 핸들러 + 동기 리렌더 | 핸들러 분할, 메모이제이션 |
| Presentation | (startTime + duration) - processingEnd | layout/paint 비용 | virtualization, contain |

### After: Event Timing 필드 매핑

```javascript
// PerformanceEventTiming의 정확한 의미
{
  startTime: 1000.0,         // event.timeStamp와 거의 같음 (입력 발생 시점)
  processingStart: 1080.0,   // 첫 listener 실행 시작
  processingEnd: 1120.0,     // 마지막 listener 실행 종료
  duration: 168.0,           // 8ms로 quantize된 "startTime ~ 다음 페인트"
  // → 실제 next paint = startTime + duration = 1168.0

  interactionId: 42,
  name: 'click',
  target: HTMLElement,
}

// 따라서:
// inputDelay = processingStart - startTime = 80ms
// processing = processingEnd - processingStart = 40ms
// presentationDelay = duration - (processingEnd - startTime) = 168 - 120 = 48ms

// 주의: duration은 8ms로 반올림 → presentation 계산도 8ms 단위 오차
// processingStart / processingEnd는 정확 (사용자 액션 후의 정보라 안전)
```

---

## 🔬 내부 동작 원리

### 1. 메인 스레드 타임라인 vs Event Timing

```
시간 →
[━━━━━━ Long Task (다른 작업) ━━━━━━]  ← 사용자가 이 사이에 클릭
                          ↑
                     event.timeStamp (startTime)
                          ↓
                     이벤트 큐에 PointerEvent 추가
                          ↓
                          ⟶ Long Task가 끝날 때까지 대기 (Input Delay)
                                                  ↓
                                          [── 핸들러 실행 ──]
                                          processingStart
                                                          ↓
                                                  processingEnd
                                                          ⟶ rendering pipeline
                                                                                ↓
                                                                          next paint
                                                                          (= startTime + duration)
```

### 2. Input Delay가 큰 경우의 분석

```javascript
// 케이스: 핸들러는 빠른데 input delay 300ms
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.interactionId) continue;

    const inputDelay = entry.processingStart - entry.startTime;
    if (inputDelay > 100) {
      console.warn(`Input Delay ${inputDelay}ms — 다른 long task가 메인 스레드 점유 중`);
      console.warn('Long Task observer와 cross-reference 필요');
    }
  }
});
observer.observe({ type: 'event', buffered: true, durationThreshold: 50 });

// 동시에 Long Task 관찰
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    // startTime ~ startTime+duration 동안 다른 입력이 막힘
    console.log(`Long Task ${entry.duration}ms @ ${entry.startTime}`);
  }
}).observe({ entryTypes: ['longtask'] });

// 두 데이터를 시간 축에서 매칭:
// 사용자 입력 startTime = 1500, processingStart = 1800 → input delay 300ms
// 같은 시점에 Long Task: startTime = 1450, duration = 350 → 1450~1800 점유
// → 결론: 그 long task가 input delay의 범인
```

### 3. Processing이 큰 경우의 분석 (React 예시)

```javascript
// React의 processing time 구성
// 1. 이벤트 핸들러 실행
// 2. setState 호출 → scheduler에 update 등록
// 3. React 동기 모드면 즉시 reconciliation 시작
//    - Virtual DOM diff
//    - 컴포넌트 함수 재실행
//    - effect dependency 체크
// 4. commit phase
//    - DOM 변경 적용
//    - layout effect 실행
// 5. processingEnd → 브라우저가 layout/paint 시작

function MyComponent() {
  const [items, setItems] = useState([]);

  const handleClick = () => {
    // 핸들러 자체는 1ms
    setItems(generateThousandItems()); // 5ms

    // 하지만 React가 이어서 동기로:
    // - 1000개 항목 컴포넌트 함수 호출 ~150ms
    // - DOM 1000개 노드 추가 ~80ms
    // → processingEnd 시점이 핸들러 끝이 아니라 commit 끝
  };

  return <List items={items} />;
}

// processingEnd - processingStart = 230ms+ (Poor processing)
```

### 4. Presentation Delay가 큰 경우

```javascript
// 핸들러는 5ms, 그런데 paint가 300ms 걸린다면?

button.addEventListener('click', () => {
  // CSS class 변경으로 50개 요소의 grid layout 재계산 유발
  document.body.classList.add('zoomed');
  // CSS: .zoomed .grid-item { transform: scale(1.2); width: 250px; }
});

// 측정:
// processingStart = 1000
// processingEnd = 1005     (핸들러 5ms)
// duration = 308          (next paint at 1308)
// → presentation delay = 303ms

// 원인:
// - 1000개 grid 요소의 width 변경 → 전체 grid relayout
// - paint 영역이 viewport 전체
// - composite 단계는 빠름 (GPU)

// 처방:
// - transform: scale 만 변경 (composite-only, no layout)
// - contain: layout paint; CSS로 영향 범위 격리
// - virtualization (보이는 것만 렌더)
```

### 5. 다음 페인트 시점이 결정되는 메커니즘

```
processingEnd 직후 브라우저는 "render opportunity"를 잡음

조건:
  - 디스플레이 vsync 신호와 동기화 (60Hz면 16.67ms마다)
  - 메인 스레드가 free 상태여야 함
  - rendering pipeline 단계가 모두 끝나야 함

단계별 평균 시간 (보통의 경우):
  rAF callbacks:        0~5ms
  Style recalculation:  1~20ms (DOM 크기와 selector 복잡도)
  Layout:               5~100ms (DOM 노드 수, 영향 범위)
  Pre-paint / Paint:    5~50ms (paint area, layer 개수)
  Composite:            1~10ms (GPU)

→ 모두 합쳐 presentation delay
→ 가장 큰 비중: Layout (특히 width/height/position 변경 시)
```

### 6. 3단계 분해 시각화 코드

```javascript
function reportINPBreakdown(entry) {
  const inputDelay = entry.processingStart - entry.startTime;
  const processing = entry.processingEnd - entry.processingStart;
  const presentation = (entry.startTime + entry.duration) - entry.processingEnd;

  // ASCII bar chart
  const total = inputDelay + processing + presentation;
  const scale = 60 / total;
  const bar = (n) => '█'.repeat(Math.round(n * scale));

  console.log(`Total: ${total.toFixed(0)}ms`);
  console.log(`  Input Delay:  ${inputDelay.toFixed(0).padStart(4)}ms ${bar(inputDelay)}`);
  console.log(`  Processing:   ${processing.toFixed(0).padStart(4)}ms ${bar(processing)}`);
  console.log(`  Presentation: ${presentation.toFixed(0).padStart(4)}ms ${bar(presentation)}`);

  // 진단
  const max = Math.max(inputDelay, processing, presentation);
  if (max === inputDelay) {
    console.log('→ 메인 스레드 점유 (long task) 의심. Long Task observer 확인.');
  } else if (max === processing) {
    console.log('→ 핸들러/리렌더 비용 의심. 핸들러 분할, 메모이제이션 검토.');
  } else {
    console.log('→ Layout/Paint 비용 의심. CSS contain, virtualization 검토.');
  }
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 3단계 동시 측정

```javascript
const obs = new PerformanceObserver((list) => {
  const interactions = new Map();

  for (const entry of list.getEntries()) {
    if (!entry.interactionId) continue;

    const existing = interactions.get(entry.interactionId) || {
      latency: 0, inputDelay: 0, processing: 0, presentation: 0, target: '', name: ''
    };

    const lat = entry.duration;
    if (lat > existing.latency) {
      existing.latency = lat;
      existing.inputDelay = entry.processingStart - entry.startTime;
      existing.processing = entry.processingEnd - entry.processingStart;
      existing.presentation = (entry.startTime + entry.duration) - entry.processingEnd;
      existing.target = entry.target?.tagName + (entry.target?.id ? `#${entry.target.id}` : '');
      existing.name = entry.name;
    }

    interactions.set(entry.interactionId, existing);
  }

  console.table([...interactions.values()].sort((a, b) => b.latency - a.latency));
});

obs.observe({ type: 'event', buffered: true, durationThreshold: 40 });
```

### 실험 2: 각 케이스 인위적 재현

```javascript
function block(ms) {
  const end = performance.now() + ms;
  while (performance.now() < end) {}
}

// 케이스 A: Input Delay 큰 버튼
// (다른 곳에서 setInterval로 long task 지속)
setInterval(() => block(200), 100);
document.getElementById('caseA').addEventListener('click', () => {
  // 핸들러 자체는 0ms
});
// 예상: inputDelay ~100ms, processing ~0ms, presentation ~16ms

// 케이스 B: Processing 큰 버튼
document.getElementById('caseB').addEventListener('click', () => {
  block(300); // 핸들러가 300ms
});
// 예상: inputDelay ~0ms, processing ~300ms, presentation ~16ms

// 케이스 C: Presentation 큰 버튼
const list = document.getElementById('huge-list');
document.getElementById('caseC').addEventListener('click', () => {
  // 5000개 li 일괄 추가
  const frag = document.createDocumentFragment();
  for (let i = 0; i < 5000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    frag.appendChild(li);
  }
  list.appendChild(frag);
  // 핸들러는 ~50ms지만 layout이 ~200ms+
});
// 예상: inputDelay ~0ms, processing ~50ms, presentation ~200ms+
```

### 실험 3: web-vitals attribution으로 검증

```javascript
import { onINP } from 'web-vitals/attribution';

onINP((metric) => {
  const a = metric.attribution;
  console.log(`INP ${metric.value}ms (${metric.rating})`);
  console.log(`  Target: ${a.interactionTarget}`);
  console.log(`  Type: ${a.interactionType}`);
  console.log(`  Input Delay: ${a.inputDelay}ms`);
  console.log(`  Processing: ${a.processingDuration}ms`);
  console.log(`  Presentation: ${a.presentationDelay}ms`);

  // LoAF entries (Chrome 123+)
  if (a.longAnimationFrameEntries?.length) {
    console.log(`  LoAF count: ${a.longAnimationFrameEntries.length}`);
    a.longAnimationFrameEntries.forEach(loaf => {
      loaf.scripts.forEach(s => {
        console.log(`    Script: ${s.invoker} (${s.duration}ms) — ${s.sourceURL}`);
      });
    });
  }
});
```

### 실험 4: DevTools에서 단계별 확인

```
Performance 패널 녹화 후:
1. Timings 트랙의 "Interaction" 항목 클릭
2. Summary 탭에서 색깔별 시간 확인:
   - 파란색: Input delay
   - 노란색: Processing duration
   - 보라색: Presentation delay
3. Main 트랙으로 이동 → Interaction 시간 범위 확인
4. 각 단계에 어떤 함수가 실행되는지 flame chart로 식별

색깔 매핑:
  Input Delay 구간 = 다른 task가 차지한 영역
  Processing 구간 = 이벤트 핸들러 + 동기 작업
  Presentation 구간 = "Recalculate Style", "Layout", "Paint", "Composite Layers" 박스들
```

---

## 📊 before/after 정량 비교

### 케이스 1: Input Delay 문제 (third-party 지연 로드)

```
Before:
  - Google Analytics, Hotjar, Intercom 모두 페이지 로드 시 동기 로드
  - 각각 ~150ms long task 발생
  - INP: 380ms
  - 분해: inputDelay 350ms / processing 20ms / presentation 10ms

After:
  - 첫 인터랙션 후로 모든 third-party 지연
  - INP: 95ms
  - 분해: inputDelay 60ms / processing 20ms / presentation 15ms
  - 개선: 4배
```

### 케이스 2: Processing 문제 (큰 리스트 React)

```
Before:
  - 검색 input 변경 시 5000개 항목 React 리렌더
  - INP: 520ms
  - 분해: inputDelay 30ms / processing 470ms / presentation 20ms

After:
  - useDeferredValue + React.memo + 가상화(react-window)
  - INP: 110ms
  - 분해: inputDelay 30ms / processing 60ms / presentation 20ms
  - 개선: 4.7배 (processing이 8배 줄어듦)
```

### 케이스 3: Presentation 문제 (큰 layout)

```
Before:
  - 사이드바 토글 시 메인 영역 width 변경 → 전체 grid relayout
  - INP: 340ms
  - 분해: inputDelay 20ms / processing 30ms / presentation 290ms

After:
  - transform: translateX 만 사용 (composite-only)
  - .main { contain: layout style; }
  - INP: 60ms
  - 분해: inputDelay 20ms / processing 30ms / presentation 10ms
  - 개선: 5.6배 (presentation이 29배 줄어듦)
```

---

## 🤔 트레이드오프

```
3단계 분해 사용 비용:
  ✅ 정확한 처방 가능
  ✅ 비용 추적 가능 (어디서 시간을 쓰는지)
  ❌ web-vitals/attribution 등 추가 코드 (~3KB)
  ❌ RUM 데이터에서 각 단계 분포를 따로 분석 필요

duration의 8ms quantization:
  ✅ 사용자 식별 어렵게 (개인정보 보호)
  ❌ presentation delay 계산에 ±8ms 오차
  → 작은 인터랙션에서 noise 크다 → durationThreshold > 16 권장

attribution 한계:
  ✅ Chrome 123+ LoAF로 script 단위 attribution 가능
  ❌ Safari, Firefox는 LoAF 미지원
  ❌ Cross-origin 스크립트는 여전히 제한적
  → RUM은 Chromium 데이터 위주로 분석

최적화 우선순위:
  inputDelay > processing > presentation 순으로 영향 큼
  같은 100ms라도 inputDelay 100ms는 다른 모든 인터랙션에도 영향
  processing/presentation은 해당 인터랙션에만 영향
```

---

## 📌 핵심 정리

```
INP 3단계 분해
  Input Delay = processingStart - startTime
    원인: 다른 long task가 메인 스레드 점유
    처방: long task 제거, third-party 지연 로드

  Processing = processingEnd - processingStart
    원인: 핸들러 + 동기 리렌더 (React commit 등)
    처방: 핸들러 분할, useTransition, 메모이제이션

  Presentation = (startTime + duration) - processingEnd
    원인: layout/paint/composite 비용
    처방: virtualization, CSS contain, transform 사용

Event Timing API 필드
  startTime: 입력 발생 시점 (정확)
  processingStart/End: 핸들러 실행 구간 (정확)
  duration: 입력 ~ 다음 페인트 (8ms quantize)

진단 우선순위
  inputDelay 큼 → Long Task observer cross-reference
  processing 큼 → Performance flame chart에서 핸들러 분석
  presentation 큼 → Layout/Paint 박스 분석

도구
  web-vitals/attribution: 자동 분해 + LoAF 연결
  PerformanceObserver(type: 'event'): 수동 분해
  DevTools Performance: 시각적 검증
```

---

## 🤔 생각해볼 문제

**Q1.** Event Timing API의 `duration`은 8ms로 quantize되는데 `processingStart`와 `processingEnd`는 왜 정확한 값을 그대로 노출하는가? 같은 PerformanceEventTiming 객체 안에 있는데 왜 처리가 다른가?

**Q2.** React 컴포넌트의 `onClick` 핸들러 안에서 `setState`만 호출했다. 이때 `processingEnd`는 setState 호출 직후인가, React reconciliation + commit이 끝난 후인가?

**Q3.** 어떤 인터랙션의 `processingEnd` 직후 다른 무거운 task(예: setTimeout 콜백)가 메인 스레드를 점유하기 시작했다. 이 경우 presentation delay에 그 task의 시간이 포함되는가?

> 💡 **해설**
>
> **Q1.** `duration`은 "사용자 입력 발생 시점 ~ 다음 페인트"이고, startTime이 사용자 액션 시점이라는 점이 핵심이다. 정확한 startTime + 정확한 duration이 노출되면 공격자가 (startTime, duration) 페어를 cross-correlate해 사용자 행동의 정확한 timing fingerprint를 만들 수 있다. 특히 cross-origin 컨텍스트에서 다른 사이트가 자신의 PerformanceObserver로 같은 입력의 timing을 보면 사용자를 식별할 수 있다. 그래서 duration을 8ms로 반올림한다. processingStart/End는 사용자 액션 이후의 메인 스레드 내부 timing이라 startTime과 cross-correlate해도 의미 있는 fingerprint를 만들기 어렵고, 이미 메인 스레드에서 직접 측정 가능한 정보이므로 정확한 값을 노출해도 추가적인 정보 누출이 없다.
>
> **Q2.** `processingEnd`는 React reconciliation + commit이 끝난 후다. 정확히는 모든 동기 이벤트 listener가 끝난 시점인데, React 17+의 root-level event delegation에서 React는 모든 이벤트 listener를 하나의 root listener로 처리하면서 그 안에서 batched update를 모두 동기로 처리한다. 즉 onClick에서 setState를 호출하면 그 setState가 트리거한 reconciliation과 commit이 같은 root listener의 실행 일부로 처리되어 processingEnd 안에 포함된다. concurrent features(startTransition 등)를 사용하면 일부 작업이 다음 task로 미뤄져 processing 밖으로 빠지지만, 동기 setState는 모두 processing에 포함된다는 점이 React 컴포넌트에서 INP processing이 커지는 주된 이유다.
>
> **Q3.** 포함된다. presentation delay는 단순히 "processingEnd ~ next paint"이며, 그 사이에 어떤 task가 실행되든 무관하게 시간만 측정한다. 즉 processingEnd 직후 setTimeout 콜백 100ms task가 실행되면 그 100ms가 끝나야 브라우저가 paint를 할 기회를 잡으므로 presentation delay에 그 100ms가 포함된다. 그래서 "핸들러는 빠른데 presentation이 큰" 케이스가 layout/paint 때문만이 아니라 직후 task 때문일 수도 있다. 진단 시 LoAF entry나 Long Task observer로 같은 시간 구간의 다른 task를 확인해야 정확한 원인을 알 수 있다. 이는 핸들러 직후 setState나 부수효과를 setTimeout/microtask로 미루는 것이 항상 안전한 최적화가 아닌 이유이기도 하다 — 미룬 작업이 다음 paint를 막으면 presentation delay로 환산되어 똑같이 INP에 잡힌다.

---

<div align="center">

**[⬅️ 이전: Long Task](./02-long-tasks.md)** | **[다음: 작업 분할 — yield, scheduler.postTask, isInputPending ➡️](./04-task-splitting.md)**

</div>
