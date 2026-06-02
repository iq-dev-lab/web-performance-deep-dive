# Service Worker 캐싱 — 5가지 전략과 Workbox, 무효화의 함정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Service Worker는 HTTP 캐시 위에 있는 별도 캐시 계층인가, 같은 것인가?
- Cache-First / Network-First / Stale-While-Revalidate 5가지 전략은 어떤 자원에 적합한가?
- Workbox의 precaching과 runtime caching은 어떻게 다른가?
- `skipWaiting`과 `clients.claim`이 왜 위험할 수 있는가?
- 한 번 잘못 배포한 SW가 사용자 브라우저를 영구 freeze시키는 시나리오는?
- SW 캐시는 `Cache-Control`을 자동으로 따르는가?

---

## 🔍 왜 이게 존재하는가

### 문제: HTTP 캐시만으로는 오프라인 지원과 정교한 캐시 정책이 불가능하다

```
HTTP 캐시의 한계:
  - 정책이 응답 헤더로만 표현 가능 (max-age, etag, vary)
  - 오프라인 폴백 불가능 (캐시 미스 → 네트워크 → 실패 → 에러)
  - 응답을 보고 동적으로 캐시할지 결정 못함
  - 어떤 자원이 어디에 캐시되었는지 JS에서 조회 불가

Service Worker는:
  - 브라우저와 네트워크 사이의 프록시 (JS로 작성)
  - fetch 이벤트를 가로채 응답을 직접 결정
  - Cache API로 명시적인 키-값 캐시 관리
  - 오프라인 시 캐시에서 응답 가능
  - "캐시 우선 / 네트워크 우선 / 둘 다 시도" 등 전략을 코드로 표현
```

```
요청 흐름 (SW 등록 시):
  
  브라우저 fetch 
     ↓
  Service Worker (fetch 이벤트 가로채기)
     ↓ event.respondWith(...) 호출 안 하면 →
  브라우저 HTTP 캐시
     ↓ 미스 시 →
  네트워크 → CDN → Origin

SW가 event.respondWith()로 응답하면 브라우저 HTTP 캐시는 거치지 않는다.
SW가 fetch()를 호출하면 그제서야 HTTP 캐시 → 네트워크로 위임된다.
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: SW에 모든 응답을 무조건 캐시한다

```javascript
// ❌ 가장 위험한 패턴
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(cached => {
      return cached || fetch(event.request).then(response => {
        const clone = response.clone();
        caches.open('v1').then(cache => cache.put(event.request, clone));
        return response;
      });
    })
  );
});

// 문제 1: POST/PUT 등 비-GET도 캐시 시도 → 에러 (Cache API는 GET만 지원)
// 문제 2: 4xx/5xx도 캐시 → 사용자가 영구히 에러 페이지 봄
// 문제 3: API 응답이 캐시되어 stale 데이터 영구 노출
// 문제 4: 캐시 무효화 전략 없음 → 영원히 v1만 사용
// 문제 5: opaque response (CORS 없는 cross-origin)도 캐시 → 디스크 폭발
```

### Before: skipWaiting + clients.claim을 무조건 활성화한다

```javascript
// ❌ "새 SW가 즉시 활성화되면 좋겠지"
self.addEventListener('install', event => {
  self.skipWaiting();  // 기존 SW를 즉시 종료
});

self.addEventListener('activate', event => {
  event.waitUntil(clients.claim());  // 열려있는 탭들 즉시 새 SW로 전환
});

// 문제: 사용자가 이미 페이지를 열어둔 상태
//   → 옛 HTML이 옛 JS를 import하던 중
//   → 새 SW가 활성화되어 새 자산만 캐시
//   → 옛 HTML이 가리키는 옛 JS는 캐시 미스 + 네트워크에서도 사라짐
//   → 페이지 break (chunk load error)
//
// 안전한 패턴: 새 SW는 대기시키고 사용자가 새로고침할 때 활성화
```

### Before: SW가 Cache-Control을 자동으로 존중한다고 믿는다

```javascript
// 응답 헤더에 max-age=60이 있는데...
const res = await fetch('/api/articles');
await cache.put('/api/articles', res);

// SW의 cache.match()는 max-age 무시!
// 한 번 캐시되면 cache.delete() 호출 전까지 영구 보관
// 캐시 만료 로직은 직접 구현해야 함

// 올바른 패턴:
// - 응답에 별도 timestamp 헤더 추가
// - cache.match() 후 만료 검사 → 만료면 다시 fetch
// - 또는 Workbox 사용 (CacheExpiration 플러그인이 자동 처리)
```

---

## ✨ 올바른 이해와 사용

### After: 5가지 캐시 전략 매트릭스

```
전략                     | 사용 시나리오                          | 동작
─────────────────────────────────────────────────────────────────────────────
Cache-First              | 해시된 정적 자산                       | 캐시 있으면 즉시
                        | (영구 불변)                            | 없으면 네트워크 → 캐시
                                                                  
Network-First            | HTML, API (최신 우선)                  | 네트워크 먼저
                        |                                        | 실패 시 캐시 폴백
                                                                  
Stale-While-Revalidate   | 이미지, 비-critical API                | 캐시 즉시 반환
                        | (즉시성 + 최신성 절충)                  | 백그라운드 갱신
                                                                  
Cache-Only               | 사전 precache된 앱 쉘                  | 캐시만 보고 네트워크 안 감
                        |                                        | 미스면 에러
                                                                  
Network-Only             | POST, 결제, 인증                       | 항상 네트워크만
                        | (캐시 절대 안 됨)                       | 캐시 사용 안 함
```

### After: Workbox로 안전한 SW 작성

```javascript
// sw.js — Workbox 7+
import { precacheAndRoute, cleanupOutdatedCaches } from 'workbox-precaching';
import { registerRoute } from 'workbox-routing';
import {
  CacheFirst, NetworkFirst, StaleWhileRevalidate, NetworkOnly
} from 'workbox-strategies';
import { ExpirationPlugin } from 'workbox-expiration';
import { CacheableResponsePlugin } from 'workbox-cacheable-response';

// [1] Precache — 빌드 시 manifest 주입
// 해시된 URL이라 v3 배포 시 새 manifest로 교체 → 자동 무효화
precacheAndRoute(self.__WB_MANIFEST);
cleanupOutdatedCaches();  // 옛 버전 캐시 정리

// [2] HTML — Network-First (새 콘텐츠 우선, 오프라인 폴백)
registerRoute(
  ({ request }) => request.mode === 'navigate',
  new NetworkFirst({
    cacheName: 'html-v1',
    networkTimeoutSeconds: 3,  // 3초 안에 응답 없으면 캐시 폴백
    plugins: [
      new CacheableResponsePlugin({ statuses: [200] }),
      new ExpirationPlugin({ maxAgeSeconds: 60 * 60 * 24 })  // 24h
    ]
  })
);

// [3] API — Stale-While-Revalidate
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/public/'),
  new StaleWhileRevalidate({
    cacheName: 'api-v1',
    plugins: [
      new CacheableResponsePlugin({ statuses: [200] }),
      new ExpirationPlugin({
        maxAgeSeconds: 60 * 5,
        maxEntries: 100  // 100개 초과 시 LRU 제거
      })
    ]
  })
);

// [4] 이미지 — Cache-First (긴 TTL)
registerRoute(
  ({ request }) => request.destination === 'image',
  new CacheFirst({
    cacheName: 'images-v1',
    plugins: [
      new CacheableResponsePlugin({ statuses: [0, 200] }),  // 0 = opaque
      new ExpirationPlugin({
        maxAgeSeconds: 60 * 60 * 24 * 30,  // 30일
        maxEntries: 200,
        purgeOnQuotaError: true  // 스토리지 부족 시 자동 정리
      })
    ]
  })
);

// [5] 결제 등 민감 API — Network-Only
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/payment/'),
  new NetworkOnly()
);

// [6] 안전한 업데이트 흐름
self.addEventListener('message', event => {
  if (event.data?.type === 'SKIP_WAITING') {
    self.skipWaiting();  // 사용자가 명시적으로 동의했을 때만
  }
});
```

### After: 사용자에게 새 SW 안내

```javascript
// 메인 앱 코드
import { Workbox } from 'workbox-window';

if ('serviceWorker' in navigator) {
  const wb = new Workbox('/sw.js');

  wb.addEventListener('waiting', () => {
    // 새 SW가 대기 중 → 사용자에게 알림
    showToast('새 버전이 준비됐어요', {
      action: '새로고침',
      onAction: () => {
        wb.messageSkipWaiting();  // SW에 SKIP_WAITING 메시지
        wb.addEventListener('controlling', () => window.location.reload());
      }
    });
  });

  wb.register();
}
```

---

## 🔬 내부 동작 원리

### 1. Service Worker 생명주기

```
[Installing]
  navigator.serviceWorker.register('/sw.js') 호출
  → 브라우저가 /sw.js 다운로드 (캐시되지 않은 새 버전이면)
  → install 이벤트 발생 → precache 등 초기 작업
  → install 성공 시 [Installed/Waiting] 상태

[Waiting]
  기존 SW가 control 중인 페이지가 모두 닫힐 때까지 대기
  (또는 skipWaiting() 호출 시 즉시 활성화)

[Activating]
  activate 이벤트 발생 → 옛 캐시 정리, 마이그레이션
  → 활성화 완료 시 [Active]

[Active]
  fetch, message, push 등 이벤트 처리
  → 페이지 control (다음 페이지 로드부터)
  → clients.claim() 호출 시 현재 열린 페이지들도 즉시 control

[Redundant]
  새 SW로 교체되거나 unregister됨

업데이트 트리거:
  - 24시간마다 또는 페이지 네비게이션 시 sw.js 자동 재요청
  - sw.js의 바이트가 1바이트라도 다르면 새 버전으로 인식
  - HTTP cache가 sw.js를 캐시하면 업데이트 안 됨 → max-age=0 권장
```

### 2. fetch 이벤트와 respondWith

```javascript
self.addEventListener('fetch', event => {
  // event.request: Request 객체
  // event.respondWith(Response 또는 Promise<Response>)
  
  // respondWith 호출 안 하면 → 브라우저가 평소대로 처리 (HTTP cache → network)
  // respondWith 호출하면 → SW가 응답 책임
  
  if (event.request.url.endsWith('.png')) {
    event.respondWith(handleImage(event.request));
  }
  // else: 브라우저에 위임
});

async function handleImage(request) {
  const cache = await caches.open('images-v1');
  const cached = await cache.match(request);
  if (cached) return cached;
  
  const response = await fetch(request);  // 여기서 HTTP cache → network
  if (response.ok) {
    cache.put(request, response.clone());  // 응답은 한 번만 읽을 수 있음
  }
  return response;
}
```

### 3. Cache API의 매칭 규칙

```javascript
// Cache.match()는 Request 또는 URL로 조회
// 기본적으로 method, URL, vary 헤더를 모두 비교

await cache.match('/api/articles');  // URL만으로 조회
await cache.match(request);          // Request 객체 (헤더 포함)

// 옵션:
await cache.match(request, {
  ignoreSearch: true,    // 쿼리스트링 무시
  ignoreMethod: true,    // method 무시 (POST도 GET 캐시와 매칭)
  ignoreVary: true       // Vary 헤더 무시
});

// 캐시 키는 strictly URL + method
// HTTP 캐시처럼 ETag/max-age로 자동 검증되지 않음
// → 만료, 검증 로직 직접 구현 필요
```

### 4. precaching의 안전한 무효화

```javascript
// Workbox precache manifest 형식
self.__WB_MANIFEST = [
  { url: '/index.html',    revision: 'a8f3c9' },
  { url: '/app.7b4e1a.js', revision: null },  // 파일명에 해시 → revision 불필요
  { url: '/styles.css',    revision: 'd2e5f1' }
];

// 새 빌드 시 manifest가 갱신되면:
// - 같은 URL + 다른 revision → 새 버전으로 캐시 교체
// - 새 URL → 새로 캐시
// - 사라진 URL → 다음 activate에서 정리
// 
// 핵심: precache는 SW install 단계에서 모두 다운로드 완료
// → 일부 자원만 다운로드된 어중간한 상태 없음 (원자성)
```

### 5. opaque response의 함정

```javascript
// cross-origin fetch (CORS 없음)
const response = await fetch('https://other.example.com/image.png', { mode: 'no-cors' });
// response.status = 0, response.body = opaque
// → JS에서 본문 읽기 불가, 헤더 검사 불가
// → 그래도 cache.put() 가능

cache.put(request, response);

// 문제:
// 1. opaque response는 실제 크기와 무관하게 ~7MB로 quota 차감 (Chrome)
// 2. 100개 opaque 이미지 → 700MB로 계산되어 quota 초과 → 캐시 실패
// 3. 에러도 opaque로 캐시 (status 0이라 구분 불가)
//
// 해결:
// - CacheableResponsePlugin({ statuses: [0, 200] }) 명시
// - purgeOnQuotaError: true로 자동 정리
// - 가능하면 CORS 활성화 (Access-Control-Allow-Origin)
```

### 6. SW 자체의 HTTP 캐싱

```http
# ❌ sw.js를 길게 캐시하면 업데이트 안 됨
Cache-Control: max-age=3600

# ✅ sw.js는 항상 재검증
Cache-Control: no-cache, max-age=0

# 브라우저는 sw.js를 24시간마다 자동 재요청하지만, 
# 사용자 활성 사용 시 더 자주 체크.
# 강제 빠른 갱신이 필요하면 max-age=0 보장
```

---

## 💻 실험으로 확인하기

### 실험 1: 캐시 상태 검사

```javascript
// 콘솔에서 직접 실행
(async () => {
  const cacheNames = await caches.keys();
  console.log('Caches:', cacheNames);
  
  for (const name of cacheNames) {
    const cache = await caches.open(name);
    const keys = await cache.keys();
    console.log(`${name}: ${keys.length} entries`);
    keys.slice(0, 5).forEach(req => console.log('  ', req.url));
  }
})();
```

### 실험 2: SW 강제 새로고침 (사용자/개발자)

```javascript
// DevTools → Application → Service Workers
//   Update on reload 체크 (개발 시)
//   skipWaiting 버튼으로 대기 중 SW 즉시 활성화

// 코드로 강제 업데이트
const reg = await navigator.serviceWorker.getRegistration();
await reg.update();  // sw.js 재다운로드 시도

// 모든 SW 제거 (최후의 수단)
const regs = await navigator.serviceWorker.getRegistrations();
await Promise.all(regs.map(r => r.unregister()));
const cacheNames = await caches.keys();
await Promise.all(cacheNames.map(n => caches.delete(n)));
```

### 실험 3: 오프라인 동작 확인

```javascript
// 1) 페이지 정상 방문 → SW가 자원 캐시
// 2) DevTools → Network → Offline 체크
// 3) 새로고침 → 캐시에서 응답
// 4) DevTools → Application → Cache Storage에서 확인

// Network-First 전략 확인
// Offline 상태에서 API 호출 → 캐시된 마지막 응답 반환
fetch('/api/articles').then(r => r.json()).then(console.log);
```

### 실험 4: 무효화 함정 재현

```javascript
// 잘못된 SW를 배포 (캐시 영구 freeze)
self.addEventListener('install', e => self.skipWaiting());
self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(c => c || fetch(e.request))
  );
});

// 사용자가 한 번 방문 → SW 등록 → 자원 캐시
// 이후 SW를 수정해도 sw.js가 캐시되어 업데이트 안 됨
// + 모든 자원이 캐시되어 영원히 v1만 보임

// 복구 어려움:
//   - 사용자가 직접 캐시 비우기 (Application 탭)
//   - 또는 새 SW를 배포하면서 self.registration.unregister() 호출
//   - 또는 도메인 변경
```

### 실험 5: Workbox로 안전 패턴

```bash
# 빌드 시 manifest 자동 생성
npm install -D workbox-build workbox-window

# workbox.config.js
module.exports = {
  globDirectory: 'dist/',
  globPatterns: ['**/*.{html,js,css,woff2,png,svg}'],
  swSrc: 'src/sw.js',
  swDest: 'dist/sw.js',
  maximumFileSizeToCacheInBytes: 5 * 1024 * 1024
};

# 빌드 후 sw.js에 __WB_MANIFEST가 자동 주입됨
npx workbox injectManifest workbox.config.js
```

---

## 📊 before/after 정량 비교

```
시나리오: 뉴스 앱, 메인 페이지(HTML+JS+CSS+이미지 8개) 재방문

[Before — SW 없음, HTTP 캐시만]
  HTML 재검증: 304 응답, 100ms
  JS/CSS: from disk cache, 즉시
  이미지: from disk cache, 즉시
  API 호출: 매번 네트워크 200ms
  총 LCP: 350ms
  오프라인: 완전 실패

[After A — SW + Cache-First (자산) + Network-First (HTML/API)]
  HTML: 네트워크 우선 → 같음 (~100ms)
  자산: SW 캐시 즉시 (HTTP 캐시보다 약간 빠름, ~5ms)
  API: 네트워크 우선 → 200ms (오프라인 시 캐시 폴백)
  총 LCP: 200ms
  오프라인: 자산은 보임, API는 마지막 응답 (시각적으로 거의 정상)

[After B — A + Stale-While-Revalidate (API)]
  API: 캐시 즉시 반환 + 백그라운드 갱신
  체감 응답: 5ms
  총 LCP: 80ms (HTML도 네트워크 평시)
  → 다음 인터랙션부터 신선한 데이터

[After C — B + precache (앱 쉘)]
  앱 쉘(HTML 골격, 메인 JS/CSS): install 시 다운로드
  메인 페이지 첫 방문 이후: 모든 자원 precache
  완전 오프라인 동작 (PWA)
  Cold LCP: 80ms (모든 자원 캐시)

PWA 효과 (실측):
  Twitter Lite: 65% 데이터 절감, p50 TTI 30% 단축
  Pinterest: SW + precache로 mobile bounce rate 40% 감소
```

---

## 🤔 트레이드오프

```
Service Worker 도입:
  ✅ 오프라인 지원
  ✅ 정교한 캐시 전략 (코드로 표현)
  ✅ PWA 기반 (홈 화면 추가, 푸시 등)
  ❌ 복잡도 (생명주기, 업데이트 흐름)
  ❌ 잘못 배포 시 복구 어려움 (사용자 캐시 freeze)
  ❌ 디버깅 난이도 (DevTools 익숙해져야 함)

Cache-First:
  ✅ 가장 빠름 (RTT 0)
  ❌ 옛 콘텐츠 노출 가능
  → 해시된 정적 자산에만

Network-First:
  ✅ 항상 최신
  ❌ 네트워크 느리면 체감 느림
  → networkTimeoutSeconds로 폴백 시간 제어

Stale-While-Revalidate:
  ✅ 즉시 + 백그라운드 갱신
  ❌ 한 박자 늦은 데이터 (다음 요청에 반영)
  → 약간의 stale 허용 가능한 데이터

skipWaiting + clients.claim:
  ✅ 새 SW가 즉시 활성화
  ❌ 열린 탭의 옛 HTML이 캐시 미스 → chunk load error
  → 사용자 동의 후 수동 활성화 권장

precache:
  ✅ 완전 오프라인, 첫 방문 후 모든 자원 보장
  ❌ 첫 방문 시 대용량 다운로드 (수 MB)
  → 앱 쉘과 critical 자원만 precache
```

---

## 📌 핵심 정리

```
Service Worker의 위치
  브라우저와 네트워크 사이의 JS 프록시
  fetch 이벤트를 가로채 응답을 결정

5가지 캐시 전략
  Cache-First           해시 자산
  Network-First         HTML, 최신성 중요 API
  Stale-While-Revalidate  이미지, 비-critical API
  Cache-Only            precache된 앱 쉘
  Network-Only          결제, 인증

SW 캐시 ≠ HTTP 캐시
  Cache API는 Cache-Control 자동 적용 안 함
  만료/검증 로직 직접 구현 또는 Workbox 사용

Workbox 권장
  precacheAndRoute + cleanupOutdatedCaches로 안전한 무효화
  ExpirationPlugin으로 maxAge/maxEntries 관리
  CacheableResponsePlugin으로 status 화이트리스트

생명주기 함정
  skipWaiting + clients.claim 무조건 ON → 위험
  사용자 동의 후 수동 활성화 권장
  sw.js는 Cache-Control: no-cache (업데이트 보장)

무효화의 함정
  잘못된 SW 한 번 배포 → 사용자 캐시 영구 freeze 가능
  복구 어려움 → 신중하게 배포, 테스트 환경 필수
```

---

## 🤔 생각해볼 문제

**Q1.** Network-First 전략에서 `networkTimeoutSeconds`를 설정하지 않으면 어떤 문제가 발생하는가? 적정값은 무엇이며 왜 그 값인가?

**Q2.** SW가 등록된 사이트에서 사용자가 첫 방문 후 새 배포가 일어나 옛 JS chunk가 origin에서 삭제됐다. 사용자가 페이지를 열어둔 채로 SPA 라우팅을 하면 어떤 일이 벌어지는가? 어떻게 방어해야 하는가?

**Q3.** Cache-First 전략으로 이미지를 캐시하고 `ExpirationPlugin({ maxAgeSeconds: 30일 })`을 적용했다. 사용자가 같은 페이지를 31일 만에 방문하면 어떤 일이 발생하는가? 만료된 캐시 항목은 언제, 어떻게 제거되는가?

> 💡 **해설**
>
> **Q1.** `networkTimeoutSeconds` 미설정 시 SW는 네트워크 응답을 무한정 기다린다. 사용자가 약한 네트워크(예: 지하철, 약한 셀룰러) 환경에 있으면 페이지가 영원히 로딩 상태로 멈춘다. Network-First의 본래 의도(빠르면 네트워크, 느리면 캐시 폴백)가 무력화된다. 적정값은 3초 — 사용자 인내심의 한계(보통 2~3초)에 맞춘다. 너무 짧으면(1초) 정상 네트워크에서도 캐시 폴백이 자주 발생해 stale 데이터 노출 빈도가 높아진다. 너무 길면(10초) 사용자가 이미 떠난다. 3초가 사용자 체감과 신선도 사이 좋은 균형점이다. 더 정교하게는 `effectiveType`(Network Information API)을 보고 slow-2g에서는 1초, 4g에서는 5초처럼 동적 조정도 가능하다.
>
> **Q2.** 옛 HTML이 가리키는 옛 JS chunk(/app.v1.js)가 origin에 없고 SW 캐시에도 없다면, SPA 라우팅이 새 chunk(/feature.v1.js)를 import하려 할 때 404가 발생한다. 사용자는 "ChunkLoadError" 또는 "Failed to fetch dynamically imported module" 에러를 본다. 방어: (1) 빌드 시 옛 chunk를 일정 기간(예: 7일) origin에 남겨둔다 — 사용자 세션이 끝날 때까지. (2) SW가 chunk load 에러를 감지하면 `window.location.reload()`로 강제 새로고침 (새 HTML + 새 chunk로 정합 회복). (3) precaching으로 모든 chunk를 SW install 시 다운로드해두면 origin에서 사라져도 캐시에 보존. (4) 동적 import 코드에 retry + reload 폴백 패턴 — `import('./feature').catch(() => window.location.reload())`. 실무에서는 (1)+(2)+(4) 조합이 안전하다.
>
> **Q3.** 31일 만에 방문 시 SW의 fetch 이벤트가 발생하고 Cache-First는 캐시를 먼저 조회한다. 캐시에는 30일 이상 된 항목이 여전히 존재한다 — `maxAgeSeconds`는 자동 만료가 아니라 "조회 시 검사"이기 때문이다. Workbox의 `ExpirationPlugin`은 `cacheDidUpdate` / `cachedResponseWillBeUsed` 훅에서 IndexedDB에 저장된 캐시 항목의 timestamp를 확인하고, 30일 초과면 캐시에서 삭제 후 미스로 처리한다. 즉, 첫 31일 방문 시: (1) `cachedResponseWillBeUsed` 훅 실행 → timestamp 검사 → 만료 → 삭제 + null 반환 → (2) Cache-First가 미스로 판단 → 네트워크 fetch → (3) 새 응답을 캐시. 만료된 항목은 그 항목을 다시 조회하는 시점에 정리되거나, `purgeOnQuotaError: true` 옵션 시 quota 초과 이벤트에서 일괄 정리된다. 즉 만료는 lazy하다 — 조회되지 않는 항목은 quota 부족 전까지 디스크에 남는다.

---

<div align="center">

**[⬅️ 이전: 프로토콜](./03-protocols.md)** | **[다음: 프리페칭 ➡️](./05-prefetching.md)**

</div>
