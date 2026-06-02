# Lighthouse Deep Dive — 점수 계산, throttling, CI 회귀 방지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Lighthouse Performance 점수 95점은 어떻게 산출되며 단일 메트릭 변화가 점수에 얼마나 기여하는가?
- "TBT 30% 가중치"가 의미하는 것은 무엇인가 — 단순 평균이 아닌 log-normal CDF의 역할은?
- simulated throttling과 devtools throttling은 같은 페이지에서 왜 다른 결과를 주는가?
- Opportunities와 Diagnostics는 어떻게 다른가, 어느 쪽을 먼저 고쳐야 하는가?
- Lighthouse CI를 PR에 통합해 회귀를 막는 assertion 작성법은?

---

## 🔍 왜 이게 존재하는가

### 문제: 메트릭이 6개인데 한 줄로 "성능이 좋아졌나"를 답해야 한다

```
원시 메트릭:
  FCP   2.1s
  LCP   3.8s
  TBT   240ms
  CLS   0.12
  SI    4.2s
  TTI   5.4s

PM 질문: "이번 배포로 성능이 좋아졌어?"
개발자: "FCP는 200ms 빨라졌고, LCP는 50ms 느려졌고, TBT는 30ms 좋아졌고, CLS는 0.02..."
PM: ".......점수 하나로 말해."

→ Lighthouse Performance Score(0~100): 6개 메트릭을 단일 숫자로 환산
→ 트레이드오프: 단순한 한 숫자라 의사소통은 쉽지만 디테일 손실
```

### Performance Score의 목적과 한계

```
목적:
  - 비전문가에게 한 숫자로 의사소통
  - PR 회귀 자동 감지 (95 → 78 떨어졌으면 알람)
  - 사이트 간 거친 비교

한계:
  - 가중치는 Google이 정한 임의 값 (도메인마다 적절치 않을 수 있음)
  - 단일 환경(Moto G4 Slow 4G) 1회 측정
  - 사용자가 실제 경험한 분포가 아님
  - INP는 점수에 들어가지 않음 (Lab 측정 불가)
  - "점수 올리기"가 목적이 되면 잘못된 최적화로 빠짐
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "점수 80 → 90으로 올려라"가 KPI

```javascript
// ❌ 점수 자체가 KPI
//
// 점수 올리는 잘못된 방법:
//   1. 메인 페이지에서 무거운 컴포넌트를 lazy-load
//      → Lighthouse는 lazy-load된 것을 측정 안 함
//      → 점수 ↑, 실사용자 경험은 그대로 (또는 악화)
//
//   2. document.write로 페이지 외부에 컴포넌트 그리기
//      → DOM 비율이 줄어 점수 ↑
//      → 사용자에게는 그대로 보임
//
//   3. 측정 시점만 빠르게 만들기 (페이지 onload 후 onClick으로 진짜 로직 실행)
//      → 실 사용자는 그 onClick까지 기다림
//
// 점수를 올리는 것과 사용자를 빠르게 하는 것은 다름.
// KPI는 실사용자 CWV (CrUX p75)여야 한다.
```

### Before: simulated와 devtools throttling 결과를 같다고 본다

```javascript
// ❌ 두 모드를 혼용해 비교
//
// PR A 측정: simulated throttling, LCP 2.1s
// PR B 측정: devtools throttling,  LCP 3.4s
//
// "B가 더 느려졌네!" → 잘못된 결론
// throttling 방식이 달라 같은 사이트도 다른 LCP가 나옴
//
// simulated: Lantern 시뮬레이터로 계산 (안정적, 빠름)
// devtools:  실제 CDP throttle (현실적, 편차 큼)
// 두 방법은 절대 비교 불가, 추세만 같은 방법으로 추적
```

### Before: "Opportunities"의 절감값을 그대로 믿는다

```javascript
// ❌ Opportunities: "이미지 압축으로 1.2s 절감 가능"
//
// 표시된 1.2s는 추정치이며, 다음 가정이 깔려있다:
//   - 다른 모든 것은 동일
//   - 이미지 압축이 즉시 LCP에 반영됨
//
// 실제로는:
//   - LCP 이미지가 압축 대상이 아니면 LCP 변화 없음
//   - 다른 critical resource가 병목이면 그것이 LCP 결정
//   - 압축 비용(CPU)이 다른 곳에 부담을 줘 INP 악화 가능
//
// Opportunities는 hint이지 보장이 아님.
// 수정 후 반드시 재측정으로 검증.
```

---

## ✨ 올바른 이해와 사용

### After: Lighthouse 점수 가중치 (v10+, 모바일 기준)

```
메트릭          가중치    의미
─────────────────────────────────────────────────
FCP             10%      첫 콘텐츠 paint
SI              10%      Speed Index (시각 진행률)
LCP             25%      최대 콘텐츠 paint
TBT             30%      메인 스레드 차단 시간
CLS             25%      누적 레이아웃 이동

합계            100%

데스크톱:
  FCP 10% / SI 10% / LCP 25% / TBT 30% / CLS 25%  (동일)

(주의: TTI는 v10+에서 점수에 포함되지 않음)
```

### After: 메트릭 값 → 점수 변환 (log-normal CDF)

```
점수 계산 공식 (메트릭 1개):
  1. 메트릭 값(예: LCP 3.2s)을 log-normal CDF에 입력
  2. CDF가 0~1 사이 값 반환
  3. × 100 → 0~100 점수

LCP 기준 (모바일, v10):
  median (50점) = 4000ms
  p10  (90점) = 2500ms
  → 2500ms 이하면 90+, 4000ms면 50, 6000ms면 ~25

log-normal CDF의 특성:
  - 임계 근처에서 점수가 가파르게 변함
  - 매우 빠른 값(1000ms)에서 더 빠르게 해도 점수 증가 미미
  - 매우 느린 값(8000ms)에서 조금 빨라져도 점수 증가 작음
  - 중간(2000~4000ms)에서 큰 변화

전체 점수 = Σ (메트릭 점수 × 가중치)
```

### After: simulated vs devtools throttling

```
simulated throttling (기본):
  1회 실제 측정 (빠른 환경) → Lantern 시뮬레이터에 입력
  → "이 데이터를 Slow 4G + 4x CPU에서 다시 계산하면" 시뮬레이션
  장점: 빠름(<10s), 안정적(편차 적음)
  단점: 시뮬레이션과 실제 차이 있음, dynamic 동작 부정확

devtools throttling:
  Chrome DevTools Protocol로 실제 throttle 후 측정
  → 실제 네트워크/CPU에 throttle 적용
  장점: 현실적
  단점: 느림(30s+), 편차 큼(±20%), CI에서 불안정

profile (구 provided):
  throttle 안 함 (현재 환경 그대로)
  로컬 진단용

CI 권장: simulated + medianRun 3회 이상
```

### After: Opportunities vs Diagnostics

```
Opportunities (기회):
  자동 추정 가능한 "이걸 고치면 N초 절감" 항목
  예: Properly size images (절감 1.2s)
      Eliminate render-blocking resources (절감 0.6s)
      Preload key requests (절감 0.4s)
  → 절감값 큰 순으로 정렬됨
  → 실제 절감은 다를 수 있음(추정치)

Diagnostics (진단):
  정보 항목, 절감 추정 없음
  예: Avoid enormous network payloads
      Minimize main-thread work
      Avoid an excessive DOM size
  → 정성적 가이드
  → Opportunities로 막힌 후 후속 진단

우선순위:
  1. Failed 메트릭 (Red) → 가장 가중치 큰 메트릭부터
  2. Opportunities 절감 큰 항목
  3. Diagnostics는 보조
```

---

## 🔬 내부 동작 원리

### 1. Lighthouse 실행 흐름

```javascript
// Lighthouse는 두 단계로 동작
//
// [1] Gather: 데이터 수집
//   - Chrome 실행, CDP로 페이지 로드
//   - 네트워크 모든 request/response 기록
//   - JS execution profile (Sampling Profiler)
//   - DOM 스냅샷, 콘솔 로그, console error
//   - 결과 → artifacts (raw data)
//
// [2] Audit: 분석/점수화
//   - artifacts를 각 audit 모듈에 입력
//   - audit별 score(0~1) + details 산출
//   - 카테고리(Performance/Accessibility 등)별 점수 계산

// CLI로 실행
import lighthouse from 'lighthouse';
import * as chromeLauncher from 'chrome-launcher';

const chrome = await chromeLauncher.launch({ chromeFlags: ['--headless'] });
const options = {
  logLevel: 'info',
  output: 'json',
  onlyCategories: ['performance'],
  port: chrome.port,
  // throttlingMethod: 'simulated' (기본) | 'devtools' | 'provided'
  // formFactor: 'mobile' (기본) | 'desktop'
};
const runnerResult = await lighthouse('https://example.com', options);
await chrome.kill();

console.log('Performance score:', runnerResult.lhr.categories.performance.score * 100);
console.log('LCP:', runnerResult.lhr.audits['largest-contentful-paint'].numericValue);
```

### 2. Lantern Simulator — simulated throttling 내부

```javascript
// Lantern은 그래프 기반 시뮬레이터
//
// 동작:
//   1. 실제 측정에서 수집한 dependency graph 구성
//      - NetworkNode (HTTP request)
//      - CPUNode (JS execution task)
//      - 노드 간 의존성: A 끝나야 B 시작 가능
//
//   2. 각 노드의 "throttled duration" 계산
//      NetworkNode: payload_size / throttled_bandwidth + RTT
//      CPUNode: original_duration × cpu_slowdown_multiplier
//      예: 100ms CPU task × 4x throttle = 400ms
//
//   3. 그래프를 시뮬레이션 실행
//      각 노드의 시작/종료 시점 계산
//      "이 환경에서 LCP는 언제 발생하는가" 답 산출

// throttling 설정 (default mobile)
const throttling = {
  rttMs: 150,                // network RTT 150ms (Slow 4G)
  throughputKbps: 1638.4,    // 1.6 Mbps
  cpuSlowdownMultiplier: 4,  // CPU 4배 느림
  requestLatencyMs: 150 * 3.75,
  downloadThroughputKbps: 1638.4 * 0.9,
  uploadThroughputKbps: 750 * 0.9,
};

// Lantern은 lighthouse 내부 패키지
// node_modules/lighthouse/core/lib/lantern/
```

### 3. 점수 계산 함수

```javascript
// lighthouse/core/audits/audit.js — 점수 계산
import { Audit } from 'lighthouse';

// LCP 점수 계산 예시
class LcpAudit extends Audit {
  static defaultOptions = {
    // 모바일 기준
    mobile: {
      scoring: {
        p10: 2500,    // 90점에 해당하는 LCP (ms)
        median: 4000  // 50점에 해당하는 LCP
      }
    },
    desktop: {
      scoring: { p10: 1200, median: 2400 }
    }
  };

  static audit(artifacts, context) {
    const lcpValue = artifacts.LargestContentfulPaint;
    const { p10, median } = this.defaultOptions[context.formFactor].scoring;

    // log-normal CDF로 점수 계산
    const score = Audit.computeLogNormalScore({ p10, median }, lcpValue);
    // score ∈ [0, 1]

    return {
      score,
      numericValue: lcpValue,
      displayValue: `${(lcpValue / 1000).toFixed(1)} s`
    };
  }
}

// 카테고리 점수 = Σ (audit.score × weight) / Σ weights
// performance.score = (fcpScore*10 + lcpScore*25 + tbtScore*30 + clsScore*25 + siScore*10) / 100
```

### 4. log-normal CDF의 특성

```javascript
// computeLogNormalScore 동작
function computeLogNormalScore({ p10, median }, value) {
  // log-normal 분포의 두 점(p10, median)으로 분포 정의
  // value가 분포의 어디에 위치하는가 → 1 - CDF
  // value <= p10 → score >= 0.9
  // value == median → score = 0.5
  // value >= 5x median → score ≈ 0

  // 핵심 효과: 임계 근처에서 가파르게 변함
  // LCP 2500 → 0.90
  // LCP 2800 → 0.84
  // LCP 3500 → 0.62
  // LCP 4000 → 0.50
  // LCP 5000 → 0.30
  // LCP 6000 → 0.18
  // → 4000ms 근처에서 가장 가파름

  // 의미: median 근처에 있으면 작은 개선으로 큰 점수 증가
  //       이미 빠르면(<p10) 더 빨라져도 점수 변화 작음
}
```

### 5. CI 통합 — Lighthouse CI

```yaml
# .github/workflows/lighthouse-ci.yml
name: Lighthouse CI
on: [pull_request]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci && npm run build
      - run: npm install -g @lhci/cli
      - run: lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

```javascript
// lighthouserc.cjs
module.exports = {
  ci: {
    collect: {
      url: ['http://localhost:3000/', 'http://localhost:3000/product/123'],
      numberOfRuns: 5,                       // 5회 측정 → median 사용
      settings: {
        preset: 'desktop',                    // or 'perf' (mobile default)
        throttlingMethod: 'simulated',
      },
      startServerCommand: 'npm run start',
    },
    assert: {
      preset: 'lighthouse:no-pwa',
      assertions: {
        // categories
        'categories:performance': ['error', { minScore: 0.9 }],
        'categories:accessibility': ['warn', { minScore: 0.95 }],

        // metrics (절대 임계)
        'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
        'cumulative-layout-shift': ['error', { maxNumericValue: 0.1 }],
        'total-blocking-time': ['error', { maxNumericValue: 200 }],
        'first-contentful-paint': ['warn', { maxNumericValue: 1800 }],

        // audits
        'uses-responsive-images': 'warn',
        'unused-javascript': ['warn', { maxLength: 5 }],
      },
    },
    upload: {
      target: 'temporary-public-storage',    // 또는 자체 LHCI 서버
    },
  },
};
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 페이지를 3가지 throttling으로 측정

```bash
# simulated (기본, CI 권장)
npx lighthouse https://example.com \
  --throttling-method=simulated \
  --output=json --output-path=./sim.json

# devtools (현실적, 편차 큼)
npx lighthouse https://example.com \
  --throttling-method=devtools \
  --output=json --output-path=./dev.json

# provided (throttle 없음)
npx lighthouse https://example.com \
  --throttling-method=provided \
  --output=json --output-path=./prov.json
```

```javascript
// 결과 비교 스크립트
import fs from 'node:fs';
const files = ['sim', 'dev', 'prov'];
files.forEach(f => {
  const r = JSON.parse(fs.readFileSync(`./${f}.json`));
  console.log(f, {
    score: r.categories.performance.score * 100,
    LCP: r.audits['largest-contentful-paint'].numericValue,
    TBT: r.audits['total-blocking-time'].numericValue,
    CLS: r.audits['cumulative-layout-shift'].numericValue,
  });
});
// 예시 출력:
// sim  { score: 78, LCP: 2840, TBT: 320, CLS: 0.05 }
// dev  { score: 65, LCP: 3920, TBT: 510, CLS: 0.05 }
// prov { score: 99, LCP:  890, TBT:  40, CLS: 0.05 }
```

### 실험 2: LCP 1초 개선이 점수에 얼마나 기여하는가

```javascript
// computeLogNormalScore 직접 호출
import { Util } from 'lighthouse/core/util-commonjs.js';
// 또는 수동 구현 (간단 버전)

function lcpScore(lcpMs) {
  // p10=2500, median=4000 기준
  const p10 = 2500, median = 4000;
  const m = Math.log(median);
  // log-normal: 두 점으로 sigma 추정
  const s = (Math.log(p10) - m) / Math.SQRT2 / -1.2816; // approximate
  const z = (Math.log(lcpMs) - m) / (s * Math.SQRT2);
  // 1 - CDF(z)
  const erf = (x) => {
    const t = 1 / (1 + 0.3275911 * Math.abs(x));
    const y = 1 - (((((1.061405429 * t - 1.453152027) * t)
      + 1.421413741) * t - 0.284496736) * t + 0.254829592) * t * Math.exp(-x*x);
    return x >= 0 ? y : -y;
  };
  return Math.max(0, Math.min(1, 0.5 * (1 - erf(z))));
}

[1500, 2000, 2500, 3000, 3500, 4000, 5000, 6000].forEach(v => {
  console.log(`LCP ${v}ms → score ${(lcpScore(v) * 100).toFixed(0)}`);
});
// LCP 1500ms → score 98
// LCP 2000ms → score 95
// LCP 2500ms → score 90
// LCP 3000ms → score 78
// LCP 3500ms → score 64
// LCP 4000ms → score 50
// LCP 5000ms → score 30
// LCP 6000ms → score 18

// 결론: 3000→2000 (1초 개선) → 17점
//      5000→4000 (1초 개선) → 20점
//      2000→1000 (1초 개선) → ~5점 (이미 빨라서 효과 작음)
```

### 실험 3: Lighthouse CI 회귀 감지

```javascript
// Before: 점수 92
// 새 PR에서 분석 스크립트 추가 → TBT 200ms → 500ms 증가

// lhci autorun 실행 → assertion failure
// assertion: 'total-blocking-time': ['error', { maxNumericValue: 300 }]
//
// 출력:
// X Failure for assertion total-blocking-time.maxNumericValue
//   Expected: < 300, Actual: 510
//   URL: http://localhost:3000/
//   Average across 5 runs (median: 510)
//
// → PR가 CI에서 fail → 머지 차단
// → 개발자가 long task 분석 → 분석 스크립트 facade화 → 다시 측정
```

---

## 📊 before/after 정량 비교

### Case: 메인 페이지 점수 개선

```
초기:
  Performance Score: 64
  FCP  2.4s   → score 70 (× 10% = 7.0)
  SI   5.1s   → score 55 (× 10% = 5.5)
  LCP  3.8s   → score 55 (× 25% = 13.8)
  TBT  580ms  → score 38 (× 30% = 11.4)
  CLS  0.08   → score 92 (× 25% = 23.0)
  ─────────────────────────────────────
  합계                            60.7 ≈ 61 (반올림 64)

진단:
  - TBT 가중치 30%인데 38점만 받음 → 가장 큰 손실
  - LCP 25% × 55점 = 13.8 → 두 번째 손실
  → 우선순위: TBT > LCP

수정:
  - long task 분할(scheduler.yield) → TBT 580 → 180ms
  - LCP 이미지 preload + AVIF → LCP 3.8 → 2.1s

수정 후:
  Performance Score: 92
  FCP  1.8s   → score 87 (× 10% = 8.7)
  SI   3.2s   → score 80 (× 10% = 8.0)
  LCP  2.1s   → score 93 (× 25% = 23.3)
  TBT  180ms  → score 90 (× 30% = 27.0)
  CLS  0.06   → score 95 (× 25% = 23.8)
  ─────────────────────────────────────
  합계                            90.8 ≈ 91 (반올림 92)

개선: 28점 (64 → 92)
  TBT 개선이 점수 16점 기여
  LCP 개선이 점수 10점 기여
```

---

## 🤔 트레이드오프

```
Lighthouse 점수를 KPI로 사용:
  ✅ 한 숫자로 의사소통 쉬움
  ✅ CI 회귀 감지 명확
  ❌ 점수가 목적이 되면 잘못된 최적화 (Goodhart's Law)
  ❌ 실사용자 경험과 괴리
  → 점수는 보조 지표, 진짜 KPI는 Field CWV

simulated throttling:
  ✅ 빠름, 안정적, CI 적합
  ❌ 시뮬레이션 한계 (dynamic 동작 부정확)

devtools throttling:
  ✅ 현실적
  ❌ 편차 큼, CI에서 false positive 빈발
  → 주 1회 등 보완 측정용

mobile preset:
  ✅ 대부분 사용자가 모바일이라 적합
  ❌ B2B/데스크톱 위주 사이트에는 부적합
  → form factor를 사용자 분포에 맞춰 선택

특정 페이지만 측정:
  ✅ 핵심 페이지 회귀 막음
  ❌ 다른 페이지 회귀 놓침
  → 주요 페이지 5~10개 정기 측정
```

---

## 📌 핵심 정리

```
Performance Score 가중치 (v10+)
  FCP 10% / SI 10% / LCP 25% / TBT 30% / CLS 25%
  (INP는 점수에 없음 - Lab 측정 불가)

점수 계산
  메트릭 값 → log-normal CDF → 0~1 → × 100
  median 근처에서 가장 가파르게 변함
  → 이미 빠른 사이트 추가 개선은 점수 변화 작음
  → 중간 사이트 개선이 점수 임팩트 큼

throttling 모드
  simulated: Lantern 시뮬레이터, 빠르고 안정적, CI 권장
  devtools:  실제 CDP throttle, 현실적이나 편차 큼
  provided:  throttle 없음, 로컬 진단용

Opportunities vs Diagnostics
  Opportunities: 추정 절감값 있음, 우선 처리
  Diagnostics:  정성적 가이드, 보조

Lighthouse CI
  lhci autorun + lighthouserc.cjs
  assertions로 score/metric 임계 강제
  numberOfRuns 3~5 → median 사용 (편차 완화)
  PR마다 회귀 감지 + GitHub status check
```

---

## 🤔 생각해볼 문제

**Q1.** Performance Score 92인데 LCP는 4.8s다. 어떻게 이게 가능한가? 점수가 잘못된 것인가?

**Q2.** Lighthouse 점수를 90 이상 유지하는 데 가장 ROI가 큰 메트릭은 무엇이며, 그 이유는?

**Q3.** Lighthouse CI에서 `total-blocking-time: ['error', { maxNumericValue: 300 }]` 임계를 설정했는데 매 PR마다 false positive로 실패한다. 어떻게 안정화할 수 있는가?

> 💡 **해설**
>
> **Q1.** 점수는 잘못되지 않았고, 다른 메트릭들이 매우 좋으면 LCP가 나빠도 점수가 높게 나올 수 있다. 예: FCP 1.0s(99점), SI 2.0s(95점), TBT 50ms(99점), CLS 0(100점), LCP 4.8s(35점). 가중평균: 99×0.1 + 95×0.1 + 35×0.25 + 99×0.3 + 100×0.25 = 9.9 + 9.5 + 8.75 + 29.7 + 25 = 82.85 → 약 83점. 92점이 나오려면 LCP가 좀 더 나아야 한다. 그러나 핵심은 "점수는 가중평균이라 단일 메트릭 fail을 가린다"이다. 점수만 보면 LCP 문제를 놓친다. 항상 score + 각 메트릭 절대값을 함께 본다. CWV는 "모든 메트릭이 통과(LCP<2.5, CLS<0.1, INP<200)" 기준이라 점수와 별개로 평가된다.
>
> **Q2.** TBT가 30%로 가장 가중치가 크고, log-normal CDF상 median(600ms) 근처에서 변화가 가파르다. TBT 600→300ms 개선 시 점수가 약 25점 증가하지만, LCP 4000→2500ms 개선 시 약 35점이지만 LCP는 critical path 의존성이 많아 개선 비용이 큼. ROI 관점: TBT는 long task 분할/3rd party 지연/scheduler.yield 등 비교적 적은 코드 변경으로 큰 효과. LCP는 인프라(CDN), 이미지 최적화 등 광범위한 작업 필요. 또한 TBT는 INP의 proxy(완벽하진 않지만 상관관계)라 INP 개선에도 도움이 된다. 따라서 일반적으로 "TBT 개선이 가장 ROI 높다 — 코드 변경량 대비 점수 + 실사용자 효과(INP)가 모두 큼"이다. 단, 도메인별로 다르므로 자기 사이트의 메트릭 분포를 먼저 본 후 가장 점수 손실이 큰 메트릭을 선정.
>
> **Q3.** false positive 원인은 측정 편차다. 안정화 방법: (1) `numberOfRuns: 5~9`로 늘리고 median 사용. (2) `throttlingMethod: 'simulated'`로 고정 (devtools면 편차 커짐). (3) CI 머신 자체의 노이즈(다른 process)가 영향 → 가능하면 dedicated runner 또는 노이즈 적은 GitHub-hosted runner의 일관된 시점 사용. (4) 임계를 ±10~20% 여유 두기 — TBT 300 대신 360. (5) `assertions`를 `minScore`처럼 점수 기반으로 바꾸기(개별 메트릭보다 평균이 안정적). (6) baseline 비교: `lhci diff`로 PR vs main 차이를 비교해 절대값이 아닌 회귀량만 체크. (7) flaky test는 retry: GitHub Actions의 `continue-on-error` + 재시도 step. 근본적으로는 CI는 "큰 회귀만 잡는다"는 철학이 맞고, 미세한 변동은 Field RUM이 잡는다.

---

<div align="center">

**[⬅️ Lab vs Field](./01-lab-vs-field.md)** | **[Performance API ➡️](./03-performance-api.md)**

</div>
