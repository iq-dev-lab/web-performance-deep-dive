# 우선순위 — 무엇부터 최적화할 것인가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Lighthouse "Opportunities"의 "Estimated Savings"는 왜 그대로 믿으면 안 되는가?
- 노력 대비 임팩트(ROI) 매트릭스를 어떻게 그리고, 사분면별 우선순위는 무엇인가?
- LCP·INP·CLS 중 무엇을 먼저 잡아야 하는지 어떻게 결정하는가?
- e-commerce·content·SaaS·news 사이트 유형별로 우선순위가 어떻게 달라지는가?
- 성능 작업의 "처음 30%가 70% 효과"라는 파레토 법칙이 실제로 어떤 항목에서 나오는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 고칠 게 너무 많다 — 무엇부터?

```
전형적인 성능 감사 결과:
  Lighthouse Opportunities: 12개 항목
  Diagnostics: 8개 경고
  Third-party: 23개 도메인
  Bundle: 1.8MB JS, 480KB CSS, 4.2MB 이미지
  Long tasks: P75에서 6개
  Layout shifts: 4개 element

각 항목마다 "고치면 좋다"는 말은 맞지만,
  - 모두 고칠 시간 없음
  - 일부는 비즈니스 임팩트 적음
  - 일부는 작업량 대비 효과 미미
  - 일부는 다른 항목과 의존성 있음
```

```
우선순위 결정의 4축:
  [1] 임팩트:    실제 사용자 지표 개선 폭 (Field, p75)
  [2] 작업량:    엔지니어 시간(일/주)
  [3] 위험도:    회귀/장애 가능성
  [4] 비즈니스: 전환·이탈·SEO 가중치

→ 모두 합치면: "이번 분기에 LCP를 0.5초 단축할 수 있는 작업 3개"가 답
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: Lighthouse Opportunities 위에서부터 차례로

```
❌ "Opportunities를 위에서부터 차례로 고치자"

Lighthouse Opportunities (예시):
  1. Properly size images          (Estimated savings: 1.2s)
  2. Eliminate render-blocking     (Estimated savings: 0.9s)
  3. Defer offscreen images        (Estimated savings: 0.8s)
  4. Reduce unused JavaScript      (Estimated savings: 0.6s)
  5. Minify JavaScript             (Estimated savings: 0.4s)
  ...

오해:
  - "Estimated savings"는 Lab 환경(통제된 1회) 추정치
  - Field에선 사용자 환경 다양성으로 차이 큼
  - 항목들끼리 의존성 있음 — 첫 번째 고치면 두 번째 추정치 변함
  - 가장 큰 "savings"가 가장 빨리 고칠 수 있는 것이 아님
```

### Before: 보이는 점수만 올리기

```
❌ "Lighthouse 점수 90 만들기" 목표

함정:
  - Lighthouse 점수 ≠ Field 사용자 경험
  - 모바일에서 simulated throttling은 INP 추정조차 없음
  - 점수 90 만들기 위해 일부 페이지만 최적화 → 다른 페이지 회귀
  - "점수가 올랐는데 전환은 안 올랐다" → 점수 자체가 KPI가 아니어야 한다는 신호

대신 봐야 할 것:
  - CrUX/RUM의 LCP p75, INP p75, CLS p75
  - 비즈니스 지표(전환, 이탈, 페이지뷰)와의 상관
  - 점수가 아닌 "지표가 임계값 안에 들어왔는가" (Good/Needs Improvement/Poor)
```

### Before: 한 페이지만 깊게 최적화

```
❌ 홈 페이지에 모든 최적화 에너지 투입

문제:
  - 사용자가 홈으로 들어오지 않을 수 있음 (검색·소셜에서 deep link)
  - SEO 관점에서 모든 페이지가 CWV 평가 대상
  - 한 페이지만 좋고 나머지는 나쁘면 사이트 전체 평가 하락

올바른 접근:
  - 트래픽 상위 N개 페이지(또는 페이지 그룹) 식별
  - 페이지 그룹별 p75 측정
  - 트래픽 가중 평균으로 사이트 수준 지표 산출
```

---

## ✨ 올바른 이해와 사용

### After: 측정 → 진단 → 우선순위 → 수정 → 검증 사이클

```
[1] 측정 (Field 우선)
  CrUX 데이터 + 자체 RUM
  페이지 그룹별 p75 (LCP, INP, CLS)
  비즈니스 지표(전환, 이탈) 동시 수집

  ↓

[2] 진단 (메커니즘으로 환원)
  LCP가 나쁘면 → 워터폴의 어느 단계?
    TTFB? 렌더 차단? 리소스 발견 지연? 다운로드?
  INP가 나쁘면 → 어떤 인터랙션? long task의 culprit?
  CLS가 나쁘면 → 어떤 element가 shift?

  ↓

[3] 우선순위 (ROI 매트릭스)
  각 후보 작업을 (임팩트, 작업량) 평면에 배치
  Q1(높은 임팩트 + 적은 작업)부터 처리

  ↓

[4] 수정 + 검증
  PR 단위로 변경 + Lighthouse CI baseline 비교
  배포 후 RUM에서 p75 변화 모니터링
  회귀 시 즉시 롤백

  ↓ 반복
```

### After: 사이트 유형별 우선순위 패턴

```
e-commerce (Shopify, Amazon류)
  최우선: LCP (제품 이미지가 LCP인 경우 多)
  2순위: INP (장바구니 담기·필터·결제 폼)
  3순위: CLS (광고/배지 삽입)
  비즈니스: 1초 늦으면 ~7% 전환 감소(Amazon)

content (블로그, 미디어)
  최우선: LCP (첫 단락 텍스트 또는 히어로 이미지)
  2순위: CLS (광고 슬롯이 큰 비중)
  3순위: INP (인터랙션 적음)
  비즈니스: 이탈률·세션 길이·구독 전환

SaaS dashboard
  최우선: INP (반복 인터랙션이 핵심)
  2순위: LCP (첫 인터랙티브 시점)
  3순위: CLS (낮은 우선순위, 보통 안정적)
  비즈니스: 사용 빈도·리텐션

news (CNN, NYT류)
  최우선: LCP (헤드라인 + 사진)
  2순위: CLS (광고 시프트 다발)
  3순위: INP (대부분 읽기 중심)
  비즈니스: 페이지뷰·구독 전환
```

---

## 🔬 내부 동작 원리 — Lighthouse Opportunities 해석법

### 1. Estimated Savings의 정체

```
Lighthouse Opportunity 카드:
  - "Properly size images"
  - Estimated savings: 1.2 s
  - 영향받는 리소스 목록: hero.jpg 1200x800 → 600x400 권장

Estimated Savings 계산 방식:
  [1] 현재 리소스 다운로드 시간 추정 (네트워크 throttle 기준)
  [2] "권장 크기"로 다운로드한다면 걸릴 시간 계산
  [3] 차이를 "savings"로 표시

함정:
  - "1.2초 절감"이 LCP 1.2초 단축은 아님
    (다운로드 시간 절감이지, LCP 자체 단축이 1:1 매핑 아님)
  - 한 항목 고치면 다른 항목 영향 (Lighthouse 다시 돌려야 정확)
  - simulated network 기준 — 실제 Field에선 다를 수 있음

실제 사용법:
  - "이 항목을 고치면 ~1초 정도의 가능성"으로 받아들임
  - 1초 미만 항목은 작업량 가성비 따져서
  - LCP 리소스(opportunities 첫 항목) 같은 critical path 우선
```

### 2. Opportunities vs Diagnostics 차이

```
Opportunities (성능 개선 잠재력)
  - 직접 LCP/TTI/TBT를 줄일 수 있는 항목
  - "Estimated Savings"로 정량
  - 예: Eliminate render-blocking, Properly size images,
        Reduce unused JS, Efficient cache policy

Diagnostics (정보 / 보조 항목)
  - 직접 점수에 반영되지 않지만 진단에 유용
  - "Estimated Savings" 없음 (있어도 정량적 아님)
  - 예: Long main-thread tasks, Avoid large layout shifts,
        Minimize critical request depth

우선순위:
  - Opportunities를 먼저 (직접 효과)
  - Diagnostics는 원인 진단용
  - 단, Diagnostics의 "Avoid large layout shifts"는 CLS 직결이므로 예외
```

### 3. ROI 매트릭스 그리기

```
임팩트(Y) × 작업량(X) 사분면:

        높은 임팩트
              │
              │
       Q2     │     Q1  ← 먼저 처리
   (대형 프로젝트)│ (Quick wins)
              │
   ───────────┼───────────
              │
       Q3     │     Q4
   (시간 낭비)│ (작지만 가성비)
              │
              │
        낮은 임팩트
   많은 작업     적은 작업

Q1 예시: preload 추가 (1줄, LCP 0.5초 단축)
Q2 예시: 이미지 파이프라인 CDN 구축 (1~2주, LCP 1초 단축)
Q3 예시: 사용 안 되는 CSS class 제거 (1주, LCP 0.05초)
Q4 예시: minify·gzip 최적화 (자동, LCP 0.1초)
```

### 4. 작업 후보의 추정치 매기기

```javascript
// 작업 후보 평가 템플릿
const candidates = [
  {
    name: 'LCP 이미지에 preload 추가',
    impact: { lcp: -500, inp: 0, cls: 0 },     // ms 단위
    effort: 'XS',                               // XS/S/M/L/XL
    risk: 'low',
    affected: ['home', 'product-list', 'product-detail'],
  },
  {
    name: '히어로 이미지 AVIF 전환',
    impact: { lcp: -300, inp: 0, cls: 0 },
    effort: 'M',
    risk: 'medium',  // 호환성 fallback 필요
    affected: ['전 페이지'],
  },
  {
    name: 'GTM container 정리(태그 12 → 5)',
    impact: { lcp: -100, inp: -120, cls: 0 },
    effort: 'S',
    risk: 'medium',  // 마케팅팀 협의
    affected: ['전 페이지'],
  },
  {
    name: '광고 슬롯 min-height 예약',
    impact: { lcp: 0, inp: 0, cls: -0.18 },
    effort: 'S',
    risk: 'low',
    affected: ['content', 'news'],
  },
];

// ROI 점수 = (LCP 단축 + INP 단축 × 2 + CLS × 10000) / 작업비용
// (INP는 가중치 ×2, CLS는 단위 변환 ×10000)
const effortCost = { XS: 1, S: 2, M: 5, L: 10, XL: 20 };
candidates.forEach(c => {
  const totalMs = -(c.impact.lcp + c.impact.inp * 2 + c.impact.cls * 10000);
  c.roi = totalMs / effortCost[c.effort];
});

candidates.sort((a, b) => b.roi - a.roi);
// 가장 위가 Quick win
```

### 5. 페이지 그룹별 트래픽 가중 우선순위

```javascript
// 트래픽 가중 사이트 수준 LCP 계산
const pageGroups = [
  { name: 'home',           traffic: 0.30, lcp_p75: 2.1 },
  { name: 'product-list',   traffic: 0.25, lcp_p75: 3.8 },  // ← 가중치 × 임팩트 가장 큼
  { name: 'product-detail', traffic: 0.20, lcp_p75: 2.6 },
  { name: 'category',       traffic: 0.10, lcp_p75: 2.9 },
  { name: 'cart-checkout',  traffic: 0.10, lcp_p75: 2.0 },
  { name: 'misc',           traffic: 0.05, lcp_p75: 5.2 },
];

// 사이트 수준 LCP (트래픽 가중 평균)
const siteLevelLcp = pageGroups.reduce(
  (sum, g) => sum + g.traffic * g.lcp_p75, 0
);
// = 2.84s

// 페이지 그룹별 "개선 잠재력"
pageGroups.forEach(g => {
  // 만약 LCP를 2.0s로 낮춘다면?
  const newSiteLevel = pageGroups.reduce(
    (sum, x) => sum + x.traffic * (x.name === g.name ? 2.0 : x.lcp_p75), 0
  );
  g.potentialReduction = siteLevelLcp - newSiteLevel;
});

// 결과:
// product-list (28%) > home (3%) > product-detail (12%) > ...
// → product-list 페이지에 최우선 투자
```

---

## 💻 실험으로 확인하기

### 실험 1: Lighthouse Opportunities → 진짜 LCP 단축 확인

```bash
# 1. baseline 측정
lighthouse https://example.com/product-list \
  --preset=desktop \
  --output=json \
  --output-path=baseline.json

# 2. opportunities 중 "Properly size images" Estimated Savings 확인
node -e "
const r = require('./baseline.json');
const op = r.audits['uses-responsive-images'];
console.log('Estimated Savings:', op.details.overallSavingsMs, 'ms');
console.log('LCP baseline:', r.audits['largest-contentful-paint'].numericValue);
"

# 3. 이미지 크기 권장대로 수정 후 재측정
lighthouse https://example.com/product-list \
  --preset=desktop \
  --output=json \
  --output-path=after.json

# 4. 실제 LCP 변화 vs Estimated Savings 비교
node -e "
const b = require('./baseline.json');
const a = require('./after.json');
const lcpDiff = b.audits['largest-contentful-paint'].numericValue
               - a.audits['largest-contentful-paint'].numericValue;
const est = b.audits['uses-responsive-images'].details.overallSavingsMs;
console.log('Estimated:', est, 'ms');
console.log('Actual LCP diff:', lcpDiff, 'ms');
console.log('Ratio:', (lcpDiff / est).toFixed(2));
"
# 보통 0.3 ~ 0.7 — estimated의 30~70% 정도만 실제 LCP에 반영
```

### 실험 2: 페이지 그룹별 RUM 분포로 ROI 매트릭스

```javascript
// 사이트 RUM 데이터 (web-vitals → analytics)에서
// 페이지 그룹별 p75 분포를 가져온다고 가정
const rumData = await fetch('/api/perf-summary?days=28').then(r => r.json());
/*
[
  { group: 'home',           lcp_p75: 2100, inp_p75: 180, cls_p75: 0.05, traffic: 0.30 },
  { group: 'product-list',   lcp_p75: 3800, inp_p75: 320, cls_p75: 0.22, traffic: 0.25 },
  ...
]
*/

// 가장 비즈니스 임팩트 큰 페이지 그룹 찾기
const candidates = rumData
  .filter(g => g.lcp_p75 > 2500 || g.inp_p75 > 200 || g.cls_p75 > 0.1)
  .map(g => ({
    ...g,
    // 트래픽 × 지표 악화도
    severity: g.traffic *
      ((g.lcp_p75 - 2500) / 2500 +
       (g.inp_p75 - 200) / 200 +
       g.cls_p75 / 0.1)
  }))
  .sort((a, b) => b.severity - a.severity);

console.table(candidates);
// 상위 1~3개에 분기 집중
```

### 실험 3: 작업 전후 비즈니스 지표 변화 측정

```sql
-- 분석 DB(BigQuery 등)에서 LCP와 전환율 상관 분석
WITH sessions AS (
  SELECT
    session_id,
    page_group,
    -- web-vitals onLCP에서 보낸 값
    MAX(IF(metric = 'LCP', value, NULL)) AS lcp_ms,
    MAX(IF(event = 'purchase', 1, 0)) AS converted
  FROM rum_events
  WHERE event_date BETWEEN '2026-04-01' AND '2026-04-30'
  GROUP BY session_id, page_group
)
SELECT
  page_group,
  CASE
    WHEN lcp_ms < 2500 THEN 'Good'
    WHEN lcp_ms < 4000 THEN 'NI'
    ELSE 'Poor'
  END AS lcp_bucket,
  COUNT(*) AS sessions,
  AVG(converted) AS conversion_rate
FROM sessions
WHERE lcp_ms IS NOT NULL
GROUP BY page_group, lcp_bucket
ORDER BY page_group, lcp_bucket;

-- Good 버킷의 전환율이 Poor 대비 얼마나 높은지로
-- "LCP 개선의 비즈니스 임팩트"를 추정
```

---

## 📊 before/after 정량 비교

```
실제 사이트 (e-commerce, MAU 200만)
  product-list 페이지 그룹 우선 작업 3가지

Before (4월 baseline):
  product-list LCP p75:  3.8s
  product-list INP p75:  320ms
  product-list CLS p75:  0.22
  전환율:                2.1%

작업 1: LCP 이미지 preload + fetchpriority="high"
  공수: 4시간
  LCP p75:  3.8s → 2.9s (-0.9s)

작업 2: AVIF + CDN 변환 파이프라인
  공수: 1주
  LCP p75:  2.9s → 2.2s (-0.7s)

작업 3: 광고 슬롯 min-height + GTM 정리
  공수: 3일
  CLS p75:  0.22 → 0.05 (-0.17)
  INP p75:  320ms → 220ms (-100ms)

After (5월 측정):
  product-list LCP p75:  2.2s  ← Good
  product-list INP p75:  220ms ← Needs Improvement
  product-list CLS p75:  0.05  ← Good
  전환율:                2.4%  (+14.3%)

ROI 분석:
  총 공수: ~10일 (1명)
  추가 전환 수익: 월 +12,000 주문 × 평균 객단가
  → 5일 회수
```

---

## 🤔 트레이드오프

```
Lab(Lighthouse) 위주 우선순위:
  ✅ 빠른 결과, CI 통합 쉬움
  ✅ 결정적 비교 가능
  ❌ Field 실제 차이 반영 안 됨
  ❌ INP 측정 정밀도 낮음
  → CI 게이트 + 기본 진단에 적합

Field(RUM) 위주 우선순위:
  ✅ 실제 사용자 환경 반영
  ✅ 비즈니스 지표와 직접 상관
  ❌ 28일 누적 → 변화 감지 느림
  ❌ 자체 RUM 구축 비용
  → 분기·반기 큰 우선순위 결정에 적합

전체 페이지 vs Top N 페이지:
  ✅ 전체: SEO 관점 일관성
  ❌ 전체: 분산되어 변화 작음
  ✅ Top N: 가중 효과 큼
  ❌ Top N: 롱테일 페이지 방치
  → 트래픽 80% 차지하는 페이지에 집중, 나머지는 표준 패턴

지표별 가중치(LCP vs INP vs CLS):
  e-commerce: LCP > INP > CLS
  SaaS:       INP > LCP > CLS
  news:       LCP ≈ CLS > INP
  → 사이트 유형과 핵심 사용자 행동에 맞춰

Quick win vs 큰 프로젝트:
  ✅ Quick win: 즉각 효과, 모티베이션
  ❌ Quick win: 누적 효과는 한계
  ✅ 큰 프로젝트: 근본 개선
  ❌ 큰 프로젝트: 분기 단위 약속
  → 매 분기 Quick win 80% + 큰 프로젝트 1개 진행
```

---

## 📌 핵심 정리

```
우선순위 결정 4축
  임팩트(Field p75 변화) × 작업량 × 위험도 × 비즈니스 가중

Opportunities 해석
  Estimated Savings는 Lab 추정 — 실제 LCP 단축은 30~70%
  Opportunities 먼저, Diagnostics는 진단 보조
  Layout Shift는 Diagnostics여도 CLS 직결 → 우선

ROI 매트릭스
  Q1(고임팩트·저작업): 먼저
  Q2(고임팩트·대작업): 분기 단위 계획
  Q3(저임팩트·대작업): 하지 마라
  Q4(저임팩트·저작업): 자동화 가능한 것만

페이지 그룹 가중
  사이트 LCP = Σ(트래픽 비율 × 페이지 LCP)
  Top 트래픽 페이지 1~3개에 집중
  롱테일은 표준 패턴(템플릿)으로 일괄 처리

사이트 유형별 우선순위
  e-commerce: LCP > INP > CLS
  content:    LCP > CLS > INP
  SaaS:       INP > LCP > CLS
  news:       LCP ≈ CLS > INP

검증 루프
  PR마다 Lighthouse CI 게이트
  배포 후 RUM에서 28일 p75 변화
  비즈니스 지표(전환·이탈)와 상관 분석
```

---

## 🤔 생각해볼 문제

**Q1.** Lighthouse Opportunities 중 "Eliminate render-blocking resources"의 Estimated Savings가 1.2초로 가장 크다. 그런데 실제로 critical CSS 인라인화를 적용했더니 LCP가 0.3초만 단축됐다. 어떤 원인이 가능한가?

**Q2.** SaaS 대시보드 사이트의 RUM에서 LCP p75 = 1.8초(Good)인데 INP p75 = 480ms(Poor)이다. 마케팅팀은 LCP를 더 줄이라고 요구한다. 어떻게 우선순위를 설득하고 INP에 자원을 투입할 근거를 제시하는가?

**Q3.** 회사 분기 OKR로 "Lighthouse 점수 80 → 90"이 잡혔다. 이 목표가 가진 함정과, KPI를 어떻게 다시 설계하면 좋은가?

> 💡 **해설**
>
> **Q1.** 여러 원인이 가능하다. (1) **워터폴의 다른 병목**이 새로 노출됨 — render-blocking을 제거하니 이번엔 LCP 이미지 다운로드가 critical path가 되어, "이미지가 늦게 발견·다운로드"되는 새로운 병목이 LCP를 잡고 있다. preload/fetchpriority를 함께 적용해야 효과 완성. (2) **Estimated Savings가 simulated network 기준** — Lighthouse는 throttling 가정으로 계산하지만 실제 사용자는 더 빠른/느린 네트워크. (3) **TTFB가 dominant** — render-blocking을 다 없애도 TTFB 1.5초면 LCP는 ~1.8초 이하로 못 내려간다. (4) **critical CSS가 충분히 critical 하지 않음** — above-the-fold 외 콘텐츠 스타일이 누락되어 추가 fetch 발생, 결국 다시 차단. 진단: WPT Waterfall + Filmstrip으로 "render-blocking 제거 후 무엇이 LCP 직전에 일어나는지" 확인. Estimated Savings는 단일 항목 isolation이지만 실제 LCP는 여러 단계의 직렬 결과이므로, "가장 큰 단일 savings"가 "가장 큰 LCP 단축"으로 1:1 매핑되지 않는다.
>
> **Q2.** 설득 근거는 (a) 비즈니스 임팩트, (b) 사용자 경험 정성, (c) SEO를 함께 든다. 비즈니스: SaaS는 "체류 시간·작업 완료율·리텐션"이 핵심 KPI. INP P75 480ms는 모든 클릭/입력이 ~0.5초씩 느린 셈 — 시간당 100번 클릭하는 power user는 누적 50초 손실 → 작업 생산성 직접 저하 → 리텐션 위험. 정성: 사용자 인터뷰/세션 리코딩으로 "버튼 누른 후 답답한 순간" 모니터링. 또한 LCP는 첫 화면이라 한 번 경험이지만, INP는 세션 내내 누적 경험이다. SEO: 2024년부터 INP가 CWV 정식 지표로 랭킹 영향. 데이터 제시: RUM에서 INP Poor 사용자의 30일 retention이 INP Good 대비 15% 낮다는 식의 자체 분석. 마케팅팀에는 "LCP는 이미 Good이라 더 줄여도 SEO 추가 이득 없음 — INP를 Good으로 진입시키는 게 같은 노력으로 더 큰 검색 노출 증가"라고 설명. OKR 재설계: "Lighthouse 점수" 대신 "INP P75 < 200ms" 같은 Field 지표 + 비즈니스 지표(예: 활성 사용자 30일 리텐션)와 함께 묶는다.
>
> **Q3.** 함정: (1) Lighthouse 점수는 simulated throttling 기반이라 환경 변화에 민감 — 실제 사용자 변화 없어도 점수 ±5점 흔들림. (2) 점수에는 INP가 반영되지 않음 — SaaS·인터랙티브 사이트는 INP 악화가 점수에 안 보임. (3) 한 페이지 점수만 올리면 OKR 달성되지만 사이트 전반은 그대로일 수 있음. (4) 점수 90 도달하는 가장 빠른 길이 실제 사용자 경험 개선이 아닐 수 있음(예: 일부 페이지만 deferred 처리). 재설계 제안: **Field 지표 OKR로 전환**. 예: (a) "트래픽 상위 5개 페이지 그룹의 LCP P75 < 2.5s 달성률 80% → 95%" — Good 임계값 통과율을 KPI로. (b) "INP P75 < 200ms 비율 60% → 80%". (c) "CLS P75 < 0.1 비율 90% → 99%". (d) 사업 정렬: "Performance 개선이 전환율에 미친 기여 +X%"를 분석/문서화. (e) Lab CI는 회귀 방지용으로 별도 운영(임계값 절대값보다 "회귀 방지" 게이트). 이렇게 하면 점수 사냥(score gaming) 함정에서 벗어나 사용자·비즈니스 임팩트로 정렬된다.

---

<div align="center">

**[⬅️ 이전: 서드파티](./05-third-party.md)** | **[다음: Chapter 6 — HTTP 캐싱 ➡️](../caching-network/01-http-caching.md)**

</div>
