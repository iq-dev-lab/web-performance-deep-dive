# 보조 지표 — TTFB·FCP·TTI·TBT가 로딩 파이프라인 어디를 측정하나

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- TTFB·FCP·TTI·TBT·Speed Index는 각각 로딩 파이프라인의 *어느 단계*를 측정하는가?
- Lab 환경에서 INP를 측정할 수 없을 때 왜 TBT를 proxy로 쓰는가? 둘의 상관관계는 얼마나 강한가?
- TTI(Time to Interactive)가 비공식 deprecated된 이유는? INP가 어떻게 TTI를 흡수하는가?
- Speed Index가 "시각적 진행률"을 측정하는 알고리즘은 어떻게 작동하는가?
- TTFB를 200ms 미만으로 유지해야 LCP 2.5s가 현실적인 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: Core Web Vitals만으로는 회귀 원인을 못 찾는다

```
시나리오: LCP가 갑자기 2.1s → 3.4s로 악화
  CWV 대시보드: LCP 등급 Good → NI
  팀: "원인이 뭐지?"

만약 보조 지표가 없다면:
  - 서버 응답이 느려진 건지?
  - 이미지 자체가 커진 건지?
  - JS 파싱이 늦어진 건지?
  - 메인 스레드 블로킹 때문인지?
  → 알 수 없음 → 모든 가능성 다 조사

보조 지표가 있으면:

  TTFB (Time to First Byte)
    280ms → 920ms  ← 서버 응답이 원인

  FCP (First Contentful Paint)
    1.2s → 1.8s    ← TTFB 영향이 그대로 전파

  TBT (Total Blocking Time)
    220ms → 240ms  ← 메인 스레드는 거의 변화 없음

  → 원인 = 서버 응답 (DB 쿼리? 캐시 미스?)
  → 1분 만에 진단 완료
```

Core Web Vitals는 "사용자 경험의 점수표"이고, 보조 지표는 **"점수표가 나빠진 이유를 찾는 진단 도구"**입니다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "FCP가 좋으면 사용자가 빠르다고 느낀다"

```javascript
// ❌ 잘못된 이해
// FCP p75 = 1.1s → "사용자에게 빠르게 보임"

// 실제:
// FCP = 첫 번째 contentful element가 paint된 시점
//      (텍스트, 이미지, SVG, 캔버스 등 어떤 것이든 첫 번째)
//
// 흔한 함정: spinner나 작은 헤더가 먼저 그려져서 FCP는 빠른데,
//           실제 메인 콘텐츠(LCP)는 한참 뒤에 나타남
//
// 예시:
// 0.6s  로딩 spinner 표시         ← FCP! (Good)
// 1.0s  헤더 + 네비 표시
// 4.2s  메인 콘텐츠 (히어로 이미지)  ← LCP (Poor)
//
// FCP만 보면 "빠른 사이트", LCP를 보면 "느린 사이트"
// → FCP는 "뭐라도 보이기 시작한 시점", 완성도 아님
```

### Before: "TTI가 낮으면 페이지 인터랙티브하다"

```javascript
// ❌ TTI 시대의 오해
// TTI = "페이지가 사용자 입력에 안정적으로 반응 가능한 시점"

// TTI의 문제:
// 1. 정의 모호:
//    "5초 연속 long task 없음 + 네트워크 idle"
//    → 정확히 무엇이 "interactive"인지 측정 어려움
//
// 2. variance 큼:
//    위 조건은 한 번이라도 깨지면 TTI가 뒤로 밀림
//    네트워크 작은 변동에 매우 민감
//
// 3. Field 측정 부정확:
//    RUM에서 TTI를 신뢰성 있게 측정하기 어려움
//    (long task 추적 + network idle 동시 추적 필요)
//
// 4. 실제 사용자 인터랙션 반영 못 함:
//    "TTI가 도래해도" 실제 인터랙션이 느릴 수 있음
//    INP가 등장하면서 TTI의 역할이 모호해짐

// 현재 권장:
// - Lab: TBT 사용 (TTI 대신)
// - Field: INP 사용 (TTI 대신)
```

### Before: "TBT가 낮으면 INP도 낮다"

```
❌ "TBT < 200ms이면 INP < 200ms 보장"

실제 상관관계 (Chrome 팀 발표):
  TBT와 INP 상관계수 ≈ 0.6 ~ 0.7
  → 강한 상관이지만 1:1 매핑 아님

차이의 이유:
  TBT: "페이지 로드 중" 메인 스레드 블로킹 합계
  INP: "페이지 생애 전체" 인터랙션 latency worst

  → 로드 중에는 메인 스레드 한가했지만,
     사용자 클릭 시 무거운 핸들러 실행 → INP 나쁨, TBT 좋음

  → 로드 중에 long task 많아 TBT 나쁨이지만,
     사용자가 그 이후 인터랙션 → INP 좋음, TBT 나쁨

권장:
  TBT를 INP의 "신호"로 사용 (TBT 악화 = INP 악화 가능성 큼)
  단, "TBT 통과 = INP 통과"는 아님
```

---

## ✨ 올바른 이해와 사용

### After: 로딩 파이프라인 단계별 지표 매핑

```
시간축 →

[0ms] 사용자 URL 입력
  ↓ DNS, TCP, TLS, HTTP request
[T1] 서버 응답 첫 바이트 도착
  │ ── TTFB (Time to First Byte) ─────────────
  ↓ HTML 파싱 시작
[T2] 첫 paint (보통 배경색)
  │ ── FP (First Paint) — 비공식 지표
  ↓ 콘텐츠 첫 그리기
[T3] 첫 contentful element paint
  │ ── FCP (First Contentful Paint) ──────────
  ↓ 더 큰 콘텐츠 그리기 (이미지, 텍스트 블록)
[T4] 가장 큰 contentful element paint
  │ ── LCP (Largest Contentful Paint) ────────
  ↓ JS 실행, 리소스 로드 계속
[T5] 메인 스레드 안정화 (long task 없음 + network idle)
  │ ── TTI (Time to Interactive) — deprecated
  │
  │ 그 사이 50ms 초과 long task 합계
  │ ── TBT (Total Blocking Time) ─────────────
  ↓
[ANY] 사용자 인터랙션 발생
  │ ── INP (Interaction to Next Paint) ───────
  ↓ 다음 paint 완료

전체 시각적 진행:
  │ ── Speed Index ──────────────────────────
  │  (각 시점의 "시각적 완성도"를 적분)


각 지표의 역할:
  TTFB: 백엔드/네트워크 진단
  FCP : 렌더 차단 리소스 진단 (CSS, 폰트, 동기 JS)
  LCP : 가장 큰 콘텐츠 로드 진단 (이미지, 폰트)
  TBT : 메인 스레드 블로킹 진단 (JS 파싱·실행)
  INP : 실제 인터랙션 반응성 진단
  CLS : 시각 안정성 진단
  Speed Index: 종합 시각 진행률
```

---

## 🔬 내부 동작 원리

### 1. TTFB — 첫 바이트까지의 분해

```
TTFB 구성 (PerformanceNavigationTiming 기준):

  TTFB = responseStart - startTime
       = (redirectTime)
       + (DNS lookup)
       + (TCP handshake)
       + (TLS negotiation)
       + (request 전송)
       + (서버 처리 시간)
       + (응답 시작 ~ 첫 바이트 수신)
```

```javascript
// TTFB 분해 측정
const nav = performance.getEntriesByType('navigation')[0];

const breakdown = {
  redirect:    nav.redirectEnd - nav.redirectStart,
  dns:         nav.domainLookupEnd - nav.domainLookupStart,
  tcp:         nav.connectEnd - nav.connectStart,
  tls:         nav.connectEnd - nav.secureConnectionStart, // -1이면 HTTP
  request:     nav.responseStart - nav.requestStart,       // 서버 처리 + 첫 바이트
  ttfb_total:  nav.responseStart,
};

console.table(breakdown);

// 진단 가이드:
// dns 높음     → DNS prefetch, 도메인 통합
// tcp/tls 높음 → HTTP/2 keep-alive, 0-RTT TLS, 도메인 통합
// request 높음 → 서버 응답 자체 (DB, 캐시, 백엔드 로직)
```

```
TTFB 권장 임계값:
  Good: ≤ 800ms
  NI:   ≤ 1800ms
  Poor: > 1800ms

LCP 2.5s 목표와의 관계:
  LCP = TTFB + 리소스 로드 + 렌더링
  TTFB 800ms를 쓰면 나머지 1700ms로 LCP 2.5s 달성해야 함
  → 현실적으로 TTFB는 200~400ms 권장 (특히 모바일)
```

### 2. FCP — 무엇이 "contentful"인가

```
FCP에 카운트되는 paint:
  ✅ 텍스트 (block-level, inline, ::before/::after content)
  ✅ <img>
  ✅ <svg> (root element, 단 빈 <svg>는 제외)
  ✅ <canvas> (그려진 내용 있어야 함)
  ✅ 비-흰색 배경 (단, 명시적 배경색 변경만)

FCP에 카운트되지 않는 paint:
  ❌ 흰 배경 (기본)
  ❌ 빈 div, 빈 박스
  ❌ opacity: 0 또는 visibility: hidden 요소
  ❌ iframe 내부 content (iframe 자체는 부모 FCP에 영향)

대표 안티패턴:
  로딩 spinner를 첫 번째 paint로 의도적으로 띄우기
  → FCP는 빠르게 보고됨
  → 사용자 인지로는 "spinner = 아직 로딩 중" → 실제 만족 없음
  → CWV에는 FCP가 들어가지 않지만, 진단에서 오해 유발
```

### 3. TBT — Lab 환경의 INP 대용

```
TBT 계산:
  FCP 이후부터 TTI 시점까지
  모든 long task(50ms 초과)의 "초과분" 합산

  task duration = 80ms → 30ms 가산 (50ms 초과분)
  task duration = 150ms → 100ms 가산
  task duration = 30ms → 0ms 가산 (long task 아님)

예시:
  FCP 1.0s
  task 1: 1.2s, 70ms duration → +20ms
  task 2: 1.5s, 120ms duration → +70ms
  task 3: 2.1s, 80ms duration → +30ms
  task 4: 3.0s, 200ms duration → +150ms
  TTI 3.5s
  TBT = 20 + 70 + 30 + 150 = 270ms

TBT 임계값:
  Good: ≤ 200ms
  NI:   ≤ 600ms
  Poor: > 600ms

INP와의 상관:
  TBT 높음 → 페이지 로드 중 메인 스레드 자주 블로킹
            → 같은 시점 사용자 인터랙션 시 input delay 큼
            → INP 악화 가능성 큼
  단, 페이지 로드 후 인터랙션의 핸들러 실행 시간은 별개
  → TBT만 보면 핸들러 무거움은 못 잡음
```

### 4. TTI — 왜 deprecated 되었나

```
TTI 정의:
  FCP 이후
  + 5초 연속 long task 없음
  + 5초 연속 network idle (in-flight request ≤ 2)
  + 위 조건이 만족된 윈도우의 시작점

TTI의 문제점:

[1] "interactive"의 모호한 정의
    "사용자 입력에 안정적 반응 가능" → 측정 가능한가?
    long task 없음 ≠ 인터랙션 빠름

[2] variance 극단적
    5초 안에 long task 한 번이라도 발생 → TTI 뒤로 밀림
    네트워크 작은 변동에 매우 민감
    같은 페이지 두 번 측정 시 2~3초 차이 흔함

[3] Field 측정의 어려움
    long task + network 동시 추적 필요
    브라우저별 구현 차이
    RUM에서 신뢰성 있게 측정 어려움

[4] 사용자 경험과 약한 연결
    TTI가 도래해도 실제 인터랙션 시 핸들러가 무거우면 느림
    INP가 이를 직접 측정 → TTI의 존재 의의 약화

현재 상태:
  Lighthouse 10에서 TTI 가중치 제거 (점수 산출에서 빠짐)
  하지만 보고는 유지 (legacy 분석용)
  공식 deprecated는 아니지만 비공식적으로 INP/TBT로 대체됨
```

### 5. Speed Index — 시각적 진행률의 적분

```
Speed Index 알고리즘:

[1] 페이지 로드 중 매 100ms마다 스크린샷 캡처
[2] 각 스크린샷의 "시각적 완성도" 계산
    = 최종 페이지와 비교한 시각적 유사도 (0~100%)
    히스토그램 차이 또는 SSIM 등으로 계산
[3] 시간 vs 완성도 그래프를 적분
[4] (총 시간) - (적분 면적) = Speed Index

직관적 의미:
  "시각적으로 완성된 상태에 평균적으로 얼마나 빨리 도달했나"
  낮을수록 좋음 (빠를수록 작음)

예시:
  사이트 A: 0.5s에 80% 완성 → 2.0s에 100%
            적분 면적 큼 → Speed Index 작음 → 빠름

  사이트 B: 0.5s에 20% 완성 → 1.5s에 100%
            적분 면적 작음 → Speed Index 큼 → 느림

  → 최종 완성 시점은 B가 빠르지만,
    "시각적으로 빠르게 채워지는 느낌"은 A가 좋음
    → Speed Index가 이 차이를 포착

권장 임계값:
  Good: ≤ 3.4s
  NI:   ≤ 5.8s
  Poor: > 5.8s

Lab 전용:
  스크린샷 비교 필요 → Lighthouse, WebPageTest에서만 측정
  RUM에서 직접 측정 불가
```

### 6. 보조 지표 측정 코드

```javascript
// 모든 보조 지표 한 번에 측정 (web-vitals + Navigation API)

import { onTTFB, onFCP, onLCP, onINP, onCLS } from 'web-vitals';

// Core Web Vitals + 보조 지표 (TTFB, FCP)
onTTFB(metric => report('TTFB', metric));
onFCP(metric => report('FCP', metric));
onLCP(metric => report('LCP', metric));
onINP(metric => report('INP', metric));
onCLS(metric => report('CLS', metric));

// TBT는 Field에서 직접 측정 가능 (long task 합산)
let tbt = 0;
let fcpTime = 0;

new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    if (entry.name === 'first-contentful-paint') {
      fcpTime = entry.startTime;
    }
  }
}).observe({ type: 'paint', buffered: true });

new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    if (entry.startTime < fcpTime) continue; // FCP 이전 무시
    if (entry.duration > 50) {
      tbt += entry.duration - 50;
    }
  }
}).observe({ type: 'longtask', buffered: true });

// 페이지 hidden 시 TBT 보고
addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    report('TBT', { value: tbt });
  }
});

function report(name, metric) {
  navigator.sendBeacon('/rum', JSON.stringify({
    metric: name,
    value: metric.value,
    rating: metric.rating,
    url: location.pathname,
  }));
}
```

---

## 💻 실험으로 확인하기

### 실험 1: 의도적 TTFB 증가 → LCP 영향 확인

```javascript
// 서버에서 응답을 1초 지연 시뮬레이션 (Service Worker)
self.addEventListener('fetch', (event) => {
  if (event.request.mode === 'navigate') {
    event.respondWith(
      new Promise(resolve =>
        setTimeout(() => resolve(fetch(event.request)), 1000)
      )
    );
  }
});

// 측정:
// TTFB +1s → FCP +1s (거의 그대로 전파) → LCP +1s
// → "TTFB 1s 추가하면 다른 지표가 모두 1s 밀린다"
// → TTFB가 전체 로딩의 lower bound
```

### 실험 2: long task 주입 → TBT/INP 동시 측정

```javascript
// 페이지 로드 직후 무거운 작업 주입
window.addEventListener('DOMContentLoaded', () => {
  // 300ms long task × 3개
  for (let i = 0; i < 3; i++) {
    setTimeout(() => {
      const start = performance.now();
      while (performance.now() - start < 300) {}
    }, i * 500);
  }
});

// 동시에 사용자가 그 사이 클릭하면:
// - TBT: (300-50) × 3 = 750ms (Poor)
// - INP: 클릭이 long task 동안 발생하면 input delay 큼 → 300~600ms (NI~Poor)

// 진단:
// TBT 높음 + INP 높음 → 메인 스레드 블로킹이 공통 원인
// TBT 낮음 + INP 높음 → 인터랙션 핸들러 자체가 무거움 (다른 원인)
```

### 실험 3: Speed Index 시각화 (WebPageTest)

```
WebPageTest 실행:
1. https://www.webpagetest.org 접속
2. URL 입력, location/browser 선택
3. "Start Test" 클릭
4. 결과의 "Filmstrip View" 확인

Filmstrip View:
  100ms 간격의 스크린샷 나열
  각 시점의 시각적 완성도 표시
  → Speed Index의 직관적 이해

비교 예시:
  사이트 A:
    0.5s [██████░░░░] 60%
    1.0s [████████░░] 80%
    1.5s [██████████] 100%
    → Speed Index ≈ 1100

  사이트 B:
    0.5s [██░░░░░░░░] 20%
    1.0s [███░░░░░░░] 30%
    1.5s [██████████] 100% (한 번에 채워짐)
    → Speed Index ≈ 1400 (B가 더 큼 = 더 느린 느낌)

  사이트 B는 LCP는 같지만 "시각적으로 늦게 채워지는 느낌"
```

---

## 📊 before/after 정량 비교

```
케이스: SSR React 사이트의 보조 지표 추적

[Before]
TTFB        950ms     서버 SSR 렌더링이 느림
FCP         1.8s      TTFB의 영향
LCP         3.6s      LCP 이미지는 빠르나 TTFB 누적
TBT         480ms     hydration 시 큰 JS 파싱
INP         320ms     초기 인터랙션 시 hydration 충돌
CLS         0.04      문제 없음
Speed Index 4.1s

진단:
  - TTFB가 lower bound → 서버 최적화 우선
  - TBT 높음 → JS 번들 크기 + hydration 비용

[After]
TTFB        220ms     CDN edge SSR 캐싱
FCP         0.7s
LCP         1.9s
TBT         180ms     라우트 splitting + selective hydration
INP         140ms
CLS         0.04
Speed Index 1.6s

작업 내용:
  - SSR 결과를 CDN edge에 캐싱 (TTFB)
  - 라우트별 코드 splitting (TBT)
  - React 18 selective hydration (INP)

CWV 결과:
  LCP/INP/CLS 모두 Good
  보조 지표가 회귀 감지의 조기 경보 역할
```

---

## 🤔 트레이드오프

```
TBT를 INP proxy로 사용:
  ✅ Lab에서 측정 가능 (Lighthouse CI)
  ✅ PR 단위 회귀 감지
  ✅ INP보다 deterministic (재현 가능)
  ❌ 인터랙션 핸들러 비용은 못 잡음
  ❌ 상관계수 0.6~0.7 → 100% 신뢰 불가

  권장: TBT를 Lab 게이트로 + INP를 Field SLA로


TTI 사용:
  ✅ Lighthouse 점수 산출에서 빠졌으나 여전히 보고됨
  ✅ "interactive 시점" 직관 제공
  ❌ variance 큼 → 회귀 감지에 부적합
  ❌ INP 등장으로 역할 모호

  권장: TTI는 사용하지 말고 TBT + INP로 대체


모든 지표 추적 vs 선택적 추적:

모든 지표 추적 (TTFB, FCP, LCP, INP, CLS, TBT, SI):
  ✅ 회귀 원인 정밀 분석
  ✅ 단계별 최적화 우선순위
  ❌ 대시보드 복잡
  ❌ 알림 피로 (false positive)

선택적 추적 (CWV + TTFB만):
  ✅ 단순, 신호 명확
  ❌ 진단 시 추가 측정 필요

권장:
  대시보드: CWV 3종 + TTFB (4개)
  PR 게이트: LCP, TBT, CLS, JS bundle size
  심층 진단 시: 보조 지표 모두 수집
```

---

## 📌 핵심 정리

```
보조 지표는 로딩 파이프라인 단계별 진단

  TTFB ─ 서버/네트워크
    Good: ≤ 800ms, 권장: ≤ 200~400ms
    LCP의 lower bound

  FCP ─ 첫 contentful paint
    Good: ≤ 1.8s
    렌더 차단 리소스 진단 (CSS, 폰트, 동기 JS)
    주의: spinner도 FCP에 포함 → "보이기 시작" ≠ "완성"

  TBT ─ Lab의 INP proxy
    Good: ≤ 200ms
    FCP~TTI 사이 long task(50ms 초과) 초과분 합산
    INP와 상관 0.6~0.7

  TTI ─ deprecated
    Lighthouse 10부터 점수 산출에서 제외
    INP/TBT로 대체 권장

  Speed Index ─ 시각적 진행률 적분
    Good: ≤ 3.4s
    Lab 전용 (WebPageTest, Lighthouse)
    "시각적으로 빠르게 채워지는 느낌"을 포착

각 지표가 잡는 영역
  TTFB 악화  → 서버, DB, 네트워크
  FCP 악화   → CSS/폰트/동기 JS 렌더 차단
  LCP 악화   → 큰 이미지/폰트 로드
  TBT 악화   → JS 파싱/실행, hydration
  INP 악화   → 인터랙션 핸들러, 메인 스레드 사용량
  CLS 악화   → 크기 미예약 요소, async 콘텐츠 삽입

진단 워크플로우
  Field RUM: CWV 회귀 감지
    → 보조 지표 확인 (TTFB, TBT 등으로 영역 좁히기)
    → Lab 도구 (Lighthouse, DevTools Performance)로 원인 파악
    → 수정 → PR Lab 게이트 통과 → Field 검증
```

---

## 🤔 생각해볼 문제

**Q1.** FCP는 좋은데(1.0s) LCP는 나쁜(4.5s) 페이지가 있다. 어떤 원인을 의심해야 하며, FCP와 LCP 사이의 "공백 시간 3.5s" 동안 무슨 일이 벌어지고 있는가?

**Q2.** Lighthouse에서 TBT는 150ms로 Good인데, Field RUM의 INP는 320ms로 NI다. 이 불일치를 어떻게 해석하고 어떤 최적화를 우선해야 하는가?

**Q3.** TTFB를 200ms에서 600ms로 의도적으로 증가시켰을 때, LCP·FCP·CLS·INP 중 어느 지표가 어떻게 변하는가? 변하지 않는 지표가 있다면 그 이유는?

> 💡 **해설**
>
> **Q1.** FCP는 첫 contentful element (헤더 텍스트, spinner, 작은 아이콘 등) 그리기 시점이고, LCP는 뷰포트의 가장 큰 contentful element 시점이다. 3.5s 공백은 "작은 콘텐츠는 빨리 보이는데 큰 콘텐츠가 늦게 도착"한다는 신호다. 의심할 원인: ① LCP 후보가 큰 이미지인데 lazy loading 또는 priority 낮음 → fetchpriority="high", preload 적용 ② LCP 이미지가 CSS 배경이라 CSS 파싱 후에야 요청됨 → `<img>`로 변경하거나 preload ③ LCP 요소가 폰트 의존 텍스트인데 font-display: block (FOIT) → font-display: swap + font preload ④ LCP가 hydration 후에야 렌더되는 React 컴포넌트 → SSR로 사전 렌더 ⑤ LCP 이미지 자체가 큼 → 압축, srcset, AVIF/WebP. 진단: web-vitals attribution으로 LCP 요소 + URL을 확인하고, Network 패널에서 그 리소스의 다운로드 시작·종료 시점을 본다.
>
> **Q2.** TBT는 "페이지 로드 중" 메인 스레드 블로킹, INP는 "페이지 생애 전체" 인터랙션 latency다. TBT 낮음 + INP 높음 = "로드는 매끄러우나 인터랙션 핸들러 자체가 무거움". 의심: ① 클릭 핸들러가 동기적으로 많은 작업 (상태 업데이트 + 큰 리스트 리렌더) ② 라우트 전환 시 큰 컴포넌트 lazy import + 동기 처리 ③ 이벤트 위임으로 핸들러 하나가 모든 클릭 처리 → 분기 로직 무거움 ④ 광고/분석 스크립트가 인터랙션 시 동기 실행. 우선 최적화: web-vitals attribution으로 INP가 발생한 element와 eventType, processingDuration 분리값 확인 → processingDuration이 크면 핸들러 분할(scheduler.yield, setTimeout, isInputPending), presentationDelay가 크면 렌더 비용(React 18 useTransition, virtual list) 최적화. TBT는 Lab 회귀 감지용으로 유지하되 INP가 진짜 SLA임을 인지.
>
> **Q3.** TTFB는 모든 후속 단계의 lower bound이므로 ① **LCP, FCP는 거의 그대로 +400ms** 증가한다(서버 첫 바이트가 늦으면 그 뒤 모든 paint가 미뤄짐). ② **CLS는 변하지 않는다** — CLS는 layout shift score의 합산이지 시간 지표가 아니다(다만 사용자가 더 오래 기다리면서 그 사이 발생하는 shift는 동일하게 합산됨). ③ **INP도 직접 변하지 않는다** — INP는 인터랙션 발생 시점의 메인 스레드 상태에 의존하지, 페이지 로드 시점과 무관(다만 사용자가 페이지 로드 중에 클릭하면 input delay가 커질 수 있어 간접 영향 가능). 정리: 시간 기반 paint 지표(LCP/FCP/TTI/Speed Index)는 TTFB에 누적되고, 인터랙션·시프트 지표(INP/CLS)는 직접 연결되지 않는다. 이것이 "TTFB를 먼저 잡아라"라는 가이드라인의 근거다 — 가장 많은 지표가 lower bound로 묶여 있기 때문이다.

---

<div align="center">

**[⬅️ 이전: Core Web Vitals](./02-core-web-vitals.md)** | **[인지 성능 — 체감 속도의 과학 ➡️](./04-perceived-performance.md)**

</div>
