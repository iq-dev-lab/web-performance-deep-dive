# CDN — PoP 분포, 캐시 키 설계, 무효화 전략

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- CDN의 PoP(Point of Presence) 분포가 실제 사용자 RTT에 미치는 영향은?
- 쿼리스트링/쿠키/Accept 헤더가 캐시 hit율을 어떻게 망치는가?
- `Cache-Status`, `CF-Cache-Status`, `X-Cache` 헤더는 무엇을 의미하는가?
- Tag-based purge(Fastly surrogate-key)와 URL purge는 어떻게 다른가?
- Origin Shield는 왜 필요하며, 언제 켜야 하는가?
- 이미지 변환 CDN(Cloudflare Images, Cloudinary)은 어떻게 단일 원본에서 수십 가지 변형을 제공하는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 빛의 속도는 유한하고, 지구는 둥글다

```
서울 사용자 → 미국 동부(버지니아) origin: 왕복 ~180ms (광속 한계)
서울 사용자 → 서울 PoP                   : 왕복 ~5ms

이 차이는 광섬유 품질이나 라우팅 최적화로 줄일 수 없다.
물리적 거리 = 시간 = RTT.

CDN은 origin의 응답을 사용자 근처 엣지에 미리 복제(또는 캐시)해
"같은 응답을 광속 한계 안에서" 전달한다.
```

```
HTTP 캐싱(→ 01)이 "같은 브라우저의 두 번째 방문"을 빠르게 한다면,
CDN은 "전 세계 사용자의 첫 번째 방문"을 빠르게 한다.

브라우저 캐시: 개인 캐시 (사용자 1명)
CDN 캐시:      공유 캐시 (수백만 사용자가 hit 공유)
```

### CDN이 줄이는 3가지

```
1. RTT (Round Trip Time)
   - 사용자 → PoP가 origin보다 훨씬 가까움
   - TLS 핸드셰이크, HTTP 요청 모두 PoP에서 종단

2. Origin 부하
   - 같은 응답을 캐시 hit으로 처리 → origin은 미스만 받음
   - 트래픽 폭주 시 origin 보호 (캐시 흡수)

3. Last-mile 대역폭
   - PoP는 대형 IX(Internet Exchange)에 직접 연결
   - 사용자 ISP까지 짧은 경로로 대용량 전송
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 쿼리스트링을 캐시 키에 그대로 포함한다

```
요청들:
  /image.jpg
  /image.jpg?utm_source=google
  /image.jpg?utm_source=facebook
  /image.jpg?fbclid=abc123
  /image.jpg?ref=newsletter
  /image.jpg?_=1717200000           ← 캐시 버스터로 흔히 붙는 timestamp

기본 CDN 설정 (쿼리스트링을 키에 포함):
  → 5개의 서로 다른 캐시 엔트리
  → 같은 이미지가 5번 origin에서 풀
  → hit율 = 거의 0
  → origin 부하 = 5배

해결:
  쿼리스트링 무시 또는 화이트리스트
  Cloudflare: "Ignore Query String" or Page Rule
  Fastly: vcl_recv에서 req.url 정규화
  CloudFront: CachePolicy → Query strings → None or Whitelist
```

### Before: Cookie를 전부 캐시 키에 포함한다

```
Set-Cookie: session_id=abc; tracking_id=xyz; consent=accepted; ga=GA1.2.123...

쿠키별로 캐시 키가 분리되면:
  → 사용자마다 거의 unique한 쿠키 조합
  → hit율 0에 수렴 → CDN이 사실상 origin 프록시
  
해결:
  - 정적 자산: Cookie 헤더를 캐시 키에서 완전 제거
  - HTML: 인증 쿠키(session)만 키에 포함, 추적 쿠키는 제거
  - API: Authorization 헤더 기반 분기, 쿠키는 키 제외
```

### Before: 캐시 무효화를 "TTL 짧게"로 해결하려 한다

```
"TTL 60초로 짧게 했으니 무효화 안 해도 되겠지"

문제:
  - 60초 동안은 잘못된 응답이 그대로 노출
  - origin 부하 = (1초 × 동시 사용자 수)에 가까워짐
  - hit율은 짧아진 TTL만큼 급락

올바른 접근:
  TTL은 길게 (1시간~1일)
  변경 시 명시적 purge로 즉시 무효화
  → 평소엔 hit율 95%+ 유지하면서도 즉시 반영
```

---

## ✨ 올바른 이해와 사용

### After: 주요 CDN의 PoP 풍경

```
2026년 기준 PoP 분포(대략):

Cloudflare    330+ 도시 (250+ 국가)
              가장 광범위, 서울/부산 등 한국 다수
              무료 플랜에서도 전 PoP 사용 가능

Fastly        ~80 PoP
              대도시 중심, 각 PoP 용량 큼
              VCL로 엣지 로직 강력

CloudFront    600+ 엣지 위치 + 12 리저널 엣지
              AWS 통합 강력, S3와 결합 최적

Akamai        4000+ 서버 위치 (가장 많음)
              대형 미디어/엔터프라이즈 강세

Bunny.net     120+ PoP, 가격 효율 좋음

선택 기준:
  - 사용자 지역 분포가 가장 중요
  - 한국 사용자 비중 높으면 → 한국 PoP 있는 CDN
  - 다국적 → 글로벌 커버리지 (Cloudflare, Akamai)
```

### After: 캐시 키 정규화 — Cloudflare Workers 예시

```javascript
// cloudflare worker - 캐시 키 정규화
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);

    // 1. 추적 파라미터 제거
    const TRACKING_PARAMS = [
      'utm_source', 'utm_medium', 'utm_campaign', 'utm_term', 'utm_content',
      'fbclid', 'gclid', 'mc_cid', 'mc_eid', '_ga', 'ref'
    ];
    TRACKING_PARAMS.forEach(p => url.searchParams.delete(p));

    // 2. 쿼리스트링 정렬 (순서 다른 동일 요청을 같은 키로)
    url.searchParams.sort();

    // 3. 캐시 키 생성 — 본 요청과 분리
    const cacheKey = new Request(url.toString(), {
      method: 'GET',
      headers: {
        // Vary될 헤더만 명시
        'Accept-Encoding': request.headers.get('Accept-Encoding') || ''
      }
    });

    const cache = caches.default;
    let response = await cache.match(cacheKey);

    if (!response) {
      response = await fetch(request);
      // 응답을 클론해서 캐시 (스트림은 한 번만 읽힘)
      response = new Response(response.body, response);
      response.headers.set('Cache-Control', 'public, max-age=3600');
      ctx.waitUntil(cache.put(cacheKey, response.clone()));
    }

    return response;
  }
};
```

### After: 캐시 상태 헤더로 hit/miss 진단

```
요청 후 응답 헤더를 보면 캐시 상태를 알 수 있다.

Cloudflare:
  CF-Cache-Status: HIT
                   MISS                 (origin에서 가져옴)
                   EXPIRED              (만료되어 재검증)
                   REVALIDATED          (304로 갱신)
                   UPDATING             (swr 중)
                   STALE                (stale-if-error 폴백)
                   DYNAMIC              (캐시 미적용)
                   BYPASS               (Page Rule로 우회)

Fastly:
  X-Cache: HIT, MISS, HIT, MISS
           (각 hop별 결과, 좌→우 = origin→사용자)
  X-Served-By: cache-icn1234-ICN, cache-jfk1000-JFK
           (어느 PoP가 응답했는지)

CloudFront:
  X-Cache: Hit from cloudfront
           Miss from cloudfront
           RefreshHit from cloudfront

표준 헤더 (RFC 9211):
  Cache-Status: cf-cloudflare; hit
                fastly; fwd=miss; stored
```

---

## 🔬 내부 동작 원리

### 1. CDN의 캐시 키 구성

```
캐시 키 = hash(
  scheme,           // https
  host,             // www.example.com (또는 정규화된)
  path,             // /api/articles/42
  query_string,     // 정규화된 쿼리 (정렬, 추적 제거)
  vary_headers,     // Vary로 명시된 헤더값들
  custom_headers,   // CDN 설정의 cache key 헤더
  cookies           // 캐시 키에 포함된 쿠키 (없으면 빈 값)
)

같은 키 → 같은 캐시 엔트리 = HIT
다른 키 → 미스 → origin 풀

설계 원칙:
  최소 정보만 키에 포함 → hit율 최대화
  보안에 필요한 분기만 명시적으로 포함
```

### 2. Origin Shield — 다단 캐시

```
일반 CDN:
  사용자 → PoP(전 세계 100곳) → origin
  
  문제: 캐시 미스 시 100개 PoP가 동시에 origin을 두드림
  → "thundering herd" — origin 부하 폭주

Origin Shield 활성화:
  사용자 → PoP → Shield PoP(1~몇 곳) → origin
  
  100개 PoP는 Shield에서 응답을 받음
  Shield 1곳만 origin과 통신
  → origin 부하 1/100

언제 켜는가:
  - 트래픽이 많고 캐시 미스 시 origin이 부담될 때
  - 동영상/대용량 자산처럼 origin 풀 비용 큰 콘텐츠
  - 위치별 사용자 분포가 분산되어 있을 때

CloudFront: "Origin Shield" 설정 (리저널 엣지 선택)
Cloudflare: Argo Tiered Cache
Fastly: Shielding (특정 PoP 지정)
```

### 3. 캐시 무효화 메커니즘

```
방법 1: URL purge (즉시, 정확)
  curl -X PURGE https://example.com/api/articles/42
  → 정확히 그 URL만 캐시 삭제
  → 모든 PoP에 전파 (~수 초)
  
  단점: 변형 URL 다 알아야 함
        /article/42?lang=en, /article/42?lang=ko 등 다 purge 필요

방법 2: Surrogate-key / Cache-Tag (그룹 무효화)
  응답 헤더로 태그 부착:
    Surrogate-Key: article-42 author-7 category-tech  (Fastly)
    Cache-Tag: article-42, author-7, category-tech    (Cloudflare)
  
  무효화:
    Fastly: curl -X POST https://api.fastly.com/service/.../purge/article-42
    Cloudflare: API로 cache tag purge
  
  장점: 의미 단위 무효화. 작가가 글을 수정 → "author-7" purge → 
        해당 작가의 모든 페이지/API 응답 무효화

방법 3: Purge by URL pattern (Wildcard)
  /assets/v3/* 전체 purge
  단점: 영향 범위 큼, 일부 CDN은 유료 기능

방법 4: 캐시 버스팅 (Cache Busting)
  URL 자체를 바꿔서 강제 미스
  /app.v2.js → /app.v3.js
  → purge 불필요, 즉시 새 응답
  → 정적 자산에 가장 안전
```

### 4. 캐시 미스 시의 흐름 (Cloudflare 기준)

```
[사용자 요청 도착 — 서울 PoP]

PoP 캐시 조회:
  HIT  → 즉시 응답 (~5ms)
  MISS → 다음 단계

Tiered Cache 활성 시:
  Regional Tier(아시아 대형 PoP) 조회:
    HIT  → PoP 캐시에 저장 + 응답
    MISS → Origin 풀

Origin 풀:
  TLS 핸드셰이크 + HTTP 요청
  응답 받으면 Cache-Control 파싱
  TTL 동안 캐시 저장
  사용자에게 응답

이 모든 과정에 "request coalescing" 적용:
  동일 URL 동시 요청 다수 → origin 풀은 1번만
  나머지 요청은 같은 응답을 공유
  → thundering herd 방지
```

### 5. 이미지 변환 CDN — On-the-fly 변환

```
일반 CDN: 원본 그대로 캐시
이미지 CDN: 변환된 결과를 캐시

요청 예시:
  /image/{transform}/path/to/image.jpg
  /cdn-cgi/image/width=400,quality=80,format=auto/image.jpg  (Cloudflare)
  /image/upload/w_400,q_80,f_auto/image.jpg                  (Cloudinary)

동작:
  [1] 사용자 → /image/w=400,f=avif/photo.jpg 요청
  [2] CDN: 이 변환 결과가 캐시에 있나? → MISS
  [3] origin에서 photo.jpg 풀 (한 번만)
  [4] AVIF 인코딩, 400px 리사이즈
  [5] 결과를 캐시 + 사용자에게 응답
  [6] 다음 요청부터는 캐시 HIT

장점:
  원본 1개로 수십~수백 가지 변형 제공
  반응형 srcset/picture와 완벽 결합 (→ Ch 5 이미지)
  format=auto: Accept 헤더 보고 AVIF/WebP/JPEG 자동 선택

캐시 키:
  URL의 변환 파라미터까지 포함
  Vary: Accept (format=auto 사용 시)
```

---

## 💻 실험으로 확인하기

### 실험 1: PoP 위치 확인 (Cloudflare)

```bash
# 어느 PoP가 응답하는지 확인
curl -I https://example.com/ | grep -i cf-ray
# cf-ray: 7d8e4f2c1a23456-ICN
# 마지막 3자 ICN = 서울 PoP (Incheon)
# NRT = 도쿄, SIN = 싱가포르, LAX = LA, ...

# Cloudflare trace
curl https://www.cloudflare.com/cdn-cgi/trace
# colo=ICN  ← PoP 코드
# loc=KR    ← 국가
```

### 실험 2: 캐시 상태 진단

```bash
# 첫 요청 — MISS
curl -I https://example.com/static/logo.png
# cf-cache-status: MISS
# age: 0

# 두 번째 요청 — HIT
curl -I https://example.com/static/logo.png
# cf-cache-status: HIT
# age: 12               ← 캐시된 지 12초

# 강제 우회 (디버깅용)
curl -I -H 'Cache-Control: no-cache' https://example.com/static/logo.png
# cf-cache-status: DYNAMIC 또는 BYPASS
```

### 실험 3: 캐시 키 누설 시뮬레이션

```bash
# 같은 자원에 추적 파라미터만 다르게
curl -I "https://example.com/img/hero.jpg?utm_source=a"
curl -I "https://example.com/img/hero.jpg?utm_source=b"
curl -I "https://example.com/img/hero.jpg?utm_source=c"

# 캐시 키 정규화 없으면:
#   각각 MISS → MISS → MISS
#   age: 0, age: 0, age: 0

# 정규화 적용 후:
#   MISS → HIT → HIT
#   age: 0, age: 1, age: 2
```

### 실험 4: Surrogate-key 기반 그룹 purge (Fastly)

```bash
# origin 응답 헤더에 태그 부착
# Express 미들웨어 예
app.get('/articles/:id', async (req, res) => {
  const article = await db.findArticle(req.params.id);
  res.set('Surrogate-Key', `article-${article.id} author-${article.authorId}`);
  res.set('Cache-Control', 'public, max-age=3600');
  res.json(article);
});

# 글 수정 시 그룹 purge
curl -X POST \
  -H "Fastly-Key: $API_KEY" \
  https://api.fastly.com/service/SERVICE_ID/purge/article-42

# 작가의 모든 글 한 번에 무효화
curl -X POST \
  -H "Fastly-Key: $API_KEY" \
  https://api.fastly.com/service/SERVICE_ID/purge/author-7
```

### 실험 5: Cloudflare Page Rule로 정적 자산 캐싱 강제

```
Page Rule: example.com/assets/*
  - Cache Level: Cache Everything
  - Edge Cache TTL: 1 year
  - Browser Cache TTL: 1 year
  - Origin Cache Control: Off (origin 헤더 무시하고 강제 캐싱)

효과:
  origin이 Cache-Control 안 보내도 CDN이 강제 캐시
  hit율 ~99%+
```

---

## 📊 before/after 정량 비교

```
시나리오: 한국 사용자 → 미국 동부 origin, 메인 페이지 1.2MB 로드

[Before — CDN 없음, 직접 origin 통신]
  TLS handshake (~3 RTT): 540ms
  HTML 풀 다운로드: 180ms + 본문 전송
  자원별 RTT × 5병렬: ~720ms
  총 FCP: ~1,800ms
  origin 부하: 100% (모든 요청 직접)

[After A — CDN 적용, 캐시 hit율 80%]
  서울 PoP TLS: 15ms
  HTML 캐시 HIT: 20ms
  자원 캐시 HIT: 평균 25ms
  미스 자원 origin 풀: ~700ms (1~2개만)
  총 FCP: ~250ms
  origin 부하: 20%

[After B — A + Origin Shield + 캐시 키 정규화]
  hit율 95%+
  origin 부하: 5%
  origin 풀이 발생해도 thundering herd 없음
  
실측 사례 (북미 → 아시아 사용자):
  CDN 미적용 → CDN 적용: p50 LCP 3,400ms → 1,200ms
  Origin Shield 추가: origin egress 트래픽 1/8 감소
  캐시 키 정규화 (utm 제거): hit율 73% → 91%
```

---

## 🤔 트레이드오프

```
CDN 도입:
  ✅ RTT 단축, origin 부하 분산
  ✅ DDoS 흡수, TLS 종단
  ✅ 글로벌 사용자 균등 경험
  ❌ 월 비용 (대역폭 + 요청 수)
  ❌ 캐시 일관성 관리 부담 (purge)
  ❌ 디버깅 복잡도 (어느 PoP가 응답했는지)

긴 TTL + 명시적 purge:
  ✅ hit율 극대화
  ✅ 변경 시 즉시 반영
  ❌ purge 누락 시 stale 노출
  ❌ 의존성 관리 (어느 태그가 어디 붙었는지)

짧은 TTL:
  ✅ 신선도 보장 자동
  ❌ hit율 낮음, origin 부하
  → API 응답에 swr과 함께 사용

Origin Shield:
  ✅ origin 부하 격감
  ❌ Shield PoP까지 1 hop 추가 (~10~30ms)
  ❌ Shield PoP 장애 시 영향 큼
  → 트래픽이 큰 자산에만 선별 적용

이미지 변환 CDN:
  ✅ 원본 1개로 모든 변형 (스토리지 1배)
  ✅ Accept 보고 최적 포맷 자동 (format=auto)
  ❌ 변환마다 CPU/시간 (첫 요청)
  ❌ 변형 파라미터 무한 조합 → 캐시 폭발 가능
  → 사용 변형을 화이트리스트로 제한
```

---

## 📌 핵심 정리

```
CDN의 본질
  origin의 응답을 사용자 근처 PoP에 복제/캐시
  RTT 단축 + origin 부하 분산 + DDoS 흡수

PoP 분포가 RTT의 하한선
  사용자 지역에 PoP가 있어야 효과 극대화
  Cloudflare(330+), CloudFront(600+ 엣지), Fastly(~80 대형)

캐시 키 설계가 hit율의 전부
  쿼리스트링: 추적 파라미터 제거, 정렬
  Cookie: 인증 외에는 키에서 제외
  Vary: 꼭 필요한 헤더만

캐시 무효화
  URL purge: 정확, 변형 다 알아야 함
  Surrogate-Key/Cache-Tag: 의미 단위 그룹 purge (권장)
  캐시 버스팅: URL 자체 변경 (정적 자산)

Origin Shield
  PoP 다수가 origin 동시 두드림 방지 (thundering herd)
  Tiered Cache로 origin 부하 1/N

캐시 상태 진단
  CF-Cache-Status, X-Cache, Cache-Status 헤더로 hit/miss 확인
  age 헤더로 캐시된 지 얼마나 됐는지

이미지 변환 CDN
  원본 1개 → URL 파라미터로 변형 (size, format, quality)
  반응형/AVIF 자동 최적화 (→ Ch 5)
```

---

## 🤔 생각해볼 문제

**Q1.** API 응답에 `Cache-Control: private, max-age=60`을 설정했다. CDN을 거치는데 hit율이 0%다. 왜 그런가? `s-maxage`를 함께 설정하면 보안 문제는 없는가?

**Q2.** 같은 origin에서 1년 캐시되는 정적 자산에 surrogate-key를 부착했고, 모바일/데스크탑별로 다른 변형을 제공한다. `Vary: User-Agent`를 켰더니 hit율이 5%로 떨어졌다. 대안은?

**Q3.** Cloudflare의 캐시 hit율이 70%다. Origin Shield(Argo Tiered Cache)를 켜면 hit율이 어떻게 변하며, origin egress(나가는 트래픽)는 어떻게 변하는가?

> 💡 **해설**
>
> **Q1.** `private` 디렉티브는 "공유 캐시(CDN/프록시)는 저장하지 마라"는 명시적 지시다. CDN은 이를 존중하여 캐시하지 않는다(`private`은 브라우저 같은 사적 캐시에서만 저장 가능). hit율이 0%인 게 정상이다. `s-maxage`를 함께 설정한다고 해도 `private`이 있으면 CDN은 캐시를 거부한다. CDN에서 캐시하려면 `private`을 제거하고 `public` 또는 디렉티브 생략(기본 public 취급)해야 한다. 그러면 보안 문제가 생긴다 — 사용자 A의 응답이 사용자 B에게 누출될 수 있다. 안전하게 캐시하려면 응답이 사용자별로 다르지 않은(공용으로 안전한) 데이터여야 하거나, `Vary: Authorization`으로 토큰별로 캐시 키를 분리해야 한다. 결론: API 응답을 CDN 캐시하려면 응답 모델 자체를 공용으로 안전하게 설계해야 한다.
>
> **Q2.** `User-Agent`는 OS/브라우저/버전/언어/디바이스 조합으로 수천 가지 변형이 존재한다. `Vary: User-Agent`는 사실상 hit율 파괴 패턴이다. 대안: (1) 모바일/데스크탑 구분이 진짜 필요한지 재검토 — 반응형 디자인으로 같은 응답을 보낼 수 있는가? (2) 서버에서 UA를 파싱해 `Sec-CH-UA-Mobile`(Client Hints) 같은 정규화된 헤더 한두 개로 줄이고 그것만 `Vary`에 명시. (3) URL을 분리 — `/m/` 경로(모바일)와 `/` 경로(데스크탑) 같은 명시적 라우팅 → 캐시 키 자연 분리, `Vary` 불필요. 실무에서는 (2)+(3) 조합이 가장 안정적이다.
>
> **Q3.** Tiered Cache를 켜면 hit율 자체는 크게 변하지 않을 수 있다(이미 자주 요청되는 자원은 PoP 캐시 hit). 그러나 origin egress는 크게 감소한다. 원리: PoP 캐시 미스가 발생해도 Regional Tier 캐시에서 응답을 받으므로 origin까지 가지 않는다. 100개 PoP에서 각각 1번씩 미스가 발생해도 origin은 1번만 풀(나머지 99번은 Regional에서 흡수). 실측 사례에서 origin egress가 1/5~1/10로 감소하는 경우가 흔하다. 사용자 체감 응답 시간은 약간 증가할 수 있다(Regional Tier까지 hop 추가, +20~50ms) — 단, 이는 origin 풀(+200ms 이상)에 비하면 미미하다. 트래픽 비용과 origin 보호 측면에서 거의 항상 유리하다.

---

<div align="center">

**[⬅️ 이전: HTTP 캐싱](./01-http-caching.md)** | **[다음: 프로토콜 ➡️](./03-protocols.md)**

</div>
