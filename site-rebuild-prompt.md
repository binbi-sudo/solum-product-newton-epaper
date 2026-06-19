# Newton E-Paper 32" 제품 소개 웹사이트 — 리빌드 프롬프트

> 이 문서는 `index.html` 하나로 구성된 B2B 제품 소개 페이지를 Claude Code로 완전히 재현하기 위한 프롬프트입니다.
> 기존 파일이 있다면 그걸 기준으로 수정하고, 없다면 이 문서만으로 처음부터 재현할 수 있습니다.

---

## 프로젝트 개요

**제품명:** Newton E-Paper 32"  
**브랜드:** SOLUM  
**타겟:** 글로벌 리테일러 / B2B 유통 담당자  
**파일 구성:** 단일 HTML 파일(`index.html`) + 이미지 에셋들  
**언어:** EN / KO / DE / JA (4개 언어 런타임 전환)  
**폰트:** Pretendard (로컬 .otf 3종: Medium, Bold, Black)

---

## 디자인 시스템 (CSS 변수)

```css
:root {
  --purple:      #2F006D;   /* 메인 브랜드 컬러 */
  --purple-dark: #1E0047;
  --purple-mid:  #4A1A8A;
  --yellow:      #FFCD00;   /* 강조/ROI 섹션 */
  --yellow-dark: #D4A017;
  --amber-bg:    #FFFBF0;
  --amber-border:#E8D888;
  --sblue:       #001973;   /* Tech 섹션 전용 SOLUM Blue */
  --sblue-mid:   #0A2FA6;
  --sblue-light: #E8EEFF;
  --ink:    #1A1A1A;
  --ink-2:  #333;
  --muted:  #555;
  --light:  #888;
  --border: #EBEAEB;
  --gray:   #F5F5F5;
  --white:  #FFFFFF;
  --bg:     #FAFAFA;
  --font: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
  --spy: clamp(56px, 9vw, 112px);   /* 섹션 상하 패딩 */
  --max: 1400px;
  --r: 14px;                         /* border-radius 기본값 */
}
```

---

## 페이지 섹션 구조 (순서대로)

1. **NAV** — 고정 상단 네비게이션 (로고 + 링크 + 언어 버튼 + CTA)
2. **HERO** (`#hero`) — 풀스크린 히어로 + 제품 이미지 + 스펙 알약
3. **THIS IS FOR** (`#this-is-for`) — 브랜드/리테일러 타겟 설명 + 3노드 플로우 다이어그램
4. **OPPORTUNITY** (`#opp`) — 80% vs 0.5% 인사이트 테이블
5. **PROBLEM** (`#problem`) — 종이 포스터 vs 디지털 사이니지 문제 카드
6. **IMPACT** (`#usecases`) — 4개 블록으로 구성 (아래 상세 설명)
7. **ROI CALCULATOR** (`#roi`) — 인터랙티브 수익 계산기
8. **HOW IT WORKS** (`#how`) — 3단계 + 대시보드 + 2가지 운영 모드
9. **TECHNOLOGY** (`#tech`) — 배터리 효율 + 지속가능성 + Red Dot 수상
10. **CTA** (`#contact`) — 최종 문의 섹션

---

## IMPACT 섹션 상세 구조 (`#usecases`)

네비게이션상 "Use Cases"로 링크되지만, 실제 섹션명은 "The Impact"입니다.  
4개 블록(`.imp-block`)으로 구성:

### Block 1 — 제품 스펙 + 3가지 설치 공간 유형
- 제품 이미지(`the-impact.png`) + 스펙 3개 (`imp-spec1/2/3`)
- 공간 유형 3종: 배선 불가 공간 / 안전 문제 공간 / 레이아웃 변동 공간

### Block 2 — Place without limits (마운트 유형)
- 6가지 마운트: Ceiling / Easel / Floor / Endcap / Top / Shelf-edge
- 각 마운트 이미지 + 레이블

### Block 3 — Digitize every print (3개 Row)
- **Row 1:** 종이 vs Newton E-Paper 비교 (Print→Attach→Remove vs Upload)
- **Row 2:** Before/Now 전 매장 배포 비교 SVG (`the-impact-before.svg`, `the-impact-now.svg`)
- **Row 3:** 타임슬롯 광고 (10:00 / 14:00 / 18:00 광고 이미지 3종)

### Block 4 — Build a trustworthy shelf
- 투톤 헤드라인: 회색("Video Draws Customers In.") + 보라색("E-Paper Closes the Sale.")
- 4단계 퍼널: In-Store Video → Approaches Shelf → Newton E-Paper → Purchase

---

## ROI 계산기 로직

```javascript
// 입력값
const d     = displays_per_store;
const s     = number_of_stores;
const sl    = daily_ad_slots;
const price = device_price;
const sub   = software_subscription_per_device_per_month;
const rate  = ad_rate_per_slot;

// 계산
annSlots    = d * s * sl * 300;          // 연간 총 슬롯 (300 영업일 기준)
grossRev    = annSlots * rate;           // 연간 광고 수익
annSubCost  = d * s * sub * 12;         // 연간 소프트웨어 비용
netRev      = grossRev - annSubCost;    // 연간 순수익
hwInvest    = d * s * price;            // 하드웨어 투자비
payback     = (hwInvest / netRev) * 12; // 투자 회수 기간 (개월)
```

**기본값:** 디스플레이 10개, 매장 10개, 단가 $550, 구독료 $5/월, 일일 슬롯 3개, 광고 단가 $1.50

**통화:** `CURRENCY = { en:{sym:'$',locale:'en-US'}, ko:{sym:'₩',locale:'ko-KR'}, de:{sym:'€',locale:'de-DE'}, ja:{sym:'¥',locale:'ja-JP'} }`

---

## 번역 시스템 구조

### T 오브젝트 (총 176개 키, 4개 언어)

```javascript
const T = {
  en: { /* 영어 원문 */ },
  ko: { /* 한국어 */ },
  de: { /* 독일어 */ },
  ja: { /* 일본어 */ }
};
```

### 언어 전환 함수

```javascript
function setLang(lang, btn) {
  window._lang = lang;
  const t = T[lang] || T.en;

  function set(sel, html) { /* querySelector로 innerHTML 교체 */ }
  function setAll(sel, htmlArr) { /* querySelectorAll로 배열 일괄 교체 */ }
  function setPlaceholder(sel, text) { /* placeholder 교체 */ }

  // ... 섹션별 set() 호출
}
```

### 섹션별 T 키 목록

**NAV:** `nav_opp, nav_uc, nav_roi, nav_how, nav_tech, nav_cta`

**HERO:** `hero_tag, hero_h, hero_sub, hero_btn1, hero_btn2, pill1~4, spec1~4`

**THIS IS FOR:** `tif_tag, tif_h, tif_p1, tif_p3, tif_n1_label, tif_n1_sub, tif_n2_sub, tif_n3_label, tif_n3_sub`

**OPPORTUNITY:** `opp_tag, opp_h, opp_col_instore, opp_col_online, opp_row1, opp_row2, opp_src1, opp_src2, opp_verdict, opp_insight`

**PROBLEM:** `prob_tag, prob_h, prob_lead, prob1_h, prob1_p, prob2_h, prob2_p, prob_verdict`

**IMPACT (전체 하드코딩 → setLang으로 연결):**
- 섹션 헤더: `imp_tag, imp_h, imp_lead`
- Block 1 스펙: `imp_spec1, imp_spec2, imp_spec3`
- Block 1 공간: `imp_space1_h/p, imp_space2_h/p, imp_space3_h/p`
- Block 2: `imp_place_h, imp_place_lead, imp_mount1~6`
- Block 3: `imp_digit_h, imp_digit_lead, imp_row1_h/p, imp_col_paper, imp_step_print/attach/remove/upload, imp_row2_h/p, imp_row3_h/p, imp_badge_p`
- Block 4: `imp_shelf_h3, imp_shelf_h4a, imp_shelf_h4b, imp_shelf_p, imp_fn1~4_tag, imp_fn1~4_desc`
- Spec CTA: `imp_spec_cta, imp_spec_dl`

**ROI:** `roi_tag, roi_h, roi_lead, roi_l1, roi_l2, roi_l4, roi_l_sub, roi_l3, roi_l5, roi_result_tag, roi_out1~6, roi_note, roi_btn, roi_install, roi_adrev`

**HOW IT WORKS:** `how_tag, how_h, how_lead, how1~3_h, how1~3_p, how_dash_h, how_dash_p, app_item1~4, mode1/2_tag, mode1/2_h, mode1/2_p`

**TECHNOLOGY:** `tech_tag, tech_h, tech_lead, tech1_h/p, tech_stat1/2, tech2_h/p, eco1~3, reddot_h, reddot_p, tech_close`

**CTA:** `cta_h, cta_sub, cta_btn`

---

## HTML ID 규칙 (setLang 타겟)

중요한 ID 목록 (setLang에서 직접 참조):

```
#hero-h, #hero-sub
#opp-h, #opp-col-instore, #opp-col-online, #opp-row1-label, #opp-row2-label
#opp-src1-link, #opp-src2-link, #opp-verdict, #opp-insight
#prob-verdict
#impact-tag, #impact-h, #impact-lead
#imp-spec1, #imp-spec2, #imp-spec3
#imp-space1-h/p, #imp-space2-h/p, #imp-space3-h/p
#imp-place-h, #imp-place-lead
#imp-mount1~6
#imp-digit-h, #imp-digit-lead
#imp-row1-h/p, #imp-col-paper, #imp-row2-h/p, #imp-row3-h/p, #imp-badge-p
#imp-shelf-h3, #imp-shelf-h4a, #imp-shelf-h4b, #imp-shelf-p
#spec-cta-p, #spec-cta-dl-text
#tif-tag, #tif-h, #tif-p1, #tif-p3
#tif-n1-label, #tif-n1-sub, #tif-n2-sub, #tif-n3-label, #tif-n3-sub
#cta-h, #cta-sub, #cta-btn
```

Class 기반 setAll() 타겟:
```
.imp-funnel-step-tag (4개)
.imp-funnel-step-desc (4개)
.imp-step-label (4개: Print / Attach / Remove / Upload)
.imp-mount-label (6개)
.roi-inputs-title (2개: Installation / Ad Revenue)
```

---

## CSS 클래스 네이밍 규칙

| 접두사 | 대상 섹션 |
|--------|-----------|
| `.nav-` | 네비게이션 |
| `.hero-` | 히어로 |
| `.sec-h2`, `.tag`, `.inner` | 공통 레이아웃 |
| `.opp-` | Opportunity |
| `.prob-` | Problem |
| `.imp-` | Impact 섹션 전체 |
| `.roi-` | ROI Calculator |
| `.how-` | How It Works |
| `.app-` | Aims 앱 대시보드 |
| `.mode-` | 로컬/비즈니스 모드 |
| `.tech-` | Technology |
| `.eco-` | 지속가능성 항목 |
| `.cta-` | CTA 섹션 |
| `.uc-` | (레거시, 현재 미사용) |

---

## 스크롤 애니메이션

```javascript
// .rv 클래스를 가진 요소가 뷰포트에 들어오면 .in 클래스 추가
const io = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });
document.querySelectorAll('.rv').forEach(el => io.observe(el));
```

CSS:
```css
.rv { opacity: 0; transform: translateY(24px); transition: opacity .6s ease, transform .6s ease; }
.rv.in { opacity: 1; transform: none; }
/* 딜레이 클래스 */
.d1 { transition-delay: .1s; }
.d2 { transition-delay: .2s; }
```

---

## 이미지 에셋 목록 (모두 index.html과 같은 폴더에 위치)

### 사용 중인 이미지
```
32inch_Elevation_View.png    — Tech 섹션 제품 이미지
32inch_Main.webp             — Hero 섹션 메인 제품 이미지
Logo.png                     — SOLUM 로고 (네비게이션용, 대형)
Solum-logo.png               — SOLUM 로고 (푸터/서브용)
Mobile_APP.webp              — How It Works 앱 화면
PD2026_RD_t.png              — Red Dot Design Award 2026 로고
This-is-for-1.png            — "This is For" 섹션 리테일 이미지

the-impact.png               — Impact Block 1 제품 이미지
the-impact-1.png             — 배선 불가 공간 예시
the-impact-2.jpg             — 안전 문제 공간 예시
the-impact-3.png             — 레이아웃 변동 공간 예시
the-impact-ceiling-mount.jpg — 천장 마운트
the-impact-easel.jpg         — 이젤 스탠드
the-impact-floor-stand.png   — 플로어 스탠드
the-impact-end-cap.webp      — 엔드캡 마운트
the-impact-top-mount.jpg     — 상단 마운트
the-impact-shelf.jpg         — 선반 엣지 마운트
the-impact-vs1.png           — Block 3 Row 1 비교: 종이 포스터
the-impact-vs2.png           — Block 3 Row 1 비교: Newton E-Paper
the-impact-before.svg        — Block 3 Row 2 Before 이미지
the-impact-now.svg           — Block 3 Row 2 Now 이미지
the-impact-morning-ad.png    — Block 3 Row 3 10:00 광고
the-impact-lunch-ad.png      — Block 3 Row 3 14:00 광고
the-impact-dinner-ad.png     — Block 3 Row 3 18:00 광고
the-impact-pic1.svg          — Block 3 Row 1 단계 아이콘: Print
the-impact-pic2.svg          — Block 3 Row 1 단계 아이콘: Attach
the-impact-pic3.svg          — Block 3 Row 1 단계 아이콘: Remove
```

### 폰트 파일 (로컬)
```
Pretendard-Medium.otf   — font-weight: 300~500
Pretendard-Bold.otf     — font-weight: 600~700
Pretendard-Black.otf    — font-weight: 800~900
```

### 기타 파일
```
Newton E-Paper 32INCH Product Brief.pdf  — Spec Sheet 다운로드 링크
```

---

## 주요 디자인 결정 사항 (수정 시 주의)

1. **Impact 섹션 ID는 `#usecases`** — 네비게이션 링크(`a[href="#usecases"]`)가 이 섹션을 가리킴. 이름을 바꾸면 네비게이션이 깨짐.

2. **`.uc-card` 클래스는 미사용** — CSS와 JS에 레거시로 남아 있지만 HTML에 실제 요소 없음. 삭제해도 무방.

3. **Impact 섹션은 전부 ID로 번역** — 이 섹션은 동적 생성이 아닌 순수 HTML이므로 setLang에서 개별 ID를 통해 번역. `.uc-lead` 클래스는 Impact lead에도 있었으나 현재 `id="impact-lead"`로 대체됨.

4. **ROI 계산기 통화 자동 전환** — `window._lang` 값에 따라 $, ₩, €, ¥ 자동 전환. `calc()` 함수는 `setLang()` 마지막에 자동 호출됨.

5. **번역 언어 전환 시 `setLang()` 전체 재실행** — 각 언어 버튼 클릭 시 `setLang('ko', this)` 형태로 호출. 기존 텍스트를 덮어씀.

6. **외부 폰트 없음** — Google Fonts 프리커넥트 태그는 있으나 실제로는 로컬 Pretendard .otf 파일을 사용. 폰트 파일이 없으면 시스템 폰트로 fallback.

7. **VESA 200×200 지원** — 제품 스펙. 마운트 타입 6종 모두 이 기준으로 설명됨.

8. **외부 링크** — 문의하기 버튼은 `https://www.solum-group.com/resources/contact-us`로 연결됨.

---

## Claude Code에게 전달할 수정 요청 프롬프트 예시

### 섹션 텍스트 수정 시
```
index.html 파일의 T 오브젝트에서 [언어].키이름 값을 수정해줘.
예: T.ko.imp_shelf_h3 = '새로운 텍스트'
수정 후 나머지 3개 언어도 동일 의미로 번역해줘.
```

### 이미지 교체 시
```
[파일명] 이미지를 [새파일명]으로 교체하고,
index.html 내 해당 src 속성도 함께 업데이트해줘.
```

### 새 섹션 추가 시
```
기존 CSS 변수와 .imp- / .how- 네이밍 패턴을 따라 새 섹션을 추가해줘.
T 오브젝트에 [섹션명]_ 접두사로 4개 언어 키를 추가하고,
setLang() 함수 내 해당 위치에 set() 호출을 추가해줘.
```

---

*최종 업데이트: 2026-06-14*  
*작성자: Wonbin Seo / SOLUM*
