# HTTP 프로토콜 — HTTP/1.1 → HTTP/2 → HTTP/3, TLS 1.3, Early Hints

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- HTTP/1.1의 "도메인당 6 connection" 제한이 어떻게 domain sharding이라는 안티패턴을 만들었는가?
- HTTP/2 멀티플렉싱이 domain sharding을 왜 무의미하게 만드는가?
- HTTP/2도 못 푼 "TCP head-of-line blocking"이 HTTP/3에서 어떻게 해결되는가?
- HTTP/3(QUIC)의 connection migration이 Wi-Fi → 4G 전환에서 어떤 차이를 만드는가?
- TLS 1.3의 1-RTT 핸드셰이크와 0-RTT resumption은 어떻게 동작하는가?
- 왜 HTTP/2 server push는 deprecated되고 103 Early Hints가 권장되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 응답 시간 = 처리 시간이 아니라 "프로토콜 오버헤드"가 대부분이다

```
같은 50KB API 응답을 받는 데 걸리는 시간 분해:
  서버 처리 시간:     20ms
  네트워크 전송 시간:  ~12ms (50KB / 10Mbps)
  TLS 핸드셰이크:    100~300ms (cold)
  TCP 핸드셰이크:    1 RTT (~30ms)
  HTTP 헤더 처리:    1 RTT
  ─────────────────────────────────
  실제 사용자 체감: 200~500ms

처리 시간은 일정한데 프로토콜 오버헤드가 응답 시간을 좌우한다.
프로토콜 버전을 올리는 게 단일 최적화 중 ROI가 가장 높은 이유.
```

```
HTTP 프로토콜 변천사:
  HTTP/1.1 (1997) — 텍스트 기반, 1 connection = 1 요청 처리
  HTTP/2   (2015) — 바이너리, 멀티플렉싱, HPACK 헤더 압축
  HTTP/3   (2022) — QUIC over UDP, stream별 독립, 0-RTT resume
  
  TLS 1.2 (2008) → TLS 1.3 (2018) — 핸드셰이크 1-RTT로 단축
  
  관련 응답 코드:
    103 Early Hints (2018) — 본문 전 prefetch 힌트 전송
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: HTTP/2를 켰는데도 여전히 domain sharding을 한다

```html
<!-- ❌ HTTP/1.1 시대의 흔적 -->
<link rel="stylesheet" href="https://css1.example.com/a.css">
<link rel="stylesheet" href="https://css2.example.com/b.css">
<img src="https://img1.example.com/hero.jpg">
<img src="https://img2.example.com/avatar.jpg">
<script src="https://js1.example.com/app.js"></script>
<script src="https://js2.example.com/vendor.js"></script>

<!-- 의도: 도메인당 6 connection 제한을 우회해 병렬도 늘리기 -->
<!-- 문제: HTTP/2는 단일 connection으로 무제한 병렬 -->
<!--       오히려 domain마다 TLS/TCP 핸드셰이크 추가 발생 → 더 느려짐 -->
<!--       HTTP/2 헤더 압축(HPACK)도 connection별이라 효율 떨어짐 -->
```

### Before: HTTP/2를 켰으니 HoL Blocking 문제가 다 해결됐다고 믿는다

```
HTTP/2가 해결한 것:
  ✅ HTTP-level HoL: 멀티플렉싱으로 한 응답이 다음 응답을 막지 않음

HTTP/2가 못 푼 것:
  ❌ TCP-level HoL: 패킷 1개가 손실되면 TCP는 재전송될 때까지 
                    뒤따르는 모든 패킷의 전달을 보류
                    → 같은 connection 위 모든 stream이 멈춤

  HTTP/1.1: 패킷 손실 → 그 connection의 요청만 영향
  HTTP/2:   패킷 손실 → 모든 stream(요청들)이 영향 ← 같거나 더 나쁨

해결책: HTTP/3 (QUIC over UDP)
  TCP를 안 쓰므로 OS의 TCP 재정렬 큐가 없음
  stream별로 독립적인 패킷 순서 관리
  한 stream의 손실이 다른 stream을 멈추지 않음
```

### Before: HTTP/2 server push로 critical CSS를 미리 보낸다

```http
# 서버에서 HTML 응답하면서 동시에 CSS도 push
Link: </styles.css>; rel=preload; as=style; nopush  # nopush가 없으면 push

# ❌ 문제:
# - 클라이언트가 이미 캐시에 가지고 있어도 모르고 push → 대역폭 낭비
# - HPACK 동기화 복잡도
# - 캐시 분석이 어려움
# - 2022년 Chrome이 HTTP/2 push 지원 제거
# - HTTP/3에서도 push 사실상 사용 안 됨

# ✅ 대안: 103 Early Hints
# 본문 응답 전에 "이런 자원 곧 필요할 거야" 힌트만 전송
# 클라이언트가 캐시 확인 후 진짜 필요한 것만 받음
```

---

## ✨ 올바른 이해와 사용

### After: HTTP 버전별 특성 매트릭스

```
                  HTTP/1.1       HTTP/2          HTTP/3
─────────────────────────────────────────────────────────────────
Transport         TCP            TCP             QUIC over UDP
Encoding          Text           Binary          Binary
Multiplexing      No (pipelining 사실상 실패)  Yes  Yes
Header compression No            HPACK           QPACK
Server push       No             Yes (deprecated) Yes (사용 안 함)
HoL blocking      HTTP level     TCP level       해결됨
Connection setup  TCP + TLS      TCP + TLS       QUIC (TLS 통합)
Setup RTT         2~3 RTT        2~3 RTT         1 RTT (0-RTT 재개 가능)
Conn migration    불가능         불가능          가능 (Wi-Fi↔셀룰러)
Port              80, 443        80, 443         443 (UDP)
```

### After: TLS 1.3 핸드셰이크 비교

```
TLS 1.2 (구):
  Client → Server: ClientHello
  Server → Client: ServerHello, Certificate, ServerKeyExchange, ServerHelloDone
  Client → Server: ClientKeyExchange, ChangeCipherSpec, Finished
  Server → Client: ChangeCipherSpec, Finished
  Client → Server: Application Data
  → 2 RTT 후 첫 데이터

TLS 1.3:
  Client → Server: ClientHello (+ KeyShare)
  Server → Client: ServerHello, Certificate, Finished (+ KeyShare)
  Client → Server: Finished + Application Data
  → 1 RTT 후 첫 데이터 (50% 단축)

TLS 1.3 + 0-RTT (재방문):
  Client → Server: ClientHello + Application Data (PSK 사용)
  → 0 RTT (즉시 데이터 전송)
  단점: replay attack 위험 (GET 같은 idempotent에만 안전)
```

### After: 103 Early Hints로 prefetch 힌트

```
[브라우저]                          [서버]
  GET /article/42  →
                                    DB 조회 시작 (느림, ~300ms)
                                    그 사이에:
                ←  103 Early Hints
                   Link: </critical.css>; rel=preload; as=style
                   Link: </hero.webp>; rel=preload; as=image
  
  ↓ 즉시 critical.css, hero.webp prefetch 시작
  
                                    DB 조회 완료
                ←  200 OK + HTML
  
  → HTML 파싱 시점에 CSS와 이미지가 이미 다운로드 완료!

103은 informational response (1xx)이므로 진짜 응답(200)을 막지 않음
TTFB가 느린 동적 페이지에서 효과 큼
```

---

## 🔬 내부 동작 원리

### 1. HTTP/1.1의 connection 모델

```
브라우저당 domain당 최대 6 connection (Chrome/Firefox 기준):
  → 11번째 자원은 앞 6개가 끝날 때까지 대기
  → keep-alive로 connection 재사용은 가능

pipelining의 실패:
  사양상 한 connection에 여러 요청 동시 전송 가능
  실제로는 첫 응답이 막히면 뒤가 다 막힘 (HoL)
  → 대부분 브라우저가 비활성화
  → 사실상 1 connection = 1 동시 요청

domain sharding 트릭:
  cdn1.example.com, cdn2.example.com으로 분리
  → 도메인당 6 × 2개 = 12 connection
  → 하지만 도메인마다 별도 TLS/TCP → 비용 증가
```

### 2. HTTP/2 멀티플렉싱

```
바이너리 프레이밍:
  요청/응답이 여러 FRAME으로 쪼개짐
  각 FRAME에 stream_id 부여
  → 단일 connection에서 stream별로 인터리브

  Connection
    ├─ Stream 1: GET /a.css 응답 프레임 (DATA frames)
    ├─ Stream 3: GET /b.js 응답 프레임 (DATA frames)
    ├─ Stream 5: GET /c.webp 응답 프레임 (DATA frames)
    └─ ...
  
  서버가 우선순위에 따라 프레임 순서 결정
  큰 응답이 작은 응답을 막지 않음 (HTTP level)

HPACK 헤더 압축:
  같은 connection 내 반복 헤더를 정적/동적 테이블 인덱스로 참조
  HTTP/1.1: User-Agent 헤더 매 요청마다 풀 전송
  HTTP/2: 첫 요청 후 인덱스 참조 (수 바이트)
  → 헤더 트래픽 ~50% 감소

connection 1개로 충분
  → domain sharding 불필요, 오히려 해롭다
```

### 3. TCP HoL Blocking 메커니즘

```
TCP의 신뢰성 보장 모델:
  패킷에 sequence number 부여
  손실 → 재전송 → 누락된 시퀀스가 도착할 때까지 OS는 후속 데이터 보류
  → 응용 계층은 "순서대로" 받아야 함

HTTP/2 위에서:
  Stream 1, 3, 5의 프레임들이 같은 TCP connection으로 흐름
  Stream 3의 패킷 1개 손실
  → TCP는 그게 도착할 때까지 Stream 1, 5의 후속 패킷도 응용에 안 넘김
  → 모든 stream이 멈춤
  → "HTTP-level HoL은 풀었는데 TCP HoL은 그대로"

특히 무선 환경에서 치명적:
  Wi-Fi → 셀룰러 전환, 약한 신호, 패킷 손실 잦음
  HTTP/2가 HTTP/1.1보다 오히려 느릴 수 있는 시나리오
```

### 4. HTTP/3 (QUIC) — UDP 위 stream 독립성

```
QUIC = UDP + 신뢰성 + 암호화 + 멀티플렉싱 (전부 user-space)

핵심 차이:
  TCP가 보장하던 "순서 보장"을 stream 단위로 격리
  Stream 3 패킷 손실 → Stream 3만 멈춤
  Stream 1, 5는 계속 진행
  → 진정한 stream 독립

connection ID 기반 식별:
  TCP: (src_ip, src_port, dst_ip, dst_port) 4-tuple로 식별
  QUIC: connection ID로 식별 → IP가 바뀌어도 같은 connection 유지

connection migration:
  사용자가 Wi-Fi → LTE 전환 (IP 바뀜)
  TCP: 연결 끊김 → 재연결 → 페이지 다시 로드
  QUIC: connection ID로 식별 → 끊김 없이 진행
  → 이동 중 동영상 스트리밍 등에서 결정적 차이

0-RTT resume:
  TLS 세션 재개 + 데이터 동시 전송
  → 재방문 시 첫 요청부터 0 RTT
  → replay 위험 때문에 idempotent 요청(GET)에만 권장
```

### 5. 103 Early Hints 흐름

```
nginx config:
  location / {
    add_header Link "</critical.css>; rel=preload; as=style" always;
    add_header Link "</app.js>; rel=preload; as=script" always;
    
    # 103 Early Hints 활성화 (nginx 1.25+)
    early_hints on;
    
    proxy_pass http://backend;
  }

Express 미들웨어 예:
  app.use((req, res, next) => {
    // 본문 처리 전 103 응답 전송
    res.writeEarlyHints({
      link: [
        '</critical.css>; rel=preload; as=style',
        '</hero.webp>; rel=preload; as=image; fetchpriority=high'
      ]
    });
    next();
  });

브라우저 동작:
  103 수신 → Link 헤더 파싱 → preload 즉시 시작
  200 수신 → HTML 파싱 → <link rel="stylesheet"> 만났을 때 이미 다운로드 완료
```

### 6. ALPN 협상 — 어떤 HTTP 버전을 쓸지

```
TLS 핸드셰이크 중 ClientHello에 ALPN 확장:
  Supported: h3, h2, http/1.1
  
서버가 응답:
  Selected: h3 (지원 시) 또는 h2 또는 http/1.1

HTTP/3 발견 메커니즘:
  방법 1: Alt-Svc 헤더
    HTTP/2 응답에 Alt-Svc: h3=":443"; ma=86400 포함
    → 다음 요청부터 HTTP/3 시도
  
  방법 2: DNS HTTPS RR
    DNS 응답에 ALPN 정보 포함
    → 첫 요청부터 HTTP/3 시도 가능
    → 가장 빠른 발견 방법
```

---

## 💻 실험으로 확인하기

### 실험 1: 어떤 프로토콜로 통신하는지 확인

```bash
# curl로 확인
curl -I --http3 https://example.com  # HTTP/3 강제
curl -I --http2 https://example.com  # HTTP/2 강제
curl -Iv https://example.com         # 협상된 프로토콜 표시
# * ALPN, server accepted to use h2
# * HTTP/2 200

# Chrome DevTools → Network 탭 → Protocol 컬럼
# h3 (HTTP/3), h2, http/1.1로 표시
```

### 실험 2: nginx에 HTTP/3 활성화

```nginx
server {
    # HTTP/2 (TCP 443)
    listen 443 ssl http2;
    
    # HTTP/3 (UDP 443)
    listen 443 quic reuseport;
    
    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_ciphers TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384;
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    # HTTP/3 광고 (Alt-Svc 헤더)
    add_header Alt-Svc 'h3=":443"; ma=86400' always;
    
    # 0-RTT 활성화 (idempotent 요청만)
    ssl_early_data on;
}
```

### 실험 3: TCP HoL Blocking 시뮬레이션 (Linux tc)

```bash
# 의도적으로 5% 패킷 손실 추가
sudo tc qdisc add dev eth0 root netem loss 5%

# HTTP/2와 HTTP/3로 같은 페이지 로드 측정
curl --http2 -w "@curl-format.txt" -o /dev/null -s https://example.com
curl --http3 -w "@curl-format.txt" -o /dev/null -s https://example.com

# 손실 환경에서 HTTP/3가 일관되게 빠름
# 손실 없는 환경에서는 거의 차이 없음

# 원복
sudo tc qdisc del dev eth0 root
```

### 실험 4: 103 Early Hints 효과 측정

```javascript
// Node.js + Express
import express from 'express';
const app = express();

app.get('/article/:id', async (req, res) => {
  // [1] 본문 처리 전 103 전송
  res.writeEarlyHints({
    link: [
      '</critical.css>; rel=preload; as=style',
      '</fonts/main.woff2>; rel=preload; as=font; crossorigin',
    ]
  });
  
  // [2] 느린 DB 조회 (~300ms)
  const article = await db.getArticle(req.params.id);
  
  // [3] HTML 응답
  res.send(`
    <link rel="stylesheet" href="/critical.css">
    <h1>${article.title}</h1>
    ...
  `);
});
```

```
측정 (DevTools Network 탭):
  Without 103: critical.css 다운로드 시작 = HTML 파싱 시점 (~350ms)
  With 103:    critical.css 다운로드 시작 = 103 수신 시점 (~30ms)
  → critical.css가 HTML보다 먼저 도착, FCP 200ms 단축
```

### 실험 5: connection migration 확인 (모바일)

```
시나리오: 모바일 디바이스에서 동영상 스트리밍 중 Wi-Fi → LTE 전환

HTTP/2 (TCP):
  Wi-Fi IP에 바인딩된 TCP connection 끊김
  새 IP로 재연결 → TLS 재핸드셰이크
  스트림 버퍼링/재시작 (~수 초)

HTTP/3 (QUIC):
  connection ID로 식별
  IP만 갱신, 같은 connection 유지
  스트림 중단 없음 (수백 ms 미만 글리치)

Chrome DevTools (모바일 디바이스):
  chrome://net-internals/#quic
  → connection migration 이벤트 확인 가능
```

---

## 📊 before/after 정량 비교

```
시나리오: 메인 페이지 첫 방문 (cold), 36개 자원, 1.5MB

[HTTP/1.1]
  6 connection × TLS/TCP 핸드셰이크
  병렬도 6 → 자원 36개를 6 × 6 라운드로 전송
  TTFB: 220ms
  LCP: 2,800ms
  
[HTTP/2 + TLS 1.2]
  1 connection (TLS handshake 2 RTT)
  멀티플렉싱 → 36개 병렬 응답
  HPACK으로 헤더 크기 ~60% 감소
  TTFB: 180ms
  LCP: 1,400ms
  → HTTP/1.1 대비 50% 단축

[HTTP/2 + TLS 1.3]
  TLS 1 RTT로 단축
  TTFB: 150ms
  LCP: 1,200ms

[HTTP/3 (QUIC) + TLS 1.3]
  QUIC 1 RTT (TLS 통합)
  손실 환경(3%): HTTP/2 대비 30% 빠름
  손실 없음: 거의 동일
  TTFB: 130ms
  LCP: 1,100ms (손실 없음), 1,400ms (손실 3%)

[HTTP/3 + 0-RTT resume (재방문)]
  TTFB: 60ms (첫 요청부터 0 RTT)
  LCP: 700ms (캐시 결합 시 더)

[+103 Early Hints]
  동적 페이지 TTFB 300ms 가정 시
  critical 자원이 TTFB 동안 prefetch 완료
  LCP -150~250ms 추가 단축
```

---

## 🤔 트레이드오프

```
HTTP/1.1 유지:
  ✅ 호환성 최고, 디버깅 쉬움 (텍스트)
  ✅ 일부 구식 클라이언트/프록시 환경
  ❌ 거의 모든 면에서 느림
  → 현대 환경에서 권장 안 함

HTTP/2:
  ✅ 멀티플렉싱, HPACK
  ✅ 모든 주요 브라우저/서버 지원
  ❌ TCP HoL blocking
  → 기본값으로 채택 적합

HTTP/3:
  ✅ TCP HoL 해결, connection migration, 0-RTT
  ✅ 손실/모바일 환경에서 명확한 이점
  ❌ UDP 차단하는 일부 네트워크 (기업/공공망)
  ❌ 설정 복잡도(QUIC 라이브러리, UDP buffer 튜닝)
  ❌ 모니터링/디버깅 도구 미성숙
  → HTTP/2 폴백 함께 운영 권장

TLS 1.3 + 0-RTT:
  ✅ 핸드셰이크 단축
  ❌ replay attack 위험 (POST/PUT에는 안전 X)
  → GET/HEAD 등 idempotent에만 0-RTT 허용

HTTP/2 server push:
  ❌ Chrome 제거, 효용 없음
  → 사용 금지, 103 Early Hints로 대체

103 Early Hints:
  ✅ TTFB 느린 동적 페이지에 효과 큼
  ❌ HTTP/1.1 클라이언트 비호환 (HTTP/2+ 필요)
  ❌ 일부 CDN/프록시가 1xx 응답 못 전달 (Cloudflare는 지원)
  → 적용 가능 환경 확인 필수

domain sharding:
  ❌ HTTP/2 이상에서 안티패턴
  → 단일 도메인 사용
```

---

## 📌 핵심 정리

```
HTTP 프로토콜 진화의 본질
  HTTP/1.1: 1 connection = 1 동시 요청 (병렬도 6)
  HTTP/2: 멀티플렉싱 (HTTP-level HoL 해결)
  HTTP/3: QUIC over UDP (TCP-level HoL 해결, conn migration)

domain sharding은 HTTP/2 시대의 안티패턴
  단일 도메인 + HTTP/2 멀티플렉싱이 정답
  shard마다 TLS/TCP/HPACK 비용 추가

TLS 1.3
  핸드셰이크 1 RTT (1.2는 2 RTT)
  0-RTT resume: idempotent 요청 한정

HTTP/3 (QUIC) 결정적 이점
  손실 환경에서 TCP HoL 회피
  Wi-Fi ↔ 셀룰러 전환 시 connection migration
  Alt-Svc 또는 DNS HTTPS RR로 발견

103 Early Hints
  본문 응답 전 prefetch 힌트 전송
  TTFB 느린 동적 페이지의 LCP 단축
  HTTP/2 push를 대체

server push는 잊어라
  Chrome 제거, 사실상 deprecated
  103 Early Hints 사용
```

---

## 🤔 생각해볼 문제

**Q1.** HTTP/1.1 사이트에서 domain sharding(cdn1, cdn2, cdn3)을 사용 중이다. HTTP/2로 전환하면서 sharding을 그대로 두면 어떤 일이 벌어지며, 어떻게 통합해야 하는가?

**Q2.** HTTP/3을 활성화했는데 일부 기업 네트워크 사용자가 페이지 로드 실패를 보고한다. 원인은 무엇이며, 어떻게 폴백을 보장해야 하는가?

**Q3.** TLS 1.3 0-RTT를 모든 요청에 활성화하면 어떤 보안 사고가 가능한가? 안전한 사용 범위는?

> 💡 **해설**
>
> **Q1.** sharding을 유지하면 HTTP/2의 이점이 크게 훼손된다. (1) 도메인마다 별도 TLS 핸드셰이크가 발생해 cold 상태에서 추가 RTT가 누적된다. (2) HPACK 헤더 압축은 connection 단위라 도메인 분리만큼 효율이 떨어진다. (3) 우선순위 스케줄링이 connection별로 독립이라 단일 connection 대비 자원 우선순위가 분산된다. 통합 방법: 단일 호스트(예: `cdn.example.com`)로 모든 자원을 통일하고 DNS/CDN 라우팅으로 처리. 기존 URL을 점진적으로 새 도메인으로 마이그레이션하면서 301 리다이렉트 또는 빌드 시점에 일괄 치환. 한 번에 다 못 바꾸면 Critical path 자원(LCP 자원, CSS, 폰트)부터 단일 도메인으로 옮긴다.
>
> **Q2.** UDP 443 포트가 차단된 환경이 원인이다. 일부 기업/공공/모바일 캐리어 방화벽이 UDP 트래픽을 막거나 QUIC 패킷을 인식하지 못해 폐기한다. 폴백 메커니즘: (1) Alt-Svc 헤더로 HTTP/3을 광고하되 HTTP/2 listener도 함께 운영 — 클라이언트가 HTTP/3 시도 실패 시 HTTP/2로 자동 폴백한다. (2) 첫 요청은 HTTP/2로 받고 Alt-Svc로 HTTP/3을 알림 → 첫 페이지 로드는 안전, 이후 HTTP/3 시도. (3) 브라우저는 HTTP/3 시도 시 짧은 타임아웃 후 HTTP/2 폴백 (Chrome 기본 동작). 핵심은 HTTP/3을 추가하는 것이지 HTTP/2를 제거하는 게 아니다. UDP가 차단된 환경에서도 사용자가 동작해야 한다.
>
> **Q3.** Replay attack이 가능하다. 0-RTT 데이터는 PSK(Pre-Shared Key)로 암호화되어 즉시 전송되는데, 공격자가 이 데이터를 캡처해서 같은 서버에 재전송하면 서버는 정상 요청으로 처리한다. GET `/transfer?amount=1000&to=attacker` 같은 요청이 재실행될 수 있다. 따라서 0-RTT는 idempotent하고 부수효과 없는 요청에만 허용해야 한다 — 일반적으로 GET, HEAD, OPTIONS. POST/PUT/DELETE는 0-RTT 거부. 추가 방어: (1) 서버에서 anti-replay 캐시 운영(Nonce 기반, 시간 윈도우 내 동일 요청 거부), (2) 1.5-RTT 미만의 추가 검증 단계, (3) 0-RTT 데이터의 영향 범위를 읽기 작업으로 제한. nginx의 `ssl_early_data on`은 안전한 경우에만 켜고 애플리케이션에서 `$ssl_early_data` 변수로 0-RTT 여부를 확인해 위험한 작업을 거부해야 한다.

---

> 더 깊이 들어가고 싶다면 [network-deep-dive 레포](https://github.com/dev-book-lab/network-deep-dive)에서 TCP/QUIC/TLS의 패킷 단위 동작과 운영 사례를 다룬다.

---

<div align="center">

**[⬅️ 이전: CDN](./02-cdn.md)** | **[다음: Service Worker 캐싱 ➡️](./04-service-worker.md)**

</div>
