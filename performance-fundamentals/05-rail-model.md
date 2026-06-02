# 성능 모델 — RAIL: 사용자 중심 성능 예산의 시작

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- RAIL의 4가지 구간(Response·Animation·Idle·Load)은 *어떤 사용자 행동*에 대응하는가?
- 16ms 프레임 예산에서 왜 "JS 처리는 10ms 이내"여야 하는가? 나머지 6ms는 어디로 가는가?
- Idle 작업을 50ms 청크로 나누는 이유와 `requestIdleCallback`의 한계는?
- 서버 중심 측정(p99 응답 시간, throughput)이 RAIL과 어떻게 다른 결론을 내는가?
- RAIL이 Core Web Vitals로 진화한 과정과 RAIL → CWV 매핑은?

---

## 🔍 왜 이게 존재하는가

### 문제: "빠르다"의 기준을 누가 정하는가

```
2010년대 초까지의 웹 성능 사고방식:

  서버 관점:
    p99 API 응답 ≤ 200ms
    Throughput ≥ 10K RPS
    Error rate ≤ 0.1%
    → "우리 서비스는 빠르다"

  프론트엔드 관점:
    페이지 로드 ≤ 3초
    onload 이벤트까지 ≤ 5초
    → "우리 페이지는 빠르다"

  하지만 사용자 관점:
    버튼 누르면 부드럽게 반응하는가?
    스크롤하면 끊김 없이 흐르는가?
    페이지 전환 시 답답하지 않은가?
    → 위 두 관점으로는 답할 수 없음

문제:
  서버 SLA, 프론트엔드 timing 둘 다
  "기계가 측정한 시간"이지 "사용자가 느낀 시간"이 아니었음
```

Google이 2015년 발표한 **RAIL 모델**은 이 격차를 메우는 첫 시도였습니다. "성능 목표를 사용자 행동 단위로 분해하고, 각 행동에 시간 예산을 부여하자"는 발상이었고, 이것이 2020년 Core Web Vitals의 직계 조상이 됩니다.

```
RAIL의 핵심 전제:
  성능은 "전체 시간"이 아니라
  "사용자가 하는 4가지 행동"에 대한 응답 시간이다.

  Response  : 사용자 입력에 반응하기
  Animation : 부드러운 시각적 변화
  Idle      : 메인 스레드가 한가할 때 작업 수행
  Load      : 첫 콘텐츠를 빠르게 보여주기
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "서버 p99 빠르면 사용자 경험 좋다"

```
❌ 서버 중심 SLA만 추적

운영 대시보드:
  API p50 = 45ms
  API p99 = 180ms
  Throughput = 12K RPS
  Error rate = 0.02%
  → 모든 지표 SLO 통과 → "건강한 서비스"

같은 시점 사용자 경험:
  홈 → 상세 진입 시 흰 화면 1.8초
  좋아요 버튼 누르면 0.5초 동안 멈춤
  스크롤 시 jank (프레임 드롭) 발생
  → "느리고 끊김 많음" 불만 다수

차이의 원인:
  - 서버 측정은 "API 처리 시간"만
  - 그 사이 네트워크, JS 파싱, 메인 스레드 블로킹, 렌더링 전부 빠짐
  - 사용자 인지 시간 = TTFB + JS실행 + 렌더링 + paint
  - 서버 시간은 그중 일부일 뿐 (보통 20~30%)

RAIL의 답:
  서버 SLA가 아닌 "사용자 행동별 예산"으로 측정
  Response 100ms, Animation 16ms 프레임 같은 직접적 시간 예산
```

### Before: "16ms 안에 paint 완료하면 60fps"

```javascript
// ❌ 잘못된 이해: "16ms = JS + 렌더링 + paint 전체"

// 실제 16ms 프레임 예산 분해:
// 16.67ms (60fps 기준)
//   - 브라우저 자체 작업 (style, layout, paint, composite) : ~6ms
//   - 가용 JS 처리 예산                                    : ~10ms

// 만약 JS가 12ms 실행하면:
//   12ms (JS) + 6ms (브라우저) = 18ms → 프레임 드롭 (16.67ms 초과)
//   → 60fps → 45fps 또는 30fps로 떨어짐
//   → 사용자 인지: jank (끊김)

// 그래서 RAIL은 "JS는 10ms 이내로 청크 분할"을 권장
// 더 보수적으로는 "8ms 이내" (저사양 기기 대비)
```

### Before: "requestIdleCallback이 있으면 idle 작업 안전하다"

```javascript
// ❌ requestIdleCallback이 만능이라는 오해

requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length) {
    processTask(tasks.shift());
  }
});

// 문제점:
// [1] Safari/Firefox 일부 버전 미지원 → 폴백 필요
// [2] 사용자 입력이 임박하면 deadline.timeRemaining() = 0
//     → 작업 거의 못 함
// [3] 50ms 청크 보장은 안 됨 — deadline.timeRemaining() 최대 50ms
// [4] long task 인식 회피용으로 잘못 쓰임
//     → 진짜 무거운 작업을 idle에 떠넘기면 결국 사용자 입력 차단

// 올바른 사용:
// - 진짜 "나중에 해도 되는" 작업만 (analytics 배치 전송, prefetch 등)
// - 시간 민감 작업은 scheduler.yield() 또는 isInputPending() 활용
// - 50ms 초과하면 자발적 yield 필수
```

---

## ✨ 올바른 이해와 사용

### After: RAIL 시간 예산 매트릭스

```
구간       사용자 행동                예산           근거
─────────────────────────────────────────────────────────────────
Response   클릭, 탭, 키 입력          ≤ 100ms       Doherty + Nielsen 즉각성 한계
                                                   사용자가 "직접 반응"으로 인지

Animation  스크롤, 드래그, 애니메이션  ≤ 16ms/프레임  60fps = 16.67ms/frame
                                     ≤ 10ms JS 처리 브라우저 자체 작업 ~6ms 제외
                                                   고주사율 (120Hz) → 8ms

Idle       백그라운드 작업            ≤ 50ms 청크   사용자 입력 latency 보장
                                                   100ms 이내 응답 가능하려면
                                                   언제든 yield 가능해야 함

Load       페이지 첫 의미 콘텐츠       ≤ 1초         Nielsen 흐름 유지 한계
                                                   3G 환경 기준으로는 5초
                                                   (현재는 LCP 2.5s로 대체)


RAIL의 단위:
  "사용자 행동 = 100ms"가 단일 SLA
  서버, 프론트, 네트워크 모두 이 100ms 안에 맞춰야 함
  → 각 레이어의 예산 분배가 자연스럽게 도출됨
```

---

## 🔬 내부 동작 원리

### 1. Response 100ms — 인지 즉각성과 시스템 예산 분배

```
사용자 입력 → 시각적 반응까지 100ms 예산 분해:

  [입력 도착]
    ↓ 0~5ms   (input dispatch)
  [event 핸들러 시작]
    ↓ 0~50ms  (JS 핸들러 실행)
  [상태 업데이트]
    ↓ 0~30ms  (스타일/레이아웃/페인트)
  [화면 반영]
    합계 ≤ 100ms

여유 50ms의 의미:
  실제 권장 = "확실히 보이는 반응"을 50ms 이내
  나머지 50ms는 "조용한 처리 시간"
  → 만약 백그라운드 처리가 더 필요하면
     즉각 피드백(예: skeleton)을 먼저 보여주고 그 뒤로 작업

INP 200ms와의 관계:
  RAIL Response 100ms는 "이상적 목표"
  INP 200ms (Good)는 "실측 p98이 보호받는 임계점"
  → 100ms를 목표로 설계하되 200ms 안에 안정적으로 들어오면 합격
```

```javascript
// Response 예산을 지키는 핵심 패턴

// ❌ 핸들러 안에서 모든 작업 동기 실행
button.addEventListener('click', () => {
  const result = heavyComputation(); // 250ms
  updateUI(result);
  // → INP 250ms+ (Poor)
});

// ✅ 즉시 피드백 + 작업 양보
button.addEventListener('click', async () => {
  showLoading(); // 즉시 (0~5ms)

  // 메인 스레드 yield 후 작업
  await new Promise(r => setTimeout(r, 0));

  const result = await heavyComputationChunked();
  // 청크 50ms 단위, 각 청크 사이 yield

  updateUI(result);
});

async function heavyComputationChunked() {
  const chunks = splitIntoChunks(data, 1000);
  const results = [];

  for (const chunk of chunks) {
    results.push(processChunk(chunk));

    // 매 청크마다 메인 스레드에 양보
    if ('scheduler' in window && 'yield' in scheduler) {
      await scheduler.yield(); // 최신 API
    } else {
      await new Promise(r => setTimeout(r, 0));
    }
  }

  return results;
}
```

### 2. Animation 16ms — 프레임 예산의 정확한 분해

```
60fps 프레임 (16.67ms) 내부 작업 순서:

  [V-Sync]
    ↓ 입력 처리       ~1ms
    ↓ requestAnimationFrame 콜백 (JS)  ★ 여기가 가용 예산
    ↓ Style 계산      ~1ms
    ↓ Layout          ~2~5ms (변화량에 따라)
    ↓ Paint           ~1~3ms
    ↓ Composite       ~1~2ms
  [V-Sync (다음 프레임)]

가용 JS 예산:
  16.67ms - (브라우저 작업 ~6ms) = ~10ms

만약 JS가 12ms 걸리면:
  12 + 6 = 18ms → 16.67ms 초과 → 프레임 드롭
  → 다음 V-Sync까지 16.67ms 더 기다림 → 33ms 화면 정지
  → 사용자 인지: jank (끊김)

120Hz 디스플레이 (최신 모바일, 게이밍 모니터):
  8.33ms / 프레임
  가용 JS 예산: ~5ms
  → 더 엄격한 예산 필요

저사양 기기 (Moto G4 등):
  같은 작업이 2~4배 더 느림
  → 데스크탑에서 10ms 작업이 모바일에선 30~40ms
  → 데스크탑 기준 8ms로 설계해야 모바일에서 안전
```

```javascript
// Animation 예산을 지키는 패턴

// ❌ requestAnimationFrame에서 무거운 작업
function animate() {
  for (let i = 0; i < 10000; i++) {
    updateParticle(particles[i]); // 30ms 걸림
  }
  draw();
  requestAnimationFrame(animate);
  // → 매 프레임 30ms → 33fps → 끊김
}

// ✅ 작업을 여러 프레임에 분산
let frameTime = 0;
function animate(timestamp) {
  const start = performance.now();
  const budget = 8; // 8ms 예산

  while (performance.now() - start < budget && particles.length) {
    updateParticle(particles[currentIndex++]);
    if (currentIndex >= particles.length) currentIndex = 0;
  }

  draw();
  requestAnimationFrame(animate);
}

// ✅ CSS 애니메이션 우선 (composite-only)
// transform, opacity → GPU에서 처리 → 메인 스레드 0ms
.box {
  transition: transform 0.3s, opacity 0.3s;
}
// layout/paint 트리거하는 width, top, left 등은 피하기
```

### 3. Idle 50ms — 사용자 입력 보호 청크

```
Idle 작업 청크 50ms 제한의 이유:

가정: 사용자가 언제든 입력할 수 있음
사용자 입력 → 100ms 이내 응답 보장하려면:
  최악의 경우 = 입력 도착 직후 idle 작업이 시작됨
  → 그 작업이 50ms 안에 끝나야
  → 나머지 50ms 동안 입력 처리 가능
  → Response 100ms 예산 보장

50ms 초과 작업의 위험:
  사용자 입력이 작업 진행 중 도착 → 끝날 때까지 대기
  100ms 초과 → INP Poor → 사용자 답답함 인지

권장 패턴:
  - 큰 작업을 50ms 미만 청크로 분할
  - 청크 사이 명시적 yield
  - 입력 임박 감지 시 즉시 yield (isInputPending)
```

```javascript
// Idle 작업 관리 — 다양한 도구

// [1] requestIdleCallback (기본)
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length) {
    runTask(tasks.shift());
  }
  if (tasks.length) requestIdleCallback(arguments.callee);
}, { timeout: 2000 });

// [2] scheduler.yield() — 명시적 양보 (Chromium 129+)
async function processLargeList(items) {
  for (const item of items) {
    process(item);

    // 메인 스레드에 입력 처리 기회 부여
    await scheduler.yield();
  }
}

// [3] isInputPending() — 입력 임박 감지
async function chunkedWork(items) {
  for (const item of items) {
    if (navigator.scheduling?.isInputPending()) {
      // 입력 대기 중 → 즉시 yield
      await new Promise(r => setTimeout(r, 0));
    }
    process(item);
  }
}

// [4] scheduler.postTask() — 우선순위별 작업 스케줄링
scheduler.postTask(() => {
  doImportantWork();
}, { priority: 'user-blocking' }); // 즉시 실행 우선

scheduler.postTask(() => {
  doBackgroundWork();
}, { priority: 'background' }); // idle 시점에 실행

// 우선순위:
//   user-blocking : 사용자 입력 반응 (최우선)
//   user-visible  : 화면 갱신 관련 (기본)
//   background    : 사용자 인지 없음 (analytics, prefetch)
```

### 4. Load 1초 — 의미 있는 콘텐츠의 정의

```
RAIL의 Load 정의 (2015):
  "1초 이내에 사용자가 의미 있는 콘텐츠를 보기"

  여기서 "의미 있는 콘텐츠"는:
  - 페이지의 주요 목적 (검색 결과, 상품 사진, 기사 본문)
  - "껍데기"(헤더, 네비, 빈 컨테이너)는 제외

  → 이 정의가 FMP(First Meaningful Paint)와 LCP의 모태

Load 1초가 비현실적인 이유 (3G/4G 모바일):
  RTT 300ms × 6번 왕복 (DNS, TCP, TLS, HTTP req, response, render) ≈ 1.8s
  → 모바일 첫 방문에서 1초는 불가능에 가까움

현재 권장 (CWV):
  LCP ≤ 2.5s (Good)
  → 더 현실적인 임계값
  → 단, "1초 미만"을 목표로 노력 (캐시 히트, prefetch, prerender)

Load 예산의 직계 후손:
  RAIL Load 1s → FMP → LCP 2.5s
```

### 5. RAIL → Core Web Vitals 매핑

```
RAIL (2015) → CWV (2020) 진화:

┌──────────────┬──────────────────┬──────────────────┐
│ RAIL         │ 직접 후손        │ CWV              │
├──────────────┼──────────────────┼──────────────────┤
│ Response     │ FID              │ INP (2024)       │
│ 100ms        │ → INP            │ Good ≤ 200ms     │
├──────────────┼──────────────────┼──────────────────┤
│ Animation    │ (CWV에는 없음)   │ 보조: TBT, INP   │
│ 16ms/frame   │                  │ jank은 INP에     │
│              │                  │ 일부 반영됨      │
├──────────────┼──────────────────┼──────────────────┤
│ Idle         │ (CWV에는 없음)   │ TBT가 부분 반영  │
│ 50ms chunk   │                  │                  │
├──────────────┼──────────────────┼──────────────────┤
│ Load         │ FMP → LCP        │ LCP              │
│ 1s           │                  │ Good ≤ 2.5s      │
├──────────────┼──────────────────┼──────────────────┤
│ (RAIL 없음)  │ Layout Stability │ CLS              │
│              │                  │ Good ≤ 0.10      │
└──────────────┴──────────────────┴──────────────────┘

RAIL이 빠진 것:
  - 시각 안정성 (Layout Shift) → CWV가 CLS로 보완
  - 측정의 객관성 (RAIL은 가이드라인, CWV는 표준 지표)

CWV가 빠진 것:
  - Animation 16ms 직접 추적 (jank 측정 표준 없음)
  - Idle 50ms 청크 자체에 대한 SLA

실무 결론:
  CWV (LCP/INP/CLS)를 KPI로
  RAIL Animation/Idle은 개발 가이드라인으로 유지
  → 둘 다 필요
```

### 6. 서버 중심 vs 사용자 중심 측정의 결정적 차이

```
같은 작업을 두 관점에서 측정:

[작업] 사용자가 상품 페이지에서 "장바구니 담기" 버튼 클릭

서버 중심 측정:
  POST /api/cart/add
  p50 = 45ms
  p99 = 180ms
  Throughput = 8K RPS
  Error = 0.05%
  → 모든 지표 SLO 통과 → "건강함"

사용자 중심 측정 (RAIL/INP):
  사용자 클릭 → 다음 paint 완료 (INP)
    = JS 핸들러 실행 (60ms)
    + 네트워크 왕복 (180ms — 서버 p99)
    + 응답 파싱 + 상태 업데이트 (80ms)
    + 리렌더 + paint (40ms)
    = 360ms (NI → Poor 경계)

같은 시스템이지만 결론이 다름:
  서버 관점: 합격
  사용자 관점: 답답함 인지 발생 가능

해결:
  서버는 빠른데 클라이언트가 느림 → 클라이언트 최적화
    - 낙관적 업데이트 (네트워크 대기 0ms)
    - 핸들러 분할 (yield)
    - 리렌더 최소화 (useTransition, virtual list)
  서버가 느림 → 서버 최적화
    - 캐시, 인덱스, CDN edge

핵심:
  사용자 SLA는 "최종 paint까지의 시간"
  각 레이어 SLA의 합 ≤ 사용자 SLA가 되도록 예산 분배
  RAIL은 이 분배의 출발점
```

---

## 💻 실험으로 확인하기

### 실험 1: 프레임 예산 측정 — long animation frame 추적

```javascript
// Chrome 123+ : Long Animation Frames API (LoAF)
// requestAnimationFrame 콜백이 50ms 초과한 프레임 추적

new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('Long animation frame:', {
      duration: entry.duration,         // 전체 프레임 시간
      blockingDuration: entry.blockingDuration, // 메인 스레드 블로킹 합계
      renderStart: entry.renderStart,
      styleAndLayoutStart: entry.styleAndLayoutStart,
      scripts: entry.scripts.map(s => ({
        name: s.name,
        duration: s.duration,
        invokerType: s.invokerType, // 'event-listener', 'timer' 등
      })),
    });
  }
}).observe({ type: 'long-animation-frame', buffered: true });

// 출력 예시:
// {
//   duration: 120,
//   blockingDuration: 80,
//   scripts: [
//     { name: 'analytics.js:1234', duration: 60, invokerType: 'event-listener' }
//   ]
// }
// → 어떤 스크립트가 프레임을 잡아먹는지 정확히 파악
```

### 실험 2: scheduler.yield() 적용 전후 비교

```javascript
// Before: 모든 작업 동기 실행
function processAllSync() {
  const start = performance.now();
  for (let i = 0; i < 10000; i++) {
    expensiveProcess(i);
  }
  console.log('Total:', performance.now() - start);
  // 출력: Total: 850ms
  // 그 사이 사용자 입력 모두 차단됨
}

// After: 청크 + yield
async function processAllChunked() {
  const start = performance.now();
  for (let i = 0; i < 10000; i++) {
    expensiveProcess(i);

    // 매 100개마다 yield
    if (i % 100 === 99) {
      if ('scheduler' in window && 'yield' in scheduler) {
        await scheduler.yield();
      } else {
        await new Promise(r => setTimeout(r, 0));
      }
    }
  }
  console.log('Total:', performance.now() - start);
  // 출력: Total: 920ms (약간 느림, 청크 비용)
  // but 사용자 입력 즉시 반응 가능
}

// 측정:
// 동시에 클릭 이벤트 핸들러에서 timing 측정:
//   Sync 버전 중 클릭: INP ≈ 800ms (Poor)
//   Chunked 버전 중 클릭: INP ≈ 50ms (Good)
// → 총 작업 시간은 늘었지만 사용자 인지는 압도적 개선
```

### 실험 3: Idle 작업의 우선순위 효과 측정

```javascript
// scheduler.postTask() 우선순위별 실행 순서 확인

// 동시에 3개 작업 등록
scheduler.postTask(() => log('background'), { priority: 'background' });
scheduler.postTask(() => log('user-visible'), { priority: 'user-visible' });
scheduler.postTask(() => log('user-blocking'), { priority: 'user-blocking' });

// 메인 스레드에 작은 long task 주입
setTimeout(() => {
  const start = performance.now();
  while (performance.now() - start < 100) {} // 100ms block
}, 0);

// 실행 순서 출력:
// user-blocking  (long task 사이 즉시 실행)
// user-visible   (long task 직후)
// background     (메인 스레드 완전 idle 후)

// 진단 활용:
//   analytics → background
//   prefetch → background
//   라우트 lazy load → user-visible
//   입력 핸들러 후속 작업 → user-blocking
```

---

## 📊 before/after 정량 비교

```
케이스: SPA 대시보드 — RAIL 기준 점검 후 리팩토링

[Before] RAIL 위반 다수
  Response (입력 응답):
    필터 클릭 → 결과 갱신 INP = 450ms (Poor)
    핸들러에서 동기 fetch + 동기 chart 재계산

  Animation:
    차트 호버 시 fps = 28~35 (jank)
    매 mousemove마다 전체 차트 재계산

  Idle:
    페이지 로드 후 백그라운드 사전 fetch가 long task 800ms
    그 동안 클릭 시 INP = 800ms+

  Load:
    LCP = 3.8s (Poor) — 큰 차트 라이브러리 동기 로드


[After] RAIL 예산 준수 리팩토링
  Response (입력 응답):
    필터 클릭 → 즉시 skeleton 표시 (0ms paint)
    fetch는 백그라운드 + scheduler.yield()로 청크 처리
    INP = 140ms (Good)

  Animation:
    차트 hover에 requestAnimationFrame + 8ms 예산 강제
    OffscreenCanvas로 worker 위임
    fps = 60 안정 (jank 없음)

  Idle:
    사전 fetch를 scheduler.postTask(priority: 'background')로
    isInputPending() 체크 후 즉시 yield
    클릭 중 사전 fetch 영향: INP +20ms 미만

  Load:
    차트 라이브러리 dynamic import (라우트 진입 시점)
    LCP 이미지 preload + fetchpriority
    LCP = 1.7s (Good)


비즈니스 영향:
  세션당 필터 사용 횟수: +85%
  대시보드 체류 시간: +40%
  "끊김 느낌" 불만 NPS: -60%
```

---

## 🤔 트레이드오프

```
RAIL 예산 준수 vs 기능 단순성:

준수:
  ✅ INP/CWV 자동 통과
  ✅ 모든 디바이스에서 일관된 부드러움
  ✅ 사용자 만족도 큰 폭 개선
  ❌ 동기 코드를 비동기로 변환하는 복잡도
  ❌ scheduler API 등 추가 학습 비용
  ❌ 동기 흐름이 단순한 코드보다 디버깅 어려움

비준수 (단순 동기):
  ✅ 코드 단순, 디버깅 쉬움
  ✅ 작업 완료 시점 명확
  ❌ 무거운 작업 시 INP 악화
  ❌ 저사양 기기에서 jank 빈발


서버 SLA vs 사용자 SLA:

서버 SLA 위주:
  ✅ 백엔드 팀 책임 명확
  ✅ 인프라 알림과 직결
  ❌ "서버는 OK인데 사용자는 느림" 시나리오 못 잡음

사용자 SLA (RAIL/CWV) 위주:
  ✅ 진짜 경험 보호
  ✅ 프론트엔드·백엔드 공통 KPI
  ❌ RUM 인프라 필요
  ❌ 원인 분해에 추가 측정 필요

권장:
  둘 다 — 서버 SLA는 인프라 알림용, 사용자 SLA는 제품 KPI용
  사용자 SLA가 깨졌을 때 서버 SLA를 진단 도구로 사용


Animation 60fps vs 120fps:

60fps 목표:
  ✅ 대부분의 기기에서 달성 가능
  ✅ 16ms 예산은 너그러움
  ❌ 120Hz 디스플레이에서 "부드러움 차이" 인지 가능

120fps 목표:
  ✅ 최신 모바일에서 압도적 부드러움
  ❌ 8ms 예산은 매우 타이트 (저사양 기기에서 사실상 불가)
  ❌ GPU 부담 증가 → 배터리 소모

권장:
  최신 기기에서는 자연스럽게 120fps 따라가도록
  코드는 60fps (16ms) 기준으로 작성
  매니페스트 또는 미디어 쿼리로 high refresh rate 지원 신호
```

---

## 📌 핵심 정리

```
RAIL = 사용자 행동 4가지에 대한 시간 예산

  Response  (사용자 입력 반응)
    ≤ 100ms (이상)
    Doherty/Nielsen 즉각성 한계
    → CWV INP 200ms (Good)의 모태

  Animation (스크롤, 드래그, 애니메이션)
    ≤ 16ms/프레임 (60fps)
    JS 처리는 ≤ 10ms (브라우저 작업 6ms 제외)
    120Hz는 ≤ 8ms (저사양은 8ms 권장)

  Idle      (백그라운드 작업)
    ≤ 50ms 청크 단위
    사용자 입력 100ms 보장하려면 언제든 yield 가능해야 함
    scheduler.yield(), isInputPending(), postTask 활용

  Load      (페이지 첫 의미 콘텐츠)
    ≤ 1초 (이상, 3G에서는 비현실)
    → CWV LCP 2.5s (Good)의 모태

RAIL → CWV 진화 매핑
  Response 100ms → FID → INP 200ms
  Load 1s        → FMP → LCP 2.5s
  (CWV 신규)     → CLS 0.10 (RAIL에 없던 시각 안정성)
  Animation/Idle → CWV 직접 매핑 없음 (TBT 부분 반영)

서버 중심 vs 사용자 중심
  서버 p99 빠름 ≠ 사용자 INP 빠름
  사용자 SLA = 입력 → 다음 paint 완료
  각 레이어 예산의 합 ≤ 사용자 SLA가 되도록 분배

핵심 도구 (Modern)
  scheduler.yield()         : 명시적 양보
  scheduler.postTask()      : 우선순위 스케줄링
  isInputPending()          : 입력 임박 감지
  Long Animation Frames API : jank 진단

다음 챕터에서 다룰 것
  [Ch2-01] LCP의 정체 — Load 1s에서 LCP 2.5s로의 진화
  [Ch3-01] INP 깊이 — Response 100ms를 실제 코드에서 지키기
  [Ch4-01] CLS의 정체 — RAIL에 없던 시각 안정성 차원
```

---

## 🤔 생각해볼 문제

**Q1.** RAIL의 Animation 16ms 예산은 60fps 디스플레이를 가정한다. 120Hz 디스플레이가 흔해진 현재, "10ms JS 예산"을 그대로 유지해도 되는가, 아니면 더 엄격하게 잡아야 하는가? 결정 기준은 무엇인가?

**Q2.** `scheduler.yield()`를 매 청크마다 호출하면 작업 총 시간이 단순 동기 실행보다 늘어난다. 그럼에도 RAIL이 이를 권장하는 이유는 무엇이며, 이 트레이드오프가 무너지는 케이스(yield가 오히려 나쁜 경우)는 어떤 상황인가?

**Q3.** CWV에는 Animation 16ms에 대응하는 명시적 지표가 없다. 그렇다면 60fps를 유지하는지를 어떻게 측정하고 SLA로 관리할 수 있는가? Long Animation Frames API와 INP를 어떻게 조합해야 하는가?

> 💡 **해설**
>
> **Q1.** "JS 10ms 예산"은 60fps 기준이며 120Hz에서는 8.33ms / 프레임이 되어 가용 JS 예산은 ~5ms로 줄어든다. 결정 기준: ① **타겟 사용자 디바이스 분포** — 120Hz 기기 비율(주로 최신 iPhone/플래그십 안드로이드) ② **콘텐츠 성격** — 스크롤·드래그·게임처럼 부드러움이 중요한가, 텍스트 위주처럼 60fps로 충분한가 ③ **저사양 기기 보호** — 120Hz 목표로 잡으면 같은 작업이 저사양 60Hz 기기에선 17ms를 초과해 jank 발생. 권장: 코드는 60fps(16ms) 기준으로 작성하되 CSS `transform/opacity` 같은 composite-only 애니메이션을 우선 사용 → 브라우저가 자동으로 120Hz 따라감. JS-driven 애니메이션은 60fps 목표, 정말 부드러움이 핵심인 인터랙션(드래그)만 120fps 최적화. 즉 "모든 코드를 8ms로"가 아니라 "필요한 곳만 8ms로".
>
> **Q2.** yield의 오버헤드는 매 호출당 ~0.5ms 정도지만, 사용자 입력에 100ms 이내 반응 보장이 압도적으로 가치 높다. 사용자는 "전체 작업이 1초 걸리는 것"은 받아들이지만 "내가 클릭했는데 800ms 멈추는 것"은 받아들이지 않는다 → 총 시간 +10%를 감수하고 응답성을 확보하는 것이 합리적. yield가 오히려 나쁜 케이스: ① **사용자가 명시적으로 작업 완료를 기다리는 상황** (예: 파일 변환 진행률 표시 중) — 이때는 yield 비용이 순수 손실 ② **작업 자체가 매우 짧음(< 50ms 총량)** — yield 비용이 작업 비용과 비슷해짐 ③ **백그라운드 워커가 적합한 작업** — yield 대신 Web Worker에 위임이 더 나음 (메인 스레드 완전 보호) ④ **batched DOM 업데이트** — yield 사이마다 reflow 발생하면 오히려 느려짐, 이 경우 `requestAnimationFrame`으로 일괄 처리. 즉 yield는 "장기 메인 스레드 작업 분할"에만 유효하고, 단기 작업이나 워커 가능 작업에는 다른 도구.
>
> **Q3.** 두 가지를 조합한다. ① **Long Animation Frames API (LoAF)** — `long-animation-frame` 엔트리로 50ms 초과 프레임의 빈도와 원인 스크립트 추적. RUM 지표로 "1분당 LoAF 횟수" 또는 "LoAF 차지 시간 비율"을 추적하면 jank의 정량적 SLA 가능. 예: "p75 사용자의 1분당 LoAF ≤ 2회" 같은 SLA. ② **INP attribution** — INP가 발생한 인터랙션의 `processingDuration`과 `presentationDelay`를 분리 추적해, presentation이 큰 케이스는 렌더링/jank 영역으로 분류. ③ **frames-per-second 직접 측정** — `requestAnimationFrame` 콜백 사이 시간으로 fps 계산해 RUM으로 전송 (스크롤·드래그 같은 특정 인터랙션 중 측정). 권장 워크플로우: 평소엔 INP를 KPI로, jank 의심 신호(INP 악화 + presentationDelay 큰 비중) 시 LoAF로 원인 스크립트 파악 → 최적화 후 LoAF 빈도와 fps 직접 검증. CWV가 명시 지표를 안 제공하는 영역은 "보조 RUM 지표"로 보완하는 패턴이며, 이는 Animation뿐 아니라 인지 성능 전반에 적용된다.

---

<div align="center">

**[⬅️ 이전: 인지 성능](./04-perceived-performance.md)** | **[Chapter 2: LCP의 정체 ➡️](../lcp-loading/01-what-is-lcp.md)**

</div>
