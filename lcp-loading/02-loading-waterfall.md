# 로딩 워터폴 — HTML 도착에서 첫 페인트까지

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- HTML 첫 바이트가 도착한 후 첫 픽셀이 그려지기까지 어떤 단계가 순서대로 일어나는가?
- Preload Scanner가 메인 파서보다 먼저 리소스 발견을 시작하는 메커니즘은?
- CRP(Critical Rendering Path) — DOM, CSSOM, render tree, layout, paint의 데이터 흐름은?
- 워터폴 다이어그램에서 "blocking" 막대와 "non-blocking" 막대는 어떻게 구분되는가?
- HTTP/2 멀티플렉싱이 워터폴 모양을 어떻게 바꿨는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "느리다"는 한 단어 안에는 너무 많은 단계가 숨어있다

LCP가 3.5초로 측정됐다. 어디서 시간을 까먹은 걸까?

```
사용자 입력: "쇼핑몰 상품 페이지가 느려요"

가능한 원인 (전부 LCP를 늦춤):
  1. DNS 조회가 200ms     (네트워크)
  2. TCP+TLS 핸드셰이크 300ms (네트워크)
  3. 서버가 응답 만드는 데 800ms (백엔드)
  4. HTML 전송이 200ms    (네트워크)
  5. CSS 다운로드/파싱 600ms (블로킹)
  6. JS 다운로드/실행 900ms  (블로킹)
  7. 히어로 이미지 발견이 늦어서 다운로드가 1200ms부터 시작
  8. 이미지 다운로드 자체 500ms
  9. 페인트 100ms

총합: 3500ms
```

각 단계가 어떻게 직렬화되는지 모르면 "이미지 압축"만 시도하다가 효과를 못 본다 — 실제 병목이 5번 CSS이면 6번 JS이면 이미지를 줄여도 LCP는 거의 그대로다.

### 워터폴(waterfall)이라는 시각화

```
요청을 가로축(시간), 리소스를 세로축으로 늘어놓으면
"폭포수"처럼 보이는 그림 = waterfall

HTML       │█████████│
           │         │
CSS        │         │ ████████│
JS         │         │        █████│
이미지      │         │              ████████│
폰트        │         │                       ████│

각 막대 = (waiting + receiving) 시간
막대 시작 위치 = 리소스가 "발견"된 시점
```

이 모양만 보면 어디서 시간이 빠지는지 한눈에 보인다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 브라우저는 HTML을 위에서 아래로만 읽으며 리소스를 발견한다

```html
<!-- ❌ 잘못된 이해: 메인 파서가 모든 리소스를 순서대로 발견 -->
<head>
  <script src="big-lib.js"></script>   <!-- 이게 끝나야 -->
  <link rel="stylesheet" href="a.css"> <!-- 이것이 발견되고 -->
  <link rel="stylesheet" href="b.css"> <!-- 이것이 발견된다? -->
</head>

<!-- 실제: Preload Scanner가 메인 파서와 별개로 미리 스캔 -->
<!-- → big-lib.js가 다 다운/실행되기 전에 a.css, b.css 발견 -->
<!-- → 동시에 다운로드 시작 -->
```

### Before: HTTP/2니까 동시 요청 100개 보내도 빠르다

```
❌ HTTP/2 멀티플렉싱 = 무한 동시 처리?

✅ 실제:
  HTTP/2는 한 TCP 커넥션 안에서 여러 stream 동시 처리 가능
  하지만 서버 처리 능력, 우선순위, congestion window는 그대로
  → 100개 동시 요청 = 100개가 모두 느려지는 결과
  → "Round Robin"으로 대역폭 분산
  → LCP 이미지가 다른 99개와 경쟁해서 늦어짐

해결: fetchpriority="high"로 우선순위 명시 (Ch2-04 참조)
```

### Before: render-blocking이 아닌 리소스는 LCP에 영향이 없다

```html
<!-- ❌ async script는 어차피 비차단이니 안전 -->
<script async src="huge-analytics.js"></script>
<!-- → 대역폭 경쟁으로 LCP 이미지 다운로드를 늦춤 -->
<!-- → CPU 점유로 페인트 늦춤 -->
<!-- → "non-blocking"은 "공짜"가 아니다 -->
```

---

## ✨ 올바른 이해와 사용

### After: 표준 로딩 워터폴의 단계

```
[1] DNS 조회        (도메인이 처음 등장한 시점)
[2] TCP 연결        (3-way handshake)
[3] TLS 핸드셰이크  (HTTPS인 경우)
[4] 요청 전송
[5] 서버 대기 (TTFB의 핵심 — server thinking time)
[6] 응답 수신       (Content Download)
[7] 파싱/실행       (HTML/CSS/JS별로 다름)
[8] 페인트

리소스별로 [1]~[8]이 직렬/병렬 혼합으로 진행됨
같은 도메인은 [1][2][3]을 재사용 → connection reuse
```

### After: CRP(Critical Rendering Path) 데이터 흐름

```
HTML 바이트 ──→ 토큰 ──→ DOM 트리
                              ↓
                              ↓ (병합)
                              ↓
CSS 바이트 ──→ 토큰 ──→ CSSOM 트리
                              ↓
                          Render Tree (보이는 요소만)
                              ↓
                            Layout (위치/크기 계산)
                              ↓
                            Paint (픽셀 생성)
                              ↓
                            Composite (레이어 합성)
                              ↓
                            화면

차단 관계:
  CSS는 CSSOM 빌드 차단 → Render Tree 차단 → Paint 차단
  → 모든 외부 CSS는 기본적으로 "render-blocking"
  JS는 (defer/async가 아니면) DOM 파싱 차단 + CSSOM 의존
  → JS 실행 대기 = DOM 차단 = Layout 지연
```

---

## 🔬 내부 동작 원리

### 1. Preload Scanner (Blink/WebKit/Gecko 공통 패턴)

```
메인 파서:
  HTML 토큰 생성 → DOM 노드 생성 → 자식 노드 처리...
  <script src=...> 만나면 → 다운로드/실행 대기 (defer/async 아니면)
  → 그동안 파싱 멈춤

Preload Scanner (별도 스레드):
  HTML 바이트만 보고 정규식 비슷한 빠른 스캔
  <link>, <script>, <img>, <video>의 src/href 추출
  → 메인 파서가 막혀있어도 미리 리소스 다운로드 시작

효과:
  메인 파서: t=100ms ─[script wait]─ t=900ms 이후 CSS 발견
  Preload Scanner: t=110ms 즉시 CSS 발견 → t=110ms 다운로드 시작
  → 900-110 = 790ms 절약

한계:
  - JS로 동적 삽입된 리소스는 미리 발견 불가
    document.createElement('link') → preload scanner 못 봄
  - CSS @import → 첫 CSS 파싱 후 발견 (지연)
```

### 2. HTML 파싱 → DOM 트리 빌드

```javascript
// 의사 코드 — 브라우저 HTML 파서 동작
function parseHTML(bytes) {
  const stream = tokenize(bytes);          // 바이트 → 토큰
  for (const token of stream) {
    if (token.type === 'StartTag') {
      const node = createElement(token);   // DOM 노드 생성
      currentParent.appendChild(node);
      currentParent = node;
    } else if (token.type === 'EndTag') {
      currentParent = currentParent.parentNode;
    } else if (token.type === 'Text') {
      currentParent.appendChild(new TextNode(token.data));
    }

    // 동기 스크립트 만나면 파싱 중단
    if (token.tagName === 'script' && !token.async && !token.defer) {
      blockParsingUntilScriptExecutes();
      // → CSS 다운로드/실행도 차단 (스크립트가 CSSOM 의존 시)
    }
  }
}
```

### 3. CSSOM 빌드 — 왜 render-blocking인가

```
CSS는 cascade를 위해 "모든 규칙"을 알아야 한다.
한 규칙만 늦게 도착해도 그 규칙이 기존 매칭을 뒤집을 수 있음.

예:
  CSS 1번 파일: h1 { color: red }
  CSS 2번 파일: h1 { color: blue !important }  ← 늦게 도착

  → 1번만으로 paint하면 red, 2번 도착 후 blue로 다시 paint
  → Flash of Unstyled Content (FOUC) 발생
  → 브라우저: "모든 CSS 다 받고 한 번에 paint하자"

결과:
  외부 <link rel="stylesheet">는 기본적으로 render-blocking
  → CSSOM 완성 전엔 Render Tree 빌드 안 함 → Paint 안 됨
```

### 4. JavaScript의 파싱/실행 차단

```html
<!-- 동기 script — DOM 파싱 + 페인트 모두 차단 -->
<script src="lib.js"></script>
<!-- 흐름:
  1. <script> 만남 → HTML 파싱 중단
  2. lib.js 다운로드
  3. CSSOM 완성 대기 (script가 CSS 의존할 수 있으므로!)
  4. lib.js 실행
  5. HTML 파싱 재개
-->

<!-- async script — 다운로드 비차단, 실행은 도착 즉시 (HTML 파싱 차단) -->
<script async src="analytics.js"></script>
<!-- 흐름:
  1. <script> 만남 → preload scanner가 다운로드 시작
  2. HTML 파싱 계속
  3. analytics.js 도착하는 즉시 → 실행 (HTML 파싱 중단!)
  4. 실행 완료 후 HTML 파싱 재개
-->

<!-- defer script — 다운로드 비차단, 실행은 HTML 파싱 완료 후 -->
<script defer src="app.js"></script>
<!-- 흐름:
  1. <script> 만남 → 다운로드 시작
  2. HTML 파싱 계속, defer script는 큐에 적재
  3. HTML 파싱 완료 (DOMContentLoaded 직전)
  4. defer script들을 선언 순서대로 실행
-->
```

### 5. 페인트 단계 — 픽셀 생성

```
Render Tree + Layout 정보 → Painter
  → 각 노드에 대해 paint instruction 생성
    (DrawRect, DrawText, DrawImage 등)
  → 레이어별로 분리 (will-change, transform, position:fixed 등)
  → GPU에 텍스처 업로드
  → Compositor가 레이어 합성 → 최종 화면 비트맵

First Contentful Paint (FCP):
  첫 콘텐츠(텍스트/이미지) 페인트 완료
  → CSSOM + DOM이 합쳐진 후 첫 paint

Largest Contentful Paint (LCP):
  뷰포트 내 가장 큰 콘텐츠가 페인트된 시점
  → 이미지면: 이미지 다운로드 + 디코드 + 페인트
  → 텍스트면: 폰트 로드 + 폰트 디코드 + 페인트
```

### 6. HTTP/1.1 vs HTTP/2 워터폴 차이

```
HTTP/1.1:
  - 도메인당 동시 연결 6개 제한 (브라우저)
  - 7번째 리소스부터 큐 대기
  - 워터폴이 "계단식"으로 늦어짐

  CSS    │█████████│
  JS     │█████████│
  img1   │█████████│
  img2   │█████████│
  img3   │█████████│
  img4   │█████████│  ← 6번째까지 병렬
  img5   │         │█████████│  ← 7번째는 대기
  img6   │         │█████████│

HTTP/2 (멀티플렉싱):
  - 한 커넥션에서 무제한 stream
  - 워터폴이 "평평"하게 시작
  - 단, 대역폭은 분산됨 (병목으로 작용)

  CSS    │██████│
  JS     │██████│
  img1   │██████│
  img2   │██████│
  img3   │██████│
  img4   │██████│
  img5   │██████│  ← 모두 동시 시작
  img6   │██████│
  → 모든 리소스가 60% 속도로 느려질 수 있음
  → 우선순위 (priority hint, fetchpriority) 더 중요해짐
```

> 더 깊은 브라우저 렌더링 파이프라인은 별도 레포 [browser-rendering-deep-dive](../README.md)에서 다룬다.

---

## 💻 실험으로 확인하기

### 실험 1: DevTools Network 탭 워터폴 분석

```
Chrome DevTools 절차:
  1. F12 → Network 탭
  2. "Disable cache" 체크
  3. 새로고침 (Cmd+R)
  4. 워터폴 컬럼 마우스 호버 → 단계별 시간 표시

각 막대 구간:
  ▓ Queueing        (브라우저 내부 큐 대기)
  ▓ Stalled         (커넥션 대기)
  ▓ DNS Lookup
  ▓ Initial connection (TCP)
  ▓ SSL              (TLS)
  ▓ Request sent
  ▓ Waiting (TTFB)   ← 서버 thinking time
  ▓ Content Download ← 응답 바이트 수신

  ↑ 어디가 가장 긴 부분인지가 핵심 신호
```

### 실험 2: Performance 탭으로 CRP 시각화

```
Chrome DevTools 절차:
  1. F12 → Performance 탭
  2. 새로고침 아이콘 클릭 → 자동 기록
  3. 결과에서 다음 트랙 확인:
     - "Network" 행 → 워터폴
     - "Frames" 행 → 페인트 발생 시점
     - "Main" 행 → 파싱/실행/스타일/레이아웃/페인트
  4. "Timings" 행에서 FCP, LCP 마커 클릭 → 해당 시점 메인 스레드 활동 확인

핵심 관찰:
  - Long Yellow Block ("Parse HTML")
  - Long Purple Block ("Recalculate Style", "Layout")
  - Long Green Block ("Paint", "Composite Layers")
```

### 실험 3: WebPageTest로 실제 사용자 환경 시뮬레이션

```
webpagetest.org 사용:
  1. URL 입력
  2. Test Location, Connection Type 선택 (예: "Mobile 3G")
  3. Run Test
  4. Waterfall View 확인
  5. "Image Analysis" 탭 → LCP 이미지 분해

워터폴에서 보이는 표시:
  검은 세로선 = Start Render
  녹색 세로선 = First Contentful Paint
  주황 세로선 = Largest Contentful Paint
  보라 세로선 = DOMContentLoaded
  파랑 세로선 = onLoad

병목 진단:
  - "Wait" (회색) 길면 → 서버 응답 느림 (TTFB 문제)
  - "Download" (녹색) 길면 → 리소스 크기 또는 대역폭 문제
  - LCP 막대 시작이 늦으면 → 발견 지연 (preload로 해결)
```

---

## 📊 before/after 정량 비교

```
시나리오: 같은 페이지를 두 가지 네트워크로 로드 (HTTP/2, TTFB 200ms)

[Before — 모든 리소스가 기본 우선순위]
t=0         Navigation
t=200       HTML 첫 바이트 (TTFB)
t=250       HTML 다운로드 완료
t=260       Preload Scanner: CSS, JS, hero.jpg 발견
t=260-700   CSS 다운로드 (440ms, 80KB)
t=260-900   JS 다운로드 (640ms, 200KB) — 같은 대역폭 경쟁
t=260-1100  hero.jpg 다운로드 (840ms, 300KB) — 대역폭 분산
t=720       CSSOM 빌드 완료
t=920       JS 실행 완료
t=1110      hero.jpg 디코드 완료
t=1150      LCP 페인트   ← LCP = 1150ms

[After — fetchpriority="high" on hero.jpg, deferred JS]
t=0         Navigation
t=200       HTML 첫 바이트
t=250       HTML 다운로드 완료
t=260       hero.jpg 우선 발견 → 우선 다운로드
t=260-560   hero.jpg 다운로드 (300ms, 우선순위 100%)
t=260-680   CSS 다운로드 (420ms)
t=260-800   JS 다운로드 (defer라 페인트 미차단)
t=580       hero.jpg 디코드
t=700       CSSOM 완성
t=720       LCP 페인트   ← LCP = 720ms

개선: 1150ms → 720ms (430ms, 37% 단축)
```

```
HTTP/1.1 vs HTTP/2 같은 페이지 (15개 리소스):

HTTP/1.1:
  도메인당 6 연결 제한
  7번째 리소스 대기 → 워터폴이 두 단계로
  총 시간 ~ 3.2초

HTTP/2:
  모두 동시 시작, 대역폭 공유
  대형 LCP 이미지가 작은 아이콘들과 대역폭 경쟁
  총 시간 ~ 2.4초
  단, fetchpriority="high" 없으면 LCP는 거의 그대로

HTTP/3 (QUIC):
  TLS 1.3 + 0-RTT (재방문 시)
  Head-of-line blocking 제거 (UDP)
  손실 환경(모바일)에서 더 강함
```

---

## 🤔 트레이드오프

```
워터폴 최적화 vs 코드 분할:
  ✅ 큰 번들 1개 → 워터폴 짧음 (다운로드 1번)
  ❌ 큰 번들 1개 → 첫 페이지에 불필요한 코드 포함
  ✅ 코드 분할 → 첫 페이지에 필요한 만큼만
  ❌ 코드 분할 → 워터폴 길어짐 (여러 chunk 순차 발견)
  → 라우트 단위 분할 + 진입 chunk는 preload 권장

도메인 분산 (sharding):
  HTTP/1.1 시대: 도메인 늘려 6 연결 제한 우회
  HTTP/2 시대: 안티패턴 (DNS/TLS 비용만 증가)
  → 단일 도메인 + HTTP/2 권장
  → 단, CDN/이미지 서버는 분리 (오리진 부담 완화)

inline vs external CSS:
  ✅ critical CSS inline → 추가 왕복 없이 즉시 paint
  ❌ inline → 캐시 불가, HTML 크기 증가
  → critical만 inline, 나머지는 external (Ch2-03)
```

---

## 📌 핵심 정리

```
표준 로딩 단계
  DNS → TCP → TLS → request → server wait (TTFB)
  → content download → parse → execute → paint

CRP 데이터 흐름
  HTML → DOM,  CSS → CSSOM,  둘 다 완성 → Render Tree → Layout → Paint

Preload Scanner
  메인 파서와 별개 스레드
  HTML 바이트에서 src/href 빠르게 추출
  → 동기 스크립트가 막아도 후속 리소스 미리 다운로드

JS 로딩 모드
  동기: HTML 파싱 + CSSOM 차단 (worst)
  async: 다운로드 비차단, 실행은 도착 즉시 (HTML 파싱 차단)
  defer: 다운로드 비차단, 실행은 HTML 파싱 완료 후 (best for general use)
  type=module: 기본 defer 동작

HTTP/2 멀티플렉싱
  ✅ 동시 stream 무제한
  ❌ 대역폭 분산으로 LCP가 작은 리소스에 밀릴 수 있음
  → fetchpriority로 명시 (Ch2-04)

워터폴에서 병목 진단
  Wait (회색) 길면 → TTFB (Ch2-06)
  Download 길면 → 리소스 크기 또는 대역폭
  막대 시작 늦으면 → 발견 지연 (preload, Ch2-04)
```

---

## 🤔 생각해볼 문제

**Q1.** `<head>`에 `<script src="big.js"></script>`(동기 1MB)와 `<link rel="stylesheet" href="small.css">`(10KB)이 순서대로 있다. Preload Scanner가 있는 환경에서 CSS 다운로드는 JS 다운로드/실행이 끝날 때까지 기다리는가?

**Q2.** HTTP/2 환경에서 16개의 작은 이미지(각 50KB)와 1개의 LCP 이미지(500KB)를 동시에 요청하면, LCP 이미지가 단독 요청 대비 몇 배 늦어지는가? 어떤 방법으로 이를 완화하는가?

**Q3.** `<head>`에 외부 CSS가 있는데 그 CSS가 한국 서버의 다른 도메인(`https://static.example.kr/main.css`)에 있다. 첫 페인트가 늦어지는 단계별 원인을 모두 나열하라.

> 💡 **해설**
>
> **Q1.** CSS 다운로드는 기다리지 않는다. Preload Scanner는 메인 파서와 독립적으로 동작하므로 `<script>` 발견 즉시 다운로드 큐에 넣고, 동시에 그 뒤의 `<link rel="stylesheet">`도 발견해 다운로드를 시작한다. 두 리소스는 동시에 다운로드된다. 단, **실행/적용 순서는 다르다**: JS 다운로드 완료 후 → CSSOM 완성 대기 → JS 실행 → HTML 파싱 재개. CSS는 다운로드는 동시지만 그 적용(CSSOM 빌드)도 함께 진행되어 JS 실행 시점에 CSSOM이 이미 준비되어 있을 수 있다. 핵심 차이: "다운로드 시작 시점"과 "실행 차단" 두 개념은 분리해서 봐야 한다. 워터폴에서 두 막대가 동시에 시작하는 모습으로 확인 가능하다.
>
> **Q2.** LCP 이미지는 단독 요청 대비 약 2~3배 늦어진다. HTTP/2는 한 TCP 커넥션의 대역폭을 stream들에 분배한다. 17개 stream이 같은 가중치(기본)면 LCP 이미지는 1/17 = 6%의 대역폭만 받게 되는 단순 모델인데, 실제로는 HTTP/2 우선순위와 BBR/CUBIC 같은 congestion control이 영향을 미친다. Chrome은 이미지를 "Low" 우선순위로 기본 분류하므로 LCP 이미지도 그 안에서 라운드로빈된다. 완화 방법: (1) **`fetchpriority="high"`**를 LCP 이미지에 부여 — Chrome이 우선순위를 "High"로 격상해 대역폭을 우선 할당. (2) 작은 아이콘들을 **CSS sprite**나 **인라인 SVG**로 통합해 stream 수 감소. (3) **`loading="lazy"`**를 below-the-fold 이미지에 적용해 LCP 시점에 경쟁하지 않게 함. (4) `preload`로 LCP 이미지를 워터폴 앞단으로. 실측: 같은 페이지에서 fetchpriority 적용 전후 LCP가 30~50% 차이 나는 경우가 많다.
>
> **Q3.** 단계별 추가 비용: **(1) DNS 조회** — `static.example.kr`이 메인 도메인과 다르므로 새 DNS lookup (~20-200ms 모바일). **(2) TCP 3-way handshake** — 새 TCP 커넥션 (~RTT 1회, 100ms). **(3) TLS 핸드셰이크** — TLS 1.3이라도 1-RTT, TLS 1.2면 2-RTT (~100-300ms). **(4) HTTP 요청 전송 + 서버 대기** — TTFB (~100-500ms). **(5) CSS 다운로드** — 본 콘텐츠. **(6) CSSOM 빌드** — 도착 후 파싱. 이 6단계가 첫 페인트를 차단하는데, (1)~(3)은 **새 origin이라는 이유만으로** 추가된다. 메인 HTML 도메인의 CSS면 connection reuse로 (1)~(3) 생략된다. 완화책: (a) `<link rel="preconnect" href="https://static.example.kr">`를 HTML 최상단에 두어 (1)~(3)을 백그라운드에서 미리 처리. (b) Critical CSS는 인라인화. (c) CSS 자체를 메인 도메인에서 서빙. 모바일 3G에서는 새 origin 한 번이 LCP를 500~800ms 늘리는 일이 흔하다.

---

<div align="center">

**[⬅️ 이전: LCP의 정체](./01-what-is-lcp.md)** | **[렌더 차단 리소스 ➡️](./03-render-blocking.md)**

</div>
