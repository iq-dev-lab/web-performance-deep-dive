# WebPageTest — 필름스트립, Connection View, 스크립팅, API 통합

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Lighthouse만으로 부족하고 WebPageTest가 필요한 상황은 언제인가?
- 필름스트립과 Connection View가 LCP 진단에 어떻게 결정적인 정보를 주는가?
- WebPageTest의 우선순위(Priority)와 Initiator로 critical path를 어떻게 추적하는가?
- SPA의 라우트 전환을 어떻게 측정하는가 — multi-step 스크립팅 패턴은?
- WebPageTest API + CI를 통합해 PR마다 실측정 검증하는 방법은?

---

## 🔍 왜 이게 존재하는가

### 문제: Lighthouse는 점수를 주지만 "왜"를 깊이 알려주지 않는다

```
Lighthouse 출력:
  "Properly size images" - 1.2s 절감 가능
  "Eliminate render-blocking" - 0.6s 절감 가능
  → "어떤 이미지가, 왜, 어느 시점에 문제인지"는 보조 정보

WebPageTest 출력:
  필름스트립: 500ms마다 화면 캡처 → 시각적 진행 확인
  Waterfall: 모든 request의 timing + priority + initiator
  Connection View: 6개 connection의 사용 패턴
  Timeline: 메인 스레드 task 분포
  → "이 시점에 이 리소스가 시작 안 됐기 때문에 LCP가 늦었다"
     수준의 시간순 증거

용도 차이:
  Lighthouse:   "무엇이 문제인가" + 점수
  WebPageTest:  "왜 이 순서로 일어났는가" + 시각적 증거
```

### WebPageTest의 핵심 가치

```
1. 실제 디바이스 (Lab이지만 throttling을 emulator로만 안 함)
   - 데이터센터에 실제 Moto G4, iPhone 등 보유
   - 진짜 모바일 GPU/CPU의 동작
   - simulated과 실제의 차이를 검증 가능

2. 다양한 위치 (Geographic)
   - Dulles(US East), Frankfurt, Tokyo, Seoul, Sao Paulo 등
   - 한국 사용자 대상이면 Seoul 위치에서 측정
   - RTT 실제 반영 (시뮬레이션이 아님)

3. 다양한 connection profile
   - 4G, 3G Fast/Slow, 2G, Cable, DSL, FIOS
   - DSL/Cable에서 자기 사이트가 어떻게 보이는지

4. 시각적 도구
   - 필름스트립 (timeline)
   - SpeedIndex chart (시각 진행률)
   - Long Task highlighting
   - LCP 표시
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 한 번 측정하고 결과를 절대값으로 받아들임

```
❌ "WebPageTest LCP 3.2s 나옴"
실제로는 ±15% 편차가 있음 (실제 디바이스, 실제 네트워크)

WPT 권장: numberOfRuns 3~9회 → median 사용
첫 view, repeat view 따로 측정
```

### Before: Connection View를 안 봄

```
❌ Waterfall만 봄
파일 순서/시간은 보지만 "왜 5번째 파일이 1초 후 시작했는가"는 추적 못함

✅ Connection View
  같은 origin은 보통 6개 connection만 사용
  6개가 다 차 있으면 새 요청은 대기
  하나가 끝나야 새 요청 시작 → "왜 늦었나" 직관적
```

### Before: SPA를 onload 측정으로만 평가

```
❌ Lighthouse/WPT 기본 측정은 navigation 1회
   → SPA의 라우트 전환은 측정 안 됨
   → 사용자가 가장 자주 하는 행동을 측정하지 않음

✅ WPT scripting으로 multi-step
   step 1: navigate
   step 2: wait
   step 3: click
   step 4: measure
```

---

## ✨ 올바른 이해와 사용

### After: WebPageTest 테스트 구성 (UI / API)

```javascript
// REST API로 테스트 트리거
const params = new URLSearchParams({
  url: 'https://example.com/product/123',
  location: 'Dulles_MotoG4:Slow4G',  // location:device:connection
  runs: 5,
  fvonly: 0,                          // 0 = first view + repeat view 모두
  video: 1,                           // 필름스트립용 영상 캡처
  lighthouse: 1,                      // Lighthouse 점수 함께
  k: process.env.WPT_API_KEY,
  f: 'json',
});
const trigger = await fetch(
  `https://www.webpagetest.org/runtest.php?${params}`
).then(r => r.json());

// trigger.data.testId, trigger.data.jsonUrl
// polling으로 결과 가져옴
const result = await pollUntilDone(trigger.data.jsonUrl);
```

### After: 결과 해석 핵심 뷰

```
1. Performance Summary
   First View / Repeat View 분리
   LCP, FCP, TTFB, Speed Index, TBT, CLS

2. Waterfall (가장 중요)
   모든 request를 시간순 stack chart
   세로축: request, 가로축: 시간
   각 request: DNS / Connect / SSL / TTFB / Download
   강조선: FCP, LCP, DOMContentLoaded, onload

3. Connection View
   세로축: connection ID (1~6 per origin)
   가로축: 시간
   같은 connection은 keep-alive로 재사용
   → 특정 시점에 connection이 다 차 있으면 대기 발생

4. Filmstrip
   500ms마다 viewport 스크린샷
   "이 시점에 LCP element가 보이는가" 시각 확인
   여러 run의 필름스트립 비교 → 일관성 확인

5. Long Tasks
   메인 스레드 50ms+ task highlighting
   → INP 위험 구간 식별

6. Optimization Checklist
   gzip, image compression, caching, CDN 사용 여부

7. Request Details
   request 클릭 → Initiator(누가 이 request 시작했나)
   Priority (Critical / Highest / High / Medium / Low / Lowest)
   Response Headers, Timing breakdown
```

### After: Initiator + Priority로 critical path 추적

```
시나리오: LCP 이미지가 늦게 시작됨

Waterfall에서 LCP 이미지 클릭:
  Initiator: app.js:1234
  Priority: Low (lazy-loaded)
  Started: 2.4s
  → app.js가 끝나야 이미지 로드 → JS 차단으로 LCP 늦음

수정:
  <img fetchpriority="high" src="hero.jpg">
  또는 <link rel="preload" as="image" fetchpriority="high">
  → Priority: Highest, Started: 0.1s
  → LCP 4초 → 1.4초
```

---

## 🔬 내부 동작 원리

### 1. WebPageTest 아키텍처

```
WPT 서버 (orchestrator)
    ↓
[Test Agent] (실제 측정 디바이스)
    실제 Chrome/Firefox/Safari 설치
    선택한 connection profile로 throttle (실제 throttle, dummynet/tc)
    측정 데이터를 .wprgo, har, video 파일로 캡처
    ↓
WPT 서버가 결과 파싱 → 웹 UI/JSON 결과

연결 throttling 방식:
  Linux: tc (Traffic Control) + netem
  Windows: dummynet
  → 시뮬레이션 아닌 실제 packet 지연/대역폭 제한
```

### 2. 필름스트립 — 시각 진행률 계산

```
필름스트립 생성:
  Chrome screencast API로 영상 캡처
  지정된 간격(보통 100~500ms)으로 프레임 추출
  각 프레임을 viewport의 "최종 모습"과 픽셀 비교

Speed Index:
  Visual Progress = (이 시점의 픽셀 일치율) / 100
  Speed Index = ∫(1 - VisualProgress) dt
  → "시각적으로 얼마나 빨리 완성됐나" 단일 숫자

LCP from Filmstrip:
  LCP element가 처음 보이는 프레임 시점
  → 측정값과 시각이 일치하는지 검증 가능
```

### 3. Connection View 원리

```
HTTP/1.1: origin당 6개 connection (브라우저 한계)
HTTP/2:   origin당 1개 connection (multiplexing)
HTTP/3:   QUIC 기반, 비슷한 multiplexing

Connection View 차트:
  세로축: connection 1, 2, 3, ...
  가로축: 시간
  각 connection 위의 막대 = 그 시점에 사용 중인 request

진단 패턴:
  6개 connection 모두 busy + 새 요청 대기:
    → "connection 부족"
    → HTTP/2로 전환하거나 sharding (다른 origin)
  특정 connection만 활발, 나머지 idle:
    → 우선순위 잘못 (브라우저가 잘못 그룹화)
  TLS handshake가 critical path에 있음:
    → preconnect 추가
```

### 4. Multi-step 스크립팅

```
# WebPageTest Script (간단한 명령형 언어)
# 첫 스텝: 홈페이지 로드
navigate https://example.com/

# 두 번째 스텝: 카테고리 클릭 후 측정
logData 0
exec document.querySelector('a.category-link').click()
logData 1
waitForJSDone

# 세 번째 스텝: 상품 상세 진입
logData 0
exec document.querySelector('.product-card').click()
logData 1
waitForJSDone

# 측정 결과: 각 logData 1 ~ waitForJSDone 구간이 별도 step
# UI에서 step별 LCP/CLS/INP 확인
```

```javascript
// Node WPT API로 스크립트 실행
import WebPageTest from 'webpagetest';

const wpt = new WebPageTest('www.webpagetest.org', process.env.WPT_API_KEY);

const script = `
  navigate https://example.com/
  logData 0
  execAndWait document.querySelector('a.category-link').click()
  logData 1
  execAndWait document.querySelector('.product-card').click()
`;

wpt.runTest(script, {
  location: 'Dulles_MotoG4:Slow4G',
  runs: 3,
  video: true,
}, (err, data) => {
  if (err) return console.error(err);
  console.log('Test ID:', data.data.testId);
  // poll로 결과 받기
});
```

### 5. Custom Metrics Injection

```javascript
// WPT에서 페이지에 임의 JS 주입하여 측정
const script = `
  navigate https://example.com/

  // 페이지 로드 후 커스텀 메트릭 측정
  exec window.__customMetric = performance.getEntriesByName('app-ready')[0]?.startTime
`;

// 결과의 custom 필드에서 가져옴
wpt.runTest(script, {
  custom: `
    [appReadyTime]
    return performance.getEntriesByName('app-ready')[0]?.startTime
    [heroImageVisible]
    return document.querySelector('.hero').getBoundingClientRect().top
  `,
}, callback);

// 결과: data.custom.appReadyTime, data.custom.heroImageVisible
```

### 6. Private Instance 운영

```
WebPageTest는 오픈소스로 자체 호스팅 가능

장점:
  - 무제한 테스트 (공개 인스턴스 daily limit 없음)
  - 사내 네트워크의 페이지 측정 가능 (방화벽 안)
  - 데이터 외부 유출 없음 (보안 요구)

구성:
  - WPT Server (orchestrator): Docker 이미지 제공
  - Test Agent: 측정 디바이스에 별도 설치
    Linux/Windows agent로 Chrome 실행
    또는 BrowserStack/SauceLabs와 통합

비용:
  - 서버: ~$20/월 (t3.small)
  - Agent: 측정 디바이스마다 ~$30~50/월
  - 공개 인스턴스보다 훨씬 빠른 결과
```

### 7. WebPageTest Carbon

```
WebPageTest는 페이지 로드 시 탄소 배출 추정도 제공

계산:
  bytes_transferred × kWh_per_byte × carbon_per_kWh
  + device CPU energy × carbon_per_kWh
  + network energy × carbon_per_kWh

용도:
  - 환경 보고서
  - 페이지 무게 KPI에 환경 차원 추가
  - 큰 페이지를 줄이는 경영 명분
```

---

## 💻 실험으로 확인하기

### 실험 1: 필름스트립으로 LCP 진단

```javascript
// 1. https://www.webpagetest.org 에서 URL 입력
// 2. Location: Dulles - Moto G4 - Slow 4G
// 3. Number of Tests to Run: 5
// 4. Capture Video: ON
// 5. Lighthouse: ON
// 6. Start Test

// 결과 확인:
// - Median Run 선택
// - Filmstrip View → 0.5s 간격 스크린샷
//   0.0s: 빈 화면
//   1.0s: 헤더만
//   2.0s: 헤더 + 회색 placeholder
//   3.5s: 히어로 이미지 보임  ← LCP 시점
//   4.0s: 텍스트 보임
//   → "왜 3.5초까지 히어로 이미지가 안 떴나" 추적
```

### 실험 2: Connection View로 critical path 진단

```javascript
// Waterfall View → "Connection View" 탭
//
// 발견 패턴 예시:
//   Connection 1: app.js (0~2.5s) 다운로드 + 실행
//   Connection 2: vendor.js (0~3s)
//   Connection 3-6: 작은 폰트/아이콘 (각 0.5초)
//   → 히어로 이미지가 보이지 않음
//
// 이유: 이미지가 app.js 안에서 createElement로 lazy 로드
//       → app.js가 끝난 후 이미지 시작 → connection 1 idle
//
// 조치: <link rel="preload" as="image" fetchpriority="high" href="hero.avif">
//       → 측정: 이미지가 connection 1과 병렬로 시작, LCP 1초대로
```

### 실험 3: Multi-step으로 SPA 라우트 전환 측정

```javascript
import WebPageTest from 'webpagetest';
const wpt = new WebPageTest('www.webpagetest.org', process.env.WPT_API_KEY);

const script = `
  // step 1: 홈 진입
  logData 1
  navigate https://example.com/
  waitForJSDone

  // step 2: 검색 페이지 라우트 전환
  logData 0
  setEventName SearchTransition
  execAndWait document.querySelector('[href="/search"]').click()
  logData 1

  // step 3: 상품 상세 라우트 전환
  logData 0
  setEventName ProductTransition
  execAndWait document.querySelector('.product-card').click()
  logData 1
`;

wpt.runTest(script, {
  location: 'Dulles_MotoG4:Slow4G',
  runs: 3,
  video: true,
}, async (err, data) => {
  const testId = data.data.testId;
  // 결과 polling
  const result = await pollResult(wpt, testId);

  // step별 메트릭
  result.data.runs[1].firstView.steps.forEach((step, i) => {
    console.log(`Step ${i+1}: ${step.eventName}`,
      'LCP:', step.chromeUserTiming.LargestContentfulPaint,
      'CLS:', step.chromeUserTiming.CumulativeLayoutShift);
  });
});
```

### 실험 4: WPT API + GitHub Actions

```yaml
# .github/workflows/wpt.yml
name: WebPageTest on PR
on:
  pull_request:
    paths: ['app/**', 'public/**']
jobs:
  wpt:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - run: npm run deploy:preview  # PR 환경에 배포, URL 출력
      - name: WebPageTest
        run: node scripts/run-wpt.mjs ${{ steps.preview.outputs.url }}
        env:
          WPT_API_KEY: ${{ secrets.WPT_API_KEY }}
```

```javascript
// scripts/run-wpt.mjs
import WebPageTest from 'webpagetest';
import fs from 'node:fs/promises';

const wpt = new WebPageTest('www.webpagetest.org', process.env.WPT_API_KEY);
const url = process.argv[2];

const test = await new Promise((resolve, reject) => {
  wpt.runTest(url, {
    location: 'Dulles_MotoG4:Slow4G',
    runs: 3,
    pollResults: 5,
    timeout: 600,
  }, (err, data) => err ? reject(err) : resolve(data));
});

const median = test.data.median.firstView;
console.log('LCP:', median.LargestContentfulPaint);
console.log('CLS:', median.CumulativeLayoutShift);
console.log('TBT:', median.TotalBlockingTime);

// 임계 비교 (예: main과 비교)
const baseline = JSON.parse(await fs.readFile('./baseline-wpt.json'));
if (median.LargestContentfulPaint > baseline.LCP * 1.1) {
  console.error('LCP regressed >10%');
  process.exit(1);
}

// PR 코멘트로 결과 + 필름스트립 링크
console.log(`::set-output name=wpt-url::${test.data.summary}`);
```

---

## 📊 before/after 정량 비교

### Case: 히어로 이미지 LCP 진단 (필름스트립으로)

```
Before:
  WPT (Moto G4, Slow 4G, Dulles, 3 runs median):
    TTFB:  680ms
    FCP:   1.9s
    LCP:   4.2s  ← Poor
    CLS:   0.08
    TBT:   240ms
    SI:    3.8s

  필름스트립:
    0.0s: 빈
    1.0s: 빈
    2.0s: 헤더만
    3.5s: 히어로 placeholder (회색 박스)
    4.2s: 히어로 이미지 보임  ← LCP

  Waterfall에서 LCP 이미지 찾음:
    URL: /hero-2400.jpg
    Started: 2.8s   ← 늦은 시작이 문제
    Priority: Low
    Initiator: app.js (라인 1542, document.createElement('img'))
    Download: 1.4s (큰 JPEG, 380KB)

진단:
  - 이미지가 JS 안에서 lazy하게 만들어짐 → 발견 늦음
  - JPEG가 너무 큼 (모바일에서 380KB)
  - Priority Low → 다른 리소스가 먼저

수정:
  <!-- 1. Preload + fetchpriority -->
  <link rel="preload" as="image" fetchpriority="high"
        href="/hero-1200.avif" type="image/avif">

  <!-- 2. AVIF + 적절한 사이즈 -->
  <img src="/hero-1200.avif" width="1200" height="600"
       fetchpriority="high" alt="...">

After:
  TTFB:  680ms (변화 없음)
  FCP:   1.5s
  LCP:   1.6s  ← Good
  CLS:   0.02
  TBT:   240ms
  SI:    1.8s

  필름스트립:
    0.0s: 빈
    1.0s: 헤더
    1.5s: 히어로 이미지 보임  ← LCP
    2.0s: 텍스트
    3.0s: 완성

  Waterfall:
    /hero-1200.avif Started 0.1s (preload)
    Priority: Highest
    Download: 0.7s (110KB, 71% 작아짐)
    Critical path와 병렬로 다운로드

개선:
  LCP 4.2s → 1.6s (62% 단축)
  SI 3.8s → 1.8s (53% 단축)
  bytes 380KB → 110KB (71% 절감)
```

---

## 🤔 트레이드오프

```
WebPageTest 공개 인스턴스:
  ✅ 무료, 즉시 사용
  ✅ 다양한 위치/디바이스
  ❌ 일일 한도 (API 무료 200회/일)
  ❌ 큐 대기 시간 (피크 시 수 분)
  ❌ 사내 네트워크 측정 불가

WPT Private Instance:
  ✅ 무제한, 빠른 결과
  ✅ 사내 페이지 측정
  ❌ 인프라 운영 부담
  ❌ 디바이스 다양성 한계 (자체 보유 디바이스만)

WebPageTest vs Lighthouse:
  WPT: 깊은 진단(필름스트립, connection view), 실제 디바이스
  LH:  점수 + opportunities, CI 통합 쉬움
  → CI는 Lighthouse, 깊은 진단은 WPT (역할 분리)

multi-step 측정:
  ✅ SPA 실제 사용 경험 측정
  ❌ 스크립트 작성/유지 비용
  → 핵심 user flow 1~3개에만 적용

attribution 데이터:
  WPT의 Initiator/Priority는 가장 강력한 진단 정보
  필름스트립으로 시각적 검증
  → 메트릭 숫자가 모호할 때 결정적 증거 제공
```

---

## 📌 핵심 정리

```
WebPageTest의 핵심 가치
  실제 디바이스 + 실제 네트워크 throttle
  필름스트립 (시각적 진행 확인)
  Waterfall + Connection View + Initiator/Priority
  Multi-step scripting (SPA 라우트 측정)
  API로 CI 통합 가능

핵심 뷰 사용법
  Filmstrip      → LCP 시점 시각 확인
  Waterfall       → request timing, 의존성
  Connection View → 6 connection 사용 패턴, 병목
  Long Tasks      → INP 위험 구간
  Optimization    → 자동 점검 항목

진단 패턴
  LCP 늦음:
    Filmstrip으로 시각 시점 → Waterfall에서 LCP 리소스 찾기
    → Initiator/Priority/Start time 확인
    → preload, fetchpriority, 압축, 조기 발견 가능 마크업으로 수정

  INP 의심:
    Long Tasks 분포 확인
    → 어떤 script가 long task의 attribution인지
    → 분할(scheduler.yield) 또는 facade 패턴 적용

  CLS:
    Filmstrip 프레임 간 비교
    → 어떤 element가 shift 일으켰는지
    → reserved space, font-display 처리

도구 비교 (Lab 도구)
  Lighthouse: 점수 + 제안, CI 통합 쉬움, simulated
  WebPageTest: 깊은 진단 + 시각화, 실제 디바이스
  → 둘 다 보완적

CI 통합
  PR 트리거 → 미리보기 배포 → WPT API 호출 → 3회 측정 median
  baseline과 비교 → 임계 초과 시 fail + 필름스트립 링크
```

---

## 🤔 생각해볼 문제

**Q1.** WebPageTest의 simulated network throttling과 dummynet/tc 기반 실제 throttling은 무엇이 다른가? CI에서는 어느 쪽이 적합한가?

**Q2.** Connection View에서 모든 6개 connection이 거의 항상 idle 상태이고, request가 단 2개의 connection으로만 직렬화되고 있다. 어떤 진단이 가능한가?

**Q3.** WPT에서 멀티 스텝 스크립트로 SPA 라우트 전환을 측정하는데, click 후 measure가 너무 일찍 또는 너무 늦게 끝난다. 어떻게 정확한 "라우트 전환 완료" 시점을 잡을 수 있는가?

> 💡 **해설**
>
> **Q1.** 두 throttling은 동작 위치가 다르다. (1) **simulated**(Lighthouse가 주로 사용): 빠른 환경에서 1회 측정 후 Lantern 시뮬레이터로 "slow 4G에서 재계산"하는 사후 계산이다. dynamic 동작(JS가 onload 후 더 요청하는 경우, lazy load 트리거 시점)이 부정확할 수 있다. (2) **실제 throttling**(WPT 기본): 측정 디바이스의 네트워크 인터페이스에서 dummynet(Windows)/tc+netem(Linux)으로 실제 packet 지연/대역폭 제한. 모든 dynamic 동작이 실제 throttle에 따라 일어남 → 더 현실적. CI 적합성: simulated가 결정적이고 빠르므로 PR 자동화에 유리. 실제 throttling은 ±10~20% 편차로 작은 회귀 감지 어려움. 따라서 CI = Lighthouse simulated(빠른 회귀 감지) + 주기 측정 = WPT 실제 throttling(현실 검증)으로 역할 분리가 표준.
>
> **Q2.** request가 2개 connection에 직렬화되는 것은 HTTP/2 또는 HTTP/3 사용 신호일 가능성이 높다. HTTP/2는 origin당 1개 connection을 다중화(multiplexing) → 모든 request가 한 connection 위에 동시 전송. 6개 connection은 HTTP/1.1 fallback 시점에만 사용. 추가 진단: (a) Response Header `:protocol` 또는 alt-svc에서 h2/h3 확인. (b) origin이 여러 개면 각 origin마다 1개 connection이라 2개 origin이면 connection 2개로 표시. (c) connection이 idle인데 request가 안 들어가는 경우 server-side priorities 또는 단순히 request가 시간상 분산되어 그렇게 보일 수 있음. HTTP/2/3에서 connection 부족은 대부분 문제가 아니지만, head-of-line blocking은 다른 종류의 문제이므로 Stream priority와 server push 활용 검토.
>
> **Q3.** "라우트 전환 완료" 시점은 페이지마다 정의가 달라 자동 탐지가 어렵다. 패턴: (1) **명시적 시그널**: 앱이 라우트 진입 완료 시 `performance.mark('route-ready')` 호출, WPT 스크립트에서 `waitForMarker route-ready`(또는 polling으로 `performance.getEntriesByName('route-ready').length > 0`). (2) **콘텐츠 기반**: `waitFor document.querySelector('.product-content')`로 특정 element 출현 대기. (3) **네트워크 idle**: `waitForJSDone`이 network idle + JS 실행 완료를 함께 기다림 (기본 2초 idle 후). (4) **시간 기반 fallback**: 위 모두 실패 시 `sleep 5000`. 가장 정확한 방법은 (1)으로, 앱 코드에 `performance.mark`를 심어 측정 도구가 일관된 시점에 멈추도록 한다. 이 방법은 WPT뿐 아니라 자체 RUM(라우트 전환 시간), Lighthouse User Flows, Playwright traces 모두 활용 가능해 측정 도구 간 비교가 가능해진다.

---

<div align="center">

**[⬅️ RUM 구축](./04-rum.md)** | **[종합 — 느린 페이지를 끝까지 고치기 ➡️](./06-end-to-end-case.md)**

</div>
