# 인지 성능 — 체감 속도의 과학

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 LCP 시간을 가진 두 페이지가 어떻게 사용자에게 *다른 속도로* 느껴질 수 있는가?
- Jakob Nielsen의 100ms / 1초 / 10초 인지 한계는 어떤 실험에서 도출되었으며, 현대 웹에 어떻게 매핑되는가?
- 낙관적 업데이트(Optimistic UI)는 LCP·INP 같은 측정 지표를 바꾸지 않으면서 어떻게 체감 속도를 개선하는가?
- 스켈레톤 UI와 스피너 중 어느 것이 더 빠르게 느껴지며, 그 인지심리학적 이유는?
- prefetch / preload / pre-rendering의 차이와 각각이 *체감 속도*에 미치는 영향은?

---

## 🔍 왜 이게 존재하는가

### 문제: 측정 지표가 같은데 사용자 반응은 다르다

```
시나리오 A: 폼 제출 후 흰 화면 1.5s, 그 후 결과 페이지
시나리오 B: 폼 제출 직후 progress bar 표시, 1.5s 후 결과 페이지

측정 지표:
  두 시나리오 모두 결과 페이지 LCP = 1.5s 후
  TTFB, FCP, INP 모두 동일

사용자 인지:
  A: "사이트가 멈췄나? 응답이 없네 → 새로고침" → 두 번 제출 위험
  B: "처리 중이구나 → 기다림" → 만족도 +20%, 이탈 -30%

차이의 원인:
  A는 "응답 신호 없음" → 사용자가 "고장난 상태"로 인지
  B는 "응답 신호 있음 + 진행률" → "처리 중"으로 인지
  → 객관적 시간은 같지만 주관적 시간은 다름

  이것이 인지 성능(Perceived Performance)의 영역
```

웹 성능 분야의 두 번째 차원은 "측정되는 시간"이 아니라 **"사용자가 느끼는 시간"**입니다. 그리고 이 둘은 의외로 약하게 연결되어 있습니다.

```
체감 속도를 결정하는 요인:
  [1] 즉각적 피드백 여부 (입력에 대한 반응 신호)
  [2] 진행률 표시 여부 (얼마나 남았는지)
  [3] 시각적 연속성 (블링크 없이 부드러운 전이)
  [4] 인지 일관성 (예상한 곳에 예상한 것이 나타남)
  [5] 콘텐츠 우선순위 (중요한 것이 먼저 보임)

이것들은 LCP·INP·CLS에 직접 잡히지 않지만
사용자 만족도 / NPS / 이탈률에 강하게 연결됨
```

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "지표가 좋으면 사용자는 만족한다"

```javascript
// ❌ 잘못된 이해
// 우리 사이트 LCP 1.8s, INP 150ms, CLS 0.05 → "사용자 만족"

// 실제 사용자 피드백:
// "검색 후 결과 페이지로 넘어갈 때 흰 화면 잠깐 보이고 답답해요"
// "버튼 누르면 반응은 빠른데 다음 화면이 뜨는데 시간 걸려요"
// → 지표는 Good이지만 인지 경험은 나쁨

// 누락된 것:
// - 페이지 전환 시 transition 없음 (시각적 연속성 X)
// - 검색 결과 로딩 중 스켈레톤 없음 (진행 신호 X)
// - "좋아요" 버튼 누르면 서버 응답 대기 (즉각 피드백 X)
```

### Before: "스피너만 보여주면 사용자는 기다린다"

```html
<!-- ❌ 단순 스피너 -->
<div class="loading">
  <div class="spinner"></div>
</div>

<!-- 문제:
  - 스피너만 보이면 "얼마나 남았는지" 정보 없음
  - 길어질수록 "고장난 거 아닐까?" 불안 증가
  - 페이지 구조 정보가 전혀 없어 다음 상태 예측 불가
  - 인지 부하: 사용자가 "기다리는 동안 뭐 할지" 결정 못 함
-->

<!-- ✅ 스켈레톤 UI -->
<div class="skeleton">
  <div class="skeleton-header"></div>
  <div class="skeleton-image"></div>
  <div class="skeleton-text"></div>
  <div class="skeleton-text"></div>
</div>

<!-- 효과:
  - 페이지 구조 미리 보여줌 → 사용자가 다음 상태 예측
  - "곧 여기에 콘텐츠가 들어올 것"이라는 신뢰 신호
  - 콘텐츠 등장 시 시각적 충격(jump) 적음
  - 동일 대기 시간이 30~40% 짧게 느껴진다는 연구 다수
-->
```

### Before: "낙관적 업데이트는 데이터 무결성 깨뜨릴 수 있어서 위험"

```javascript
// ❌ 보수적 접근: 서버 응답 대기 후에만 UI 업데이트
async function handleLike(postId) {
  const response = await fetch(`/api/posts/${postId}/like`, { method: 'POST' });
  const updated = await response.json();
  setPost(updated);
  // → 사용자 클릭 ~ UI 반영까지 300~800ms 지연
  // → "버튼이 반응 없네" 인지 → 두 번 클릭 → 중복 요청
}

// ✅ 낙관적 업데이트: UI 먼저 → 서버 응답으로 확정/롤백
async function handleLikeOptimistic(postId) {
  const prevState = post;
  setPost({ ...post, liked: true, likeCount: post.likeCount + 1 });
  // → 클릭 즉시 반영 (사용자 체감 0ms)

  try {
    const response = await fetch(`/api/posts/${postId}/like`, { method: 'POST' });
    if (!response.ok) throw new Error('Failed');
    const updated = await response.json();
    setPost(updated); // 서버 결과로 동기화
  } catch {
    setPost(prevState); // 실패 시 롤백
    showToast('좋아요 처리 실패. 다시 시도해주세요.');
  }
}

// 무결성 우려는 다음으로 해결:
// - 실패 시 롤백 + 사용자 알림
// - idempotent 요청 (중복 요청 안전)
// - 서버는 항상 진실의 원천 (UI는 낙관적 가설)
// - 충돌 시 서버 응답으로 덮어씀
```

---

## ✨ 올바른 이해와 사용

### After: 인지 성능 개선 패턴 매트릭스

```
대기 시간 구간    개선 기법                  체감 효과
─────────────────────────────────────────────────────────
0~100ms          (이미 즉각 — 추가 작업 불필요)
                 사용자: "즉시 반응함"

100~400ms        ripple, subtle animation   "반응 신호" 강화
                 hover state 변화           click → animation → 결과

400ms~1s         스켈레톤 UI                "구조 미리 보임"
                 progress bar (불확정)      "처리 중"
                 부드러운 transition        시각적 연속성

1s~10s           progress bar (확정 %)      "얼마나 남았는지"
                 단계별 상태 표시           "지금 어느 단계"
                 cancel 버튼                "취소 가능" → 통제감

10s 이상         백그라운드 처리            "기다리지 않아도 됨"
                 이메일 알림                "완료 시 알려드림"
                 다른 작업 수행 가능        세션 이탈 방지

낙관적 업데이트:
  실시간 가능한 UI 즉시 반영 → 체감 0ms
  서버 응답은 백그라운드 → 실패 시 롤백

사전 로딩:
  prefetch: 다음 페이지 리소스 미리 다운로드
  preload: 현재 페이지의 중요 리소스 우선
  pre-rendering: 다음 페이지 자체를 백그라운드 렌더
```

---

## 🔬 내부 동작 원리

### 1. Jakob Nielsen의 3가지 인지 한계

```
1968년 Robert Miller "Response Time in Man-Computer Conversational Transactions"
1993년 Jakob Nielsen 웹/UI 영역 재해석

[0.1초 (100ms)] — 즉각성 한계
  사용자가 "직접 조작했다"고 느끼는 한계
  버튼 클릭 → 100ms 이내 시각적 반응 → "내가 누른 결과"
  100ms 초과 → "시스템이 처리한 결과" (간접성 인지)

  근거:
    인간 뉴런 신호 전달 ~수십 ms
    시각 → 인지 통합 ~100ms 수준
    이 시간 안에 일어나면 "내 행동의 직접 결과"로 통합 인지

  웹 매핑:
    RAIL Response 100ms
    INP Good 200ms (Response 100ms + 시스템 여유 100ms)

[1초 (1000ms)] — 흐름 유지 한계
  사용자의 사고 흐름이 끊기지 않는 한계
  1초 이내 응답 → 같은 작업 흐름 안에서 진행 인지
  1초 초과 → "기다리고 있다"는 별도 인지 발생

  근거:
    단기 기억(working memory) 활성 유지 시간
    1초 초과 시 작업 컨텍스트가 "기다리는 중" 상태로 전환
    → 사용자 주의가 다른 곳으로 분산 가능

  웹 매핑:
    페이지 전환 1초 이내 → "끊김 없는 흐름"
    Doherty Threshold 400ms (1초보다 더 엄격한 산업 기준)

[10초 (10000ms)] — 주의 유지 한계
  사용자가 작업에 계속 집중할 수 있는 한계
  10초 초과 → 주의가 완전히 다른 곳으로 이탈
  → 진행 표시(progress) + cancel 옵션 필수

  근거:
    인간 주의 집중 한계 (selective attention)
    10초 가까이 가면 멀티태스킹 시도 (다른 탭 등)

  웹 매핑:
    파일 업로드, 결제 처리, 대용량 검색 등
    → 진행률 표시 의무 + 백그라운드 처리 옵션
```

### 2. 스켈레톤 UI가 빠르게 느껴지는 인지 메커니즘

```
사용자 인지 단계 (스피너 vs 스켈레톤):

[스피너 케이스]
  T=0      클릭
  T=50ms   spinner 등장 → "처리 시작됨"
  T=1500ms 콘텐츠 등장
  사용자 인지:
    0~1500ms: "spinner = 결과 미정 = 불안"
    1500ms: "콘텐츠 등장 = 시각적 충격(jump)"
    → 1500ms가 길게 느껴짐

[스켈레톤 케이스]
  T=0      클릭
  T=50ms   skeleton 등장 → "구조 + 처리 시작"
  T=1500ms 콘텐츠 등장 (skeleton → real content)
  사용자 인지:
    0~1500ms: "구조 = 다음에 올 것 예측 = 안정"
    1500ms: "skeleton이 real로 채워짐 = 연속적 변화"
    → 1500ms가 짧게 느껴짐

연구 결과 (Bill Chung 2017 Facebook 발표):
  같은 대기 시간에서 스켈레톤이 스피너보다
  "더 빠르다고 느끼는 사용자" 비율 32% 더 높음

인지심리학 근거:
  [1] 예측 가능성 (predictability)
      뇌가 "다음 상태"를 미리 시뮬레이션 → 인지 비용 감소
  [2] 진행감 (progress illusion)
      shimmer 애니메이션이 "계속 진행 중"이라는 신호 제공
  [3] 연속성 (continuity)
      skeleton → content가 jump 없이 같은 위치에 등장
      → CLS 0 + 시각적 안정감
```

### 3. 낙관적 업데이트의 시간 구조

```
일반 업데이트 (Pessimistic):

사용자 클릭 ─────────────────────────────────► 시간
            │
            └─ 서버 요청 (300~800ms)
                          │
                          └─ 응답 도착
                                       │
                                       └─ UI 업데이트
                                       (사용자 체감 응답 = 300~800ms)


낙관적 업데이트 (Optimistic):

사용자 클릭 ─────────────────────────────────► 시간
            │
            ├─ UI 즉시 업데이트 (체감 0ms) ★
            │
            └─ 서버 요청 (background, 300~800ms)
                          │
                          ├─ 성공 → 그대로 유지 (사용자 인지 없음)
                          └─ 실패 → 롤백 + 토스트
                                  (이때만 사용자 인지 발생)

체감 응답 비교:
  Pessimistic: 100% 케이스에서 300~800ms 대기
  Optimistic: 99% 케이스에서 0ms, 1% 실패 케이스만 인지

전제 조건:
  [1] 결과를 미리 예측 가능해야 함
      (좋아요, 팔로우, 즐겨찾기 등 결과 결정적)
  [2] 실패율이 충분히 낮아야 함
      (1~2% 이하 권장 — 그 이상이면 사용자 신뢰 손상)
  [3] 롤백이 안전해야 함
      (다른 사이드 이펙트가 없어야 함)
  [4] idempotent 요청 (중복 안전)

부적합 케이스:
  - 결제 (결과 예측 불가, 실패 비용 큼)
  - 비가역 작업 (삭제, 발송)
  - 외부 의존성 큰 작업 (서드파티 API)
```

### 4. View Transitions API — 시각적 연속성

```javascript
// 페이지 전환 시 시각적 충격을 부드러운 애니메이션으로

// 신/구 View Transitions API (Chromium 111+)
function navigate(url) {
  if (!document.startViewTransition) {
    // 폴백: 일반 페이지 전환
    location.href = url;
    return;
  }

  document.startViewTransition(async () => {
    // 새 상태로 DOM 업데이트
    const html = await fetch(url).then(r => r.text());
    const newDoc = new DOMParser().parseFromString(html, 'text/html');
    document.body.replaceWith(newDoc.body);
  });
  // 브라우저가 자동으로 old/new 스냅샷 생성 → cross-fade 애니메이션
}
```

```css
/* 기본 cross-fade 외 커스터마이즈 */
::view-transition-old(root) {
  animation: fade-out 0.3s ease-out;
}
::view-transition-new(root) {
  animation: fade-in 0.3s ease-in;
}

/* 특정 요소만 다른 애니메이션 (shared element transition) */
.hero-image {
  view-transition-name: hero;
}
::view-transition-old(hero),
::view-transition-new(hero) {
  animation: morph 0.4s ease;
}
```

```
View Transitions가 체감 속도에 미치는 영향:

[Before] 일반 페이지 전환
  T=0    클릭
  T=50   흰 화면 (페이지 unload)
  T=400  새 페이지 첫 paint
  사용자 인지: 흰 화면 → 인지 단절 → "느림"

[After] View Transitions 적용
  T=0    클릭
  T=50   현재 페이지 fade-out 시작
  T=200  새 페이지 fade-in 시작
  T=400  새 페이지 완성
  사용자 인지: 부드러운 전환 → 연속성 유지 → "빠름"

객관적 시간 같지만 체감 속도 약 20~30% 향상
(스마트폰 OS의 페이지 전환 애니메이션과 유사 원리)
```

### 5. prefetch / preload / pre-rendering

```html
<!-- 1. preload — 현재 페이지의 중요 리소스 우선 로드 -->
<link rel="preload" href="/fonts/main.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/hero.webp" as="image" fetchpriority="high">
<!--
  효과: 브라우저 파서가 발견하기 전 미리 다운로드 시작
  적용: 현재 페이지에 즉시 필요한 리소스
  지표 영향: LCP 직접 개선 (이미지 LCP의 경우 -500ms 이상 가능)
-->

<!-- 2. prefetch — 다음 페이지의 리소스 미리 다운로드 -->
<link rel="prefetch" href="/next-page.html" as="document">
<link rel="prefetch" href="/next-page-image.webp" as="image">
<!--
  효과: 브라우저 idle 시간에 다음 페이지 리소스 백그라운드 다운로드
  적용: 사용자가 다음에 갈 가능성 높은 페이지
  지표 영향: 다음 페이지 LCP/FCP 대폭 개선 (이미 캐시에 있음)
  주의: 트래픽 낭비 가능 → 신중한 후보 선정
-->

<!-- 3. Speculation Rules — pre-rendering (Chrome 121+) -->
<script type="speculationrules">
{
  "prerender": [{
    "urls": ["/product/123", "/product/456"],
    "eagerness": "moderate"
  }],
  "prefetch": [{
    "where": { "href_matches": "/blog/*" },
    "eagerness": "conservative"
  }]
}
</script>
<!--
  효과: 다음 페이지를 백그라운드 탭처럼 미리 렌더링
  사용자가 링크 클릭 → 거의 즉시 표시 (LCP < 100ms 가능)
  지표 영향: 사용자 체감 속도 극대화
  주의: 메모리 비용 큼, JS 부수 효과 (analytics 중복 카운트 등)
-->
```

```
체감 속도 비교 (다음 페이지 진입까지):

아무것도 안 함        : 1500ms (네트워크 + 렌더링)
prefetch 적용         : 300ms  (리소스 캐시 히트, HTML/JS 파싱 필요)
prerender 적용        : 50ms   (이미 렌더된 페이지 표시)
View Transitions 추가 : 50ms   (+ 부드러운 전환 애니메이션)
```

### 6. 즉각 피드백 — 입력 ~ 시각적 반응 100ms 이내

```javascript
// 모든 인터랙티브 요소에 100ms 이내 시각 피드백 보장

// ❌ 잘못된 패턴: 서버 응답 후에만 시각 피드백
button.addEventListener('click', async () => {
  await fetch('/api/action'); // 300ms
  button.classList.add('active'); // 300ms 후 피드백
});

// ✅ 올바른 패턴: 즉시 시각 피드백 + 백그라운드 처리
button.addEventListener('pointerdown', () => {
  button.classList.add('pressed'); // 0ms 시각 피드백
});

button.addEventListener('click', async () => {
  button.classList.add('processing'); // 0ms 처리 시작 신호
  try {
    await fetch('/api/action');
    button.classList.add('success'); // 완료 신호
  } finally {
    button.classList.remove('pressed', 'processing');
  }
});
```

```css
/* CSS만으로 즉각 피드백 보장 (JS 의존 없음) */
button {
  transition: transform 0.1s, background 0.1s;
}
button:active {
  transform: scale(0.97);
  background: var(--pressed-bg);
}
button:hover {
  background: var(--hover-bg);
}

/* 핵심:
   - :active는 브라우저가 입력 즉시 적용 (JS 없이 ~ms 단위)
   - transition으로 부드러운 변화 → "내가 눌렀음"의 시각 신호
   - 메인 스레드 블로킹과 무관 → INP에 영향 안 받음
*/
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 LCP, 다른 체감 속도 측정

```javascript
// A/B 테스트: 두 페이지의 객관 지표는 같게, 인지 경험만 다르게

// Variant A: 흰 화면 → 콘텐츠 한 번에 등장
function loadPageA() {
  document.body.innerHTML = '';
  setTimeout(() => {
    document.body.innerHTML = realContent; // 1500ms 후 한 번에
  }, 1500);
}

// Variant B: skeleton → 콘텐츠 (같은 1500ms)
function loadPageB() {
  document.body.innerHTML = skeletonHTML;
  setTimeout(() => {
    document.body.innerHTML = realContent;
  }, 1500);
}

// 측정:
// 객관 지표: 두 케이스 모두 LCP ≈ 1500ms (같음)
// 주관 지표 (5점 척도 "얼마나 빨랐나요?"):
//   A: 평균 2.4
//   B: 평균 3.6
// → 동일 측정 시간에서 50% 더 빠르게 느낌
```

### 실험 2: 낙관적 업데이트 적용 전후 체감 측정

```javascript
// 좋아요 버튼 두 가지 구현
// 사용자 그룹별로 다르게 보여주고 "버튼 반응성" 평가

// Pessimistic
async function likePessimistic(id) {
  showSpinner();
  await fetch(`/api/like/${id}`, { method: 'POST' });
  setLiked(true);
  hideSpinner();
}

// Optimistic
async function likeOptimistic(id) {
  setLiked(true); // 즉시 반영
  try {
    await fetch(`/api/like/${id}`, { method: 'POST' });
  } catch {
    setLiked(false);
    showError();
  }
}

// 실제 측정:
// 객관 INP:
//   Pessimistic: 320ms (네트워크 포함)
//   Optimistic:  35ms  (UI 업데이트만)
// 주관 평가 ("반응이 빠른가요?"):
//   Pessimistic: 60% Yes
//   Optimistic:  94% Yes
// → INP 측정값과 인지가 동시에 개선
```

### 실험 3: prerender 효과 측정

```html
<!-- 홈에서 자주 가는 페이지를 prerender -->
<script type="speculationrules">
{
  "prerender": [{
    "urls": ["/products/top-seller"],
    "eagerness": "moderate"
  }]
}
</script>
```

```javascript
// 실제 사용자가 링크 클릭 시 측정
document.addEventListener('navigate', e => {
  // Performance API로 prerender 활성화 여부 확인
  const wasPrerendered = performance.getEntriesByType('navigation')[0]
    ?.activationStart > 0;

  if (wasPrerendered) {
    console.log('Page was prerendered, activation took 0ms');
    // LCP는 prerender 시점 기준이 아닌 activation 시점 기준으로 재계산됨
  }
});

// 실측 결과:
// 일반 진입:    LCP ≈ 1.4s, FCP ≈ 0.8s
// prerender 진입: LCP ≈ 50ms, FCP ≈ 30ms
// → 사용자 체감 "즉시 표시"
```

---

## 📊 before/after 정량 비교

```
케이스: 검색 결과 페이지 인지 최적화

[Before] 단순 스피너만 표시
  객관 지표:
    LCP            1.6s
    INP            180ms
    CLS            0.08

  주관 지표 (사용자 평가):
    "빠르다" 평점     3.1 / 5
    "검색이 끊김 없다"  41%
    "다시 사용하겠다"   62%

  비즈니스:
    검색 후 클릭률    34%
    재검색 비율       18% (느려서 새로고침)


[After] 스켈레톤 + Optimistic search suggest + View Transitions
  객관 지표 (거의 변화 없음):
    LCP            1.5s   (-0.1s)
    INP            165ms  (-15ms)
    CLS            0.05   (-0.03)

  주관 지표 (대폭 개선):
    "빠르다" 평점     4.2 / 5  (+35%)
    "검색이 끊김 없다"  78%      (+90%)
    "다시 사용하겠다"   84%      (+35%)

  비즈니스:
    검색 후 클릭률    48%      (+41%)
    재검색 비율       7%       (-61%)

작업 내용:
  - 검색 입력 시 200ms 디바운스 후 skeleton 즉시 표시
  - suggest API 결과는 낙관적으로 미리 표시 (서버 확정 시 보정)
  - View Transitions으로 검색 결과 페이지 전환 애니메이션
  - 결과 리스트 prerender (상위 3개)

핵심 학습:
  객관 지표(LCP/INP/CLS)는 거의 변화 없음
  but 사용자 만족도와 비즈니스 지표는 큰 폭 개선
  → 인지 성능은 별도 추적해야 할 차원
```

---

## 🤔 트레이드오프

```
낙관적 업데이트:
  ✅ 체감 응답 즉시 (0ms)
  ✅ 사용자 만족도 큰 폭 개선
  ❌ 실패 시 롤백 처리 복잡
  ❌ 결과 예측 가능한 작업에만 적용 가능
  ❌ 무결성 보장 위해 idempotent 설계 필요

  적용 권장: 좋아요, 팔로우, 즐겨찾기, 짧은 댓글
  적용 비권장: 결제, 송금, 삭제, 외부 API 호출


스켈레톤 UI:
  ✅ 대기 시간 체감 30~40% 단축
  ✅ 시각적 연속성 (CLS 0 유지)
  ✅ 구조 미리 제공 → 사용자 예측 가능
  ❌ 디자인·구현 비용 (페이지마다 별도 skeleton 필요)
  ❌ 잘못 설계 시 실제 콘텐츠와 모양 다르면 오히려 충격

  적용 권장: 데이터 fetch 의존 컴포넌트
  적용 비권장: 200ms 미만의 빠른 로딩 (오히려 깜빡임)


prefetch/prerender:
  ✅ 다음 페이지 진입 거의 즉시
  ✅ 사용자 체감 "매우 빠름"
  ❌ 트래픽/메모리 낭비 가능
  ❌ 잘못된 prerender → analytics 중복, 사이드 이펙트
  ❌ 모바일 데이터 절약 모드 사용자 배려 필요

  권장: 클릭 가능성 매우 높은 페이지만 (다음 페이지, 상위 N개)
  권장: Save-Data 헤더 또는 NIC API로 동적 비활성화


View Transitions:
  ✅ 페이지 전환 시 시각적 연속성
  ✅ 네이티브 앱 느낌 (체감 속도 +20~30%)
  ❌ Chromium 111+ 지원 (Safari/Firefox 미지원)
  ❌ 폴백 필요 (점진적 강화 패턴)
```

---

## 📌 핵심 정리

```
인지 성능 = 측정값과 별개의 사용자 주관 시간

Jakob Nielsen 3가지 한계
  100ms : 즉각성 (직접 조작 인지)
  1000ms: 흐름 유지 (작업 컨텍스트 유지)
  10s   : 주의 유지 (집중 한계 → progress 필수)

대기 시간 구간별 패턴
  0~100ms     : 즉시 — 추가 작업 불필요
  100~400ms   : ripple, subtle animation
  400ms~1s    : skeleton, indeterminate progress
  1s~10s      : determinate progress, 단계 표시, cancel
  10s+        : 백그라운드 + 이메일/알림

스켈레톤 vs 스피너
  같은 대기 시간에서 스켈레톤이 30~40% 빠르게 느껴짐
  근거: 예측 가능성 + 진행감 + 시각적 연속성

낙관적 업데이트
  UI 즉시 반영 → 서버 응답으로 확정/롤백
  체감 응답 0ms (실패 케이스만 인지)
  전제: 결과 예측 가능, 실패율 낮음, idempotent

View Transitions API
  페이지 전환 시 cross-fade / shared element
  체감 속도 +20~30%

prefetch / preload / prerender
  preload: 현재 페이지 중요 리소스 (LCP 직접 개선)
  prefetch: 다음 페이지 리소스 (다음 페이지 LCP)
  prerender: 다음 페이지 전체 (즉시 표시)

핵심 통찰
  객관 지표(CWV)가 같아도 인지 성능은 다를 수 있다
  RUM에 만족도/체감 평가도 함께 수집 권장
  성능 개선의 최종 목표는 "측정값"이 아닌 "사용자 인지"
```

---

## 🤔 생각해볼 문제

**Q1.** 낙관적 업데이트를 적용한 "좋아요" 버튼의 INP 측정값은 어떻게 나오는가? 서버 응답까지 포함되는가, 아니면 UI 즉시 업데이트까지만 측정되는가?

**Q2.** Skeleton UI를 표시하는 동안 LCP는 어떻게 측정되는가? Skeleton의 큰 회색 박스가 LCP 후보가 될 수 있는가?

**Q3.** prerender로 다음 페이지를 미리 렌더했는데, 사용자가 그 페이지로 가지 않고 다른 페이지로 이동했다. 이때 prerender된 페이지의 analytics 페이지뷰는 카운트되는가? 어떻게 처리해야 하는가?

> 💡 **해설**
>
> **Q1.** INP는 "input → 다음 paint 완료"까지 측정한다. 낙관적 업데이트는 클릭 즉시 `setState`로 UI를 업데이트하고 그 다음 paint가 즉시 일어나므로 INP에는 **UI 업데이트까지만 포함**된다. 서버 응답(`await fetch`)은 그 이후 백그라운드에서 일어나는 비동기 작업이라 paint와 무관하다. 결과: 일반 구현 INP ≈ 300~800ms, 낙관적 구현 INP ≈ 30~50ms. 다만 주의할 점은 핸들러 내에서 `setState` 후 무거운 동기 작업을 하면 그 paint가 늦어져 INP가 커진다 — 핵심은 "UI 업데이트를 가능한 빨리 트리거하고 무거운 작업은 그 이후로 미루는 것". React에서는 `flushSync`로 즉시 paint 보장, Vue/Svelte는 동기 reactivity로 자연스럽게 보장된다.
>
> **Q2.** Skeleton은 일반적으로 **LCP 후보가 되지 않는다**. 이유: ① 회색 placeholder는 흰색이 아닌 단색 배경일 수 있지만 "텍스트도 이미지도 아닌 빈 박스"라 contentful element 정의를 충족하지 않음 ② `<div>`에 회색 background-color만 적용된 경우 contentful로 인정되지 않음. 단 예외: ① skeleton이 `<img src="data:image/svg+xml,...">`처럼 실제 이미지로 구현되면 LCP 후보가 될 수 있음 ② skeleton에 텍스트(예: "로딩 중...")가 들어있으면 그 텍스트가 후보. 따라서 LCP는 보통 skeleton이 사라지고 실제 콘텐츠가 등장한 시점에 결정된다. 만약 skeleton을 LCP에 카운트하고 싶다면 실제 콘텐츠와 같은 크기/위치를 가진 inline SVG로 만들면 되지만, 이는 "측정값 조작"이며 사용자 경험에는 도움이 안 되므로 권장되지 않는다.
>
> **Q3.** Speculation Rules로 prerender된 페이지는 **activation되기 전까지는 hidden 상태**로 렌더된다. `document.prerendering`이 `true`이고 `visibilityState`는 `'hidden'`. 일반적인 analytics 라이브러리(GA4, Mixpanel 등)는 `visibilityState === 'visible'`일 때만 페이지뷰를 보내므로 prerender만 되고 활성화 안 된 경우 페이지뷰가 카운트되지 않는다. 하지만 잘못 구현된 코드(`document.addEventListener('DOMContentLoaded', sendPageview)`)는 prerender 시점에 즉시 전송되어 중복 카운트 발생. 올바른 처리: ① `document.prerendering`을 체크하고 `true`면 `'prerenderingchange'` 이벤트를 기다림 ② activation 시점에서만 페이지뷰/A/B 노출/광고 임프레션을 전송 ③ `performance.getEntriesByType('navigation')[0].activationStart > 0` 확인. web-vitals 라이브러리 v3+는 이를 자동 처리해 prerender activation 이후 시점 기준으로 지표를 보고한다.

---

<div align="center">

**[⬅️ 이전: 보조 지표](./03-supplementary-metrics.md)** | **[성능 모델 — RAIL ➡️](./05-rail-model.md)**

</div>
