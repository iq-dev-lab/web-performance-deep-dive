# CLS의 정체 — Cumulative Layout Shift 계산 공식과 세션 윈도우

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- CLS(Cumulative Layout Shift) 점수는 정확히 어떻게 계산되는가 — `impact fraction × distance fraction`의 의미는?
- 세션 윈도우(session window)는 무엇이며, 왜 "단순 합산"이 아닌 "윈도우 최대값"으로 측정하는가?
- Good(0.1) / Needs Improvement(0.25) / Poor 기준은 어디서 유래했으며 시각적으로 어떤 차이를 만드는가?
- 사용자 입력 후 500ms 내의 시프트가 제외되는(`hadRecentInput`) 이유는?
- "예상되지 않은(unexpected) 레이아웃 시프트"와 "예상된(expected) 레이아웃 시프트"는 어떻게 구분되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 페이지가 "조용히" 점프하면 사용자는 잘못된 버튼을 누른다

```
시나리오 — 뉴스 기사 페이지

T = 0ms     서버에서 HTML 도착
            [헤더]
            [기사 제목]
            [본문 문단 1]
            [본문 문단 2]
            [공유 버튼]
            [댓글 입력]
            ↑ 사용자가 "공유 버튼"을 누르려고 손가락을 가져감

T = 800ms   상단 광고 배너가 비동기로 로드됨 (높이 250px)
            [헤더]
            [광고 배너 250px] ← 새로 삽입
            [기사 제목]      ← 250px 아래로 밀림
            [본문 문단 1]    ← 250px 아래로 밀림
            [본문 문단 2]    ← 250px 아래로 밀림
            [공유 버튼]      ← 250px 아래로 밀림 → 사용자 손가락 위치에는 "삭제 버튼"이 와있음

T = 810ms   사용자가 "삭제 버튼"을 잘못 탭함  💥
```

이런 식의 "예상치 못한 시프트(unexpected layout shift)"는 다음을 일으킨다.

- **잘못된 클릭/탭** — 의도하지 않은 버튼 활성화
- **읽던 위치 상실** — 본문을 다시 스크롤해 찾아야 함
- **신뢰도 저하** — "이 사이트는 불안정하다"는 인식

CLS는 이 "시프트의 누적 영향"을 0~∞ 사이의 점수로 정량화해 비교 가능한 지표로 만든다.

```
Core Web Vitals 3대 지표:
  LCP — 가장 큰 콘텐츠가 그려지는 시점 (로딩 체감)
  INP — 인터랙션 응답 지연 (반응성)
  CLS — 시각적 안정성 (이번 챕터의 주제)

CLS의 목표:
  "페이지가 보이는 동안 사용자가 시각적으로 얼마나 흔들렸는가"를 측정
  → 점수가 낮을수록(0에 가까울수록) 안정적
  → Good: 0.1 이하 / Poor: 0.25 초과
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: CLS는 "시프트 횟수"의 합이다

```javascript
// ❌ 잘못된 이해 — CLS = 시프트 발생 횟수
// "시프트가 3번 일어났으니 CLS가 높다"

// ✅ 실제:
// CLS는 횟수가 아니라 "각 시프트의 점수"의 합 (세션 윈도우 기준)
// 작은 시프트 100번 < 큰 시프트 1번 일 수 있음

// 예시:
// 시프트 A: 화면의 1% 영역이 1% 거리만큼 이동 → 0.0001
// 시프트 B: 화면의 50% 영역이 50% 거리만큼 이동 → 0.25
// → A를 100번 일으켜도 0.01, B 한 번이 25배 더 나쁨
```

### Before: 모든 레이아웃 시프트가 CLS에 포함된다

```javascript
// ❌ 잘못된 이해 — 모든 DOM 변경 = CLS

// ✅ 실제: 두 가지 조건을 모두 만족해야 CLS에 포함
// 1. 기존에 보이던 요소가 새로운 위치로 이동했는가? (visible → moved)
// 2. 사용자 입력 후 500ms 이내에 발생하지 않았는가? (hadRecentInput === false)

// CLS에 포함 안 되는 케이스:
// - 처음부터 보이지 않던 요소가 새로 나타남 (시프트 아님, paint)
// - transform 으로만 이동 (layout이 아닌 composite)
// - 사용자가 버튼을 누른 직후 모달이 뜨면서 콘텐츠가 밀림 (의도된 시프트)
// - 스크롤로 인한 위치 변화 (브라우저 스크롤은 시프트가 아님)
```

### Before: CLS는 페이지 로드 직후 한 번만 측정된다

```javascript
// ❌ 잘못된 이해 — "초기 로드 안정성" 지표

// ✅ 실제: CLS는 페이지가 unload 될 때까지 누적
// SPA에서 라우트 전환, 무한 스크롤, lazy 로딩 등 페이지 생명주기 전체
// → 사용자가 페이지에 30초 머무는 동안 발생하는 모든 시프트가 측정 대상

// web-vitals 라이브러리:
import { onCLS } from 'web-vitals';
onCLS(metric => {
  // 콜백은 "현재 누적값이 갱신될 때마다" 호출됨
  // 페이지 hidden 시점에 최종값이 RUM으로 전송됨
});
```

---

## ✨ 올바른 이해와 사용

### After: 한 시프트의 점수 — `impact fraction × distance fraction`

```
공식:
  layout shift score = impact fraction × distance fraction

impact fraction (영향 분수):
  = (시프트 이전과 이후, 화면에 보이는 모든 unstable 요소가 차지한 영역) / 뷰포트 면적
  → "얼마나 큰 영역이 흔들렸는가"

distance fraction (거리 분수):
  = (unstable 요소들이 이동한 가장 큰 거리) / (뷰포트의 가장 큰 축 — 보통 height)
  → "얼마나 멀리 흔들렸는가"
```

#### 시각화

```
뷰포트: 1000 × 1000 (단순화)

시프트 전:
  ┌────────────────────┐
  │ [헤더 100px]       │
  │                    │
  │ [기사 본문 700px]  │  ← unstable element (시프트 대상)
  │  점유: y=100~800   │
  │                    │
  │ [푸터 200px]       │
  └────────────────────┘

광고 배너 200px 삽입 후:
  ┌────────────────────┐
  │ [헤더 100px]       │
  │ [광고 200px] ← NEW │
  │                    │
  │ [기사 본문 700px]  │  ← 200px 아래로 이동
  │  점유: y=300~1000  │
  │ [푸터 200px]       │  ← 뷰포트 밖으로 일부 밀려남
  └────────────────────┘

계산:
  영향받은 영역 = 본문이 시프트 전(y=100~800) ∪ 시프트 후(y=300~1000) 차지한 영역
              = y=100~1000 = 900px (높이)
  impact fraction = 900 / 1000 = 0.9

  이동 거리 = 200px (본문이 아래로 이동한 거리)
  distance fraction = 200 / 1000 = 0.2

  layout shift score = 0.9 × 0.2 = 0.18
```

### After: 세션 윈도우(Session Window) — 단순 합산이 아닌 이유

```
세션 윈도우 규칙:
  - 시프트 발생 시 새 윈도우 시작
  - 윈도우 내 시프트는 누적
  - 다음 시프트가 1초 이내에 발생 → 같은 윈도우에 추가
  - 1초 이상 간격 → 새 윈도우 시작
  - 윈도우 최대 길이: 5초

CLS = 모든 윈도우 중 최대 누적값

이유:
  무한 스크롤 / 장기 체류 페이지에서 작은 시프트가 누적되어
  "사용자 체감과 무관하게" 점수가 폭증하는 문제를 방지

예시 — 두 페이지의 비교:
  페이지 A: 한 윈도우에 0.05 시프트 × 4번 = 0.20 (한 번에 흔들림)
  페이지 B: 10초마다 0.05 시프트 × 4번 = 0.05 (각각 별도 윈도우)

  단순 합산이면: A=0.20, B=0.20 (동일하게 평가)
  세션 윈도우: A=0.20, B=0.05 (A가 4배 나쁨 — 체감과 일치)
```

### After: CLS 등급 기준

```
CLS 점수    등급                  체감
─────────────────────────────────────────
0 ~ 0.10    Good                  거의 흔들림 없음 — 사용자가 인지 못함
0.10 ~ 0.25 Needs Improvement     약간 흔들림 — 짜증 유발
0.25 ~      Poor                  심한 시프트 — 잘못된 클릭 발생

기준의 근거 (Google 연구):
  - 0.1: 75th percentile 데스크탑 페이지 수준 (현실적 목표)
  - 0.25: 사용성 연구에서 사용자가 "불편함"을 명확히 느끼는 임계점
```

---

## 🔬 내부 동작 원리 — 브라우저는 시프트를 어떻게 감지하는가

### 1. 레이아웃 단계와 시프트 감지 시점

```
브라우저 렌더링 파이프라인:
  HTML/CSS 파싱
    ↓
  DOM + CSSOM 트리 생성
    ↓
  Style 계산 (각 요소의 최종 스타일)
    ↓
  Layout (각 요소의 위치/크기 계산)         ← 시프트 감지 지점
    ↓
  Paint (픽셀 그리기)
    ↓
  Composite (레이어 합성)

시프트 감지:
  매 Layout 단계가 끝날 때마다, 직전 Layout 결과와 비교
  → 같은 노드(=node identity 유지)가 다른 위치에 있으면 시프트 후보
  → 단, 새로 추가된 노드는 시프트가 아님 (이전 위치가 없음)
  → transform 으로 인한 시각적 이동도 시프트 아님 (Composite 단계, Layout 변경 없음)
```

### 2. unstable elements 추적

```
브라우저 내부 의사 코드:

class LayoutShiftDetector {
  observeLayout(previousLayout, currentLayout) {
    const unstableElements = [];
    let maxMoveDistance = 0;

    for (const node of currentLayout.nodes) {
      const prevRect = previousLayout.getRect(node.id);
      if (!prevRect) continue;  // 새로 추가된 노드 → skip

      const currRect = currentLayout.getRect(node.id);

      // 시프트가 발생했는가?
      const moved = (prevRect.top !== currRect.top) ||
                    (prevRect.left !== currRect.left);

      if (moved && node.isVisible) {
        unstableElements.push({ node, prevRect, currRect });
        const distance = Math.max(
          Math.abs(prevRect.top - currRect.top),
          Math.abs(prevRect.left - currRect.left)
        );
        maxMoveDistance = Math.max(maxMoveDistance, distance);
      }
    }

    if (unstableElements.length === 0) return;

    // impact fraction: 영향받은 영역 합집합 / 뷰포트
    const impactArea = unionRects(
      unstableElements.flatMap(e => [e.prevRect, e.currRect])
    );
    const impactFraction = impactArea / viewport.area;

    // distance fraction: 최대 이동 거리 / 뷰포트 최대축
    const distanceFraction = maxMoveDistance / Math.max(viewport.w, viewport.h);

    const score = impactFraction * distanceFraction;

    this.dispatchEvent({ type: 'layout-shift', value: score, sources: unstableElements,
                         hadRecentInput: this.recentInputWithin500ms() });
  }
}
```

### 3. hadRecentInput 플래그

```
사용자 입력 직후 500ms 이내의 시프트는 hadRecentInput=true 로 마킹되어
CLS 누적에서 제외된다.

대상 입력:
  - click, tap
  - keydown (단, 일부 키는 제외 — Tab, 화살표 등 스크롤 키)
  - 단, scroll 이벤트는 입력이 아님 (브라우저가 트리거 가능)

이유:
  사용자가 "버튼 클릭 → 모달 오픈 → 콘텐츠 밀림"은 의도된 시프트
  → "내가 한 행동의 결과"는 예측 가능 → CLS에 미포함

주의:
  hover, focus 만으로는 hadRecentInput=false
  → hover 시 펼쳐지는 메뉴가 본문을 밀면 CLS에 포함됨
```

### 4. 세션 윈도우 상태 머신

```
초기 상태: no window

[시프트 발생]
  ↓
새 윈도우 시작
  windowStart = now
  windowEnd = now
  windowScore = shift.value
  ↓
다음 시프트 대기

[다음 시프트 발생]
  if (now - windowEnd <= 1000ms && now - windowStart <= 5000ms)
    같은 윈도우에 누적
    windowScore += shift.value
    windowEnd = now
  else
    이전 윈도우 종료 → cls = max(cls, prevWindowScore)
    새 윈도우 시작

[페이지 hidden 또는 unload]
  마지막 윈도우 종료 → cls = max(cls, lastWindowScore)
  → RUM 으로 최종값 전송
```

---

## 💻 실험으로 확인하기

### 실험 1: PerformanceObserver 로 layout-shift 엔트리 관찰

```html
<!DOCTYPE html>
<html>
<head><title>CLS 실험</title></head>
<body>
  <div id="content" style="height: 500px; background: #eee;">초기 콘텐츠</div>

  <script>
    // [1] layout-shift 엔트리 구독
    const observer = new PerformanceObserver(list => {
      for (const entry of list.getEntries()) {
        console.log({
          시프트점수: entry.value,
          최근입력여부: entry.hadRecentInput,
          시작시각: entry.startTime.toFixed(0) + 'ms',
          원인노드들: entry.sources.map(s => ({
            node: s.node?.tagName + '#' + (s.node?.id || ''),
            이전위치: { top: s.previousRect.top, left: s.previousRect.left },
            현재위치: { top: s.currentRect.top, left: s.currentRect.left }
          }))
        });
      }
    });
    observer.observe({ type: 'layout-shift', buffered: true });

    // [2] 1초 후 콘텐츠 위에 배너 삽입 (의도적 시프트)
    setTimeout(() => {
      const banner = document.createElement('div');
      banner.style.cssText = 'height: 200px; background: red;';
      banner.textContent = '광고 배너';
      document.body.insertBefore(banner, document.getElementById('content'));
    }, 1000);
  </script>
</body>
</html>
```

```
콘솔 출력 예시:
{
  시프트점수: 0.4,
  최근입력여부: false,
  시작시각: "1024ms",
  원인노드들: [{
    node: "DIV#content",
    이전위치: { top: 8, left: 8 },
    현재위치: { top: 208, left: 8 }   ← 200px 아래로 이동
  }]
}
```

### 실험 2: web-vitals 라이브러리로 CLS 누적값 측정

```javascript
import { onCLS } from 'web-vitals';

onCLS(metric => {
  console.log('CLS 누적값:', metric.value.toFixed(4));
  console.log('등급:', metric.rating); // 'good' | 'needs-improvement' | 'poor'
  console.log('윈도우 내 엔트리 수:', metric.entries.length);
}, { reportAllChanges: true });  // 모든 갱신 보고 (디버깅용)

// 프로덕션:
// onCLS(metric => sendToRUM(metric));
// → 페이지 hidden 시점에 최종값 1회 전송
```

### 실험 3: hadRecentInput 동작 확인

```html
<button id="trigger">콘텐츠 추가</button>
<div id="target" style="height: 300px; background: lightblue;">콘텐츠</div>

<script>
  const observer = new PerformanceObserver(list => {
    list.getEntries().forEach(e => {
      console.log(`시프트 ${e.value.toFixed(3)} — hadRecentInput=${e.hadRecentInput}`);
    });
  });
  observer.observe({ type: 'layout-shift', buffered: true });

  // 케이스 A: 사용자 클릭으로 시프트 → hadRecentInput=true (CLS 제외)
  document.getElementById('trigger').addEventListener('click', () => {
    const div = document.createElement('div');
    div.style.cssText = 'height: 100px; background: yellow;';
    document.body.insertBefore(div, document.getElementById('target'));
  });

  // 케이스 B: 자동 시프트 → hadRecentInput=false (CLS 포함)
  setTimeout(() => {
    const div = document.createElement('div');
    div.style.cssText = 'height: 100px; background: pink;';
    document.body.insertBefore(div, document.getElementById('target'));
  }, 3000);
</script>
```

---

## 📊 before/after 정량 비교

### 시나리오: 뉴스 페이지 — 광고 배너 비동기 삽입

```
페이지 구조:
  헤더 80px / 광고 슬롯 / 기사 본문 800px / 푸터 200px
  뷰포트: 375 × 812 (모바일)

Before — 공간 예약 없음 (광고 200px 비동기 삽입):
  T = 0ms     광고 슬롯 0px (빈 영역)
  T = 1200ms  광고 200px 도착 → 본문이 200px 아래로
              impact: 본문 일부가 시프트 → ~0.7
              distance: 200/812 = 0.25
              점수: 0.7 × 0.25 = 0.175
  CLS = 0.175 (Needs Improvement)

After — min-height: 200px 로 공간 예약:
  T = 0ms     광고 슬롯 200px (회색 placeholder)
  T = 1200ms  광고 이미지 도착 → 같은 위치에 paint (시프트 없음)
  CLS = 0 (Good)

CLS 점수 비교:
  Before: 0.175
  After:  0.000
  개선:   완전 제거
```

### 시나리오: 무한 스크롤 — 세션 윈도우 효과

```
페이지: 카드 리스트 무한 스크롤
  10초마다 스크롤 → 새 카드 로드 → 약간의 시프트 (0.03)

100초 체류 동안 시프트 발생:
  T=10s   시프트 0.03 (윈도우 1 시작)
  T=20s   시프트 0.03 (윈도우 2 시작 — 10초 간격, 1초 초과)
  T=30s   시프트 0.03 (윈도우 3 시작)
  ...
  T=100s  시프트 0.03 (윈도우 10)

단순 합산 가정: 0.03 × 10 = 0.30 (Poor)
실제 세션 윈도우: max(0.03, 0.03, ..., 0.03) = 0.03 (Good)

→ 세션 윈도우 덕분에 "장기 체류 페이지의 작은 시프트 누적" 불이익이 사라짐
```

---

## 🤔 트레이드오프

```
세션 윈도우 vs 단순 합산:
  ✅ 사용자 체감과 일치 (한 번에 큰 시프트가 문제)
  ✅ 장기 체류 페이지에 불리하지 않음
  ❌ "조금씩 자주 흔들리는" 어노이언스를 과소평가할 수 있음
  → 실무: 시프트가 자주 발생하면 RUM에서 별도 추적

hadRecentInput 500ms 제외:
  ✅ 의도된 인터랙션 결과를 제외 (모달, 드롭다운 등)
  ❌ 일부 악용 가능 (입력 직후 광고 삽입으로 점수 회피)
  → 정직한 측정을 위해 RUM 시 sources[] 분석 필요

impact fraction 의 합집합 정의:
  ✅ "흔들린 영역 전체"를 측정 (체감과 일치)
  ❌ 작은 시프트가 큰 영역을 차지하면 점수가 부풀려질 수 있음
  → 시프트 영역이 작더라도 큰 컨테이너 안에 있으면 impact 가 큼

CLS 0.1 임계값:
  ✅ 명확한 목표치 제공
  ❌ 0.099 와 0.101 은 체감상 동일하지만 등급이 다름
  → 0.05 이하를 내부 목표로 삼는 팀도 많음
```

---

## 📌 핵심 정리

```
CLS 계산 공식
  단일 시프트 점수 = impact fraction × distance fraction
    impact = 시프트 영향받은 영역(합집합) / 뷰포트 면적
    distance = 최대 이동 거리 / 뷰포트 최대 축

  CLS = max(세션 윈도우들의 누적 점수)
    윈도우: 시프트 간격 ≤ 1초, 윈도우 길이 ≤ 5초

등급 기준
  Good: 0.10 이하 / Needs Improvement: ~0.25 / Poor: 0.25 초과

CLS 제외 케이스
  hadRecentInput=true: 사용자 입력 500ms 이내 시프트
  새로 추가된 노드: 이전 위치가 없으므로 시프트 아님
  transform 이동: Layout 단계 변경 없음 (Composite)
  스크롤: 브라우저 스크롤은 시프트가 아님

측정 도구
  PerformanceObserver({type:'layout-shift'}) — entry.sources[] 로 원인 추적
  web-vitals onCLS — 실무 표준
  DevTools Performance "Experience" 트랙

CLS는 페이지 생명주기 전체 누적
  초기 로드뿐 아니라 SPA 라우트 전환, 무한 스크롤 모두 측정 대상
```

---

## 🤔 생각해볼 문제

**Q1.** 페이지에 작은 알림 배너(높이 20px)가 화면 최상단에 비동기로 삽입되는데, 뷰포트가 1000px인 데스크탑과 400px인 모바일에서 같은 시프트가 발생하면 CLS 점수는 어느 쪽이 더 높은가?

**Q2.** SPA에서 라우트를 전환할 때(`history.pushState`로 URL 변경 + DOM 교체) 발생하는 시프트는 CLS에 포함되는가? "사용자가 링크를 클릭했으므로 의도된 시프트"로 간주되는가?

**Q3.** `transform: translateY(200px)` 로 요소를 아래로 200px 이동시키면 시각적으로 다른 요소를 가리지만, CLS에는 포함되지 않는다. 그 이유와, 만약 시각적으로 같은 효과를 `margin-top: 200px` 변경으로 만들면 어떻게 다른가?

> 💡 **해설**
>
> **Q1.** 모바일에서 점수가 더 높다. distance fraction은 "시프트 거리 / 뷰포트 최대 축"으로 계산된다. 20px의 시프트는 데스크탑(1000px)에서 distance fraction = 20/1000 = 0.02, 모바일(400px 가정 — 실제 distance는 뷰포트의 max(w,h)를 쓰지만 모바일은 보통 height가 큼)에서는 20/812 ≈ 0.025 정도. 더 중요한 차이는 impact fraction이다. 모바일에서 같은 픽셀 크기의 콘텐츠는 화면에서 차지하는 비율이 훨씬 크므로 impact fraction이 크게 나온다. 예: 뷰포트 면적 대비 시프트 영향 영역이 모바일에서 80%, 데스크탑에서 30%라면 점수는 모바일이 2~3배 더 나쁘다. 이것이 모바일 우선 CLS 최적화가 중요한 이유다.
>
> **Q2.** 라우트 전환의 시프트는 일반적으로 CLS에 포함된다. 사용자가 링크를 클릭한 시점부터 500ms 이내의 시프트는 `hadRecentInput=true`로 제외되지만, SPA에서 라우트 전환은 보통 클릭 → 데이터 fetch → 렌더링이라는 비동기 흐름이 있어 500ms를 초과하는 경우가 많다. 게다가 SPA는 페이지가 unload 되지 않으므로 같은 페이지 생명주기 안에서 CLS가 계속 누적된다. 이를 해결하려면 라우트 전환 시점에 명시적으로 CLS 측정을 리셋하거나(web-vitals 라이브러리는 자동으로 처리하지 않음), 라우트 전환 시 `view-transition-name` API를 사용해 시프트 없는 전환을 만들어야 한다. 많은 SPA가 "초기 로드는 Good인데 RUM CLS는 Poor"인 이유가 이것이다.
>
> **Q3.** `transform`은 Composite 단계에서 GPU가 처리하는 변형이며 Layout 단계의 위치 정보(boundingClientRect의 layout-time 값)를 변경하지 않는다. 브라우저의 시프트 감지는 "두 Layout 결과의 노드 위치 비교"에 기반하므로 transform 변경은 시프트로 잡히지 않는다. 반면 `margin-top` 변경은 Layout 단계에서 실제 위치가 바뀌므로(box model 재계산) Layout 결과가 달라지고, 그 결과 시프트로 감지된다. 시각적 효과가 같더라도 브라우저 입장에서 두 변경은 완전히 다른 처리 경로다. 이것이 애니메이션을 `transform`/`opacity` 로 만들도록 권장하는 이유 — 시각적 변화는 만들되 Layout/CLS 영향은 없게 하기 위함이다.

---

<div align="center">

**[⬅️ 이전: Chapter 3: INP 개선](../inp-interaction/05-inp-optimization.md)** | **[시프트 원인 ➡️](./02-shift-causes.md)**

</div>
