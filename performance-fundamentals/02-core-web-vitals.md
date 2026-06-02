# Core Web Vitals — LCP·INP·CLS의 정확한 정의와 측정 의미

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- LCP·INP·CLS는 *각각 어떤 사용자 경험*을 대표하는가 — 왜 이 세 개로 줄어들었는가?
- 2024년 3월 INP가 FID를 대체한 이유는? FID가 무엇을 놓쳤기에 폐기되었는가?
- LCP 2.5s, INP 200ms, CLS 0.1 — 이 임계값들은 어떻게 도출되었는가?
- p75 기준은 "한 페이지에서" 적용되는가, "origin 전체"에서 적용되는가?
- Lab 데이터에서 INP를 측정하지 못하는 이유와 TBT가 대신 쓰이는 근거는?

---

## 🔍 왜 이게 존재하는가

### 문제: 수십 개 지표를 다 추적할 수는 없다

```
2010년대 중반의 웹 성능 지표 난립:
  - Time to First Byte (TTFB)
  - First Paint (FP)
  - First Contentful Paint (FCP)
  - First Meaningful Paint (FMP)        ← deprecated
  - Speed Index (SI)
  - Time to Interactive (TTI)           ← 사실상 deprecated
  - Total Blocking Time (TBT)
  - First Input Delay (FID)             ← 2024년 deprecated
  - Largest Contentful Paint (LCP)
  - Cumulative Layout Shift (CLS)
  - Interaction to Next Paint (INP)
  ...

문제:
  - 어느 지표가 사용자 경험을 대표하는지 불분명
  - 팀마다 다른 지표 사용 → 비교 불가
  - "Lighthouse 점수" 같은 합성 지표는 회귀 원인 파악 어려움
  - "성능 등급" 합의 부재 → SLA 정의 못 함

Google의 답 (2020):
  사용자 경험의 3대 축 = 로딩 / 상호작용 / 시각 안정성
  각 축에 대표 지표 1개씩 → Core Web Vitals 3종

  로딩      → LCP (Largest Contentful Paint)
  상호작용  → FID → INP (2024년 교체)
  시각 안정 → CLS (Cumulative Layout Shift)

  나머지 지표는 "보조 지표(Supplementary)"로 격하
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "LCP = 페이지 로드 완료 시점"

```javascript
// ❌ 잘못된 이해
// "LCP는 페이지가 다 그려진 시점"

// 실제:
// LCP = "뷰포트 안에 보이는 가장 큰 contentful 요소가
//        화면에 처음 그려진 시점"
// → 페이지 전체가 아니라 "그 시점에 뷰포트에서 가장 큰 요소"
// → 스크롤 없이 보이는 영역(above the fold)만 대상

// 후보 요소 (contentful):
//   <img>, <image> in <svg>,
//   <video> (poster image),
//   배경 이미지 (CSS url())
//   텍스트 블록 (block-level element)

// 제외:
//   투명도 0 또는 visibility:hidden
//   placeholder 이미지 (low quality, 곧 교체될 것)
//   전체 뷰포트와 같거나 큰 요소 (배경처럼 취급)
```

### Before: "FID가 낮으면 페이지가 반응성 좋다"

```javascript
// ❌ FID 시대의 오해
// FID p75 = 80ms → "Good 등급, 인터랙션 빠름"

// FID의 측정 한계:
// - 첫 번째 입력의 input delay만 측정 (input → processing 시작 시간)
// - 처리 시간(processing time)은 측정 안 함
// - 렌더링 시간은 측정 안 함
// - 두 번째 이후 입력은 측정 안 함

// 실제 시나리오:
// 1. 사용자가 페이지 로드 후 5초 기다림 (메인 스레드 한가)
// 2. 첫 클릭 → FID = 20ms (Good)
// 3. 하지만 클릭 핸들러가 800ms 실행 → 화면 멈춤
// 4. FID는 측정 못 함 (입력 → 처리 시작은 빨랐으므로)
// 5. 사용자: "버튼 눌렀는데 반응이 없네" → 이탈

// INP가 해결한 것:
// input → processing → rendering 전체 시간 측정
// 모든 인터랙션 중 worst (98 percentile) 사용
// → "한 번이라도 느린 인터랙션"을 포착
```

### Before: "CLS는 페이지 로드 시점만 측정"

```javascript
// ❌ "CLS는 페이지가 로드되는 동안의 레이아웃 시프트만 본다"

// 실제: CLS는 페이지 생애 전체(또는 세션의 페이지 활성 기간) 측정
// 단, 그룹화 규칙(session window) 적용:
//   - 5초 이내 연속된 shift들을 하나의 "session window"로 묶음
//   - 한 window의 최대 길이 = 5초
//   - 가장 큰 window의 합계가 CLS 값

// 예시:
// 0s   페이지 로드, shift 0.05
// 1s   shift 0.03
// 2s   shift 0.02     ← window 1: 0.10
// 6s   shift 0.08
// 7s   shift 0.04     ← window 2: 0.12
// 30s  사용자 클릭으로 모달 열림 → user-initiated, CLS 제외
//
// → CLS = max(0.10, 0.12) = 0.12 (Needs Improvement)

// 흔한 실수:
// - 사용자 클릭으로 발생한 shift는 CLS에 포함 안 됨 (500ms 이내)
// - 이를 악용해 "초기 로드는 shift 많이, 클릭으로 정렬" 안티패턴 등장
```

---

## ✨ 올바른 이해와 사용

### After: 3개 지표가 3개 사용자 경험에 정확히 대응

```
사용자 경험        지표    임계값 (p75 기준)
─────────────────────────────────────────────────────
"빨리 보이나?"     LCP    Good: ≤ 2.5s
                          NI:   ≤ 4.0s
                          Poor: > 4.0s

"빨리 반응하나?"   INP    Good: ≤ 200ms
                          NI:   ≤ 500ms
                          Poor: > 500ms

"안 흔들리나?"     CLS    Good: ≤ 0.10
                          NI:   ≤ 0.25
                          Poor: > 0.25


Origin Level Good 인정 조건:
  세 지표 모두 p75 기준 Good 등급
  Mobile + Desktop 양쪽 별도 평가
  → 한 지표라도 NI/Poor면 origin 전체가 "Good 아님"
```

각 지표가 하나의 직관적 질문에 매핑되도록 설계된 것이 Core Web Vitals의 핵심입니다. "성능"이라는 추상 개념을 **세 개의 측정 가능한 사용자 경험**으로 분해한 것입니다.

---

## 🔬 내부 동작 원리

### 1. LCP — Largest Contentful Paint 결정 알고리즘

```
브라우저 LCP 산출 단계:

[1] LCP 후보 식별
    뷰포트에 보이는 contentful 요소를 모두 수집
    각 요소의 size 계산:
      이미지: 표시 크기와 내재 크기 중 작은 값 (원본보다 크게 표시해도 원본 크기 사용)
      텍스트: 텍스트가 차지하는 가장 큰 사각형

[2] 가장 큰 후보 선정
    면적이 가장 큰 요소 → "현재 LCP 후보"
    페이지가 진행되며 더 큰 요소가 나타나면 후보 업데이트

[3] LCP 시점 기록
    PerformanceObserver('largest-contentful-paint')로 보고
    각 새 후보의 renderTime (또는 loadTime) 보고

[4] LCP 확정
    사용자 상호작용(키 입력, 클릭, 스크롤) 발생 시 LCP 후보 변경 중단
    또는 페이지 hidden 상태 진입 시 중단
    → 가장 마지막에 보고된 후보가 최종 LCP

핵심 코드 (web-vitals 라이브러리):
```

```javascript
// web-vitals: LCP 측정 코어 로직 (간략화)
let lcpEntry;

const po = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const lastEntry = entries[entries.length - 1];

  // 더 큰 후보가 들어오면 갱신
  if (!lcpEntry || lastEntry.startTime > lcpEntry.startTime) {
    lcpEntry = lastEntry;
  }
});
po.observe({ type: 'largest-contentful-paint', buffered: true });

// 상호작용 또는 페이지 가시성 변경 시 LCP 확정
['keydown', 'click'].forEach(type => {
  addEventListener(type, finalizeLCP, { once: true, capture: true });
});
addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') finalizeLCP();
});

function finalizeLCP() {
  if (lcpEntry) {
    report({
      name: 'LCP',
      value: lcpEntry.startTime,
      element: lcpEntry.element,  // 어떤 요소가 LCP인지
      url: lcpEntry.url,          // 이미지 LCP의 경우 URL
    });
  }
}
```

### 2. INP — 모든 인터랙션의 worst 측정

```
INP 측정 알고리즘:

[1] 모든 인터랙션의 latency 측정
    interaction = pointerdown→pointerup→click의 한 그룹
                  또는 keydown→keyup의 한 그룹
                  또는 터치 한 번
    latency = (인터랙션 시작 timestamp)
              ~ (다음 paint completed)

[2] 측정되는 시간 = input delay + processing + presentation
    input delay     : 입력 도착 ~ 이벤트 핸들러 시작 (메인 스레드 busy 영향)
    processing time : 이벤트 핸들러 + 동기 작업 실행 시간
    presentation    : 핸들러 종료 ~ 다음 paint 완료

[3] 세션 동안 모든 인터랙션 수집
    인터랙션 < 50개: 가장 느린 인터랙션 = INP
    인터랙션 ≥ 50개: 가장 느린 1개 무시, 그 다음 (대략 p98) = INP
                    → 이상치 1개 제거 효과

[4] 페이지 가시성 변경 시 INP 보고
```

```javascript
// INP 측정 핵심 (web-vitals 간략화)
const interactions = new Map(); // interactionId → 최대 duration

const po = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.interactionId) continue;

    // 한 interactionId 내 여러 event entry의 최대값을 누적
    const existing = interactions.get(entry.interactionId) ?? 0;
    interactions.set(entry.interactionId, Math.max(existing, entry.duration));
  }
});
po.observe({ type: 'event', durationThreshold: 40, buffered: true });

function getINP() {
  const sorted = [...interactions.values()].sort((a, b) => b - a);
  const count = sorted.length;

  // 50개 이상이면 worst 1개 제외 (≈ p98)
  const index = count >= 50 ? Math.floor(count / 50) : 0;
  return sorted[index];
}
```

### 3. FID → INP 교체의 결정적 이유

```
FID가 측정하던 것:
  첫 입력의 input delay만
  = 입력 도착 ~ 이벤트 핸들러 *시작* 시점

FID가 놓치던 것:
  ❌ 이벤트 핸들러 *실행* 시간
  ❌ 핸들러 종료 ~ 화면 *paint* 시간
  ❌ 두 번째 이후의 모든 인터랙션
  ❌ 사용자가 페이지에 머문 동안의 worst case

대표 시나리오:
  페이지 로드 직후 5초 가만히 있다가 첫 클릭 → FID = 20ms (Good)
  하지만 그 클릭 핸들러가 800ms 실행 → 사용자 인지 응답성 끔찍
  FID는 이를 측정 못 함

INP가 채운 것:
  ✅ input delay + processing + presentation 전체
  ✅ 페이지 생애의 모든 인터랙션 중 worst
  ✅ "한 번이라도 답답하면 잡힘" → 진짜 반응성 지표

교체 일정:
  2022-05 INP 실험적 지표로 도입
  2023-05 정식 후보 지표
  2024-03 FID 공식 폐기, INP가 Core Web Vitals 편입
```

### 4. CLS — Session Window 알고리즘의 진화

```
초기 CLS (2020):
  페이지 생애 동안 모든 shift score의 단순 합산
  → 긴 세션이거나 무한 스크롤 사이트에 매우 불리
  → "30분 머무는 사용자"가 "1분 머무는 사용자"보다 CLS 큼 → 부당

개선된 CLS (2021~현재): Session Window
  - 1초 이상 shift 없는 구간이 있으면 window 분리
  - 한 window 최대 5초
  - 가장 큰 window의 합계 = CLS

shift score 계산:
  impact fraction = 영향받은 영역 / 뷰포트 영역
  distance fraction = 가장 멀리 이동한 거리 / 뷰포트 크기
  shift score = impact fraction × distance fraction

  예: 뷰포트의 50%가 25% 거리만큼 이동 → 0.5 × 0.25 = 0.125

사용자 상호작용 예외:
  사용자 입력(click, keydown) 후 500ms 이내 발생한 shift는 제외
  → "버튼 눌렀더니 메뉴가 펼쳐졌다"는 의도된 shift이므로 페널티 없음

  주의: 이 500ms 윈도우 안에서 발생한 모든 shift가 제외됨
        악용 사례: 자동 트리거하는 fake 클릭으로 shift를 가리는 안티패턴
```

### 5. p75 — origin level 평가의 의미

```
Google의 평가 단위:

페이지 레벨 (page-level):
  한 URL의 모든 페이지뷰 중 p75
  → 특정 페이지 단위 진단에 유용
  → CrUX에서는 일부 인기 URL만 제공

오리진 레벨 (origin-level):
  도메인 전체의 모든 페이지뷰 중 p75
  → 검색 랭킹 시그널에 사용
  → CrUX에서 모든 origin 제공

p75 만족 조건:
  Mobile p75 LCP ≤ 2.5s AND
  Desktop p75 LCP ≤ 2.5s
  → 한 폼팩터라도 Poor면 origin은 Good 아님

실무 함정:
  특정 인기 페이지(/login, /home)는 매우 빠른데
  방대한 long-tail 페이지가 느리면 origin은 NI
  → 진단 우선순위: 트래픽 가중 × 성능
```

### 6. 측정 가능한 지표와 측정 불가능한 영역

```
지표         Lab 측정 가능?  Field 측정 가능?  Lab proxy
─────────────────────────────────────────────────────────
LCP          ✅              ✅                LCP 그대로
INP          ❌ (사용자 입력 필요)  ✅          TBT (Total Blocking Time)
CLS          ⚠️ (제한적)      ✅                CLS (단, 사용자 상호작용 시뮬레이션 필요)
FCP          ✅              ✅                FCP
TTFB         ✅              ✅                TTFB

INP가 Lab에서 측정 불가능한 이유:
  INP는 "실제 사용자 인터랙션"이 필요
  Lighthouse는 자동화된 단일 페이지 로드 시나리오
  → 인터랙션 없음 → INP 측정 불가
  → 대안: TBT (페이지 로드 중 50ms 초과 long task 합계)
  → TBT가 높으면 INP도 높을 가능성 큼 (상관관계 ≈ 0.7)
```

---

## 💻 실험으로 확인하기

### 실험 1: LCP 후보 요소 시각화

```javascript
// DevTools Console에서 실행
// 현재 페이지의 LCP 후보를 빨간 박스로 표시

new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    const el = entry.element;
    if (!el) continue;

    el.style.outline = '3px solid red';
    el.style.outlineOffset = '-3px';

    console.log('LCP candidate:', {
      element: el,
      time: entry.startTime.toFixed(0) + 'ms',
      size: entry.size,
      url: entry.url || '(text)',
    });
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });

// 페이지를 새로고침하면 LCP가 결정되는 과정에서
// 후보들이 빨간 박스로 표시됨
// 최종 LCP 요소가 무엇인지 시각적으로 확인 가능
```

### 실험 2: 인위적 long task로 INP 악화 재현

```javascript
// 의도적으로 모든 클릭에 200ms 블로킹 주입

document.addEventListener('click', () => {
  const start = performance.now();
  while (performance.now() - start < 200) {
    // busy wait — 메인 스레드 200ms 점유
  }
});

// 그 후 web-vitals로 INP 측정:
import { onINP } from 'web-vitals/attribution';
onINP((metric) => {
  console.log('INP:', metric.value, 'ms');
  console.log('attribution:', metric.attribution);
  // attribution.eventTarget   = 어떤 요소가 느렸나
  // attribution.eventType     = click, keydown 등
  // attribution.inputDelay    = 입력 도착 ~ 핸들러 시작
  // attribution.processingDuration = 핸들러 실행 시간
  // attribution.presentationDelay  = 핸들러 종료 ~ paint
});

// 결과: INP ≈ 200ms 이상 (Needs Improvement~Poor)
// processingDuration이 대부분을 차지함을 확인
```

### 실험 3: CLS session window 재현

```javascript
// CLS 측정 + 시각화
import { onCLS } from 'web-vitals/attribution';

onCLS((metric) => {
  console.log('CLS:', metric.value);
  console.log('largest shift sources:',
    metric.attribution.largestShiftSource);
  console.log('largest shift target:',
    metric.attribution.largestShiftTarget);
  console.log('largest shift time:',
    metric.attribution.largestShiftTime);
}, { reportAllChanges: true });

// shift 강제 발생 (테스트용)
setTimeout(() => {
  const el = document.body.firstElementChild;
  el.style.marginTop = '100px';  // 100px shift 강제
}, 1500);

setTimeout(() => {
  const el = document.body.firstElementChild;
  el.style.marginTop = '200px';  // 추가 shift
}, 2500);
// → 두 shift가 한 session window에 묶임 → 합산 CLS 보고
```

---

## 📊 before/after 정량 비교

```
케이스: 뉴스 사이트 메인 페이지

[Before] 최적화 전
지표         p75 값      등급
─────────────────────────────────────
LCP          4.8s        Poor      (히어로 이미지 lazy 로드)
INP          380ms       NI        (광고 스크립트 long task)
CLS          0.42        Poor      (광고 슬롯 크기 미예약)

CrUX 결과: Origin "Poor" → SEO 페널티

[After] 최적화 후
지표         p75 값      등급      개선
─────────────────────────────────────────────
LCP          2.1s        Good      -56% (히어로 이미지 priority, preload)
INP          165ms       Good      -57% (광고 스크립트 async + idle scheduling)
CLS          0.08        Good      -81% (광고 슬롯 min-height 고정)

CrUX 결과: Origin "Good" → 검색 랭킹 회복

비즈니스 임팩트:
  - 오가닉 트래픽 +12% (3개월 후 측정)
  - 광고 노출 -3% (광고 lazy 적용 영향)
  - 페이지뷰당 광고 수익 +18% (이탈 감소)
  - 순매출 +9%
```

---

## 🤔 트레이드오프

```
3개 지표만 추적 vs 다중 지표 추적:

3개 지표만 (CWV에 집중):
  ✅ 팀 합의 용이, KPI 명확
  ✅ Google 랭킹과 직접 연결
  ✅ "Good 등급" 같은 직관적 목표
  ❌ 원인 분석에는 보조 지표 필요
  ❌ TTFB/FCP가 나빠도 LCP만 좋으면 CWV는 통과

다중 지표 (TTFB·FCP·TTI·TBT 등도):
  ✅ 회귀 원인 정밀 분석
  ✅ 로딩 파이프라인 단계별 진단
  ❌ 대시보드 복잡도 증가
  ❌ "어느 지표를 우선?" 결정 비용

권장:
  KPI/SLA: Core Web Vitals 3종 (p75)
  진단: 보조 지표 [Ch1-03] 함께 추적
  배포 게이트: CWV + perf budget(JS 크기, 이미지 크기)


Lab vs Field 우선순위:

Lab 우선 (Lighthouse CI):
  ✅ 회귀 즉시 감지 (PR 단위)
  ✅ 재현 가능, variance 통제
  ❌ INP 측정 불가 (TBT proxy)
  ❌ 실 사용자 환경과 괴리

Field 우선 (RUM/CrUX):
  ✅ 진짜 사용자 경험 반영
  ✅ INP 정확 측정
  ❌ 배포 후에야 알 수 있음
  ❌ variance 큼, 큰 트래픽 필요

권장: 둘 다, 역할 분리
  Lab → "회귀 막기"
  Field → "사용자 보호 SLA"
```

---

## 📌 핵심 정리

```
Core Web Vitals = 사용자 경험 3대 축의 대표 지표

  LCP (Largest Contentful Paint)  ─ 로딩
    뷰포트 안 가장 큰 contentful 요소의 paint 시점
    Good: ≤ 2.5s, NI: ≤ 4.0s, Poor: > 4.0s
    p75 기준, 사용자 상호작용/페이지 hidden 시 확정

  INP (Interaction to Next Paint) ─ 상호작용
    모든 인터랙션의 input delay + processing + presentation
    페이지 생애의 worst (50개 이상이면 worst 1개 제외 ≈ p98)
    Good: ≤ 200ms, NI: ≤ 500ms, Poor: > 500ms

  CLS (Cumulative Layout Shift)   ─ 시각 안정성
    예상치 못한 layout shift score의 session window 합산
    가장 큰 window 값 사용
    Good: ≤ 0.10, NI: ≤ 0.25, Poor: > 0.25

INP가 FID를 대체한 이유 (2024.03)
  FID: 첫 입력의 input delay만 → 처리·렌더링 누락, worst 못 잡음
  INP: 전체 인터랙션, 전체 latency, p98 → 진짜 반응성

p75 평가
  origin level: Mobile + Desktop 양쪽 모두 p75 통과 → "Origin Good"
  검색 랭킹 시그널은 origin level 평가
  page level은 진단 용도

Lab에서 INP 측정 불가
  → TBT를 proxy로 사용 (Lighthouse)
  → 정확한 INP는 Field RUM에서만

다음 챕터에서 다룰 것
  [Ch1-03 보조 지표] TTFB/FCP/TTI/TBT가 로딩 파이프라인 어디를 측정하나
  [Ch2 LCP의 정체] LCP 결정 요인 분해 + 로딩 워터폴
  [Ch3 INP 깊이] 메인 스레드 블로킹과 long task 최적화
```

---

## 🤔 생각해볼 문제

**Q1.** 뷰포트 전체를 덮는 배경 이미지가 있는 페이지에서 LCP 후보는 무엇이 되는가? 이 배경 이미지를 더 빠르게 로드하면 LCP가 개선되는가?

**Q2.** SPA에서 사용자가 클릭으로 라우트 이동을 한 경우, "두 번째 페이지"의 LCP·INP·CLS는 각각 어떻게 측정되는가? 일반적인 페이지 로드 측정과 차이가 있는가?

**Q3.** 인터랙션이 정확히 50번 발생한 세션에서, 가장 느린 인터랙션이 800ms, 두 번째 느린 인터랙션이 180ms였다. 이 세션의 INP 값은 무엇인가? 만약 인터랙션이 49번이면 어떻게 달라지는가?

> 💡 **해설**
>
> **Q1.** 뷰포트 전체를 덮거나 그보다 큰 요소는 LCP 후보에서 **제외**된다. 이는 "배경처럼 사용된 요소는 사용자에게 중요한 콘텐츠가 아니다"라는 가정 때문이다. 따라서 풀스크린 배경 이미지를 빠르게 로드해도 LCP는 개선되지 않으며, LCP 후보는 그 위에 놓인 텍스트나 카드 같은 작은 요소가 된다. 단, 배경 이미지가 뷰포트의 일부(예: 80%)만 차지한다면 후보가 될 수 있다. 진단 시 web-vitals attribution 또는 DevTools Performance 패널의 LCP 마커로 실제 후보 요소를 먼저 확인해야 한다.
>
> **Q2.** SPA의 라우트 이동은 기본적으로 **새 페이지 로드로 인식되지 않는다**. 브라우저 입장에서는 같은 document가 유지되므로 LCP·CLS는 첫 페이지 로드 시점에 한 번만 확정되고, 라우트 이동 후의 paint·shift는 측정되지 않는다. INP만 페이지 생애 전체 측정되므로 라우트 이동 후 인터랙션도 포함된다. 이 한계를 해결하려고 "Soft Navigation API" 표준이 진행 중이며, web-vitals 라이브러리도 실험적 지원을 제공한다. 현실적 대안으로는 라우트 이동 시점에 직접 마크를 찍어 "soft LCP", "soft CLS"를 별도 RUM 지표로 수집한다.
>
> **Q3.** 인터랙션 50개 이상일 때 INP는 "worst를 제외한 다음 (≈ p98)"이므로, 50번이면 가장 느린 800ms를 무시하고 두 번째 느린 **180ms가 INP**가 된다. 인터랙션이 49번이면 50 미만이므로 worst 그대로 사용 → **800ms가 INP**가 되어 Poor 등급이다. 이 알고리즘은 "측정 노이즈로 인한 단일 outlier(예: 우연히 백그라운드 작업과 겹친 한 번의 클릭) 영향을 줄이되, 인터랙션이 적은 페이지는 보호선을 엄격히 유지"하는 균형이다. 50개 임계는 통계적 신뢰성과 실용성의 타협점으로, web-vitals 라이브러리에서 `Math.floor(count / 50)` 인덱스로 구현되어 100개면 worst 2개 제외, 150개면 worst 3개 제외 식으로 확장된다.

---

<div align="center">

**[⬅️ 이전: 왜 성능인가](./01-why-performance.md)** | **[보조 지표 — TTFB·FCP·TTI·TBT ➡️](./03-supplementary-metrics.md)**

</div>
