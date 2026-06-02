<div align="center">

# 🌐 Web Performance Deep Dive

**"점수를 올리는 것과, 지표가 어느 메커니즘에서 나오는지 알고 근본을 고치는 것은 다르다"**

<br/>

> *"Lighthouse 점수가 90점이 되었다 vs LCP가 왜 2.8초였는지, 무엇을 고쳤더니 1.4초가 되었는지 설명할 수 있다 — 둘은 다르다"*

Core Web Vitals(LCP·INP·CLS)를 점수가 아니라 *렌더링 파이프라인·메인 스레드·레이아웃 시프트*의 결과로 분해하고,
**왜 그 지표가 그 숫자로 나왔는가** 라는 질문으로 웹 성능의 근본을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Web Vitals](https://img.shields.io/badge/Core_Web_Vitals-LCP·INP·CLS-FF6F00?style=flat-square&logo=googlechrome&logoColor=white)](https://web.dev/articles/vitals)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-12.x-F44B21?style=flat-square&logo=lighthouse&logoColor=white)](https://developer.chrome.com/docs/lighthouse)
[![web-vitals](https://img.shields.io/badge/web--vitals-4.x-4285F4?style=flat-square&logo=google&logoColor=white)](https://github.com/GoogleChrome/web-vitals)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

웹 성능 자료는 넘쳐납니다. 하지만 대부분은 **"점수를 올리는 팁"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "LCP는 2.5초 이하로 유지하세요" | LCP가 결정되는 워터폴 — TTFB → 렌더 차단 해제 → LCP 리소스 발견 → 다운로드 → 페인트, 각 단계가 LCP에 기여하는 시간 분해 |
| "이미지에 `loading=lazy`를 붙이세요" | LCP 후보 이미지에 `loading=lazy`를 붙이면 발견 지연 → LCP 악화, `fetchpriority=high` + `preload`로 발견·우선순위 제어하는 원리 |
| "긴 작업을 쪼개세요" | INP가 input delay + processing + presentation delay로 분해되는 구조, `scheduler.yield()`·`isInputPending()`·청킹으로 메인 스레드 양보 메커니즘 |
| "이미지 크기를 지정하세요" | CLS가 `impact fraction × distance fraction`으로 계산되는 공식, `aspect-ratio`·skeleton·`contain-intrinsic-size`로 공간 예약하는 원리 |
| "Lighthouse 점수만 보세요" | Lab(통제 1회)과 Field(p75 RUM)가 다른 이유 — INP는 Lab에서 측정 불가, Field를 믿고 Lab으로 원인 진단 |
| 팁 나열 | 실행 가능한 demos/(나쁜→좋은 예제) + Lighthouse/WebPageTest 출력 + web-vitals before/after 정량 비교 |

> **선행 학습 권장**: [Browser Rendering Deep Dive](https://github.com/dev-book-lab/browser-rendering-deep-dive) (CRP·페인트), [Event Loop & Async Deep Dive](https://github.com/dev-book-lab/event-loop-async-deep-dive) (long task), [Network Deep Dive](https://github.com/dev-book-lab/network-deep-dive) (로딩) — 이 세 레포의 메커니즘이 LCP·INP·CLS의 원인 분석에 그대로 연결됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Performance](https://img.shields.io/badge/🔹_Ch1-왜_성능인가-FF6F00?style=for-the-badge&logo=googlechrome&logoColor=white)](./performance-fundamentals/01-why-performance.md)
[![LCP](https://img.shields.io/badge/🔹_Ch2-LCP의_정체-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](./lcp-loading/01-what-is-lcp.md)
[![INP](https://img.shields.io/badge/🔹_Ch3-INP의_정체-34A853?style=for-the-badge&logo=googlechrome&logoColor=white)](./inp-interaction/01-what-is-inp.md)
[![CLS](https://img.shields.io/badge/🔹_Ch4-CLS의_정체-EA4335?style=for-the-badge&logo=googlechrome&logoColor=white)](./cls-visual-stability/01-what-is-cls.md)
[![Assets](https://img.shields.io/badge/🔹_Ch5-이미지_최적화-FBBC04?style=for-the-badge)](./asset-optimization/01-images.md)
[![Cache](https://img.shields.io/badge/🔹_Ch6-HTTP_캐싱-0F9D58?style=for-the-badge)](./caching-network/01-http-caching.md)
[![Measure](https://img.shields.io/badge/🔹_Ch7-Lab_vs_Field-F44B21?style=for-the-badge&logo=lighthouse&logoColor=white)](./measurement-monitoring/01-lab-vs-field.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 성능의 정의

> **핵심 질문:** "성능 점수"가 아니라, *무엇을* 측정하면 사용자가 빠르다고 느끼는가?

<details>
<summary><b>비즈니스 임팩트부터 Core Web Vitals, RAIL 모델까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 왜 성능인가](./performance-fundamentals/01-why-performance.md) | 100ms 지연이 전환율·이탈률에 미치는 사례 연구, 사용자 인지 성능과 비즈니스 지표의 상관관계, "성능은 기능이다"의 의미 |
| [02. Core Web Vitals — LCP·INP·CLS](./performance-fundamentals/02-core-web-vitals.md) | 세 지표의 정의와 임계값(Good/Needs Improvement/Poor), 각 지표가 *어떤 사용자 경험*을 대표하는가, 2024년 INP가 FID를 대체한 이유 |
| [03. 보조 지표 — TTFB·FCP·TTI·TBT](./performance-fundamentals/03-supplementary-metrics.md) | 각 지표가 로딩 파이프라인의 어느 단계를 측정하는가, TBT와 INP의 관계, TTI가 사라진 이유와 INP로의 흡수 |
| [04. 인지 성능 — 체감 속도의 과학](./performance-fundamentals/04-perceived-performance.md) | 스켈레톤 UI·낙관적 업데이트가 실제 지표를 바꾸지 않으면서 체감 속도를 개선하는 원리, 100/1000ms 인지 한계 |
| [05. 성능 모델 — RAIL](./performance-fundamentals/05-rail-model.md) | Response/Animation/Idle/Load 각각의 예산(budget) 기준, 사용자 중심 측정이 서버 중심 측정과 다른 이유 |

</details>

<br/>

### 🔹 Chapter 2: 로딩 성능 — LCP

> **핵심 질문:** 같은 페이지인데 LCP가 1.2초와 3.8초로 나뉘는 차이는 워터폴의 *어느 단계*에서 결정되는가?

<details>
<summary><b>LCP 분해부터 리소스 힌트, 이미지 LCP, TTFB까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. LCP의 정체](./lcp-loading/01-what-is-lcp.md) | LCP 후보 요소 선정 규칙(`<img>`/`<video>`/배경 이미지/블록 텍스트), 뷰포트 진입 시점에 갱신되는 동작, 보통 무엇이 LCP가 되는가 |
| [02. 로딩 워터폴](./lcp-loading/02-loading-waterfall.md) | HTML 도착 → CSS/JS 파싱 → 리소스 발견 → 다운로드 → 페인트 순서, Preload Scanner가 메인 파서보다 먼저 리소스를 발견하는 메커니즘, CRP 연결 |
| [03. 렌더 차단 리소스](./lcp-loading/03-render-blocking.md) | `<head>`의 동기 `<script>`·외부 CSS가 첫 렌더를 막는 구조, critical CSS 인라인화, `media="print"` 트릭으로 비차단 로딩 만들기 |
| [04. 리소스 힌트 — preload·preconnect·fetchpriority](./lcp-loading/04-resource-hints.md) | `<link rel="preload">`로 LCP 리소스를 워터폴 앞단으로 끌어오기, `preconnect`로 DNS+TLS 비용 미리 지불, `fetchpriority="high"`로 같은 우선순위 그룹 내 순서 제어 |
| [05. 이미지 LCP 최적화](./lcp-loading/05-image-lcp.md) | LCP 후보 이미지에 `loading=lazy`를 붙이면 안 되는 이유, `<picture>`·`srcset`·`sizes`로 디바이스별 최적 이미지 제공, AVIF/WebP fallback 구성 |
| [06. TTFB와 서버 응답](./lcp-loading/06-ttfb-server.md) | TTFB가 LCP의 하한선을 결정하는 구조, CDN·엣지 캐싱이 TTFB를 단축하는 원리, 서버 렌더링 시간 vs 네트워크 시간 분리 |

</details>

<br/>

### 🔹 Chapter 3: 상호작용 — INP

> **핵심 질문:** 클릭과 화면 반응 사이의 지연은 메인 스레드의 *무엇이* 만드는가?

<details>
<summary><b>INP 분해부터 long task, 작업 분할, 리렌더 회피까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. INP의 정체](./inp-interaction/01-what-is-inp.md) | INP가 전체 세션의 인터랙션 응답성 분포 중 p98을 대표하는 이유, FID와의 결정적 차이(전체 지연 vs 입력 지연만), 200ms·500ms 임계값의 근거 |
| [02. long task — 메인 스레드를 막는 50ms](./inp-interaction/02-long-tasks.md) | 50ms 규칙의 근거(60fps 프레임 예산 16ms × 3), Long Tasks API가 long task를 식별하는 방식, event-loop 레포의 매크로태스크와의 연결 |
| [03. 입력 지연 분해 — input delay / processing / presentation delay](./inp-interaction/03-input-delay-breakdown.md) | 3단계 각각이 어디서 시간을 잡아먹는가, DevTools Performance에서 각 구간을 식별하는 방법, "처리는 빠른데 input delay가 큰" 케이스의 원인 |
| [04. 작업 분할 — yield·청킹·Web Worker](./inp-interaction/04-task-splitting.md) | `await scheduler.yield()`로 메인 스레드 양보하기, `setTimeout(fn, 0)`·`requestIdleCallback`·`isInputPending()` 비교, 무거운 계산을 Web Worker로 이전하는 패턴 |
| [05. INP 개선 — 이벤트 핸들러와 리렌더 경량화](./inp-interaction/05-inp-optimization.md) | 디바운스/스로틀로 핸들러 호출 빈도 제어, React 동시성(`startTransition`·`useDeferredValue`)으로 리렌더 우선순위 낮추기, 메모이제이션이 INP에 미치는 영향 |

</details>

<br/>

### 🔹 Chapter 4: 시각 안정성 — CLS

> **핵심 질문:** 콘텐츠가 갑자기 밀리는 시프트는 *어느 시점*의 *어떤 레이아웃 변경*에서 생기는가?

<details>
<summary><b>CLS 계산 공식부터 시프트 원인, 공간 예약, 폰트 시프트까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. CLS의 정체](./cls-visual-stability/01-what-is-cls.md) | `impact fraction × distance fraction` 계산 공식, 세션 윈도우(5초·1초) 기반 점수 누적 방식, 0.1·0.25 임계값의 의미 |
| [02. 시프트 원인 — 크기 미지정·동적 삽입·웹폰트](./cls-visual-stability/02-shift-causes.md) | 가장 흔한 5가지 시프트 패턴(이미지 크기 누락, 광고 슬롯, 동적 배너, FOIT/FOUT, async 콘텐츠 삽입)과 각각의 발생 메커니즘 |
| [03. 공간 예약 — aspect-ratio·skeleton·contain-intrinsic-size](./cls-visual-stability/03-space-reservation.md) | `width/height` 속성으로 종횡비 추론, CSS `aspect-ratio`로 명시적 공간 확보, `content-visibility: auto` + `contain-intrinsic-size`로 오프스크린 콘텐츠 예약 |
| [04. 폰트와 시프트 — FOIT/FOUT 제어](./cls-visual-stability/04-fonts-and-shifts.md) | `font-display: swap/optional/fallback`의 동작 차이, `size-adjust`·`ascent-override`로 fallback 폰트 메트릭 매칭, css-engine 레포의 텍스트 메트릭과 연결 |
| [05. 측정·디버깅 — Layout Shift 출처 추적](./cls-visual-stability/05-debugging-cls.md) | DevTools Performance의 "Layout Shift" 영역 시각화, `PerformanceObserver`로 `layout-shift` 엔트리에서 `sources` 추적, WebPageTest 필름스트립으로 시프트 시점 식별 |

</details>

<br/>

### 🔹 Chapter 5: 자산 최적화

> **핵심 질문:** 무엇을 *먼저* 최적화하면 가장 큰 LCP/INP 개선이 오는가?

<details>
<summary><b>이미지·폰트·JS·CSS·서드파티까지 자산별 최적화 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 이미지 — 포맷·반응형·CDN 변환](./asset-optimization/01-images.md) | AVIF/WebP/JPEG 압축 효율 비교, `<picture>` + `srcset` + `sizes`로 디바이스별 최적 이미지, Cloudinary/imgix CDN 변환 파이프라인 |
| [02. 폰트 — 서브셋·preload·가변 폰트](./asset-optimization/02-fonts.md) | unicode-range로 서브셋 분할, `<link rel="preload" as="font" crossorigin>`의 필수 속성, 가변 폰트(Variable Fonts)로 여러 굵기를 한 파일로 |
| [03. JavaScript — 번들 크기·코드 스플리팅·지연 로딩](./asset-optimization/03-javascript.md) | tree-shaking 작동 조건과 한계, route/component 기반 코드 스플리팅, dynamic `import()`로 인터랙션 시점 로딩, frontend-build-tools 레포 연결 |
| [04. CSS — critical CSS·미사용 제거·로딩 순서](./asset-optimization/04-css.md) | above-the-fold CSS만 인라인화하는 도구(Critters, Penthouse), PurgeCSS로 미사용 selector 제거, `@import` chain의 위험성 |
| [05. 서드파티 — 태그·분석 스크립트의 비용](./asset-optimization/05-third-party.md) | GTM·Hotjar·채팅 위젯이 메인 스레드를 점유하는 양 측정, facade 패턴(YouTube/Map placeholder), `<script async/defer/module>`의 동작 차이 |
| [06. 우선순위 — 무엇부터 최적화할 것인가](./asset-optimization/06-prioritization.md) | Lighthouse "Opportunities" 해석법, 노력 대비 임팩트(ROI) 매트릭스, LCP·INP·CLS 중 무엇을 먼저 잡을지 결정 기준 |

</details>

<br/>

### 🔹 Chapter 6: 캐싱과 네트워크

> **핵심 질문:** 두 번째 방문은 왜 빨라야 하며, 그 차이는 *캐시 계층의 어디서* 만들어지는가?

<details>
<summary><b>HTTP 캐싱부터 CDN, HTTP/3, Service Worker, 프리페칭까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. HTTP 캐싱 — Cache-Control·ETag·immutable](./caching-network/01-http-caching.md) | `max-age` vs `s-maxage` vs `stale-while-revalidate`, ETag 기반 조건부 요청(304), `immutable` 디렉티브로 재검증조차 생략하는 패턴 |
| [02. CDN — 엣지 캐싱과 지역 지연](./caching-network/02-cdn.md) | PoP(Point of Presence) 분포와 RTT 단축, 캐시 키 설계(쿠키·헤더 변형 함정), Cloudflare/Fastly/CloudFront 무효화 전략 |
| [03. 프로토콜 — HTTP/2·HTTP/3의 로딩 영향](./caching-network/03-protocols.md) | HTTP/2 멀티플렉싱이 6 connection 제한을 푸는 원리, HTTP/3 QUIC가 0-RTT/connection migration으로 모바일 성능을 바꾸는 방식, network 레포 연결 |
| [04. Service Worker 캐싱 — 오프라인·즉시 로딩](./caching-network/04-service-worker.md) | Cache-First / Network-First / Stale-While-Revalidate 전략 차이, Workbox로 routing/precaching/runtime caching 구성, 캐시 무효화의 함정 |
| [05. 프리페칭 — 다음 페이지 예측 로딩](./caching-network/05-prefetching.md) | `<link rel="prefetch">` vs `prerender` vs Speculation Rules API, hover/viewport 기반 예측 프리페칭, 과용 시 데이터 비용·CPU 부담 트레이드오프 |

</details>

<br/>

### 🔹 Chapter 7: 측정과 모니터링

> **핵심 질문:** Lighthouse 점수와 사용자가 실제 겪은 성능은 왜 다른가, 무엇을 믿어야 하는가?

<details>
<summary><b>Lab vs Field부터 web-vitals, RUM 구축, before/after 사례까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. Lab vs Field — Lighthouse는 왜 INP를 못 재는가](./measurement-monitoring/01-lab-vs-field.md) | Lab(통제 환경, 1회 측정)과 Field(실사용자, p75 분포)의 본질적 차이, INP가 Lab에서 측정 불가한 이유(상호작용이 없음), 두 측정값이 다를 때의 진단 절차 |
| [02. Lighthouse 해석법](./measurement-monitoring/02-lighthouse-deep-dive.md) | Performance 점수가 5개 지표 가중 평균으로 계산되는 공식, "Opportunities"와 "Diagnostics"의 차이, throttling 설정이 점수에 미치는 영향 |
| [03. Performance API — 직접 측정하기](./measurement-monitoring/03-performance-api.md) | `performance.mark()`/`measure()`로 커스텀 구간 측정, `PerformanceObserver`로 `largest-contentful-paint`·`event`·`layout-shift` 수집, web-vitals 라이브러리의 내부 구현 |
| [04. RUM 구축 — 실사용자 지표 수집·집계](./measurement-monitoring/04-rum.md) | `sendBeacon`으로 unload 시 안전한 전송, p75 집계의 의미와 구현, Sentry/Datadog/SpeedCurve RUM 비교, 자체 구축 시 샘플링 전략 |
| [05. WebPageTest — 워터폴 심층 분석](./measurement-monitoring/05-webpagetest.md) | 필름스트립으로 LCP 페인트 시점 시각화, Connection View로 리소스 우선순위 분석, Multi-step 테스트로 SPA 라우팅 측정 |
| [06. 종합 — 느린 페이지를 끝까지 고치기](./measurement-monitoring/06-end-to-end-case.md) | 실제 사이트 사례: 지표 측정 → 메커니즘 진단 → 근본 수정 → before/after 비교(LCP 3.8→1.4초, INP 420→180ms, CLS 0.32→0.02) |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "Lighthouse 점수가 자꾸 떨어지는데 뭘 고쳐야 할지 모르겠다" — 빠른 진단 (1주)</b></summary>

<br/>

**Day 1~2 — 무엇을 측정하는지부터**
```
Ch1-02  Core Web Vitals — LCP·INP·CLS의 정의와 임계값
Ch1-03  보조 지표 — TTFB·FCP·TTI·TBT
Ch7-01  Lab vs Field — Lighthouse만 보지 않기
Ch7-02  Lighthouse 해석법
```

**Day 3~5 — 가장 임팩트 큰 한 가지부터**
```
Ch2-01  LCP의 정체 → 워터폴부터 본다
Ch2-02  로딩 워터폴 → 어느 단계가 병목인지 식별
Ch5-06  우선순위 — 노력 대비 임팩트 매트릭스
Ch7-06  종합 — 실제 before/after 사례
```

</details>

<details>
<summary><b>🔵 LCP·INP·CLS를 원리로 이해하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 성능의 정의와 RAIL 모델
Week 2  Chapter 2 전체 — LCP 워터폴부터 TTFB까지
Week 3  Chapter 3 전체 — INP와 메인 스레드 점유
Week 4  Chapter 4 전체 — CLS 계산과 시프트 원인
Week 5  Chapter 5 전체 + Chapter 6 전체 — 자산 최적화와 캐싱
Week 6  Chapter 7 전체 — Lab/Field 측정과 종합 사례
```

</details>

<details>
<summary><b>🔴 프로덕션 사이트의 성능을 즉시 개선해야 하는 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (지표별 직접 개선)

LCP 개선
  Step 1  Ch2-02  로딩 워터폴 → 병목 식별
  Step 2  Ch2-04  리소스 힌트 (preload·fetchpriority)
  Step 3  Ch2-05  이미지 LCP (lazy 함정 + AVIF)
  Step 4  Ch6-01  HTTP 캐싱 (immutable)

INP 개선
  Step 5  Ch3-02  long task 식별
  Step 6  Ch3-04  작업 분할 (yield·청킹·Worker)
  Step 7  Ch5-05  서드파티 점유 줄이기 (facade 패턴)

CLS 개선
  Step 8  Ch4-03  공간 예약 (aspect-ratio·skeleton)
  Step 9  Ch4-04  폰트 시프트 (font-display·size-adjust)

각 문서의 "📊 before/after" 섹션에서 정량 비교를 확인하세요.
```

</details>

---

## 🔬 검증 환경

> docker 불필요. **Lighthouse + WebPageTest + DevTools + web-vitals** 만으로 모든 검증 가능.

```bash
# 도구 설치
npm i web-vitals                # 코드에서 지표 직접 수집
npm i -g lighthouse             # Lab 측정

# 1. Lighthouse: 통제된 Lab 측정
lighthouse https://your-site.com --view --preset=desktop
lighthouse https://your-site.com --view --form-factor=mobile --throttling-method=devtools

# 2. DevTools Performance: 워터폴·long task·layout shift 직접 관찰
#    LCP 마커, Long Tasks 영역, Layout Shift regions 확인

# 3. web-vitals: 실제 지표 수집 (Field 측정의 시작)
#    import { onLCP, onINP, onCLS } from 'web-vitals';
#    onLCP(console.log); onINP(console.log); onCLS(console.log);

# 4. WebPageTest: 워터폴 + 필름스트립으로 시점 분석
#    https://webpagetest.org → Advanced → Connection: Cable / 4G / 3G Fast

# 5. before/after: 같은 페이지를 최적화 전후 측정
#    동일 throttling·동일 디바이스·동일 네트워크 조건으로 비교

# 6. 저사양 재현: CPU 4x 슬로다운 + Fast 3G 스로틀링
#    DevTools → Performance → CPU/Network 설정
```

---

## 🔗 다른 레포와의 연결

```
⬆️ 선행 메커니즘 — 이 레포의 "왜"를 설명하는 레포
   browser-rendering-deep-dive  →  LCP(CRP·페인트)의 원리
   event-loop-async-deep-dive   →  INP(long task·매크로태스크)의 원리
   network-deep-dive            →  TTFB·HTTP/3 로딩의 원리

🤝 시너지 — 함께 보면 깊어지는 레포
   rendering-strategy-deep-dive →  CSR/SSR/SSG 전략별 LCP·INP 패턴
   frontend-build-tools-deep-dive → 번들 크기와 코드 스플리팅
   css-engine-layout-deep-dive  →  CLS의 텍스트 메트릭·레이아웃 시프트

🧬 수렴 지점 — 프론트엔드 전 레포의 성능 결과가 모이는 곳
   이 레포는 위 모든 레포에서 다룬 메커니즘이
   "사용자가 체감하는 성능 지표"로 어떻게 표현되는지 종합합니다
```

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 사용자 경험 문제와 지표 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 빠지는 함정 |
| ✨ **올바른 이해와 사용** | After — 원리를 알고 난 후의 접근 |
| 🔬 **내부 동작 원리** | 지표가 만들어지는 파이프라인 메커니즘 + 다이어그램 |
| 💻 **실험으로 확인하기** | Lighthouse·WebPageTest·DevTools·web-vitals로 직접 측정 |
| 📊 **before/after 정량 비교** | 최적화 전후 CWV 수치 + 워터폴 변화 |
| 🤔 **트레이드오프** | 이 최적화의 비용, 언제 다른 방법을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 메커니즘을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🙏 Reference

- [web.dev Core Web Vitals](https://web.dev/articles/vitals)
- [web-vitals 라이브러리 (GitHub)](https://github.com/GoogleChrome/web-vitals)
- [Optimize INP (web.dev)](https://web.dev/articles/optimize-inp)
- [WebPageTest Documentation](https://docs.webpagetest.org/)
- [Lighthouse Performance Scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)
- [High Performance Browser Networking — Ilya Grigorik](https://hpbn.co/)
- [Chrome for Developers — Performance](https://developer.chrome.com/docs/devtools/performance)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"점수를 올리는 것과, 지표가 어느 메커니즘에서 나오는지 알고 근본을 고치는 것은 다르다"**

</div>
