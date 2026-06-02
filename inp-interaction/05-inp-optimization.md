# INP 개선 — 실전 패턴: 디바운스, useTransition, 메모이제이션, 가상화

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 검색창의 매 keystroke에 fetch를 보내는 코드를 어떻게 고치는가 — 디바운스, 스로틀 중 무엇을 쓰며 시간은 얼마로?
- React `startTransition`/`useTransition`은 정확히 무엇을 "transition"하는가? 클릭 핸들러에 무작정 감싸면 어떤 부작용이 있는가?
- `useDeferredValue`와 `useTransition`은 언제 어떻게 다른가?
- `React.memo`로 감싸면 항상 빨라지는가 — 오히려 느려지는 케이스는?
- 1만 행 테이블을 react-window 같은 가상화 없이도 INP를 살릴 수 있는 방법이 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 핸들러도 호출 빈도/렌더 비용에 따라 INP가 달라진다

```
같은 검색 컴포넌트, 같은 5000개 데이터:

설정 A: 매 keystroke마다 동기 필터 + 동기 렌더
  → 100ms × 매 글자 = 매 인터랙션 long task
  → INP 500ms+ (Poor)

설정 B: 200ms 디바운스 + useTransition + 가상화
  → keystroke는 즉시 input value만 업데이트 (5ms)
  → 200ms 후에 필터링 시작 (background priority)
  → 결과 도착 시 가상화 컴포넌트가 viewport 내 ~10개 행만 렌더
  → INP 30ms (Good)

코드 변경: 50줄, 외부 라이브러리 1개
효과: 16배 개선
```

### React 동시성과 INP

```
React 18 도입 배경:
  React 17까지는 setState → 동기 reconciliation + commit
  → state 업데이트가 무겁다면 전체가 long task
  → INP 직격탄

React 18+ Concurrent Features:
  startTransition: "이 업데이트는 덜 시급하다" 선언
  → React가 reconciliation을 chunk로 분할 (~5ms씩)
  → 사이에 입력/paint 끼어들 수 있음
  useDeferredValue: 값을 "지연된 버전"으로 사용
  useTransition: state 업데이트를 transition으로 mark
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 디바운스만 걸면 끝

```javascript
// ❌ 디바운스로 검색 호출 줄임
let timer;
input.addEventListener('input', (e) => {
  clearTimeout(timer);
  timer = setTimeout(() => {
    const results = filter(items, e.target.value); // 동기 100ms
    render(results);                                // 동기 80ms
  }, 300);
});

// INP는 여전히 200ms+
// 이유: 디바운스는 호출 빈도만 줄임, 한 번의 처리는 여전히 무거움
// 그리고 디바운스 콜백 자체도 메인 스레드 task
// → 그 task가 long task면 똑같이 INP 악화
```

### Before: useTransition으로 모든 setState를 감싸기

```jsx
// ❌ 무분별한 transition
const [, startTransition] = useTransition();

function handleSubmit() {
  startTransition(() => {
    setSubmitting(true);     // 버튼 상태 — 즉시 반영 필요!
    setFormData(data);       // form 값 — 즉시 반영 필요!
    submitToServer(data);    // 비동기 — transition과 무관
  });
}

// 문제:
// transition으로 마킹된 setState는 "interrupt 가능" + "lower priority"
// → 버튼 disabled가 즉시 안 보임
// → 사용자가 다시 클릭 시도 → 중복 제출 위험
// → 모든 state를 transition으로 옮기면 UI가 stale해보임

// ✅ 올바른 사용: "급하지 않은" 업데이트만 transition
function handleSubmit() {
  setSubmitting(true);           // 즉시 (urgent)
  startTransition(() => {
    setSearchResults(filter()); // 무거운 리스트 갱신 (non-urgent)
  });
}
```

### Before: React.memo는 항상 빠르다

```jsx
// ❌ 모든 컴포넌트에 memo
const Item = React.memo(({ name, onClick }) => {
  return <div onClick={onClick}>{name}</div>;
});

// 부모:
function List({ items }) {
  return items.map(item => (
    <Item
      key={item.id}
      name={item.name}
      onClick={() => handleClick(item.id)}  // 매 렌더마다 새 함수!
    />
  ));
}

// 문제:
// onClick이 매 렌더마다 새 함수 → memo의 shallow equality 실패
// → 모든 Item이 매번 리렌더
// → memo의 비교 비용만 추가 + 효과 없음 → 오히려 느림

// ✅ useCallback과 함께
const handleClick = useCallback((id) => { ... }, []);
return items.map(item => (
  <Item key={item.id} name={item.name} onClick={handleClick} id={item.id} />
));

// 더 근본적: memo의 비용 vs 효과 측정 필요
// 작은 컴포넌트는 비교 비용이 렌더 비용과 비슷 → memo 무의미
```

### Before: 큰 폼의 모든 input을 부모에서 controlled

```jsx
// ❌ 부모가 모든 필드 state 관리
function BigForm() {
  const [form, setForm] = useState({ name: '', email: '', phone: ''/*... 50 필드 */ });

  return (
    <>
      <input value={form.name} onChange={e => setForm({...form, name: e.target.value})} />
      <input value={form.email} onChange={e => setForm({...form, email: e.target.value})} />
      {/* ... 50개 input */}
    </>
  );
}

// 문제:
// 한 글자 타이핑 → 부모 setState → 모든 50개 input 리렌더
// → 50개 input 각각 reconciliation → INP 200ms+

// ✅ 필드별 분리 또는 ref 기반
function Field({ name, defaultValue }) {
  const [value, setValue] = useState(defaultValue);
  return <input value={value} onChange={e => setValue(e.target.value)} />;
}

// 또는 react-hook-form 사용 — uncontrolled + 필드별 격리
```

---

## ✨ 올바른 이해와 사용

### After: 빈도 제어 — 디바운스 vs 스로틀

```javascript
// 디바운스: "마지막 호출 이후 N ms 조용해지면 1번 실행"
// 사용처: 검색 입력 (타이핑 끝나길 기다림)
function debounce(fn, wait) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
}

// 스로틀: "N ms당 최대 1번만 실행"
// 사용처: 스크롤, 리사이즈 (연속 발생, 주기적 갱신 필요)
function throttle(fn, wait) {
  let lastCall = 0;
  let timer;
  return (...args) => {
    const now = Date.now();
    const remaining = wait - (now - lastCall);
    if (remaining <= 0) {
      lastCall = now;
      fn(...args);
    } else {
      clearTimeout(timer);
      timer = setTimeout(() => {
        lastCall = Date.now();
        fn(...args);
      }, remaining);
    }
  };
}

// 시간 선택 가이드:
// 검색 디바운스: 150~300ms (사용자 타이핑 리듬)
// resize 스로틀: 100~200ms (layout 비용 분산)
// scroll 스로틀: 16ms (60fps에 맞춤) 또는 rAF
```

### After: React 동시성 활용

```jsx
import { useState, useTransition, useDeferredValue, useMemo } from 'react';

function SearchableList({ items }) {
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();

  // 패턴 1: useTransition으로 무거운 업데이트 분할
  const handleChange = (e) => {
    setQuery(e.target.value); // 즉시 (urgent)
    startTransition(() => {
      // 무거운 부수 업데이트가 있다면 여기 (현재 예시는 query 자체만)
    });
  };

  // 패턴 2: useDeferredValue로 자식 컴포넌트에 지연된 값 전달
  const deferredQuery = useDeferredValue(query);

  const filtered = useMemo(
    () => items.filter(i => i.name.includes(deferredQuery)),
    [items, deferredQuery]
  );

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <ExpensiveList items={filtered} />
    </>
  );
}
```

### After: useTransition vs useDeferredValue 사용 가이드

```
useTransition:
  state setter를 transition으로 마킹
  사용처: setState를 직접 호출하는 곳
  코드: const [, startTransition] = useTransition();
         startTransition(() => setX(...));
  → "이 업데이트는 lower priority로 처리해줘"

useDeferredValue:
  값 자체를 지연
  사용처: prop으로 받은 값을 그대로 자식에게 넘길 때
  코드: const deferred = useDeferredValue(value);
        <Child value={deferred} />
  → "이 값이 변하면 자식 리렌더는 lower priority"

선택 기준:
  state 소유자(setter 있음): useTransition
  값만 받는 소비자(setter 없음): useDeferredValue

조합:
  부모: setState (즉시) + useDeferredValue로 자식 전달 (지연)
  → 입력 즉시 반영 + 자식 렌더는 background
```

---

## 🔬 내부 동작 원리

### 1. React Concurrent의 chunked reconciliation

```
React 18 fiber scheduler 내부:

setState 호출
  ↓
update 큐에 등록
  ↓
priority 결정:
  - urgent (default): SyncLane
  - transition (startTransition): TransitionLane

scheduler가 작업 시작:
  ┌─ SyncLane: 동기 reconciliation (이전 방식, INP 위험)
  └─ TransitionLane: chunked reconciliation
       각 fiber 처리 후 shouldYield() 체크
       → 5ms 넘으면 yield (다음 task slot 대기)
       → 사이에 입력 들어오면 처리

shouldYield() 내부:
  - performance.now() - startTime > 5ms 인지
  - navigator.scheduling.isInputPending() (Chromium)
  → true면 다음 yield까지 작업 중단
```

### 2. useTransition 코드 흐름

```jsx
const [isPending, startTransition] = useTransition();

startTransition(() => {
  setState(newValue);
});

// 내부 동작:
// 1. startTransition 호출 → React가 "현재 update가 transition임" mark
// 2. setState → TransitionLane 큐에 등록
// 3. React scheduler가 작업 시작 → chunked로 reconcile
// 4. 도중에 다른 urgent update(예: 입력) 들어오면:
//    - 현재 transition reconcile 중단
//    - urgent update 먼저 처리
//    - 완료 후 transition 다시 시작 (처음부터)
//    → "interruptible reconciliation"

// isPending:
// transition 작업이 진행 중인지 boolean
// → 로딩 인디케이터 표시 가능
```

### 3. React.memo의 shallow equality

```jsx
const MemoComponent = React.memo(MyComponent, areEqual?);

// areEqual 기본값 (shallow):
function defaultAreEqual(prev, next) {
  for (const key in prev) {
    if (!Object.is(prev[key], next[key])) return false;
  }
  return true;
}

// 비용:
// props key 수에 비례한 비교
// → props가 적고 자주 안 변하면 효과 큼
// → props에 inline object/function 있으면 매번 false → 효과 없음 + 비교 비용만 추가

// 효과 있는 경우:
const Item = React.memo(({ id, name, isSelected }) => { /* heavy */ });
// id, name, isSelected는 primitive → shallow 비교 잘 동작

// 효과 없는 경우:
const Item = React.memo(({ data, onClick, style }) => { ... });
// data가 매번 새 객체, onClick이 매번 새 함수 → 매 렌더 false
```

### 4. useMemo의 동작과 비용

```jsx
const filtered = useMemo(
  () => items.filter(i => i.name.includes(query)), // 비싼 계산
  [items, query]                                    // dependency
);

// 내부:
// 1. dependency array를 이전 값과 비교 (shallow)
// 2. 같으면 캐시된 값 반환 (계산 X)
// 3. 다르면 함수 실행 후 결과 캐싱

// 메모리 비용: 결과 1개 항상 보관
// 비교 비용: dependency 수에 비례 (보통 1~5개)
// → dependency가 자주 바뀌면 효과 없음 (매번 다시 계산 + 비교 비용)

// 진짜 효과:
// - 비싼 계산 (>1ms)
// - dependency 가 한동안 안 변함
// → 둘 다 만족해야 의미

// 잘못된 사용:
const sum = useMemo(() => a + b, [a, b]); // 계산이 너무 싸서 무의미
```

### 5. 가상화 (Virtualization) 원리

```jsx
// react-window 동작 원리

// 일반 리스트:
<ul>
  {items.map(item => <li>{item}</li>)} {/* 10000개 DOM 노드 */}
</ul>
// → 메모리 폭발, layout 비용 폭발

// 가상화:
<FixedSizeList itemSize={50} itemCount={10000} height={500}>
  {({ index, style }) => (
    <div style={style}>{items[index]}</div>
  )}
</FixedSizeList>

// 내부:
// 1. height 500px / itemSize 50px = 10개 visible
// 2. buffer 5개 추가 → 15개만 DOM 렌더
// 3. 전체 높이 = 10000 × 50 = 500000px 짜리 빈 div로 스크롤 영역 확보
// 4. scroll 이벤트 → visible 범위 계산 → 해당 항목만 새로 렌더
// 5. translateY로 보이는 위치에 absolute 배치

// 효과:
// DOM 노드: 10000개 → 15개 (665배 감소)
// Layout 시간: ~300ms → ~3ms (100배)
// memory: ~50MB → ~500KB (100배)
```

### 6. 큰 폼의 필드 분리

```jsx
// 부모가 form state 전부 관리하면:
function Parent() {
  const [form, setForm] = useState({/* 50 fields */});
  // 한 필드 변경 → 부모 리렌더 → 50개 자식 모두 리렌더 candidates

  return form.fields.map(f => (
    <Input value={form[f.name]} onChange={...} /> // 매 keystroke마다 모두 리렌더
  ));
}

// 필드별 자기 state:
function Field({ name, defaultValue, onCommit }) {
  const [value, setValue] = useState(defaultValue);
  return <input value={value} onChange={e => setValue(e.target.value)}
                onBlur={() => onCommit(name, value)} />;
}

function Parent() {
  const formRef = useRef({});
  return fields.map(f => (
    <Field key={f.name} name={f.name}
           onCommit={(n, v) => formRef.current[n] = v} />
  ));
}

// 효과:
// 한 글자 타이핑 → 해당 Field만 리렌더 (1개)
// 부모와 다른 형제 → 리렌더 안 됨
// INP: 200ms → 5ms
```

---

## 💻 실험으로 확인하기

### 실험 1: 디바운스 효과 측정

```javascript
import { onINP } from 'web-vitals';

// 측정 시작
onINP(metric => console.log('INP:', metric.value));

// Before
input.addEventListener('input', (e) => {
  const result = heavyFilter(items, e.target.value); // 100ms
  render(result);
});
// 100 글자 타이핑 → INP ~300ms

// After: 250ms 디바운스
let timer;
input.addEventListener('input', (e) => {
  clearTimeout(timer);
  timer = setTimeout(() => {
    const result = heavyFilter(items, e.target.value);
    render(result);
  }, 250);
});
// 100 글자 타이핑 → 마지막 한 번만 처리 → 사이 keystroke INP ~10ms
// 단, 250ms 후의 처리 자체는 여전히 100ms+
```

### 실험 2: useTransition 효과

```jsx
function SearchDemo({ items }) {
  const [query, setQuery] = useState('');
  const [filtered, setFiltered] = useState(items);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e) => {
    const value = e.target.value;
    setQuery(value); // 즉시

    startTransition(() => {
      // 무거운 필터링은 transition으로
      setFiltered(items.filter(i => i.name.includes(value)));
    });
  };

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && '...'}
      <List items={filtered} />
    </>
  );
}

// 측정:
// transition 없이: INP ~280ms (필터 + 리스트 렌더 동기 처리)
// transition 사용: INP ~35ms
//   input 자체는 즉시 반영, 리스트는 background로 처리됨
//   chunked reconciliation 덕분에 도중 입력 가능
```

### 실험 3: 가상화 비교

```jsx
// Before: 10000개 항목 직접 렌더
function ListNoVirtualization({ items }) {
  return (
    <ul>
      {items.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}

// 첫 렌더 + 정렬 시 INP: ~800ms
// DOM 노드: 10000개

// After: react-window 가상화
import { FixedSizeList } from 'react-window';

function ListVirtual({ items }) {
  return (
    <FixedSizeList height={500} itemCount={items.length} itemSize={40}>
      {({ index, style }) => (
        <div style={style}>{items[index].name}</div>
      )}
    </FixedSizeList>
  );
}

// 첫 렌더 + 정렬 시 INP: ~25ms
// DOM 노드: ~15개 (viewport + buffer)
// 개선: 32배
```

### 실험 4: 필드 분리 효과

```jsx
// Before: 부모 controlled
function FormBad() {
  const [data, setData] = useState({ name: '', email: '', /* 50 fields */ });
  return (
    <>
      {Object.keys(data).map(key => (
        <input
          key={key}
          value={data[key]}
          onChange={e => setData({ ...data, [key]: e.target.value })}
        />
      ))}
    </>
  );
}
// 타이핑 INP: ~140ms (50개 input 매번 리렌더)

// After: 필드별 분리
const Field = React.memo(({ name, defaultValue, onSave }) => {
  const [value, setValue] = useState(defaultValue);
  return (
    <input
      value={value}
      onChange={e => setValue(e.target.value)}
      onBlur={() => onSave(name, value)}
    />
  );
});

function FormGood() {
  const data = useRef({});
  const save = useCallback((k, v) => { data.current[k] = v; }, []);
  return fields.map(f => (
    <Field key={f.name} name={f.name} defaultValue="" onSave={save} />
  ));
}
// 타이핑 INP: ~8ms (해당 input만 리렌더)
```

---

## 📊 before/after 정량 비교

### 종합 시나리오: 5만 행 admin 대시보드

```
페이지 구성:
  - 검색 input (타이핑 시 필터링)
  - 5만 행 테이블
  - 정렬 가능한 컬럼 5개
  - 행마다 삭제 버튼

Before (naive 구현):
  - input onChange → 매 keystroke 즉시 필터링 + 렌더
  - 모든 행 DOM에 렌더
  - 부모가 selected state 관리 → 행 클릭마다 5만 행 비교

  측정:
  - 타이핑 INP: 480ms
  - 정렬 INP: 720ms
  - 행 클릭 INP: 280ms
  - Long Tasks: 페이지 사용 1분당 ~40개
  - 메모리: 580MB

After (전면 최적화):
  - input: 200ms 디바운스 + useDeferredValue
  - 필터링: useMemo + 결과를 transition으로 적용
  - 테이블: react-virtuoso 가상화
  - 행: React.memo + 안정적인 onClick (useCallback)
  - 정렬: useTransition + chunked merge sort + Web Worker (옵션)
  - 행 선택: Set으로 관리 + 자식이 selected 여부만 받음

  측정:
  - 타이핑 INP: 28ms
  - 정렬 INP: 45ms
  - 행 클릭 INP: 12ms
  - Long Tasks: 페이지 사용 1분당 ~2개
  - 메모리: 65MB

개선 요약:
  타이핑: 17배
  정렬: 16배
  행 클릭: 23배
  Long Task 빈도: 20배 감소
  메모리: 9배 감소
```

### 기법별 효과 (가장 흔한 케이스)

| 기법 | 적용 케이스 | 평균 INP 개선 |
|------|------------|--------------|
| 디바운스 (200ms) | 검색/자동완성 | 2~3배 |
| 스로틀 (16ms, rAF) | 스크롤 반응 UI | 3~5배 |
| useTransition | 큰 리스트 갱신 | 4~8배 |
| useDeferredValue | 무거운 자식 컴포넌트 | 3~5배 |
| React.memo (제대로) | 자주 안 바뀌는 자식 | 2~4배 |
| 가상화 (react-window) | 1000+ 항목 리스트 | 10~50배 |
| 필드 분리 | 큰 폼 | 10~30배 |
| Web Worker | 무거운 계산 (>30ms) | 5~20배 |

---

## 🤔 트레이드오프

```
디바운스:
  ✅ 호출 빈도 감소, 서버 부하 감소
  ❌ 사용자 인지 지연 추가 (200~300ms)
  → 검색은 OK, 입력 검증은 inline 응답이 더 자연스러움

useTransition:
  ✅ 무거운 업데이트 chunked
  ❌ 업데이트가 중단/재시작될 수 있음 → side effect 주의
  ❌ isPending 표시 안 하면 UI가 stale해보임
  ❌ 너무 자주 사용하면 코드 복잡도

useDeferredValue:
  ✅ 자식 컴포넌트의 렌더만 지연
  ❌ "지연된 값"이 다음 렌더에 반영 → flash 발생 가능
  → 보조 시각 표시 (opacity 낮춤 등) 권장

React.memo:
  ✅ 자주 리렌더되는 무거운 자식 차단
  ❌ shallow equality 비용 (props 많을수록)
  ❌ inline function/object props면 효과 없음
  → 측정 없이 막 쓰면 안 됨

useMemo / useCallback:
  ✅ 비싼 계산 캐싱, 자식의 memo 보존
  ❌ 모든 곳에 쓰면 메모리/비교 비용 누적
  → 비싼 계산이거나 의존성을 정말 안정시키려는 곳만

가상화:
  ✅ 큰 리스트 INP 폭발적 개선
  ❌ Ctrl+F 페이지 검색 불가 (DOM에 없으니까)
  ❌ 가변 높이 항목은 구현 복잡
  ❌ 접근성 (스크린 리더) 주의 필요

Web Worker:
  ✅ 진정한 병렬
  ❌ 통신 비용, DOM 접근 불가
  → 큰 순수 계산만
```

---

## 📌 핵심 정리

```
빈도 제어
  디바운스: 마지막 호출 후 N ms 조용 → 1회 (검색)
  스로틀: N ms당 최대 1회 (스크롤, 리사이즈)
  적정 시간: 검색 200~300ms, 스크롤 16ms

React 동시성
  useTransition: state setter를 lower priority로 (interruptible)
  useDeferredValue: 값을 지연된 버전으로 사용 (자식 렌더 지연)
  조합: 부모 즉시 update + 자식에 deferred prop

메모이제이션
  React.memo: shallow eq로 prop 비교, props 안정성 필수
  useMemo: 비싼 계산 캐싱, dependency 안정성 필수
  useCallback: 자식의 memo를 보존하기 위한 함수 안정화
  → 모두 측정 후 적용, 무차별 사용 금지

가상화
  큰 리스트(>1000)에 필수
  react-window, react-virtuoso, TanStack Virtual
  접근성 / 페이지 검색 한계 인지

큰 폼
  필드별 자기 state로 분리 → 다른 필드 리렌더 안 함
  uncontrolled (ref) + onBlur commit 패턴
  react-hook-form 같은 라이브러리 활용

전체 우선순위
  1. 핸들러 자체 무거우면 → 분할 (Ch3-04)
  2. 호출 빈도 많으면 → 디바운스/스로틀
  3. 리렌더가 무거우면 → useTransition, useDeferredValue, memo
  4. DOM 크면 → 가상화
  5. 순수 계산 무거우면 → Web Worker
```

---

## 🤔 생각해볼 문제

**Q1.** 검색 input에 300ms 디바운스를 걸었더니 INP는 좋아졌는데 사용자 만족도 조사에서 "느리다"는 불만이 늘었다. 무엇이 잘못되었을 가능성이 있는가?

**Q2.** `useTransition`으로 감싼 setState 안에서 부수효과(예: localStorage 저장, 분석 이벤트 전송)를 실행해도 안전한가? React가 transition을 interrupt하면 이 부수효과는 어떻게 되는가?

**Q3.** 1만 행 테이블에 `React.memo`로 감싼 `Row` 컴포넌트를 사용하고 있다. 사용자가 어떤 행을 선택하면 그 행만 강조되어야 하는데, 측정해보니 9999개 row가 매번 리렌더된다. 어떤 안티패턴이 있을 가능성이 큰가? 어떻게 진단하고 고치는가?

> 💡 **해설**
>
> **Q1.** 두 가지 가능성이 있다. 첫째, 디바운스 시간이 너무 길어 사용자 체감 응답이 늦어졌다 — 300ms 지난 후에 결과가 보이기 시작하므로 빠르게 타이핑하는 사용자는 "결과가 안 나오는 듯한" 인상을 받는다. 200ms 이하로 줄이거나 inline 시각 피드백(스피너, 카운트)을 즉시 보여줘야 한다. 둘째, 디바운스 콜백 자체가 무거운 작업을 동기로 수행해서 콜백이 실행되는 순간 long task가 발생, 그 시점 근처의 인터랙션이 막힌다. INP는 평균/p98이라 가끔 발생하는 무거운 작업이 그대로 잡히지 않을 수 있지만, 사용자는 "결과가 나타나는 순간 화면이 멈춤"으로 인지한다. 콜백 안의 필터링도 청크 분할/Worker 처리, 결과 렌더는 useTransition으로 감싸야 한다. 핵심: 디바운스는 "호출 빈도"만 줄이고 "한 번의 처리 비용"은 줄이지 않는다.
>
> **Q2.** 안전하지 않다. React는 transition을 다른 urgent update가 들어오면 interrupt하고 다시 처음부터 reconcile할 수 있다. 만약 reconciliation 도중에 부수효과를 실행했다면 그 부수효과는 이미 발생했고(localStorage에 저장, 분석 이벤트 전송 완료), 그 후 React가 작업을 폐기하면 사용자에게 보이는 결과는 없는데 부수효과는 발생한 상태가 된다 — 즉 "보이지 않는 클릭"이 분석에 잡힌다. 해결: 부수효과는 컴포넌트 함수 본문이나 reducer/setState 안이 아니라 `useEffect` 안에서 commit phase 이후에 실행해야 한다. useEffect는 실제로 화면에 반영된 후에만 실행되므로 transition이 interrupt되어도 효과 실행 자체가 일어나지 않는다. 또는 startTransition 콜백 안에서는 setState만 하고, 부수효과는 콜백 밖에서 실행하면 된다.
>
> **Q3.** 두 가지 흔한 안티패턴이 있다. (1) `<Row onClick={() => select(item.id)} />` 같은 inline function — 부모 리렌더마다 새 함수 생성으로 memo의 shallow eq 실패. 해결: `useCallback`으로 안정화하거나 `onClick={handleClick} data-id={item.id}` 패턴으로 id를 attribute로 넘기고 단일 핸들러에서 처리. (2) 부모 컴포넌트가 `selectedItems` 같은 객체/배열을 그대로 prop으로 내려보내고 각 row가 `selectedItems.includes(id)`로 판단 — 부모의 array가 매번 새 참조면 매 row가 selectedItems 변경으로 인식하여 리렌더. 해결: 각 row에 `isSelected={selectedSet.has(item.id)}` 같은 boolean primitive만 전달. 또는 더 나은 방법으로 selection state를 별도 context/store로 빼고 각 row가 자신의 id만 useSelector로 구독. 진단: React DevTools Profiler로 "왜 리렌더되었는가(why did this render?)" 기능 활성화 → 각 row 클릭 시 어떤 prop이 변경되었는지 확인. 또는 `<Row>`에 useEffect로 prop reference 변화를 로깅. 한 row만 변경되는데 9999개가 다 잡힌다면 부모가 매번 새 객체를 만들어내고 있다는 신호다.

---

<div align="center">

**[⬅️ 이전: 작업 분할](./04-task-splitting.md)** | **[다음: Chapter 4 — CLS의 정체 ➡️](../cls-visual-stability/01-what-is-cls.md)**

</div>
