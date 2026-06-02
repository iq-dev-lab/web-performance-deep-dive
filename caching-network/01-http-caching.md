# HTTP Caching — Cache-Control 디렉티브와 조건부 요청의 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `max-age`와 `s-maxage`는 어떻게 다르며, CDN 환경에서 왜 둘을 분리해야 하는가?
- `no-cache`와 `no-store`의 차이는 무엇이며, 어느 쪽이 "캐시 금지"인가?
- `immutable` 디렉티브는 304 재검증조차 생략하는데, 어떤 자원에 안전하게 쓸 수 있는가?
- `stale-while-revalidate`가 사용자 입장에서 "체감 0ms 갱신"을 만드는 메커니즘은?
- ETag와 Last-Modified는 동시에 보낼 수 있는가? 우선순위는?
- `Vary: Accept-Encoding`을 빠뜨리면 어떤 캐시 오염(cache poisoning)이 발생하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 자원을 매 요청마다 전송하면 대역폭과 RTT가 낭비된다

```
사용자가 같은 페이지를 두 번 방문하는 시나리오 (캐시 헤더 없음):

[1차 방문]
  GET /assets/app.a8f3.js
  → 200 OK, 350KB 다운로드 (RTT + 350KB 전송)

[2차 방문 — 1시간 후]
  GET /assets/app.a8f3.js
  → 200 OK, 350KB 다시 다운로드
  → 파일 내용은 단 1바이트도 안 바뀌었는데도 전체 재전송
  → 사용자 데이터 350KB 낭비, FCP 800ms 손실
```

```
HTTP Caching의 두 단계:
  1. 신선도(Freshness) 판정 — 캐시를 그대로 써도 되는가?
     → max-age, Expires 등으로 결정 (네트워크 호출 0회)
  2. 재검증(Validation) — 만료된 캐시가 여전히 유효한가?
     → ETag/Last-Modified로 조건부 요청 (RTT 1회, 본문 미전송 시 304)

신선도 판정에서 통과하면 RTT 자체가 0. 이게 "두 번째 방문이 빨라야 하는" 
가장 본질적인 메커니즘이다.
```

### HTTP 캐시 계층의 풍경

```
Browser Cache         (사용자 디스크/메모리, 1대당)
  ↑
Service Worker Cache  (도메인별, JS로 제어, → 04-service-worker.md)
  ↑
CDN/Edge Cache        (공유 캐시, 모든 사용자가 공유, → 02-cdn.md)
  ↑
Reverse Proxy         (Varnish, nginx — origin 앞단)
  ↑
Origin Server         (애플리케이션)

요청은 위에서 아래로 내려가며 가장 가까운 캐시에서 응답.
Cache-Control 디렉티브는 "이 응답을 어느 계층까지, 얼마나 오래" 저장할지를 지시한다.
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: `no-cache`는 "캐시하지 마라"는 뜻이다

```http
# ❌ 잘못된 이해
Cache-Control: no-cache

# 실제 의미: "캐시는 해도 되지만, 사용 전에 반드시 origin에 재검증해라"
# → 캐시는 저장됨
# → 매 요청마다 If-None-Match로 304 검증 → 변경 없으면 본문은 안 받음
# → 본문이 작지 않다면 여전히 효율적 (304 응답은 헤더만)

# 진짜 "저장 금지"는:
Cache-Control: no-store
# → 캐시 계층 어디에도 저장 안 됨 (개인정보, 금융정보 등)
# → 매 요청 풀 다운로드
```

```
no-cache  = "쓰기 전에 검증"      (저장 O, 재검증 필수, 304 가능)
no-store  = "저장 자체 금지"       (저장 X, 매번 풀 다운로드)
max-age=0 = no-cache와 사실상 동일 (만료 즉시 → 재검증)

가장 흔한 실수:
  "민감 데이터에 no-cache 걸었으니 안전하다" → 틀림
  → no-cache는 디스크에 그대로 남는다
  → 민감 데이터에는 반드시 no-store + private
```

### Before: 모든 자원에 `max-age=3600`을 일괄 적용한다

```http
# ❌ HTML도, JS 번들도, 이미지도, API 응답도 전부 1시간
Cache-Control: max-age=3600

# 문제 1: HTML 캐싱이 너무 길다
#   → 사용자가 새 배포를 1시간 동안 못 봄
#   → 그 사이에 JS는 새 버전을 가리키는데 HTML은 옛 버전 → 404 미스매치

# 문제 2: 해시된 정적 자산이 너무 짧다
#   → /assets/app.a8f3.js는 절대 안 바뀌는데도 1시간 후 재검증
#   → 불필요한 RTT 발생

# 문제 3: 공유 캐시 분리가 없음
#   → 개인화된 응답이 CDN에 캐시되어 다른 사용자에게 누출
```

### Before: ETag와 Last-Modified 중 뭘 쓸지 모르겠다 → 둘 다 안 쓴다

```http
# ❌ 검증자(validator) 헤더 없음
HTTP/1.1 200 OK
Cache-Control: max-age=60
Content-Type: text/html

# 60초 후 캐시 만료 → 재검증해야 하는데 검증자가 없음
# → 무조건 풀 다운로드 (조건부 요청 불가)
# → max-age=60의 의미가 거의 사라짐
```

---

## ✨ 올바른 이해와 사용

### After: 자원 종류별 캐시 전략 매트릭스

```
자원 종류                  | Cache-Control 권장값                            | 검증자
─────────────────────────────────────────────────────────────────────────────────────
HTML (entry point)         | no-cache, must-revalidate                       | ETag
                           | 또는 max-age=0, s-maxage=60, swr=600
해시된 JS/CSS              | public, max-age=31536000, immutable             | (불필요)
  /app.a8f3.js             |
해시되지 않은 JS/CSS       | public, max-age=3600, must-revalidate           | ETag
이미지 (해시 URL)          | public, max-age=31536000, immutable             | (불필요)
이미지 (해시 없는 URL)     | public, max-age=86400, stale-while-revalidate=604800 | ETag
폰트 (.woff2)              | public, max-age=31536000, immutable, crossorigin| (불필요)
API 응답 (개인화)          | private, no-cache                               | ETag
API 응답 (공용, 짧은 TTL)  | public, max-age=30, s-maxage=300, swr=60        | ETag
민감 데이터                | no-store, private                               | (없음)
```

### After: 빌드 시 해시된 파일명 + immutable의 조합

```
배포 빌드 결과:
  /assets/app.a8f3c9d2.js   ← 콘텐츠 해시 포함
  /assets/main.7b4e1a.css
  /index.html               ← 위 파일들을 <script src="..."> 로 참조

캐싱 전략:
  HTML:    Cache-Control: no-cache, must-revalidate
           → 항상 재검증, 새 배포 시 1RTT 만에 새 HTML 받음
  
  해시 자산: Cache-Control: public, max-age=31536000, immutable
           → 1년 캐시, 재검증조차 안 함
           → 콘텐츠가 바뀌면 해시가 바뀌어 URL이 달라짐 → 자연스러운 무효화

장점:
  - 정적 자산은 영구 캐시 (RTT 0)
  - HTML만 가벼운 재검증 (304 ~300 bytes)
  - 새 배포가 즉시 반영 (HTML의 src가 새 해시를 가리키므로)
```

### After: stale-while-revalidate로 체감 0ms 갱신

```http
Cache-Control: public, max-age=60, stale-while-revalidate=600

# 동작:
# 0~60초:    캐시에서 즉시 반환 (fresh)
# 60~660초:  ① 만료된 캐시를 즉시 반환 (체감 0ms)
#            ② 백그라운드에서 origin에 재요청 → 캐시 업데이트
# 660초~:    풀 재요청
```

---

## 🔬 내부 동작 원리

### 1. 신선도 계산 — `age`와 `freshness_lifetime`

```
브라우저가 캐시 사용 여부를 결정하는 공식 (RFC 7234):

  freshness_lifetime = 
    s-maxage (공유 캐시)
    OR max-age
    OR (Expires - Date)
    OR heuristic (Last-Modified로부터 추정, 보통 10%)

  current_age = max(0, response_time - date_value)
                + (now - response_time)
                + Age header (if 중간 캐시 거쳤음)

  is_fresh = (current_age < freshness_lifetime)

  if is_fresh:
    → 캐시 그대로 사용 (네트워크 0회)
  else if stale-while-revalidate not expired:
    → 캐시 즉시 반환 + 백그라운드 재검증
  else:
    → 조건부 요청 (If-None-Match / If-Modified-Since)
    → 304면 캐시 사용, 200이면 새 본문
```

### 2. 조건부 요청 — ETag와 If-None-Match

```
[1차 요청]
  Client → Server: GET /api/articles/42
  Server → Client: 200 OK
                   ETag: "v3-7b8a"
                   Cache-Control: max-age=60
                   <본문 50KB>

[60초 후, 2차 요청]
  Client → Server: GET /api/articles/42
                   If-None-Match: "v3-7b8a"      ← 캐시했던 ETag를 전송
  
  Server: 현재 리소스의 ETag를 계산 → "v3-7b8a"와 비교
    동일 → 304 Not Modified (본문 없음, ~200 bytes)
    다름 → 200 OK + 새 본문 + 새 ETag

비교 알고리즘:
  Strong validator:  W/ prefix 없음 → 바이트 단위 동일 보장
                     ETag: "abc123"
  Weak validator:    W/ prefix → 의미적 동일 (gzip 다르지만 같은 내용)
                     ETag: W/"abc123"
```

### 3. ETag 생성 전략

```
방법 1: 콘텐츠 해시
  ETag = md5(body) 또는 sha1(body) 앞 8자리
  장점: 정확, 자동
  단점: 매 응답마다 해시 계산 (CPU)

방법 2: 버전 + 타임스탬프
  ETag = "v" + entity.version + "-" + entity.updated_at
  장점: 빠름 (DB에서 직접)
  단점: 엔티티 모델에 의존

방법 3: 약한 ETag (W/)
  Last-Modified를 시간 단위로 절사 → ETag로 사용
  → 동일 시간대 요청은 같은 ETag
```

### 4. Vary 헤더 — 캐시 키 분기

```
시나리오: 같은 URL이 사용자/요청 헤더에 따라 다른 응답을 내야 한다.

  GET /api/me
    Authorization: Bearer A → 응답 A
    Authorization: Bearer B → 응답 B
  
  Vary 헤더 없으면:
    캐시 키 = URL만 → A의 응답이 B에게 누출됨 (보안 사고)
  
  Vary: Authorization 설정 시:
    캐시 키 = URL + Authorization 헤더 → 분리 캐시

가장 흔한 Vary:
  Vary: Accept-Encoding   → gzip/br/identity 분리
  Vary: Accept-Language   → 다국어 분리
  Vary: User-Agent        → 위험! (UA 무한 변형으로 캐시 hit율 0에 수렴)

Vary: Cookie의 함정:
  쿠키 값이 조금만 바뀌어도 캐시 미스
  → 거의 캐시 안 됨
  → 차라리 no-store 또는 쿠키 제거 후 캐시
```

### 5. 우선순위 — 누가 최종 결정자인가

```
같은 응답에 여러 디렉티브가 충돌할 때:

  no-store > no-cache > max-age 충돌 시 보수적인 것이 이김
  
  Cache-Control vs Expires:
    Cache-Control 우선 (HTTP/1.1)
  
  s-maxage > max-age (공유 캐시 한정)
  
  Pragma: no-cache (HTTP/1.0 호환):
    Cache-Control 있으면 무시됨

브라우저 캐시 vs Service Worker 캐시:
  Service Worker가 먼저 fetch 이벤트 수신
  → SW가 cache.match()로 반환하면 브라우저 HTTP 캐시는 거치지 않음
  → SW가 fetch()로 위임하면 그제서야 브라우저 HTTP 캐시 작동
  → SW 캐시는 Cache-Control을 자동으로 따르지 않음 (수동 관리, → 04 문서)
```

---

## 💻 실험으로 확인하기

### 실험 1: nginx로 자원 종류별 헤더 설정

```nginx
# nginx.conf
server {
    listen 443 ssl http2;

    # HTML — 항상 재검증
    location ~ \.html$ {
        add_header Cache-Control "no-cache, must-revalidate" always;
        etag on;
    }

    # 해시된 정적 자산 — 영구 캐시
    location ~* \.[a-f0-9]{8,}\.(js|css|woff2|png|jpg|webp|avif)$ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        # immutable: 재검증조차 생략 (Firefox, Safari 강력 지원)
    }

    # 일반 정적 자산 — 짧은 캐시 + swr
    location ~* \.(jpg|png|webp)$ {
        add_header Cache-Control "public, max-age=86400, stale-while-revalidate=604800" always;
        etag on;
    }

    # API — 공용 응답
    location /api/public/ {
        add_header Cache-Control "public, max-age=30, s-maxage=300, stale-while-revalidate=60" always;
        add_header Vary "Accept-Encoding" always;
    }

    # API — 개인화 응답
    location /api/me {
        add_header Cache-Control "private, no-cache" always;
        add_header Vary "Authorization" always;
    }

    # 민감 데이터
    location /api/payment {
        add_header Cache-Control "no-store" always;
        add_header Pragma "no-cache" always;
    }
}
```

### 실험 2: curl로 304 재검증 확인

```bash
# [1] 첫 요청 — 200 OK + ETag 확인
curl -i https://example.com/api/articles/42
# HTTP/2 200
# etag: "v3-7b8a"
# cache-control: max-age=60
# content-length: 51234

# [2] If-None-Match로 조건부 요청
curl -i -H 'If-None-Match: "v3-7b8a"' https://example.com/api/articles/42
# HTTP/2 304               ← 본문 없음
# etag: "v3-7b8a"
# (Content-Length 없음, 본문 0 bytes)

# [3] 의도적으로 다른 ETag — 200으로 풀 응답
curl -i -H 'If-None-Match: "stale"' https://example.com/api/articles/42
# HTTP/2 200
# etag: "v3-7b8a"
# content-length: 51234
```

### 실험 3: Chrome DevTools로 캐시 적중 관찰

```
DevTools → Network 탭 → "Size" 컬럼:

  "(memory cache)"   → 메모리 캐시 (탭 살아있는 동안만, 0ms)
  "(disk cache)"     → 디스크 캐시 (탭 닫혀도 유지, ~1ms)
  "(ServiceWorker)"  → SW 캐시 (→ 04 문서)
  "(prefetch cache)" → prefetch된 자원 (→ 05 문서)
  실제 바이트 수     → 네트워크에서 받음

  Status 컬럼:
    200 (from disk cache) → 신선도 OK, 네트워크 0
    304                   → 조건부 요청, 헤더만 받음
    200                   → 풀 다운로드

체크포인트:
  - 새로고침(F5): max-age 무시하고 재검증 (If-None-Match 자동 전송)
  - 강력 새로고침(Cmd+Shift+R): 캐시 완전 무시, 풀 다운로드
  - 주소창 Enter: 캐시 정상 사용
```

### 실험 4: stale-while-revalidate 동작 측정

```javascript
// 클라이언트에서 측정
async function measureSWR() {
  // [1] 첫 요청 (캐시 채움)
  await fetch('/api/articles/42');

  // [2] 70초 대기 (max-age=60 만료, swr=600 활성)
  await new Promise(r => setTimeout(r, 70_000));

  // [3] 측정 — 캐시가 즉시 반환되어야 함
  const t0 = performance.now();
  const res = await fetch('/api/articles/42');
  const t1 = performance.now();
  console.log(`체감 응답: ${t1 - t0}ms`);
  // 기대: < 5ms (캐시 즉시)
  // 백그라운드에서는 origin으로 재요청 진행 중

  // [4] 잠시 후 다시 — 캐시가 새 응답으로 갱신됐는지
  await new Promise(r => setTimeout(r, 500));
  // 이때 캐시는 백그라운드 갱신 완료된 새 응답
}
```

---

## 📊 before/after 정량 비교

```
시나리오: 메인 페이지 재방문 (HTML 1 + JS 5 + CSS 2 + 이미지 12, 총 1.2MB)

[Before — Cache-Control 미설정 또는 max-age=0]
  모든 자원 풀 다운로드
  RTT: 20회 (HTTP/2 다중화 가정 시 7 RTT)
  전송량: 1.2MB
  4G 환경: ~2,200ms
  3G 환경: ~6,800ms

[After A — 해시 자산 immutable + HTML no-cache]
  HTML: 304 (~300 bytes)
  나머지: from disk cache (0 RTT)
  전송량: ~300 bytes
  4G 환경: ~180ms (HTML 검증만)
  → 12배 향상

[After B — A + stale-while-revalidate on HTML]
  HTML: 캐시 즉시 반환 + 백그라운드 갱신
  체감 응답: ~30ms (디스크 캐시 읽기)
  → 73배 향상

캐시 hit율 vs FCP (실측 사례, 중간값):
  hit율 0%   → FCP 1,800ms
  hit율 50%  → FCP 1,100ms
  hit율 90%  → FCP 450ms
  hit율 100% → FCP 180ms (HTML 재검증만)
```

---

## 🤔 트레이드오프

```
긴 max-age + immutable:
  ✅ 최대 캐시 효율, RTT 0
  ✅ CDN/엣지 부하 감소
  ❌ 잘못 배포 시 사용자 캐시 영구 freeze
  ❌ 반드시 콘텐츠 해시 URL과 함께 써야 안전
  → 정적 자산에만 (해시 URL 전제)

no-cache (재검증 강제):
  ✅ 항상 최신 보장
  ✅ 본문 안 바뀌면 304로 가벼움
  ❌ RTT는 반드시 1회 발생
  → HTML, API 응답에 적합

no-store:
  ✅ 디스크에 흔적 남지 않음 (보안)
  ❌ 매 요청 풀 다운로드 (최악의 성능)
  → 민감 데이터 한정

stale-while-revalidate:
  ✅ 체감 0ms + 백그라운드 갱신
  ✅ 사용자에게 stale 데이터 노출되지만 곧 신선해짐
  ❌ stale 윈도우 동안 옛 데이터 표시 가능
  → 약간의 신선도 손해를 감수하는 곳에 강력

Vary 헤더:
  ✅ 응답 분기 안전 (Authorization, Accept-Encoding)
  ❌ Vary 값이 다양할수록 캐시 hit율 급락
  ❌ Vary: Cookie/User-Agent는 거의 캐시 무효화
```

---

## 📌 핵심 정리

```
Cache-Control 디렉티브 6대장
  max-age=N         캐시 유효 시간 (초)
  s-maxage=N        공유 캐시(CDN)에만 적용 — max-age 덮어씀
  public / private  공유 캐시 저장 가능 여부
  no-cache          저장은 OK, 사용 전 반드시 재검증
  no-store          캐시 자체 금지
  immutable         만료 전까지 재검증조차 금지 (해시 URL 전용)
  stale-while-revalidate=N  만료 후 N초 동안 stale 반환 + 백그라운드 갱신
  stale-if-error=N  origin 5xx 시 N초 동안 stale 폴백

조건부 요청
  ETag → If-None-Match  (강한 검증자, 권장)
  Last-Modified → If-Modified-Since (1초 해상도 제한)
  둘 다 있으면 ETag 우선

캐시 키 분기
  Vary 헤더로 분기, 값이 적을수록 hit율 높음
  Authorization, Accept-Encoding 정도가 적정선

자원별 권장 패턴
  HTML:             no-cache, must-revalidate + ETag
  해시 정적 자산:    max-age=31536000, immutable
  비해시 자산:       max-age=N + swr=M + ETag
  개인화 API:        private, no-cache + Vary: Authorization
  민감 데이터:       no-store

Service Worker가 있으면 그쪽이 1순위
  HTTP 캐시는 SW가 fetch()로 위임할 때만 작동 (→ 04 문서)
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 자원에 `Cache-Control: public, max-age=31536000, immutable`을 설정했다. 그런데 콘텐츠 해시 없이 `/app.js`라는 고정 URL을 사용 중이다. 어떤 사고가 발생할 수 있으며, 어떻게 무효화할 수 있는가?

**Q2.** `Cache-Control: public, max-age=0, s-maxage=300`을 설정했다. 브라우저와 CDN은 각각 이 응답을 얼마나 캐시하는가? `max-age=0`인데도 CDN이 캐시하는 이유는?

**Q3.** API 응답에 `Cache-Control: no-cache`와 `ETag: "abc"`를 설정했다. 매 요청마다 If-None-Match가 전송되어 304가 돌아온다. 응답 본문은 50KB지만 RTT는 100ms다. `Cache-Control: max-age=60, stale-while-revalidate=600`으로 바꾸면 평균 응답 시간이 어떻게 변하는가?

> 💡 **해설**
>
> **Q1.** 사용자 브라우저에는 `/app.js`가 1년 동안 캐시된다. `immutable`이므로 재검증조차 시도하지 않는다. 새 버전을 배포해도 사용자는 영원히 옛 JS를 받는다(원칙적으로 1년). 강제 무효화 수단이 거의 없다 — Service Worker를 통한 강제 캐시 비우기, 또는 URL 자체를 바꾸는(`/app.js?v=2`) 트릭이 필요한데, `immutable`이 적용된 후라면 쿼리스트링 변경도 일부 브라우저에서는 무시될 수 있다. 교훈: `immutable`은 반드시 콘텐츠 해시가 포함된 URL에만 적용해야 한다. 해시가 바뀌면 URL이 바뀌고, 새 URL은 캐시 미스이므로 자연스럽게 새로 다운로드된다.
>
> **Q2.** 브라우저는 0초 캐시(즉, 매 요청 재검증), CDN은 300초 캐시한다. `s-maxage`는 공유 캐시(CDN/프록시) 한정 디렉티브로 `max-age`를 덮어쓴다. `max-age=0`은 사적 캐시(브라우저)에만 적용되고, CDN은 `s-maxage=300`을 따른다. 이 조합은 매우 유용하다: 사용자별로는 항상 신선한 응답을 보장하면서(브라우저는 매번 재검증), CDN 차원에서는 origin 부하를 줄인다(300초 동안 같은 응답을 모든 사용자에게 서빙). 단, 응답이 공용으로 안전한 경우에만 가능 — 개인화 응답에는 `private`을 함께 쓰거나 `s-maxage` 없이 가야 한다.
>
> **Q3.** `no-cache + ETag`에서는 매 요청마다 100ms RTT가 발생한다(304라도 RTT는 필수). 평균 응답 시간 = 100ms. `max-age=60 + swr=600`으로 바꾸면: 0~60초 구간은 캐시 즉시 반환(~1ms), 60~660초 구간은 캐시 즉시 반환 + 백그라운드 갱신(~1ms 체감), 660초 초과만 풀 요청(100ms + 본문). 사용자가 1분 내 재방문하는 비율이 80%, 1~10분 내 재방문이 15%, 10분 초과가 5%라면 평균 응답 시간 ≈ 0.8×1 + 0.15×1 + 0.05×100 = **약 6ms**. 약 17배 빨라진다. 트레이드오프는 사용자가 stale 데이터를 잠깐 볼 수 있다는 점인데, 백그라운드에서 즉시 갱신되므로 다음 상호작용에서는 신선한 데이터를 본다.

---

<div align="center">

**[⬅️ 이전: Chapter 5 — 우선순위](../asset-optimization/06-prioritization.md)** | **[다음: CDN ➡️](./02-cdn.md)**

</div>
