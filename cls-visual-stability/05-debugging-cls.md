# CLS 디버깅 — DevTools, PerformanceObserver, RUM 으로 원인 노드 추적

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Chrome DevTools 의 "Layout Shift Regions" 와 Performance 패널의 "Experience" 트랙은 각각 무엇을 보여주는가?
- `PerformanceObserver({type:'layout-shift'})` 의 `entry.sources[]` 는 어떤 정보를 담고 있으며 어떻게 원인 노드를 추적할 수 있는가?
- web-vitals 라이브러리의 attribution 모드는 일반 모드와 어떤 차이가 있으며 무엇을 추가로 제공하는가?
- WebPageTest 의 필름스트립 분석은 시프트 원인 식별에 어떻게 활용되는가?
- 프로덕션 RUM 환경에서 시프트를 일으킨 element selector 를 어떻게 수집하고 분석하는가?

---

## 🔍 왜 이게 존재하는가

CLS 점수는 0.25 라는 숫자 하나만 알려준다. 정작 알아야 할 것은:

```
필요 정보:
  1. 어느 시점(T=?ms)에 시프트가 발생했는가?
  2. 어떤 노드(<div class="..."> 등)가 시프트되었는가?
  3. 시프트 원인은 무엇인가? (이미지 로드? 광고? 폰트?)
  4. 사용자에게 얼마나 자주 발생하는가? (1% 사용자? 50%?)

이 정보 없이는 "어디를 고쳐야 하는가" 를 알 수 없음
→ 디버깅 도구가 필수
```

이 챕터는 로컬 개발 → 스테이징 → 프로덕션 RUM 의 디버깅 흐름을 다룬다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Lighthouse 점수만 보면 충분

```
❌ Lighthouse는 단일 측정 (lab data)
  - 한 번의 페이지 로드 결과만 보여줌
  - 실제 사용자 환경(네트워크, 디바이스) 과 다름
  - 시프트 발생 시점/원인 노드 정보 부족

✅ 실제 디버깅:
  - Lighthouse: 빠른 점수 확인
  - DevTools Performance: 시프트 시점 + 원인 노드
  - PerformanceObserver: 코드로 자세한 정보 수집
  - WebPageTest: 다양한 환경에서 비교
  - RUM (Real User Monitoring): 실제 사용자 데이터
```

### Before: 로컬에서 CLS 0.0 이면 끝

```
❌ 로컬 환경 vs 프로덕션 환경
  - 로컬: 빠른 네트워크 → 이미지 즉시 로드 → 시프트 안 보임
  - 프로덕션: 느린 3G → 이미지 600ms 후 로드 → 시프트 발생
  - 로컬: 광고/A/B 테스트 비활성화
  - 프로덕션: 광고 SDK 동작 → 추가 시프트

→ DevTools throttling (Slow 3G) 으로 재현 필수
→ 프로덕션 RUM 으로 실사용자 데이터 확인 필수
```

### Before: `entry.value` 만 로그 찍으면 디버깅 가능

```javascript
// ❌ 점수만 보면 원인 파악 불가
new PerformanceObserver(list => {
  list.getEntries().forEach(e => {
    console.log('CLS:', e.value);  // 0.15 — 알게 된 것: 점수만
  });
}).observe({ type: 'layout-shift' });

// ✅ 원인 정보까지 수집해야 함
//   entry.sources[]
//   entry.sources[i].node (시프트된 DOM 노드)
//   entry.sources[i].previousRect / currentRect (이동 전후 위치)
```

---

## ✨ 올바른 이해와 사용

### 디버깅 도구 매트릭스

```
도구                            환경         정보 깊이              사용 시점
─────────────────────────────────────────────────────────────────────────────
Lighthouse                      Lab          점수만                 빠른 확인
DevTools "Layout Shift Regions" Lab          시프트 영역 시각화      개발 중 시각 확인
DevTools Performance "Experience" Lab        타임라인 + 원인 노드    상세 분석
PerformanceObserver            Lab/RUM       프로그래매틱 (모든 정보) 자동화/수집
web-vitals (attribution)        Lab/RUM       largest shift + 원인   프로덕션 RUM
WebPageTest                     Lab          필름스트립 + 다양 환경  비교 분석
RUM (Datadog/SpeedCurve)        Production   실사용자 통계          지속 모니터링
```

---

## 🔬 내부 동작 원리 — 각 도구 상세

### 1. Chrome DevTools — "Layout Shift Regions" 토글

```
Chrome DevTools → Rendering 패널 열기:
  Cmd+Shift+P → "Show Rendering"

체크박스: "Layout Shift Regions"
  → 시프트 발생 시 영역이 파란색으로 0.5초간 깜빡임
  → 어디서 시프트가 일어났는지 즉시 시각 확인

활용:
  - 페이지 로드 후 1~3초간 관찰
  - 깜빡이는 영역 = 시프트 원인
  - 광고/이미지/폰트 등 어떤 카테고리인지 파악

한계:
  - 점수 정보 없음 (시각만)
  - 원인 노드 정보 없음 (Inspect 로 별도 확인)
```

### 2. DevTools Performance 패널 — "Experience" 트랙

```
Performance 패널 열기 → Record → 페이지 로드 → Stop

타임라인 구성:
  ┌──────────────────────────────────────────────┐
  │ Network                                      │
  │ Frames     ▓░░░░▓░░▓░▓░▓                    │
  │ Experience    ▓▓     ← Layout Shift 마커     │
  │ Main          ░░░░░░▓▓▓░░░░                 │
  │ Renderer                                     │
  └──────────────────────────────────────────────┘

Layout Shift 마커 클릭:
  → 하단 패널에 상세 정보:
    - Score: 0.1245
    - Cumulative Score: 0.18
    - Had recent input: false
    - Moved from / Moved to: 노드 클릭 가능 → DOM 인스펙터로 이동
```

```
인터프리테이션 예시:
  T=820ms 위치에 Layout Shift 마커
  Score: 0.45
  Moved nodes:
    - <img class="hero" src="hero.jpg">  (Moved from y=100 to y=550)
  → "Hero 이미지가 로드되면서 본문이 450px 밀렸다"
```

### 3. PerformanceObserver — 프로그래매틱 수집

```javascript
// 완전한 정보 수집 — entry.sources[] 활용
function setupShiftDebugger() {
  const observer = new PerformanceObserver(list => {
    for (const entry of list.getEntries()) {
      if (entry.hadRecentInput) continue;  // 의도된 시프트 제외

      console.group(`[${entry.startTime.toFixed(0)}ms] Layout Shift ${entry.value.toFixed(4)}`);

      entry.sources.forEach((source, i) => {
        const node = source.node;
        if (!node) {
          console.log(`Source ${i}: <노드 제거됨>`);
          return;
        }

        // 노드 정보 추출
        const selector = getCssSelector(node);
        const prev = source.previousRect;
        const curr = source.currentRect;
        const movedY = curr.top - prev.top;
        const movedX = curr.left - prev.left;

        console.log(`Source ${i}:`, {
          selector,
          tag: node.tagName,
          이전위치: { top: prev.top, left: prev.left, width: prev.width, height: prev.height },
          현재위치: { top: curr.top, left: curr.left, width: curr.width, height: curr.height },
          이동거리: { y: movedY, x: movedX },
          html: node.outerHTML?.slice(0, 100)
        });
      });

      console.groupEnd();
    }
  });

  observer.observe({ type: 'layout-shift', buffered: true });
}

// CSS selector 추출 헬퍼
function getCssSelector(el) {
  if (!el) return null;
  if (el.id) return `#${el.id}`;
  if (el.className && typeof el.className === 'string') {
    return `${el.tagName.toLowerCase()}.${el.className.split(' ').join('.')}`;
  }
  // 부모 경로 추적
  const path = [];
  while (el && el.tagName) {
    path.unshift(el.tagName.toLowerCase());
    el = el.parentElement;
    if (path.length > 5) break;
  }
  return path.join(' > ');
}

setupShiftDebugger();
```

```
콘솔 출력 예시:
[820ms] Layout Shift 0.4521
  Source 0: {
    selector: "article.post > div.content",
    tag: "DIV",
    이전위치: { top: 80, left: 0, width: 800, height: 600 },
    현재위치: { top: 680, left: 0, width: 800, height: 600 },
    이동거리: { y: 600, x: 0 },
    html: "<div class='content'>...</div>"
  }
```

### 4. web-vitals 라이브러리 — Attribution 모드

```javascript
// 기본 모드 — 점수만
import { onCLS } from 'web-vitals';
onCLS(metric => {
  console.log(metric.value);  // 0.15
});

// Attribution 모드 — 원인 정보 추가
import { onCLS } from 'web-vitals/attribution';
onCLS(metric => {
  console.log({
    value: metric.value,                          // 0.15
    rating: metric.rating,                         // 'needs-improvement'

    // attribution 객체 — 추가 정보
    largestShiftTarget: metric.attribution.largestShiftTarget,
    // 예: "html>body>main>article>img.hero"
    // 가장 큰 시프트를 일으킨 노드의 CSS selector

    largestShiftTime: metric.attribution.largestShiftTime,
    // 예: 820 (ms)

    largestShiftValue: metric.attribution.largestShiftValue,
    // 예: 0.12 (전체 CLS 0.15 중 가장 큰 단일 시프트)

    largestShiftSource: metric.attribution.largestShiftSource,
    // LayoutShiftAttribution 객체 (원본 sources[i])

    loadState: metric.attribution.loadState,
    // 'loading' | 'dom-interactive' | 'dom-content-loaded' | 'complete'
    // 어느 로드 단계에서 발생했는지
  });
}, { reportAllChanges: false });
```

```
프로덕션 RUM 전송 예시:
import { onCLS } from 'web-vitals/attribution';
onCLS(metric => {
  navigator.sendBeacon('/rum/collect', JSON.stringify({
    type: 'cls',
    value: metric.value,
    largestShiftTarget: metric.attribution.largestShiftTarget,
    largestShiftValue: metric.attribution.largestShiftValue,
    loadState: metric.attribution.loadState,
    page: location.pathname,
    timestamp: Date.now()
  }));
});

// 서버에서 집계:
// SELECT largestShiftTarget, COUNT(*), AVG(value)
// FROM rum_cls
// WHERE value > 0.1
// GROUP BY largestShiftTarget
// ORDER BY COUNT(*) DESC
//
// 결과 예시:
//   article > img.hero            count=1245  avg=0.18
//   div.ad-slot[data-pos='top']   count=842   avg=0.21
//   header > div.cookie-banner    count=523   avg=0.09
```

### 5. WebPageTest — 필름스트립 분석

```
WebPageTest 사용법:
  1. webpagetest.org 접속
  2. URL 입력 → 위치/디바이스/네트워크 설정 (Mobile + 3G 권장)
  3. "Start Test" → 결과 대기

필름스트립 (Filmstrip View):
  100ms 간격의 페이지 스크린샷 시퀀스
  ┌────┬────┬────┬────┬────┬────┐
  │ 0s │.1s │.2s │.3s │.4s │.5s │
  └────┴────┴────┴────┴────┴────┘

분석:
  - 프레임 간 시각적 차이를 눈으로 확인
  - 어느 시점에 콘텐츠가 점프했는가?
  - 광고/이미지가 들어온 시점과 시프트 시점 매칭

Layout Shift 시각화:
  결과 페이지에서 "Layout Shifts" 탭
  → 시프트 발생 시점에 빨간 박스로 영향 영역 표시
  → 각 시프트의 점수, 원인 노드 표시
```

### 6. RUM 통합 — 프로덕션 모니터링

```javascript
// RUM 전송 클라이언트
class CLSReporter {
  constructor(endpoint) {
    this.endpoint = endpoint;
    this.buffer = [];
    this.setupObserver();
    this.setupFlush();
  }

  setupObserver() {
    if (!('PerformanceObserver' in window)) return;
    new PerformanceObserver(list => {
      for (const entry of list.getEntries()) {
        if (entry.hadRecentInput) continue;
        this.buffer.push({
          value: entry.value,
          startTime: entry.startTime,
          sources: entry.sources.slice(0, 3).map(s => ({
            selector: this.getSelector(s.node),
            tag: s.node?.tagName,
            distance: Math.max(
              Math.abs(s.currentRect.top - s.previousRect.top),
              Math.abs(s.currentRect.left - s.previousRect.left)
            )
          }))
        });
      }
    }).observe({ type: 'layout-shift', buffered: true });
  }

  setupFlush() {
    // 페이지가 hidden 되거나 unload 시 전송
    const flush = () => {
      if (this.buffer.length === 0) return;
      const payload = {
        url: location.pathname,
        ua: navigator.userAgent,
        connection: navigator.connection?.effectiveType,
        viewport: { w: innerWidth, h: innerHeight },
        shifts: this.buffer
      };
      navigator.sendBeacon(this.endpoint, JSON.stringify(payload));
      this.buffer = [];
    };

    addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'hidden') flush();
    });
    addEventListener('pagehide', flush);
  }

  getSelector(node) {
    if (!node) return null;
    if (node.id) return `#${node.id}`;
    if (node.dataset?.testid) return `[data-testid="${node.dataset.testid}"]`;
    let s = node.tagName?.toLowerCase() || '';
    if (node.className && typeof node.className === 'string') {
      s += '.' + node.className.split(' ').slice(0, 2).join('.');
    }
    return s;
  }
}

new CLSReporter('/api/rum/cls');
```

```
서버에서 분석 — selector 빈도 상위:

SELECT
  shift_source->>'selector' AS selector,
  COUNT(*) AS occurrences,
  AVG(shift_source->>'distance')::float AS avg_distance_px,
  SUM((shifts->>'value')::float) AS total_cls_contribution
FROM rum_events,
     jsonb_array_elements(shifts) AS shifts,
     jsonb_array_elements(shifts->'sources') AS shift_source
WHERE url = '/products'
  AND created_at > NOW() - INTERVAL '24 hours'
GROUP BY selector
ORDER BY total_cls_contribution DESC
LIMIT 10;

-- 결과 예시:
-- selector                      | occurrences | avg_dist | total_cls
-- ─────────────────────────────┼─────────────┼──────────┼──────────
-- img.product-hero              | 12450       | 380px    | 245.6
-- div.recommendations-list      | 8211        | 420px    | 198.3
-- div.ad-slot[data-pos='top']   | 5602        | 250px    | 142.1
```

---

## 💻 실험으로 확인하기

### 실험 1: DevTools 디버깅 워크플로우

```
[1] 페이지 열기 → DevTools 열기 (F12)

[2] Network 탭: Throttling = "Slow 3G" 설정
    (느린 네트워크에서 시프트 더 잘 보임)

[3] Rendering 패널: "Layout Shift Regions" 체크
    Cmd+Shift+P → "Show Rendering"

[4] Performance 패널:
    - Cmd+E (또는 녹화 버튼)
    - 페이지 새로고침
    - 3~5초 후 녹화 중지

[5] Performance 결과:
    - Experience 트랙 확인
    - Layout Shift 마커 클릭
    - "Moved from" / "Moved to" 노드 클릭 → DOM Inspector

[6] 발견된 원인 노드의 부모/조상 확인:
    - 이미지면 width/height 속성 있는지
    - 광고 슬롯이면 min-height 있는지
    - 컴포넌트면 SSR 되는지
```

### 실험 2: web-vitals 로 실시간 시프트 추적

```html
<!DOCTYPE html>
<html>
<head>
  <script type="module">
    import { onCLS } from 'https://unpkg.com/web-vitals@4/attribution?module';

    const log = document.createElement('pre');
    log.style.cssText = 'position:fixed; bottom:0; right:0; background:#000; color:#0f0; padding:10px; font-size:12px; max-width:400px; z-index:99999;';
    document.body.appendChild(log);

    onCLS(metric => {
      log.textContent = JSON.stringify({
        CLS: metric.value.toFixed(4),
        rating: metric.rating,
        largest: metric.attribution.largestShiftValue?.toFixed(4),
        target: metric.attribution.largestShiftTarget,
        loadState: metric.attribution.loadState
      }, null, 2);
    }, { reportAllChanges: true });
  </script>
</head>
<body>
  <!-- 페이지 콘텐츠 -->
</body>
</html>
```

### 실험 3: 시프트 원인 노드의 outline 강조

```javascript
// 시프트 발생 시 그 노드를 1초간 빨간 outline 으로 강조
new PerformanceObserver(list => {
  list.getEntries().forEach(e => {
    if (e.hadRecentInput) return;
    e.sources.forEach(s => {
      if (!s.node) return;
      const original = s.node.style.outline;
      s.node.style.outline = '4px solid red';
      s.node.style.outlineOffset = '-4px';
      setTimeout(() => { s.node.style.outline = original; }, 2000);

      // 콘솔에도 출력
      console.log('🔴 시프트 원인:', s.node, `(${e.value.toFixed(4)})`);
    });
  });
}).observe({ type: 'layout-shift', buffered: true });
```

---

## 📊 before/after 정량 비교

### RUM 데이터 — 디버깅 → 개선 사이클

```
Phase 1: 초기 측정 (RUM 1주 데이터)
  P75 CLS: 0.22 (Needs Improvement)
  주요 원인 selector (시프트 기여도 순):
    1. img.product-hero            (35% 기여)
    2. div.recommendations         (28%)
    3. div.ad-slot[data-pos='top'] (18%)
    4. .cookie-banner              (12%)
    5. .pretendard-text            (7%)

Phase 2: 우선순위 1 (이미지) 수정
  <img src="..."> → <img src="..." width="..." height="...">
  RUM 1주 재측정:
  P75 CLS: 0.12 (45% 감소)
  주요 원인: 이미지가 상위 10에서 사라짐

Phase 3: 우선순위 2 (recommendations) 수정
  SSR + skeleton 적용
  RUM 1주 재측정:
  P75 CLS: 0.07 (Good 진입)
  주요 원인: 광고가 1위로 상승

Phase 4: 광고 + 쿠키 배너 수정
  광고 min-height 320px, 쿠키 배너 fixed bottom
  P75 CLS: 0.03 (안정적 Good)

Phase 5: 폰트 매칭
  next/font 적용
  P75 CLS: 0.02 (지속 Good)
```

### 도구별 발견 능력 비교

```
시나리오: 페이지에 5가지 시프트 원인 존재

도구                            발견된 원인 수    소요 시간
─────────────────────────────────────────────────────────
Lighthouse                      0 (점수만)        5초
DevTools Layout Shift Regions    3~4 (시각만)      1분
DevTools Performance (Lab)       5 (정확)          5분
PerformanceObserver (코드)        5 (자동)          개발 30분
web-vitals attribution + RUM     모두 (사용자 환경별) 1주
```

---

## 🤔 트레이드오프

```
Lab 측정 (DevTools, Lighthouse):
  ✅ 빠른 반복 (즉시 결과)
  ✅ 통제된 환경 (재현 가능)
  ❌ 실사용자 환경과 차이
  → 개발 단계에 적합

RUM 측정:
  ✅ 실제 사용자 데이터 (네트워크/디바이스 다양)
  ✅ 빈도 정보 (1%? 50% 사용자?)
  ❌ 데이터 수집 인프라 필요
  ❌ 결과 분석에 시간 (1주 누적 등)
  → 프로덕션 모니터링 필수

attribution 모드:
  ✅ 원인 노드 자동 식별 (largestShiftTarget)
  ❌ 약간의 추가 클라이언트 비용
  ❌ DOM 이 unmount 되면 selector 추출 실패
  → 사실상 모든 RUM 에 필수

sources[] 직접 처리:
  ✅ 모든 시프트 정보 접근
  ❌ 코드 복잡
  ❌ 페이로드 크기 (RUM 전송 비용)
  → 상위 3개만 보내는 등 제한 필요
```

---

## 📌 핵심 정리

```
디버깅 흐름 (로컬 → 프로덕션)

[1] 로컬 빠른 확인
  Lighthouse — 점수
  DevTools Rendering "Layout Shift Regions" — 시각 확인

[2] 로컬 상세 분석
  DevTools Performance "Experience" 트랙
  → 시프트 시점 + 원인 노드 + 이동 거리

[3] 코드 자동화
  PerformanceObserver({type:'layout-shift'})
  entry.sources[] — node, previousRect, currentRect
  → 빌드/CI 단계에서 자동 측정

[4] 비교 분석
  WebPageTest 필름스트립 — 다양한 환경에서 시각 비교

[5] 프로덕션 모니터링
  web-vitals attribution 모드
  → RUM 으로 largestShiftTarget 수집
  → selector 별 빈도/평균 시프트 집계
  → 우선순위 결정

핵심 정보 4가지:
  1. 시프트 점수 (entry.value)
  2. 발생 시점 (entry.startTime, loadState)
  3. 원인 노드 (entry.sources[].node → selector)
  4. 이동 거리/영역 (previousRect / currentRect)

실무 RUM 권장 구성:
  web-vitals/attribution + sendBeacon
  서버: selector 별 기여도 정렬
  → 상위 3~5개 원인부터 순차 수정
```

---

## 🤔 생각해볼 문제

**Q1.** `entry.sources[i].node` 가 `null` 인 경우가 있다. 어떤 상황에서 발생하며, 이 경우 원인 추적은 어떻게 해야 하는가?

**Q2.** RUM 으로 수집한 CLS 데이터의 P75 가 0.15 인데, 같은 페이지의 Lighthouse 측정값은 0.02 다. 왜 차이가 나며, 어느 것을 신뢰해야 하는가?

**Q3.** 무한 스크롤 페이지에서 사용자가 1000개 카드를 스크롤하며 각 카드 로드 시점에 작은 시프트가 발생한다. web-vitals 의 `onCLS` 콜백이 한 번만 호출되었고 값이 0.08 이라면, 1000개 시프트가 모두 측정된 것인가? 어느 시점의 어떤 값인가?

> 💡 **해설**
>
> **Q1.** `entry.sources[i].node` 가 `null` 인 가장 흔한 경우는 시프트를 일으킨 노드가 그 후에 DOM 에서 제거된 경우다. 예: 광고가 시프트 후 즉시 다른 광고로 교체되거나, 모달이 시프트 직후 닫히는 경우. PerformanceObserver 의 콜백은 시프트 발생 후 비동기로 호출되므로 그 사이에 노드가 사라질 수 있다. 추적 방법: (1) Observer 콜백을 microtask 로 더 빨리 실행하려고 시도(`queueMicrotask`)해도 도움 안 됨 — 브라우저가 결정. (2) 좌표 정보(`previousRect`/`currentRect`)는 항상 있으므로 그 시점에 그 위치에 있던 요소를 추정 (`document.elementFromPoint(rect.left, rect.top)` 사용). (3) MutationObserver 를 함께 돌려 노드 제거 직전 정보를 저장. (4) RUM 에서는 이 경우 `selector: null` 로 기록하고 좌표 정보만 분석. 실무에서는 5~10% 의 sources 가 `null` 인 것이 일반적이며, 이는 데이터 손실로 받아들이고 대규모 통계로 보완한다.
>
> **Q2.** 차이의 원인은 측정 환경과 사용자 인터랙션이다. Lighthouse 는 (1) 데스크탑 빠른 네트워크에서 한 번의 페이지 로드만 측정, (2) 사용자 스크롤이나 인터랙션이 없음, (3) 광고/A/B 테스트가 빠진 환경일 수 있음(개발 환경). RUM 은 (1) 모바일 + 3G 사용자 포함 — 느린 네트워크에서 이미지 로드 지연 → 더 큰 시프트, (2) 사용자가 스크롤하면서 lazy 로드된 콘텐츠 시프트, (3) 광고/A/B 테스트 모두 활성, (4) 페이지 hidden 시점까지의 모든 시프트 누적. 둘 다 신뢰해야 한다 — Lighthouse 는 "이론적 최소", RUM 은 "실제 사용자 경험". 프로덕션 의사결정은 RUM 기준, 회귀 방지는 Lighthouse 기준. RUM 데이터에서 selector 별로 분석해 가장 큰 기여자(예: lazy 이미지)를 수정해야 한다.
>
> **Q3.** 1000개 시프트가 모두 측정되지만, 콜백이 보고하는 값은 "최악의 세션 윈도우"의 누적값이다. web-vitals 의 `onCLS` 는 기본적으로 페이지 hidden 시 한 번 보고(`reportAllChanges: false`)하며, 값은 모든 윈도우 중 최대 누적값. 0.08 이라는 값은 가장 시프트가 몰린 5초 윈도우(또는 1초 이내 간격으로 이어진 시프트 그룹)의 누적값이다. 즉 1000개 시프트가 각각 0.0001 이라면 단순 합 0.1 이지만, 무한 스크롤은 보통 카드마다 1초 이상 간격이라 각 시프트가 별도 윈도우가 되어 max는 0.0001 정도. 따라서 0.08 은 1000개 중 일부가 짧은 간격으로 몰렸을 가능성이 크다. 예: 초기 로드 시 hero + 카드 6개가 동시에 시프트 → 한 윈도우에 누적. `entry.startTime` 분포를 보면 어디서 몰렸는지 알 수 있다. `reportAllChanges: true` 로 모든 갱신을 받으면 윈도우별 누적 변화를 볼 수 있어 디버깅에 유용.

---

<div align="center">

**[⬅️ 이전: 폰트와 시프트](./04-fonts-and-shifts.md)** | **[Chapter 5: 이미지 — 포맷·반응형·CDN 변환 ➡️](../asset-optimization/01-images.md)**

</div>
