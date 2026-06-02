# TTFB와 서버 응답 — LCP의 하드 하한

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- TTFB가 LCP의 "하드 하한"(hard lower bound)인 이유는 무엇인가?
- TTFB는 어떤 단계로 구성되며 각 단계는 어떻게 측정/분리하는가?
- CDN PoP 분산이 TTFB를 줄이는 정확한 메커니즘은?
- `Server-Timing` 헤더로 서버 내부의 시간 소비를 어떻게 노출하는가?
- HTTP `103 Early Hints`, Streaming SSR, Edge Functions는 TTFB를 어떻게 단축하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 네트워크와 서버를 합쳐도 LCP보다 빠를 수 없다

```
LCP의 구성:
  LCP = TTFB + 리소스 발견 시간 + 리소스 다운로드 시간 + 디코드 + 페인트

  TTFB = navigation 시작 ~ HTML 첫 바이트 도착
       = DNS + TCP + TLS + request + server thinking + first byte send

  → TTFB가 800ms면 LCP는 절대 800ms 미만 불가
  → 모든 프론트엔드 최적화의 천장
```

```
TTFB가 LCP에 미치는 영향 (실측):

TTFB     LCP의 빠른 한계   현실적 LCP (잘 최적화 시)
─────────────────────────────────────────────────────
200ms    300ms             400-700ms (Good)
500ms    600ms             800-1200ms (Good)
800ms    900ms             1100-1500ms (경계)
1500ms   1600ms             1800-2500ms (Needs Improvement)
3000ms   3100ms             3500-5000ms (Poor)

→ TTFB가 좋은 LCP의 절대 기준
→ 프론트엔드 다 최적화해도 TTFB > 1초면 Good LCP 불가
```

### Web Vitals 기준 TTFB

```
좋은 TTFB (Google 권장):
  ≤ 800ms (p75)     → Good
  800ms ~ 1800ms    → Needs Improvement
  > 1800ms          → Poor
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: TTFB = 서버 응답 시간

```
❌ TTFB = "서버가 빨리 응답하는 시간" → 서버 최적화만 하면 됨
✅ TTFB = DNS + TCP + TLS + 서버 + 네트워크 = 모든 합

예:
  서버 처리: 50ms
  DNS: 100ms (콜드)
  TCP: 100ms (RTT)
  TLS: 100ms (TLS 1.3 1-RTT)
  네트워크 전송: 50ms
  → TTFB = 400ms (서버는 50ms뿐)

  서버를 0ms로 줄여도 TTFB는 350ms
  → DNS/TCP/TLS도 같이 줄여야 함 (CDN, HTTP/3, 0-RTT)
```

### Before: 모든 페이지를 SSR하면 LCP가 빨라진다

```javascript
// ❌ "SSR 하면 무조건 빠르다"
app.get('*', async (req, res) => {
  const data = await fetchAllData();     // 1.5초
  const html = renderToString(<App data={data} />);  // 0.3초
  res.send(html);
});
// → 서버 처리에 1.8초 → TTFB = 1.8초+
// → CSR이면 빈 HTML 즉시 + 데이터 fetch는 클라이언트에서
// → 어느 쪽이 LCP에 유리한지는 케이스별 분석 필요

// 잘못된 SSR:
//   "서버에서 다 만들면 클라이언트가 편하다" → TTFB 폭발
// 잘못된 CSR:
//   "빈 HTML 빠르게 보내고 클라이언트가 fetch" → 추가 왕복, 큰 JS 번들
// 올바른 접근:
//   Streaming SSR, RSC, edge functions로 균형
```

### Before: 글로벌 사용자에 단일 리전 서버

```
❌ 모든 트래픽이 us-east-1 1개 리전으로
   → 한국 사용자: 250ms RTT × 다회 = TTFB 1초+
   → 일본 사용자: 150ms RTT
   → 미국 사용자: 30ms RTT
   → 글로벌 LCP 일관성 X

✅ CDN으로 PoP 분산
   → 한국 사용자: 서울 PoP, 5ms RTT → TTFB 100ms
   → 정적 자산은 캐시 응답
   → 동적 컨텐츠는 edge function 또는 origin proxy
```

---

## ✨ 올바른 이해와 사용

### After: TTFB 분해 모니터링

```javascript
// PerformanceNavigationTiming으로 TTFB 분해
const nav = performance.getEntriesByType('navigation')[0];

const breakdown = {
  redirect:    nav.redirectEnd - nav.redirectStart,
  dnsLookup:   nav.domainLookupEnd - nav.domainLookupStart,
  tcpConnect:  nav.connectEnd - nav.connectStart,
  tlsHandshake: nav.connectEnd - nav.secureConnectionStart,
  serverWait:  nav.responseStart - nav.requestStart,
  contentDownload: nav.responseEnd - nav.responseStart,

  // 총 TTFB
  ttfb: nav.responseStart - nav.startTime,
};

console.table(breakdown);

// 분석 서버로 전송 (RUM)
navigator.sendBeacon('/rum', JSON.stringify(breakdown));
```

### After: Server-Timing 헤더로 백엔드 시간 노출

```
HTTP/2 200 OK
content-type: text/html
server-timing: db;dur=120, render;dur=45, cache;dur=8, total;dur=180
cache-control: public, max-age=60, stale-while-revalidate=600
```

```javascript
// 클라이언트에서 자동으로 PerformanceObserver에 노출됨
const entry = performance.getEntriesByType('navigation')[0];
entry.serverTiming.forEach(t => {
  console.log(`${t.name}: ${t.duration}ms`);
  // db: 120ms
  // render: 45ms
  // cache: 8ms
  // total: 180ms
});

// → 서버 내부 어디서 시간 까먹는지 RUM으로 추적 가능
```

```javascript
// Node.js Express 예시
app.get('/page', async (req, res) => {
  const t0 = performance.now();
  const data = await db.query('...');
  const t1 = performance.now();
  const html = renderToString(<Page data={data} />);
  const t2 = performance.now();

  res.set('Server-Timing',
    `db;dur=${(t1-t0).toFixed(0)}, render;dur=${(t2-t1).toFixed(0)}`
  );
  res.send(html);
});
```

---

## 🔬 내부 동작 원리

### 1. TTFB 분해 — 정확한 단계

```
브라우저 navigation 타임라인 (W3C Navigation Timing API):

navigationStart ─────┐
                     │
fetchStart           │
                     │
redirectStart ───────┤  ← 리다이렉트 (있으면)
redirectEnd          │
                     │
domainLookupStart ───┤  ← DNS 조회
domainLookupEnd      │
                     │
connectStart ────────┤  ← TCP 3-way handshake
secureConnectionStart│  ← TLS 핸드셰이크 시작
connectEnd           │  ← TCP + TLS 완료
                     │
requestStart ────────┤  ← HTTP 요청 전송
                     │
responseStart ───────┤  ← 첫 바이트 도착 (TTFB 끝!)
responseEnd          │  ← 응답 본문 완료
                     │
DOMContentLoaded     │
load                 │

TTFB = responseStart - startTime

각 단계 시간:
  DNS:    cold 50-300ms, cached 0ms
  TCP:    1 RTT (~50-200ms)
  TLS:    TLS 1.3 1-RTT, TLS 1.2 2-RTT, 0-RTT 가능
  request transfer: ~0-50ms
  server thinking:  애플리케이션 로직
  first byte send:  서버 → 첫 바이트 전송 시작
```

### 2. CDN PoP 분산의 효과

```
원본 서버 단일 (us-east-1):

한국 사용자 → us-east-1 직접:
  RTT 250ms
  TCP: 250ms × 1 = 250ms
  TLS: 250ms × 1 (TLS 1.3) = 250ms
  request + server + first byte: 100ms (서버 가까운 미국 기준)
  → TTFB: 600ms (네트워크가 대부분)

CDN with 서울 PoP:

한국 사용자 → 서울 PoP (캐시 적중):
  RTT 5ms
  TCP: 5ms
  TLS: 5ms
  request + server + first byte: 30ms
  → TTFB: 45ms

CDN with 서울 PoP (캐시 미스, origin fetch):
  RTT (user → PoP): 5ms
  RTT (PoP → origin): 200ms (백본 최적화)
  TLS user-PoP: 5ms (재사용)
  origin 처리: 100ms
  → TTFB: 약 320ms (단일 origin 직접보다 절반)
```

### 3. HTTP 103 Early Hints

```
일반 응답:
  서버: [DB query 500ms] → 200 OK + HTML
  클라이언트: HTML 받기 시작 → preload scanner → 리소스 발견
  → 리소스 다운로드 시작은 t=500ms 이후

Early Hints (103) 응답:
  서버: 즉시 103 Early Hints 전송 (preload 힌트 포함)
        ↓
        [DB query 500ms]
        ↓
        200 OK + HTML 전송
  클라이언트: 103 받자마자 → 힌트의 리소스 미리 다운로드 시작
  → 리소스 다운로드 시작이 t=0 + RTT
  → 200 OK 도착 시점에 이미 리소스 다운 진행 중
```

```http
# 서버 응답 예
HTTP/2 103 Early Hints
link: </app.css>; rel=preload; as=style
link: </hero.avif>; rel=preload; as=image; fetchpriority=high

[500ms 후]

HTTP/2 200 OK
content-type: text/html
link: </app.css>; rel=preload; as=style
link: </hero.avif>; rel=preload; as=image
<html>...</html>
```

```javascript
// Node.js (HTTP/2)
http2.createSecureServer({...}).on('stream', (stream, headers) => {
  // 즉시 103 보내기
  stream.additionalHeaders({
    ':status': 103,
    'link': '</app.css>; rel=preload; as=style, </hero.avif>; rel=preload; as=image',
  });

  // 그동안 DB 쿼리
  const html = await renderPage();

  // 200 응답
  stream.respond({ ':status': 200, 'content-type': 'text/html' });
  stream.end(html);
});
```

### 4. Streaming SSR — TTFB와 LCP를 동시에 줄이는 방법

```
일반 SSR (Buffered):
  서버: [모든 데이터 fetch + 모든 컴포넌트 렌더] = 1500ms
       → HTML 한 번에 전송
  TTFB: 1500ms (전부 만든 후 첫 바이트)

Streaming SSR (React 18 renderToPipeableStream):
  서버: <html><head>... 즉시 전송 (TTFB ~50ms)
       → 위쪽 컴포넌트부터 점진적 전송
       → Suspense 경계의 데이터 도착 시마다 stream으로 전송
  TTFB: 50ms (첫 바이트는 즉시)
  LCP: above-the-fold가 빨리 도착 → 빠름
```

```javascript
// React 18 Streaming SSR
import { renderToPipeableStream } from 'react-dom/server';

app.get('*', (req, res) => {
  const { pipe } = renderToPipeableStream(<App />, {
    bootstrapScripts: ['/main.js'],
    onShellReady() {
      // 셸(static skeleton) 준비 즉시 응답 시작
      res.setHeader('content-type', 'text/html');
      pipe(res);
    },
    onError(error) {
      console.error(error);
    },
  });
});

// 클라이언트:
// TTFB 빠름 (셸 즉시)
// Suspense fallback이 우선 표시
// 데이터 도착하면 React가 자동 hydrate
```

### 5. Edge Functions — 서버 자체를 사용자 근처로

```
일반 서버리스 (Lambda, us-east-1):
  한국 사용자 → us-east-1 Lambda 직접
  → 250ms RTT + 콜드 스타트 500ms + 처리 100ms
  → TTFB: ~850ms

Edge Function (Cloudflare Workers, Vercel Edge):
  한국 사용자 → 서울 PoP의 Worker 실행
  → 5ms RTT + 콜드 스타트 5ms (V8 isolate) + 처리 30ms
  → TTFB: ~40ms

핵심:
  - V8 isolate는 컨테이너보다 가벼움 (콜드 스타트 거의 0)
  - PoP 자체에서 실행 → 사용자와 가까움
  - DB가 멀리 있으면 DB query는 여전히 RTT
    → Cloudflare D1, Vercel KV 같은 edge DB 또는
      origin DB의 read replica를 가까운 리전에
```

```javascript
// Cloudflare Worker
export default {
  async fetch(request, env) {
    const user = await env.DB.prepare('SELECT * FROM users WHERE id = ?')
      .bind(123).first();
    return new Response(JSON.stringify(user), {
      headers: { 'content-type': 'application/json' },
    });
  },
};

// Vercel Edge Function
export const config = { runtime: 'edge' };
export default async function handler(req) {
  return new Response('Hello from edge', {
    headers: { 'content-type': 'text/plain' },
  });
}
```

### 6. 캐싱으로 TTFB 단축

```
HTML 캐싱 (CDN edge):
  cache-control: public, max-age=60, stale-while-revalidate=600
  → 첫 사용자: origin 1000ms
  → 두 번째 사용자 60초 이내: edge 캐시 30ms (TTFB 폭축)
  → 60-660초 사이: stale 즉시 반환 + 백그라운드 갱신

ISR (Incremental Static Regeneration, Next.js):
  - 빌드 시 static HTML 생성
  - revalidate=60 옵션 → 60초마다 백그라운드 재생성
  - 사용자는 항상 static HTML 받음 (TTFB ~30ms)

상세는 [Ch6 — 캐싱과 네트워크](../caching-network/) 참조
```

---

## 💻 실험으로 확인하기

### 실험 1: curl로 TTFB 분해 측정

```bash
# 단계별 시간 측정
$ curl -w "@curl-format.txt" -o /dev/null -s https://example.com/

# curl-format.txt
time_namelookup:    %{time_namelookup}\n
time_connect:       %{time_connect}\n
time_appconnect:    %{time_appconnect}\n
time_pretransfer:   %{time_pretransfer}\n
time_starttransfer: %{time_starttransfer}\n  ← TTFB
time_total:         %{time_total}\n

# 결과 예:
time_namelookup:    0.045  (DNS)
time_connect:       0.145  (DNS + TCP)
time_appconnect:    0.245  (DNS + TCP + TLS)
time_pretransfer:   0.245
time_starttransfer: 0.580  (← TTFB)
time_total:         0.625

# 단계별 시간:
# DNS: 45ms
# TCP: 100ms
# TLS: 100ms
# server wait: 335ms (starttransfer - appconnect)
# content download: 45ms
```

### 실험 2: DevTools Network 탭 Timing

```
Chrome DevTools 절차:
  1. F12 → Network → document 요청 클릭 → Timing 탭
  2. 각 단계 ms 확인:
     - Queueing
     - Stalled
     - DNS Lookup
     - Initial connection
     - SSL
     - Request sent
     - Waiting for server response (TTFB의 server thinking)
     - Content Download

  대부분 "Waiting" 시간이 길면 → 서버 최적화 필요
  "DNS/TCP/SSL" 길면 → 네트워크/CDN 최적화 필요
```

### 실험 3: Server-Timing 활용

```javascript
// 서버에서 Server-Timing 헤더 발행
app.use((req, res, next) => {
  const start = performance.now();
  res.on('finish', () => {
    const duration = performance.now() - start;
    res.setHeader('Server-Timing', `total;dur=${duration.toFixed(0)}`);
  });
  next();
});

// 클라이언트에서 RUM 수집
const obs = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.serverTiming?.length) {
      const metrics = Object.fromEntries(
        entry.serverTiming.map(t => [t.name, t.duration])
      );
      navigator.sendBeacon('/rum', JSON.stringify({
        url: entry.name,
        ttfb: entry.responseStart - entry.startTime,
        ...metrics,
      }));
    }
  }
});
obs.observe({ type: 'navigation', buffered: true });
```

---

## 📊 before/after 정량 비교

```
시나리오 1: 단일 origin → CDN으로 이동

[Before — us-east-1 단일 서버, 한국 사용자]
  DNS:    150ms (콜드)
  TCP:    250ms (RTT)
  TLS:    250ms (TLS 1.3 1-RTT)
  server: 200ms
  total TTFB: 850ms
  LCP 가능 최저: ~1200ms

[After — Cloudflare CDN with 서울 PoP, 한국 사용자]
  DNS:    20ms (자체 DNS)
  TCP:    5ms (PoP)
  TLS:    5ms (TLS 1.3 0-RTT 재방문)
  server: 30ms (edge function)
  total TTFB: 60ms
  LCP 가능 최저: ~400ms

TTFB 개선: 850 → 60 = 93% 감소
LCP 개선: ~800ms 단축 (다른 요인 동일 시)
```

```
시나리오 2: SSR 동기 fetch → Streaming SSR

[Before — Buffered SSR]
  서버 흐름:
    데이터 fetch: 800ms
    렌더링: 200ms
    HTML 만든 후 전송 시작
  TTFB: 1000ms+
  LCP: 1500-2000ms

[After — Streaming SSR]
  서버 흐름:
    셸 즉시 전송 (50ms TTFB)
    Suspense 컴포넌트는 데이터 도착 시 stream
  TTFB: 50ms (97% 감소)
  LCP: 800-1200ms (위쪽 콘텐츠 빨리 도착)
```

```
시나리오 3: Lambda → Edge Function

[Before — AWS Lambda us-east-1]
  Cold start: 500ms
  Warm execution: 100ms
  RTT (KR ↔ US): 250ms
  평균 TTFB: 800ms (cold) / 350ms (warm)

[After — Cloudflare Worker]
  Cold start: 5ms (V8 isolate)
  Execution: 50ms
  RTT (KR ↔ Seoul PoP): 5ms
  평균 TTFB: 60ms
```

---

## 🤔 트레이드오프

```
CDN:
  ✅ 글로벌 TTFB 균등화
  ✅ 정적 자산 캐시
  ❌ 비용 (트래픽 기반 과금)
  ❌ 동적 컨텐츠는 origin fetch 필요 (캐시 미스)
  → Cloudflare는 무료 tier 강함, Fastly는 캐시 정교
  → AWS CloudFront는 AWS 통합 좋음

Streaming SSR:
  ✅ TTFB 폭축, 위쪽 콘텐츠 빠른 표시
  ❌ 구현 복잡 (Suspense 경계, 에러 처리)
  ❌ SEO: 크롤러가 전체 HTML 기다리지 않을 위험 (구글은 OK)
  → React 18, Next.js App Router, Remix에서 기본 지원

Edge Functions:
  ✅ TTFB 폭축 (PoP 실행 + V8 isolate)
  ❌ Node API 제한 (Workers는 일부 Node 모듈 X)
  ❌ DB가 멀면 의미 반감 (edge DB 또는 read replica 필요)
  → 인증, A/B 테스트, redirect 같은 가벼운 로직에 적합

ISR/SSG:
  ✅ TTFB 거의 0 (static HTML)
  ❌ 동적 데이터에 부적합 (재생성 주기 필요)
  ❌ 사용자별 컨텐츠 처리 어려움
  → 마케팅 페이지, 블로그, 카탈로그에 최적

Server-Timing 노출:
  ✅ 서버 병목 RUM으로 추적 가능
  ❌ 민감 정보 노출 위험 (내부 구조)
  → 헤더 이름 추상화 (db→stage1)
```

---

## 📌 핵심 정리

```
TTFB는 LCP의 하드 하한
  LCP ≥ TTFB
  TTFB 1초면 Good LCP(2.5초) 어려움

TTFB 구성
  DNS + TCP + TLS + request + server thinking + first byte send
  네트워크 + 서버 둘 다 영향

좋은 TTFB
  ≤ 800ms (p75) → Good
  > 1800ms → Poor

CDN PoP 분산
  사용자 근처 서버 → RTT 폭축
  정적 캐시 + 동적 origin fetch 조합

Server-Timing 헤더
  server-timing: db;dur=120, render;dur=45
  PerformanceObserver로 RUM에 자동 수집

103 Early Hints
  200 응답 전에 preload 힌트 먼저 전송
  클라이언트가 리소스 미리 다운 시작

Streaming SSR
  셸 즉시 → TTFB ~50ms
  Suspense 경계로 점진 전송

Edge Functions
  V8 isolate, 콜드 스타트 ~5ms
  PoP에서 실행 → 글로벌 TTFB 균등화

캐싱 전략
  HTML CDN 캐시 (max-age + SWR)
  ISR/SSG로 static HTML
  → Ch6 캐싱 챕터 참조
```

---

## 🤔 생각해볼 문제

**Q1.** TTFB가 50ms로 매우 좋은데 LCP는 3.5초로 나쁘다. TTFB 이후 단계에서 어떤 문제들이 있을 수 있는지 단계별로 나열하라.

**Q2.** 한 페이지의 TTFB를 한국 사용자 200ms, 미국 사용자 50ms, 유럽 사용자 800ms로 RUM에서 관측했다. CDN이 모든 지역에 PoP를 가진다고 가정할 때, 이런 분포가 발생할 수 있는 이유는?

**Q3.** Streaming SSR을 도입했더니 TTFB는 70ms로 줄었는데 LCP가 오히려 늦어졌다. 가능한 원인과 디버깅 방법은?

> 💡 **해설**
>
> **Q1.** TTFB 이후 LCP까지의 단계를 모두 점검해야 한다. **(1) render-blocking CSS/JS** — `<head>`의 큰 외부 CSS나 동기 script가 첫 페인트를 1-2초 차단. critical CSS 인라인화로 해결. **(2) LCP 리소스 발견 지연** — LCP 이미지가 CSS 안의 background-image이거나 JS로 동적 삽입되어 preload scanner가 못 봄. preload + fetchpriority로 해결. **(3) LCP 이미지 크기 과다** — 모바일에 데스크톱 이미지를 줘서 다운로드 자체가 2초+. srcset + AVIF로 해결. **(4) 폰트 FOIT** — LCP가 텍스트인데 폰트 도착 대기로 페인트 보류. font-display: swap 또는 preload. **(5) JS 메인 스레드 점유** — hydration 중 main thread 블록으로 페인트 지연. defer/async + 코드 분할. **(6) 워터폴 경쟁** — HTTP/2에서 LCP 이미지가 다른 리소스와 대역폭 경쟁. fetchpriority="high". 진단 순서: Lighthouse → "Largest Contentful Paint" 항목의 4단계 분해(TTFB, load delay, load time, render delay)를 본다. load delay가 크면 (2), load time이 크면 (3), render delay가 크면 (1)(4)(5).
>
> **Q2.** 가능한 원인 여러 가지: **(1) 유럽 PoP 캐시 미스율 높음** — 트래픽이 작아서 캐시가 자주 만료, origin fetch 비율 높음. 캐시 적중률 모니터링 필요. **(2) 유럽 PoP가 origin과 멀리 있음** — origin이 us-east-1이면 유럽 PoP → origin 왕복 ~100ms 추가. origin도 multi-region으로 두거나 edge DB 사용. **(3) DNS 설정 문제** — 유럽 사용자가 잘못된 PoP로 라우팅. GeoDNS 또는 Anycast 설정 확인. **(4) TLS 핸드셰이크 차이** — 유럽 사용자가 TLS 1.2를 사용하는 경우 1-RTT 추가. TLS 1.3 강제, 0-RTT 활성화. **(5) ISP 라우팅 문제** — 일부 유럽 ISP가 BGP 라우팅 비효율. CDN 제공자 변경 또는 multi-CDN 전략. **(6) 콜드 스타트 빈도** — edge function 콜드 스타트가 트래픽 적은 PoP에서 자주 발생. keep-warm 또는 다른 PoP로 fallback. 디버깅: RUM에서 유럽 사용자만 추출해 connectStart/secureConnectionStart/requestStart 분해, WebPageTest의 유럽 위치로 직접 측정해 PoP 응답 확인.
>
> **Q3.** Streaming SSR이 TTFB는 줄여도 LCP를 늦출 수 있는 이유: **(1) 셸만 먼저 도착하고 LCP 컨텐츠는 Suspense 안에서 stream으로 늦게 도착** — 즉, "빈 셸 + 로딩 스피너"가 일찍 그려지고 진짜 LCP 콘텐츠는 데이터 도착 후 표시. LCP가 느려진 게 아니라 사용자 체감은 더 좋아졌을 수 있음. **(2) Hydration 비용** — 셸이 일찍 그려지면 클라이언트가 JS hydrate를 시작하는데, 메인 스레드 점유로 후속 페인트 지연. **(3) Layout thrashing** — Stream으로 컨텐츠가 추가될 때마다 layout 재계산. LCP가 변경되면서 측정도 변함. **(4) LCP 후보 우선순위 변경** — 셸의 큰 skeleton이 일시적으로 LCP 후보였다가, 진짜 컨텐츠 도착하면서 LCP 갱신. 진단: **(a)** LCP entry의 element를 확인 (셸 요소인가 진짜 컨텐츠인가). **(b)** Performance 탭에서 navigation 직후 stream 도착 시점을 확인 — 큰 chunk가 늦게 도착하면 그게 LCP를 늦춤. **(c)** Suspense 경계를 above-the-fold 위로 옮겨 핵심 LCP는 셸 안에 포함되게 한다. 해결: LCP 후보(히어로 이미지/텍스트)는 Suspense 밖에 두어 셸에 포함시키고, below-the-fold 데이터만 Suspense로 stream. RSC(React Server Components)에서는 LCP 영역을 클라이언트 컴포넌트 + preload로 최적화.

---

<div align="center">

**[⬅️ 이전: 이미지 LCP](./05-image-lcp.md)** | **[Chapter 3: INP의 정체 ➡️](../inp-interaction/01-what-is-inp.md)**

</div>
