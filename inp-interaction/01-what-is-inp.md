# INP의 정체 — Interaction to Next Paint와 응답성의 통계학

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- INP(Interaction to Next Paint)는 정확히 무엇을 측정하며, FID(First Input Delay)와 무엇이 다른가?
- 한 세션에서 100번의 클릭이 있었다면 INP는 그중 어떤 값을 고르는가? p98이라는 통계가 등장하는 이유는?
- 왜 임계값이 200ms(Good) / 500ms(Poor)인가 — 60fps와 인간의 지각 한계는 어떻게 엮여 있는가?
- 어떤 이벤트가 측정되고(`click`, `keydown`, `pointerup`) 어떤 이벤트가 측정에서 제외되는가(`scroll`, `mousemove`)?
- 모바일 INP가 데스크톱보다 보통 2~5배 나쁜 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: FID는 "첫 입력의 입력 지연"만 본다

```
FID(First Input Delay, 2018~2024):
  사용자의 "첫 번째 인터랙션"에서
  입력 → 핸들러 시작까지의 지연(input delay)만 측정
  → 핸들러 실행 시간, paint 시간은 무시
  → 두 번째 클릭부터는 아예 측정 안 함

문제 시나리오:
  페이지 로드 후 첫 클릭: 50ms (Good)
  검색창 타이핑 중 한 글자마다 400ms 끊김: 측정 안 됨
  결과: FID는 Good, 사용자 체감은 끔찍

  → 실제 응답성을 반영하지 못하는 지표
```

### INP의 등장: 세션 전체 인터랙션의 응답성을 본다

```
INP(Interaction to Next Paint, 2024년 3월 Core Web Vitals 정식 채택):
  세션의 모든 인터랙션을 측정
  각 인터랙션: 입력 → 다음 페인트까지 전체 지연(input delay + processing + presentation)
  → 최악(또는 p98) 값을 INP로 보고

차이점 요약:
  FID = "첫 클릭이 얼마나 빨리 반응을 시작했나"
  INP = "세션 전체에서 가장 느렸던 인터랙션이 화면에 반영되기까지 얼마나 걸렸나"
```

| 지표 | 측정 대상 | 측정 범위 | 단계 |
|------|---------|---------|------|
| FID | 첫 입력 1회 | input delay만 | 입력 → 핸들러 시작 |
| INP | 모든 인터랙션 | 전체 지연 | 입력 → 다음 페인트 |

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: INP는 클릭 핸들러의 실행 시간이다

```javascript
// ❌ 잘못된 이해: 핸들러만 빠르면 INP가 좋다
button.addEventListener('click', () => {
  // 0.5ms — 매우 빠른 핸들러
  console.log('clicked');
});

// 그런데 같은 페이지에서 다른 곳:
setInterval(() => {
  heavyComputation(); // 매 100ms마다 300ms long task
}, 100);

// 실제 INP:
// 클릭 시점에 long task가 실행 중이면
// 핸들러가 시작될 때까지 200~300ms 대기(input delay)
// → INP = 300ms+ (Poor)
// 핸들러 코드 자체는 0.5ms여도 의미 없음
```

### Before: INP는 단순히 모든 인터랙션 평균이다

```javascript
// ❌ 잘못된 이해: 평균 응답시간 = INP
// 100번 클릭의 평균이 100ms면 INP = 100ms?

// ✅ 실제 알고리즘:
// 인터랙션 수 < 50 → 최대값(worst) 사용
// 인터랙션 수 >= 50 → 50개당 1개씩 제외 후 최악값
//   (대략 p98 — 98 percentile)
// → "가끔 발생하는 끔찍한 인터랙션"이 INP가 됨
// → 평균이 100ms여도 1번의 800ms가 INP를 결정할 수 있음

// 정확한 공식:
// excludedCount = Math.floor(totalInteractions / 50)
// INP = (excludedCount번째로 큰 값)
// 예: 250번 인터랙션 → 5개 제외 → 6번째로 큰 값이 INP
```

### Before: 모든 이벤트가 측정된다

```javascript
// ❌ 잘못된 이해: scroll, mousemove도 INP에 포함

// ✅ 실제: INP에 포함되는 이벤트는 제한적
// 포함:
//   click, auxclick, contextmenu (마우스 클릭)
//   pointerdown / pointerup (터치/포인터)
//   keydown / keyup (키보드)
// 제외:
//   scroll (브라우저가 별도 컴포지터 스레드에서 처리)
//   mousemove, mouseover (너무 빈번)
//   hover 이벤트
//   wheel
//
// 이유:
// scroll은 메인 스레드와 독립된 합성(compositor) 스레드가 처리해
// 메인 스레드가 바빠도 부드럽게 동작할 수 있음
// hover/mousemove는 사용자가 "응답"을 기대하는 액션이 아님
```

---

## ✨ 올바른 이해와 사용

### After: INP의 정확한 정의

```
INP는 "세션 중 발생한 인터랙션들의 latency 분포 중 p98 근처의 값"이다.

1개 인터랙션의 latency:
  startTime: 사용자가 입력을 시작한 시점 (예: pointerdown)
  endTime: 입력에 대한 응답이 다음 프레임에 페인트된 시점
  latency = endTime - startTime

세션 INP:
  모든 인터랙션을 latency 내림차순 정렬
  앞에서부터 floor(N / 50) 개 제외
  남은 것 중 첫 번째(= 최악) 값이 INP
  N < 50 일 때는 단순히 최대값
```

### After: 임계값의 근거

```
Good:  ≤ 200ms
       사용자가 "즉각적"이라고 느끼는 한계 (Nielsen Norman Group 연구)
       60fps 환경에서 ~12 프레임 안에 응답

Needs Improvement: 200~500ms
       "지연을 느끼지만 작업은 계속할 수 있음"

Poor:  > 500ms
       사용자가 "버벅거린다"고 명확히 인지
       클릭이 무시된 것처럼 보여서 재클릭(double-click) 유도
```

### After: 측정 가능한 이벤트들과 그룹화

```
Interaction = 사용자 의도 1회 = 여러 이벤트 그룹
  탭/클릭 1회 = pointerdown → pointerup → click (3개 이벤트, interactionId 같음)
  키 입력 1회 = keydown → keypress → keyup (interactionId 같음)
  → 같은 interactionId 안에서 가장 큰 latency가 그 인터랙션의 latency

interactionId:
  Event Timing API가 부여
  pointerdown ~ pointerup 사이의 모든 이벤트
  keydown ~ keyup 사이의 모든 이벤트
  하나의 interactionId = 사용자가 인지하는 1번의 인터랙션
```

---

## 🔬 내부 동작 원리

### 1. 인터랙션의 3단계 분해

```
┌─────────────┬──────────────────┬──────────────────┐
│ Input Delay │ Processing Time  │ Presentation     │
│             │                  │ Delay            │
├─────────────┼──────────────────┼──────────────────┤
│ 입력 발생   │ 이벤트 핸들러    │ 핸들러 종료      │
│ ↓           │ 실행             │ ↓                │
│ 핸들러 시작 │                  │ 다음 페인트      │
└─────────────┴──────────────────┴──────────────────┘

Input Delay (입력 지연):
  사용자 입력 발생 시점부터 이벤트 핸들러가 실행되기까지
  주범: 메인 스레드가 long task로 점유된 상태
  → 다른 작업이 끝날 때까지 이벤트 큐에서 대기

Processing Time (처리 시간):
  핸들러 실행 시간 (이벤트 리스너 + 프레임워크 리렌더)
  → React/Vue의 상태 업데이트와 가상 DOM diff/reconcile 포함

Presentation Delay (페인트 지연):
  핸들러 끝 → 브라우저가 layout, paint, composite를 마치고 화면에 반영
  → 큰 reflow, 무거운 paint operation이 주범
```

### 2. 인터랙션의 latency 계산 — Event Timing API

```javascript
// 브라우저 내부의 의사 코드
// 각 이벤트마다 PerformanceEventTiming entry 생성

class PerformanceEventTiming {
  startTime;       // 이벤트가 큐에 들어간 시점 (입력 발생)
  processingStart; // 핸들러 실행 시작
  processingEnd;   // 핸들러 실행 종료
  duration;        // startTime ~ 다음 페인트 (8ms 단위로 반올림)
  interactionId;   // 같은 인터랙션 그룹의 식별자
  name;            // 'click', 'keydown', 'pointerup' 등

  // INP 계산용 latency
  get latency() {
    return this.duration; // = (다음 페인트 시점 - startTime)
  }
}

// 인터랙션 1회의 latency:
//   pointerdown.duration, pointerup.duration, click.duration 중 최대값
```

### 3. INP 계산 알고리즘 (web-vitals 라이브러리 기준)

```javascript
// 세션 동안 누적되는 인터랙션 latency 배열
const interactions = []; // {id, latency} 배열

function onEvent(entry) {
  if (!entry.interactionId) return; // 인터랙션이 아닌 이벤트 제외

  // 같은 interactionId 그룹 찾기
  const existing = interactions.find(i => i.id === entry.interactionId);
  if (existing) {
    // 같은 인터랙션의 다른 이벤트(pointerup → click 등)
    existing.latency = Math.max(existing.latency, entry.duration);
  } else {
    interactions.push({ id: entry.interactionId, latency: entry.duration });
  }

  // 메모리 관리: 상위 10개만 유지 (INP는 최악 근처만 필요)
  interactions.sort((a, b) => b.latency - a.latency);
  if (interactions.length > 10) interactions.length = 10;
}

function getINP(totalInteractionCount) {
  // p98 인덱스 계산
  const excludedCount = Math.min(
    interactions.length - 1,
    Math.floor(totalInteractionCount / 50)
  );
  return interactions[excludedCount]?.latency ?? 0;
}

// 예시:
// 인터랙션 49번 → excludedCount=0 → interactions[0] (최대값)
// 인터랙션 50번 → excludedCount=1 → interactions[1] (두 번째로 큰 값)
// 인터랙션 250번 → excludedCount=5 → interactions[5] (6번째로 큰 값)
```

### 4. 다음 페인트 시점 결정 — rendering pipeline

```
사용자 클릭
  ↓
[1] 이벤트 큐에 PointerEvent 추가
  ↓
[2] 메인 스레드가 현재 task 종료 (혹은 yield 지점 도달)
  ↓
[3] 메인 스레드가 PointerEvent task pickup
  ↓
[4] pointerdown → pointerup → click 핸들러 순차 실행
  ↓
[5] requestAnimationFrame 콜백 실행 (있다면)
  ↓
[6] style/layout 재계산
  ↓
[7] paint
  ↓
[8] composite (GPU로 전달)
  ↓
[9] 화면에 표시 ← 이 시점이 "Next Paint"
  ↓
PerformanceEventTiming.duration 확정
```

### 5. interactionId 부여 규칙

```
포인터(터치/마우스):
  pointerdown → 새 interactionId 생성
  pointerup → 같은 id 유지
  click → 같은 id 유지
  → 한 번의 탭/클릭은 1개 interactionId

  드래그 (pointerdown → pointermove × N → pointerup):
  pointermove는 interactionId 없음 (스크롤과 비슷한 이유)
  → 드래그 전체가 1개의 인터랙션으로 카운트

키보드:
  keydown → 새 interactionId 생성
  keypress → 같은 id 유지
  keyup → 같은 id 유지
  → 한 글자 입력은 1개 interactionId

  키 길게 누르기 (auto-repeat):
  반복되는 keydown 각각이 새 interactionId
  → 같은 키여도 1초간 누르면 ~30개 인터랙션
```

### 6. 8ms duration quantization (개인정보 보호)

```javascript
// PerformanceEventTiming.duration은 8ms 단위로 반올림됨
// 이유: 정확한 timing으로 사용자 식별 가능 → 개인정보 보호

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.duration);
    // 0, 8, 16, 24, 32, 40... (8의 배수만)
  }
});
observer.observe({ type: 'event', buffered: true });

// processingStart / processingEnd는 정확함 (사용자가 액션을 시작한 후이므로 안전)
// 단, INP 측정에는 duration을 사용 → 8ms 해상도가 한계
```

---

## 💻 실험으로 확인하기

### 실험 1: web-vitals 라이브러리로 실시간 INP 측정

```javascript
// web-vitals 5.x
import { onINP } from 'web-vitals/attribution';

onINP((metric) => {
  console.log('INP:', metric.value, 'ms');
  console.log('Rating:', metric.rating); // 'good' | 'needs-improvement' | 'poor'

  // attribution: 어떤 인터랙션이 INP를 결정했는가
  const attr = metric.attribution;
  console.log('Event type:', attr.interactionType);  // 'pointer' | 'keyboard'
  console.log('Event target:', attr.interactionTarget); // 'button#submit'
  console.log('Input delay:', attr.inputDelay);
  console.log('Processing duration:', attr.processingDuration);
  console.log('Presentation delay:', attr.presentationDelay);
}, { reportAllChanges: true });

// reportAllChanges: true → INP가 갱신될 때마다 콜백
// false (기본) → 페이지 떠날 때 1번만
```

### 실험 2: PerformanceObserver로 직접 측정

```javascript
const interactions = new Map();

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.interactionId) continue;

    const existing = interactions.get(entry.interactionId);
    if (existing) {
      existing.latency = Math.max(existing.latency, entry.duration);
    } else {
      interactions.set(entry.interactionId, {
        latency: entry.duration,
        name: entry.name,
        target: entry.target?.tagName,
        // 3단계 분해
        inputDelay: entry.processingStart - entry.startTime,
        processing: entry.processingEnd - entry.processingStart,
        presentation: (entry.startTime + entry.duration) - entry.processingEnd,
      });
    }
  }

  // 현재까지의 최악 인터랙션 출력
  const sorted = [...interactions.values()].sort((a, b) => b.latency - a.latency);
  console.table(sorted.slice(0, 5));
});

observer.observe({ type: 'event', buffered: true, durationThreshold: 16 });
// durationThreshold: 16ms 미만은 무시 (Good 인터랙션은 알 필요 없음)
```

### 실험 3: 인공적으로 Poor INP 만들기

```javascript
// long task를 가짜로 발생시켜 INP 악화 시연
function blockMainThread(ms) {
  const end = performance.now() + ms;
  while (performance.now() < end) {} // busy wait
}

document.getElementById('slow-button').addEventListener('click', () => {
  blockMainThread(600); // 핸들러가 600ms 점유
  document.getElementById('result').textContent = 'done';
});

// 결과:
// 클릭 → INP ~600ms (Poor)
// 분해: input delay ~0ms / processing ~600ms / presentation ~16ms

// 비교: blockMainThread를 setInterval로 옮기면
setInterval(() => blockMainThread(300), 100);
document.getElementById('fast-button').addEventListener('click', () => {
  console.log('clicked'); // 핸들러 자체는 빠름
});
// 클릭 → INP ~300ms (Poor)
// 분해: input delay ~300ms / processing ~0ms / presentation ~16ms
// → 핸들러가 빨라도 input delay로 인해 Poor
```

### 실험 4: Chrome DevTools Performance 패널

```
1. DevTools > Performance > 녹화 시작
2. 페이지에서 클릭/타이핑 수행
3. 녹화 종료
4. Timings 트랙에서 "Interaction" 항목 확인
   - 파란색: input delay
   - 노란색: processing
   - 보라색: presentation delay
5. 가장 긴 인터랙션을 클릭 → 상세 breakdown
6. Main 트랙에서 해당 시점의 Long Task와 실행된 함수 확인
```

---

## 📊 before/after 정량 비교

### 시나리오: 검색 입력 자동완성 컴포넌트

```javascript
// Before: 매 keystroke마다 동기적 필터링
input.addEventListener('input', (e) => {
  const query = e.target.value;
  const results = items.filter(item =>
    item.name.toLowerCase().includes(query.toLowerCase())
  ); // 10,000개 항목 필터 ~80ms
  renderResults(results); // DOM 업데이트 ~120ms
});

// 측정 (100번 타이핑):
// 평균 latency: 210ms
// p98 latency: 280ms
// INP: 280ms (Poor)
```

```javascript
// After: 디바운스 + 작업 분할
let timer = null;
input.addEventListener('input', (e) => {
  const query = e.target.value;
  clearTimeout(timer);
  timer = setTimeout(async () => {
    // requestIdleCallback 또는 scheduler.yield()로 분할
    const results = await filterInChunks(items, query);
    renderResults(results);
  }, 150);
});

async function filterInChunks(items, query) {
  const result = [];
  const CHUNK = 1000;
  for (let i = 0; i < items.length; i += CHUNK) {
    const chunk = items.slice(i, i + CHUNK);
    result.push(...chunk.filter(item =>
      item.name.toLowerCase().includes(query.toLowerCase())
    ));
    if (i + CHUNK < items.length) await scheduler.yield(); // 메인 스레드 양보
  }
  return result;
}

// 측정 (100번 타이핑):
// 평균 latency: 24ms
// p98 latency: 48ms
// INP: 48ms (Good) — 5.8배 개선
```

### 측정 도구별 비교

| 도구 | INP 측정 방식 | 장점 | 단점 |
|------|--------------|------|------|
| CrUX (Chrome UX Report) | 실제 사용자 RUM | 진짜 사용자 데이터 | 28일 이동 평균 |
| PageSpeed Insights | CrUX + Lighthouse | 즉시 확인 가능 | Lab 환경 |
| web-vitals (RUM) | 사이트에 직접 삽입 | 실시간, 세분화 | 직접 구현 필요 |
| DevTools Performance | 1회 세션 추적 | 상세 breakdown | 개발자 환경 |

---

## 🤔 트레이드오프

```
INP를 강박적으로 0에 가깝게 만들기:
  ✅ 모든 인터랙션이 즉각적
  ❌ 코드 복잡도 폭발 (모든 핸들러를 yield 분할)
  ❌ 마이크로 최적화로 개발 속도 저하
  → 200ms 이하면 충분, 500ms 이상만 집중

p98 vs 평균:
  p98 사용 이유: 평균은 가끔 있는 끔찍한 경험을 숨김
  단점: 가끔 발생하는 long task 1개가 전체 점수를 결정
  → "최악의 1%" 사용자 경험 보호가 우선

FID에서 INP로의 전환:
  많은 사이트가 FID는 Good이지만 INP는 Poor
  → 첫 클릭은 빠르지만 SPA 라우팅 / 검색 / 폼 입력에서 막힘
  → 페이지 로드 최적화에서 인터랙션 최적화로 무게중심 이동

scroll/hover 제외:
  ✅ 컴포지터 스레드가 처리하므로 의미 있음
  ❌ scroll-jank가 심해도 INP는 Good
  → CLS와 함께 봐야 전체 응답성 평가 가능
```

---

## 📌 핵심 정리

```
INP = Interaction to Next Paint
  세션 동안 발생한 모든 인터랙션의 latency 분포
  N < 50: 최대값
  N >= 50: floor(N/50) 개 제외 후 최악값 (대략 p98)

FID와의 차이
  FID: 첫 입력의 input delay만 (1차원)
  INP: 모든 인터랙션의 입력 지연 + 처리 + 페인트 (3차원)

3단계 분해
  Input Delay: 입력 → 핸들러 시작 (long task가 막음)
  Processing: 핸들러 실행 (이벤트 리스너 + 리렌더)
  Presentation: 핸들러 끝 → 다음 페인트 (layout/paint)

임계값
  Good ≤ 200ms / Poor > 500ms
  근거: 60fps × ~12프레임 = 200ms (즉각감), > 500ms는 명확한 지연 인지

측정 대상
  click, pointerdown/up, keydown/keyup
  scroll, mousemove, hover 제외 (컴포지터/비의도적)
  duration은 8ms로 quantize (개인정보 보호)
```

---

## 🤔 생각해볼 문제

**Q1.** 사용자가 페이지에서 단 1번 클릭만 했고 그 클릭의 latency가 800ms였다. 같은 페이지에서 100번 클릭한 다른 사용자는 모든 클릭이 80ms였다. CrUX는 두 사용자의 INP를 어떻게 다르게 보고하는가?

**Q2.** `<input>` 필드에서 1초간 키를 누르고 있어 auto-repeat로 30번의 keydown이 발생했다. 이 30번의 keydown은 1개 인터랙션인가, 30개 인터랙션인가? INP 계산에 어떻게 반영되는가?

**Q3.** 핸들러 안에서 `await fetch(...)` 후 setState를 호출하는 React 컴포넌트가 있다. 네트워크 응답이 2초 걸린다면 이 인터랙션의 INP latency는 2000ms 이상인가? 아니라면 왜인가?

> 💡 **해설**
>
> **Q1.** 단일 사용자의 INP는 그 사용자의 세션 인터랙션 분포에서 결정된다. 첫 사용자(1번 클릭): N<50이므로 최대값 = 800ms → 그 사용자의 INP = 800ms(Poor). 두 번째 사용자(100번 클릭): excludedCount = floor(100/50) = 2 → 3번째로 큰 값이 INP. 모든 클릭이 80ms이므로 INP = 80ms(Good). CrUX는 이런 개별 사용자의 INP들을 모아 분포를 만들고, 75 percentile을 사이트의 대표 INP로 보고한다. 따라서 사이트 입장에서는 두 사용자가 각각 다른 INP 값으로 분포에 기여한다.
>
> **Q2.** auto-repeat의 각 keydown은 별도의 새로운 `interactionId`를 부여받는다. 즉 30번의 keydown = 30개의 인터랙션. INP는 그중 가장 느린 keydown 처리의 latency를 후보로 본다. 인터랙션 수가 N에 30이 추가되므로 excludedCount(p98 위치) 계산에도 영향을 준다. 사용자 입장에서는 "키 한 번 길게 누름"이지만 시스템 입장에서는 30개 인터랙션이라 통계적으로 INP를 끌어내리는 데 기여할 수 있다(자동 반복 이벤트는 일반적으로 처리 비용이 낮기 때문). 단, auto-repeat 키 입력 중 무거운 reactive UI(예: 검색)가 있다면 30번 모두 long processing이 되어 그중 하나가 INP를 결정할 수 있다.
>
> **Q3.** INP latency는 2000ms 이상이 아니다. `await fetch(...)`는 마이크로태스크로 핸들러의 동기 부분을 끝낸 뒤, fetch 응답이 오면 then 콜백이 새로운 task로 실행된다. INP의 duration은 "이벤트 startTime ~ 다음 페인트"이며, 핸들러의 동기 부분이 끝나면 브라우저는 곧 페인트를 수행할 수 있다(상태 변경이 없다면). 따라서 fetch 자체는 INP에 직접 영향을 주지 않는다. 다만 fetch 응답 후 setState로 인한 리렌더가 무겁다면 그건 별개의 작업이고 INP는 핸들러 동기 부분과 그 직후의 페인트까지만 측정한다. 사용자에게 보이는 "응답성"은 좋지만, 데이터가 화면에 반영되는 시간은 별개의 UX 문제라는 점을 구분해야 한다. (정확히는 비동기 응답 후 setState로 인한 추가 렌더도 별도의 새 작업으로, INP에 직접 잡히지 않는다.)

---

<div align="center">

**[⬅️ 이전: Chapter 2 — TTFB와 서버 응답](../lcp-loading/06-ttfb-server.md)** | **[다음: Long Task — 메인 스레드를 묶는 50ms 규칙 ➡️](./02-long-tasks.md)**

</div>
