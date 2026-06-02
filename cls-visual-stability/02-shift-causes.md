# 시프트 원인 — 5가지 흔한 패턴과 발생 메커니즘

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `<img>` 태그에 `width`/`height` 속성이 없으면 왜 정확히 어느 시점에 시프트가 발생하는가?
- 광고/임베드 슬롯의 크기는 누가, 언제 결정하며 왜 클라이언트 시점에야 알 수 있는가?
- 동적 배너(쿠키 알림, 프로모션)가 페이지 위쪽에 삽입될 때 시프트 영향이 큰 이유는?
- 웹폰트 스왑(FOIT/FOUT)에서 fallback 폰트와 웹폰트의 메트릭 차이가 왜 시프트로 이어지는가?
- React hydration 이나 A/B 테스트의 클라이언트 콘텐츠 삽입은 어떤 식으로 시프트를 만드는가?

---

## 🔍 왜 이게 존재하는가

CLS 점수를 최적화하려면 **"어떤 시점에 무엇이 시프트를 일으키는가"**를 정확히 분류해야 한다. 현실에서 발생하는 시프트의 95% 이상은 다음 5가지 패턴 중 하나에 속한다.

```
시프트 원인 5대 분류:
  1. 크기 미지정 이미지       — 로드 후 자연 크기로 펼쳐짐
  2. 광고/임베드 슬롯          — 외부 스크립트가 크기 결정
  3. 동적 배너 (페이지 위쪽)   — 쿠키 동의, 프로모션, 알림
  4. 웹폰트 스왑 (FOIT/FOUT)  — fallback ↔ 웹폰트 메트릭 차이
  5. async 콘텐츠 삽입         — hydration, A/B 테스트, 광고 인젝션
```

각 패턴은 **발생 시점**과 **시프트 크기 결정 메커니즘**이 다르므로, 각각의 메커니즘을 이해하고 해당 챕터([03 공간 예약](./03-space-reservation.md), [04 폰트와 시프트](./04-fonts-and-shifts.md))에서 다루는 해결 기법을 매칭해야 한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "이미지에 CSS로 width 줬으니 시프트 없겠지"

```html
<!-- ❌ CSS만으로는 부족 — width/height 속성이 없으면 -->
<style>
  img.hero { width: 100%; height: auto; }
</style>
<img class="hero" src="hero.jpg" alt="">

<!-- 문제:
  CSS는 외부 시트 파싱 후 적용 → 적용 전까지 이미지는 0×0
  이미지 로드 완료 시점에 자연 크기(예: 1600×900)로 펼쳐짐
  → CSS가 width:100%를 적용하면 다시 크기 변경
  → 두 번의 시프트 가능
-->
```

### Before: "광고는 어쩔 수 없는 시프트 원인이다"

```html
<!-- ❌ 광고 슬롯을 빈 div 로 두면 시프트 발생 -->
<div id="ad-slot-top"></div>
<article>...</article>

<!-- 광고 스크립트가 동작:
  T = 0ms     div는 height: 0
  T = 1500ms  광고 스크립트가 iframe 삽입 → height: 250px
  → 본문 250px 아래로 시프트
-->
```

### Before: "FOUT는 폰트 보이니까 좋은 거지"

```css
/* ❌ FOUT(Flash of Unstyled Text) 도 시프트를 만든다 */
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/pretendard.woff2') format('woff2');
  font-display: swap;  /* FOUT 유발 */
}
body { font-family: 'Pretendard', sans-serif; }

/* 동작:
  T = 0ms     fallback (sans-serif, OS 폰트) 로 렌더
  T = 800ms   웹폰트 도착 → 스왑
              fallback과 웹폰트의 메트릭(x-height, advance width) 차이로
              텍스트 줄바꿈 위치 변경 → 본문 길이 변화 → 하위 콘텐츠 시프트
-->
```

---

## ✨ 올바른 이해와 사용

### 5가지 시프트 원인의 발생 시점과 메커니즘

```
원인              발생 시점              크기 결정 주체           해결 방향
─────────────────────────────────────────────────────────────────────────────
1. 이미지         이미지 로드 완료       HTML 속성 / CSS         width/height 속성 + aspect-ratio
2. 광고/임베드    iframe/스크립트 실행   외부 광고 서버           min-height 또는 고정 슬롯
3. 동적 배너      JS 실행 후 삽입        애플리케이션 로직        상단 고정 + reserve 또는 하단 배치
4. 폰트 스왑      웹폰트 로드 완료       폰트 메트릭              size-adjust / 폰트 매칭
5. async 콘텐츠   hydration / fetch     클라이언트 컴포넌트       SSR placeholder / skeleton
```

---

## 🔬 내부 동작 원리 — 각 패턴별 메커니즘

### 패턴 1: 크기 미지정 이미지

```html
<!-- 원인 -->
<img src="hero.jpg" alt="">
<!-- width/height 속성 없음 -->

<!-- 브라우저 처리 흐름 -->
<!--
  T = 0ms     HTML 파싱 → <img> 발견
              현재 자연 크기 모름 → 0×0 박스로 레이아웃
              ┌────────────┐
              │ (img: 0×0) │
              │ [본문]      │
              └────────────┘

  T = 600ms   hero.jpg 로드 완료 → 자연 크기 1600×900 알게 됨
              CSS가 max-width:100% 등을 적용한 결과 화면 표시 크기 계산
              예: 화면폭 1000px → 표시 크기 1000×562
              ┌────────────┐
              │ (img: 1000×562) │  ← 새 박스로 다시 레이아웃
              │ [본문]            │  ← 562px 아래로 시프트
              └────────────────────┘
-->
```

```
시프트 크기 결정:
  영향 = 본문이 시프트 (impact ≈ 1.0)
  거리 = 562px / 뷰포트 = 0.69
  점수 = 0.69 → CLS 단독으로 Poor

해결 ([03-space-reservation.md](./03-space-reservation.md)):
  <img src="hero.jpg" width="1600" height="900" alt="">
  → 브라우저가 16:9 종횡비를 사전 계산 → 0×0 단계 없음
```

### 패턴 2: 광고/임베드 슬롯

```html
<!-- Google AdSense 예시 -->
<div class="ad-container">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXX"
       data-ad-slot="123"
       data-ad-format="auto"></ins>
</div>

<!-- 발생 메커니즘:
  T = 0ms       <ins> 는 height: auto, content 없음 → 0px
                ┌────────────┐
                │ [헤더]      │
                │ [ad: 0px]  │
                │ [본문]      │  ← 광고 자리 비어있음
                └────────────┘

  T = 800ms     adsbygoogle.js 실행
  T = 1500ms    광고 서버에서 광고 응답 → iframe 삽입
                광고 크기는 광고주가 결정 (250px 일 수도, 600px 일 수도)
                ┌────────────┐
                │ [헤더]      │
                │ [ad: 600px] │  ← 새 크기로 채워짐
                │ [본문]      │  ← 600px 아래로 시프트
                └────────────┘

  → 가장 큰 문제: 광고 크기를 사전에 알 수 없음 (광고 서버 응답에 의존)
-->
```

```
임베드 종류별 크기 결정:
  YouTube  iframe — 비율 16:9 알려져 있음 (사전 예약 가능)
  Twitter  embed  — 트윗 내용에 따라 가변 (예측 어려움)
  Facebook embed  — 가변
  CodePen  iframe — height 지정 가능
  광고      — 광고주 응답에 의존 (사전 알 수 없음)

해결:
  비율 알려진 임베드 → aspect-ratio 또는 width/height
  광고 → min-height 로 "최소 점유 영역" 보장 + 광고 크기 통계 기반 적정값 설정
```

### 패턴 3: 동적 배너 (페이지 위쪽 삽입)

```javascript
// 일반적인 쿠키 동의 배너 코드
document.addEventListener('DOMContentLoaded', () => {
  if (!localStorage.getItem('cookieConsent')) {
    const banner = document.createElement('div');
    banner.id = 'cookie-banner';
    banner.style.cssText = 'position:relative; padding:16px; background:#000; color:#fff;';
    banner.innerHTML = '...쿠키 동의 메시지...';
    document.body.insertBefore(banner, document.body.firstChild);
    // ← document.body 의 맨 앞에 삽입
  }
});
```

```
시프트 영향이 큰 이유:

상단에 200px 삽입 시:
  ┌────────────┐
  │ [헤더]      │
  │ [기사 제목] │
  │ [기사 본문] │   ← 전체 페이지가 200px 밀림
  │ [공유 버튼] │      → impact: 화면 전체가 영향 (≈1.0)
  │ [댓글]      │      → distance: 200/812 = 0.25
  └────────────┘      → 점수: 0.25 (단독으로 Poor 진입)

하단에 200px 삽입 시:
  ┌────────────┐
  │ [헤더]      │
  │ [기사 제목] │   ← 위쪽은 시프트 없음 (영향 작음)
  │ [기사 본문] │
  │ [공유 버튼] │
  │ [댓글]      │
  │ [배너]      │   ← 화면 밖이거나 보이지 않는 영역에 삽입
  └────────────┘   → impact ≈ 0 또는 매우 작음

→ 동적 콘텐츠는 가능한 한 뷰포트 하단 또는 fixed/sticky 로 배치
→ 어쩔 수 없이 위쪽이면 페이지 로드 전에 SSR로 미리 포함
```

### 패턴 4: 웹폰트 스왑 (FOIT/FOUT)

```css
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/Pretendard.woff2') format('woff2');
  font-display: swap;
}
body { font-family: 'Pretendard', -apple-system, sans-serif; }
```

```
FOUT 시프트 메커니즘:

T = 0ms     HTML 파싱 → font-family: Pretendard, -apple-system
            웹폰트 미로드 → fallback (-apple-system) 으로 렌더
            "안녕하세요 반갑습니다"  ← system 폰트 메트릭
              x-height: 14.2px
              평균 advance width: 8.5px
              줄 높이 계산 결과: 5줄

T = 700ms   Pretendard 도착 → 텍스트 다시 그림
            "안녕하세요 반갑습니다"  ← Pretendard 메트릭
              x-height: 15.8px  ← 다름
              평균 advance width: 8.9px  ← 다름
              줄 높이 계산 결과: 5줄 (같지만 줄 높이가 큼)
            → 본문 전체 높이 변화 → 하위 콘텐츠 시프트
            → 줄바꿈 위치도 달라질 수 있음 (advance width 차이)
```

```
font-display 별 시프트:
  swap:     fallback → 웹폰트 (시프트 큼, LCP 빠름)
  block:    invisible (3s) → 웹폰트 (시프트 적음, LCP 느림)
  fallback: invisible (100ms) → fallback (3s) → 웹폰트
  optional: invisible (100ms) → 사용 가능한 폰트 (스왑 안 함)
            → 시프트 0, 하지만 페이지 진입 마다 폰트 다를 수 있음

해결 ([04-fonts-and-shifts.md](./04-fonts-and-shifts.md)):
  size-adjust / ascent-override 로 fallback 메트릭을 웹폰트와 일치시킴
  → fallback과 웹폰트가 같은 줄 높이/너비로 렌더 → 스왑 시 시프트 없음
```

### 패턴 5: async 콘텐츠 삽입 (Hydration, A/B 테스트, 광고 인젝션)

```jsx
// Next.js / React — Client Component만 표시되는 케이스
'use client';
export default function Recommendations({ userId }) {
  const [items, setItems] = useState(null);

  useEffect(() => {
    fetch(`/api/recommend?user=${userId}`)
      .then(r => r.json())
      .then(setItems);
  }, [userId]);

  if (!items) return null;  // ← 문제: SSR 시점에 빈 영역

  return (
    <section className="recommendations">
      {items.map(item => <Card key={item.id} item={item} />)}
    </section>
  );
}
```

```
시프트 메커니즘 — 클라이언트 fetch 후 콘텐츠 추가:

T = 0ms       SSR: items=null → 컴포넌트가 null 렌더 → 영역 0px
              ┌────────────┐
              │ [헤더]      │
              │ [제품 정보] │
              │ [추천: 0px] │  ← 빈 영역
              │ [푸터]      │
              └────────────┘

T = 1500ms    fetch 완료 → 추천 카드 6개 렌더 (높이 400px)
              ┌────────────┐
              │ [헤더]      │
              │ [제품 정보] │
              │ [추천 400px]│  ← 콘텐츠 채워짐
              │ [푸터]      │  ← 400px 아래로 시프트
              └────────────┘

A/B 테스트 비슷한 메커니즘:
  - 페이지 로드 후 실험 ID에 따라 일부 컴포넌트를 교체
  - 새 컴포넌트의 높이가 다르면 시프트

광고 인젝션:
  - GTM (Google Tag Manager) 가 페이지 중간에 광고 삽입
  - SSR 단계에서는 알 수 없음 → 모두 시프트 후보

해결:
  - SSR 가능하면 SSR (Next.js Server Component)
  - 불가능하면 skeleton 으로 같은 높이의 placeholder
  - 광고는 슬롯 영역 고정 → min-height 보장
```

---

## 💻 실험으로 확인하기

### 실험 1: 5가지 원인을 각각 재현

```html
<!DOCTYPE html>
<html>
<body>
  <h1>CLS 5가지 원인 데모</h1>
  <div id="content">기준 콘텐츠</div>

  <script>
    const observer = new PerformanceObserver(list => {
      list.getEntries().forEach(e => {
        if (e.hadRecentInput) return;
        console.log(`[${e.startTime.toFixed(0)}ms] 시프트 ${e.value.toFixed(4)} —`,
          e.sources.map(s => s.node?.outerHTML?.slice(0, 60)).join(' / '));
      });
    });
    observer.observe({ type: 'layout-shift', buffered: true });

    // 원인 1: 이미지 (width/height 없음)
    setTimeout(() => {
      const img = document.createElement('img');
      img.src = 'https://picsum.photos/1200/800';
      // width/height 속성 의도적 누락
      document.body.insertBefore(img, document.getElementById('content'));
    }, 500);

    // 원인 2: 광고 슬롯 (가짜 — 비동기 크기 결정)
    setTimeout(() => {
      const ad = document.createElement('div');
      ad.style.cssText = 'background:#fdd; width:100%;';
      ad.textContent = '광고';
      document.body.insertBefore(ad, document.getElementById('content'));
      setTimeout(() => { ad.style.height = '250px'; }, 300);  // 광고 로드 시뮬
    }, 1500);

    // 원인 3: 동적 배너 (상단 삽입)
    setTimeout(() => {
      const banner = document.createElement('div');
      banner.style.cssText = 'background:#000;color:#fff;padding:20px;';
      banner.textContent = '쿠키 동의';
      document.body.insertBefore(banner, document.body.firstChild);
    }, 3000);
  </script>
</body>
</html>
```

### 실험 2: 광고 크기 다양화 시 시프트 영향

```javascript
// 광고 크기를 100~600px 사이에서 무작위로 결정 — 실제 광고 서버 시뮬
function simulateAdLoad(slotId, minH = 100, maxH = 600) {
  const slot = document.getElementById(slotId);
  setTimeout(() => {
    const h = minH + Math.floor(Math.random() * (maxH - minH));
    slot.style.height = h + 'px';
    slot.style.background = '#fde';
    console.log(`광고 크기: ${h}px`);
  }, 1000 + Math.random() * 2000);
}

// 페이지 로드 시 광고 로드
simulateAdLoad('ad-top');     // 위쪽 광고 — 시프트 영향 큼
simulateAdLoad('ad-middle');  // 중간 광고
simulateAdLoad('ad-bottom');  // 아래쪽 광고 — 시프트 영향 적음 (보이지 않음)
```

### 실험 3: 폰트 스왑 시프트 측정

```html
<style>
  @font-face {
    font-family: 'TestFont';
    src: url('https://fonts.example.com/test.woff2') format('woff2');
    font-display: swap;
  }
  .text { font-family: 'TestFont', Arial; font-size: 18px; line-height: 1.5; }
</style>

<p class="text">
  웹폰트가 로드되면 메트릭 차이로 인해 줄바꿈 위치가 달라지고
  본문 전체 높이가 변할 수 있습니다. 이로 인해 하위 콘텐츠가 시프트됩니다.
</p>
<div id="below" style="background:#dfd; padding:20px;">하위 콘텐츠</div>

<script>
  document.fonts.ready.then(() => {
    console.log('웹폰트 로드 완료 — 이 시점 전후 시프트 비교');
  });
  // PerformanceObserver로 layout-shift 감지
</script>
```

---

## 📊 before/after 정량 비교

### 5가지 원인의 일반적 시프트 점수 (1000×800 뷰포트 기준)

```
원인                             영향 영역    이동 거리    점수
─────────────────────────────────────────────────────────────
크기 미지정 이미지 (Hero)        80%          562/800     0.56
광고 슬롯 250px (위쪽)           70%          250/800     0.22
쿠키 배너 80px (상단)            100%         80/800      0.10
폰트 스왑 (본문 평균)            40%          30/800      0.015
async 컴포넌트 (중간 영역)       50%          400/800     0.25

총합 (단순 합):  1.15 → 매우 Poor
세션 윈도우 적용 (보통 1초 내 발생): ~0.7 ~ 1.0 → 여전히 Poor
```

### Before/After — 뉴스 페이지 종합 개선

```
Before — 모든 원인 방치:
  Hero 이미지: 0.56
  광고 (상단): 0.22
  쿠키 배너: 0.10
  폰트 스왑: 0.015
  총 CLS: ~0.8 (Poor 한참 초과)

After — 각 원인별 해결 적용:
  Hero 이미지: 0 (width/height 속성)
  광고 (상단): 0 (min-height 250px)
  쿠키 배너: 0 (position:fixed 하단 배치)
  폰트 스왑: 0.003 (size-adjust 매칭)
  총 CLS: ~0.003 (Good)
```

---

## 🤔 트레이드오프

```
이미지 width/height 속성:
  ✅ 시프트 완전 제거 (현대 브라우저)
  ❌ 종횡비 다양한 사용자 콘텐츠에는 부적합 (CMS 업로드)
  → CMS 단계에서 이미지 메타데이터 추출해 속성 채우기

광고 min-height 고정:
  ✅ 시프트 0
  ❌ 광고가 더 클 경우 잘림 또는 추가 시프트
  ❌ 광고 없으면 빈 공간 낭비
  → 광고 크기 통계 기반 P95 또는 P90 값 선택 권장

배너 상단 vs 하단:
  ✅ 하단/fixed 배치 시 CLS 0
  ❌ 사용자 인지도 / 동의율 낮을 수 있음
  → 비즈니스 요구와 UX 안정성 사이 균형

폰트 size-adjust 매칭:
  ✅ FOUT 시프트 거의 제거
  ❌ 약간의 fallback 시각 차이 (현실적으로 무시 가능)

SSR 또는 skeleton:
  ✅ 시프트 제거
  ❌ SSR 비용 증가 (서버 부하)
  ❌ skeleton 디자인 추가 작업 필요
  → 큰 컴포넌트만 skeleton, 작은 건 빈 영역 허용
```

---

## 📌 핵심 정리

```
시프트 5대 원인 — 발생 시점과 해결 매핑

1. 크기 미지정 이미지
   시점: 이미지 로드 완료
   해결: width/height 속성 + CSS aspect-ratio

2. 광고/임베드 슬롯
   시점: 외부 스크립트 실행 후
   해결: min-height 고정, 광고 통계 기반 적정값

3. 동적 배너
   시점: JS 실행 후 DOM 삽입
   해결: SSR 포함, fixed/sticky 하단, position:absolute overlay

4. 폰트 스왑 (FOIT/FOUT)
   시점: 웹폰트 로드 완료
   해결: font-display: optional 또는 size-adjust 매칭

5. async 콘텐츠 (hydration/A/B/광고)
   시점: 클라이언트 fetch / 실험 분기
   해결: SSR, skeleton, 고정 슬롯

발견 우선순위:
  - 사용자 첫 화면(ATF: above the fold) 영향 큰 원인부터
  - 광고/이미지 → 폰트 → async 순으로 영향 큰 경우가 많음
```

---

## 🤔 생각해볼 문제

**Q1.** 이미지가 `display: none` 상태에서 CSS로 lazy 로드된다(`.lazy-loaded { display: block; }` 클래스 토글). 이때 발생하는 변화는 CLS에 잡히는가? `display: none` 이 아니라 `visibility: hidden` 이었다면 어떨까?

**Q2.** Google AdSense 광고 슬롯에 `min-height: 250px`를 줬는데, 실제 광고가 600px로 로드된다면 어떤 시프트가 발생하는가? 반대로 광고가 응답하지 않아 슬롯이 비어있다면 CLS는 어떻게 측정되는가?

**Q3.** Next.js 13의 React Server Component는 서버에서 렌더된 HTML이 클라이언트에 도착해 hydration 된다. hydration 자체는 보통 시프트를 일으키지 않는데, 왜 그런가? "hydration 직후 useEffect 에서 fetch"는 시프트를 일으키는가?

> 💡 **해설**
>
> **Q1.** `display: none → block` 토글은 새로운 노드를 추가하는 것과 사실상 동일하게 처리된다 — `display:none` 상태에서는 박스가 생성되지 않으므로 layout 트리에 위치 정보가 없다. 따라서 보이게 되는 순간은 "새 노드 추가"이며 그 자체는 시프트가 아니지만, 그 노드 아래의 기존 콘텐츠가 밀려나면 그 콘텐츠는 시프트로 집계된다(이전 위치 있음 → 새 위치로 이동). 반면 `visibility: hidden`은 박스가 이미 생성되어 공간을 차지하고 있으므로, `visible`로 바꾸는 것은 시프트 자체를 일으키지 않는다(자기 자신도, 주변 콘텐츠도 위치 변화 없음). 핵심 차이: `display`는 박스 모델 자체를 켜고 끄지만 `visibility`는 보이게 할지만 결정한다.
>
> **Q2.** `min-height: 250px`인 슬롯에 600px 광고가 로드되면 `min-height`는 "최소"이므로 슬롯이 600px로 늘어난다 → 350px만큼의 시프트가 발생한다. 이 경우 CLS는 0이 아니라 0.1~0.2 수준이 될 수 있다. 해결: 광고의 P95 크기에 맞춰 `min-height` 설정, 또는 광고 슬롯에 `height: 250px` + `overflow: hidden`으로 잘라내기(광고 품질 저하 트레이드오프). 반대로 광고가 응답 없이 슬롯이 비어있다면 슬롯은 그냥 250px 빈 영역으로 남는다 — 시프트는 0이지만 사용자에게는 빈 공간이 보인다. 광고 미응답을 감지해 슬롯을 숨기면 그 시점에 다시 시프트가 발생하므로(콘텐츠가 위로 당겨짐), 광고 미응답 시에는 슬롯을 유지하는 것이 CLS 관점에서 낫다.
>
> **Q3.** React Server Component 의 hydration 은 서버가 렌더한 DOM 트리를 그대로 두고 이벤트 핸들러만 연결하는 과정이다 → DOM 구조와 스타일이 변하지 않으므로 layout shift 가 발생할 이유가 없다. 단, hydration mismatch (서버와 클라이언트 렌더 결과가 다름) 가 발생하면 React가 DOM을 다시 그리면서 시프트가 발생할 수 있다 — 예: 서버에서 `<Date />`를 "2026-06-01"로 렌더, 클라이언트에서 "2026-06-02"로 렌더 시 hydration mismatch → DOM 교체 → 시프트. "hydration 직후 useEffect 에서 fetch"는 명백히 시프트를 일으킨다. useEffect는 hydration 이후 실행되며, fetch 결과로 state 변경 → 추가 콘텐츠 렌더 → 기존 콘텐츠 시프트. 이것이 흔히 말하는 "hydration 후 시프트" 패턴이고, 해결은 서버에서 데이터를 미리 fetch 해 같은 결과를 SSR 하거나 (`async` Server Component), 충분한 placeholder를 SSR 단계에서 포함하는 것이다.

---

<div align="center">

**[⬅️ 이전: CLS의 정체](./01-what-is-cls.md)** | **[공간 예약 ➡️](./03-space-reservation.md)**

</div>
