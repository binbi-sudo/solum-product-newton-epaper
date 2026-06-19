# Claude Code 프롬프트 — index-v1_2026-06-10.html 수정 (595~674줄)

---

## 작업 개요

`index-v1_2026-06-10.html` 파일의 **595번째 줄부터 674번째 줄까지** (S4. IMPACT 섹션, `<section id="usecases">` 전체)를 아래 명세대로 교체한다.

**절대 건드리지 말 것:**
- 674줄 이후 (ROI Calculator 섹션 포함, 이하 모든 섹션)
- 594줄 이전 (S3. PROBLEM 섹션 포함, 이전 모든 섹션)
- 기존 `<style>` 블록의 내용 (수정 금지)

**CSS 추가가 필요한 경우:** 기존 `<style>` 블록 내부에서 S4. USE CASES 관련 CSS (`#usecases`, `.uc-lead`, `.uc-cards` 등) 바로 뒤에 신규 클래스를 추가한다. 기존 클래스는 절대 수정하지 않는다. 신규 클래스 prefix는 `.imp-`로 한다.

---

## 섹션 구조 명세

전체는 `<section id="usecases">` 하나로 유지하며, 내부를 `<div class="inner">` 로 감싼다. 배경은 `var(--white)`, padding은 `var(--spy) 0`.

---

### 섹션 상단 헤더 (기존에서 변경)

```
태그: <span class="tag tag--purple rv">The Impact</span>
h2: Monetize Every Space
lead 문단: High-traffic spaces that were too costly for digital signage and too inflexible for paper — don't leave them unmonetized. Every wall, every aisle, every surface — now ad inventory.
```

- h2는 기존과 동일하게 `.sec-h2 rv` 클래스 사용
- lead 문단은 기존 `.uc-lead rv` 클래스 재활용

---

### [블록 1] 제품 특장점 + 3가지 공간 유형

#### 블록 1-A: 이미지(좌) + 스펙 텍스트(우) — 2열 레이아웃

- 좌측: 이미지 플레이스홀더 (넉넉한 높이, aspect-ratio 유지)
- 우측: 아래 3개 스펙을 수직으로 나열. 각 항목은 **굵은 핵심어(bold) + 설명** 형식.
  1. **16.4 mm slim.** Fits any space.
  2. **Just 2.3 kg.** Place it anywhere.
  3. **Battery-powered.** No wiring needed.
- 레이아웃 클래스: `.imp-spec-row`
- 이 블록 하단에 구분선 또는 여백으로 블록 1-B와 시각적 분리

#### 블록 1-B: 3가지 공간 유형 행 (이미지 좌, 텍스트 우)

기존 `.uc-card` 스타일 (image + body 2열 그리드)을 참고해 3개 행을 구성한다.
각 행: 좌측 이미지 플레이스홀더(소형) + 우측 타이틀 + 설명

| 번호 | 타이틀 | 설명 |
|------|--------|------|
| 1 | Where wiring was never an option | Entrances, escalators, parking areas, etc. |
| 2 | Where heavy screens were a safety risk | Glass walls, overhead endcaps, checkout zones, etc. |
| 3 | Where layouts change constantly | Island fixtures, promotional shelves, etc. |

- 타이틀: bold, `var(--ink)`, 적절한 크기(1.1~1.4rem)
- 설명: `var(--muted)`, 1rem 전후
- 각 행은 `border: 1px solid var(--border)`, `border-radius: var(--r)`, `background: var(--bg)` 처리

---

### [블록 2] Place Without Limits

#### 서브 제목
- 텍스트: **Place Without Limits**
- 스타일: bold, 대략 `clamp(1.6rem, 2.2vw, 2.2rem)`, `var(--ink)`, `letter-spacing: -.02em`
- 클래스: `.imp-sub-h` (신규)
- 상단 여백 충분히 (블록 1과 구분)

#### 설명 텍스트
Mount it, move it, remount it — with standard VESA and a range of accessories, you can create ad placements wherever your next opportunity is.

- 스타일: `var(--muted)`, `line-height: 1.8`, `clamp(1rem, 1.4vw, 1.2rem)`
- 클래스: `.imp-sub-lead` (신규)

#### 6개 마운트 옵션 그리드

2열 3행(데스크톱 기준 3열 2행도 가능) 그리드. 각 아이템: 이미지(상) + 라벨(하)

| # | 라벨 |
|---|------|
| 1 | Ceiling Mount |
| 2 | Easel Stand |
| 3 | Floor Stand |
| 4 | Endcap Mount |
| 5 | Top Mount |
| 6 | Shelf-edge Mount |

- 각 아이템: `border: 1px solid var(--border)`, `border-radius: var(--r)`, `background: var(--gray)`, padding 적절히
- 이미지 영역: aspect-ratio 1/1 또는 4/3, 이미지 플레이스홀더
- 라벨: `font-weight: 600`, `var(--ink)`, `font-size: clamp(.85rem, 1vw, 1rem)`, 중앙 정렬
- 그리드 클래스: `.imp-mount-grid` (신규)

---

### [블록 3] Digitize Every Print

#### 서브 제목
- 텍스트: **Digitize Every Print**
- 클래스: `.imp-sub-h` (블록 2와 동일)

#### 설명 텍스트
What used to take days of printing and manual labor now takes a single upload — with the flexibility to rotate ads by hour, by season, or by store.

- 클래스: `.imp-sub-lead`

#### 콘텐츠 행 3개

**행 1 — 텍스트(좌) + 이미지(우)**
- 타이틀: Weekly brand promotions, simplified.
- 본문: No more printing, hanging, and tearing down posters every week. Just upload once — done.

**행 2 — 텍스트(좌) + 이미지(우)**
- 타이틀: Consistent content across every store.
- 본문: Rolling out promotions to every location used to take days. Now update all stores at once — from one dashboard.

**행 3 — 텍스트(상) + 이미지(하)**
- 타이틀: Activate the still image ad inventory
- 부제: Different ads by different times of day – without manual change
- 이미지 플레이스홀더: 와이드 비율(16/5 또는 유사)로 하단 배치

- 행 1, 2: 2열 레이아웃 (`grid-template-columns: 1fr 1fr`), 각각 `border: 1px solid var(--border)`, `border-radius: var(--r)`, `background: var(--bg)`
- 행 타이틀: `font-weight: 700`, `var(--ink)`, `clamp(1.1rem, 1.5vw, 1.3rem)`
- 행 본문: `var(--muted)`, `line-height: 1.8`, `clamp(1rem, 1.2vw, 1.1rem)`
- 클래스: `.imp-print-row` (신규)

---

### [블록 4] Complete the Shelf Media

#### 서브 제목
- 텍스트: **Complete the Shelf Media**
- 클래스: `.imp-sub-h`

#### 2열 레이아웃 (이미지 좌 + 텍스트존 우)

- 좌측: 이미지 플레이스홀더 (비율 3/4 또는 1/1)
- 우측: `<!-- TODO: 텍스트 콘텐츠 추가 예정 -->` 주석 + 임시 placeholder 텍스트 표시
  - 임시 placeholder 스타일: `color: var(--light)`, `font-style: italic`, `font-size: 1rem`
  - 텍스트: "Content coming soon."
- 클래스: `.imp-shelf-row` (신규)

---

## 공통 규칙

### 이미지 처리 (전체 공통)
모든 이미지는 아래 패턴 사용:
```html
<img src="" alt="[설명]"
  onerror="this.parentElement.style.background='var(--gray)';this.style.display='none'">
```
이미지 컨테이너에는 항상 `background: var(--gray)` 기본값 적용.
각 이미지 태그 바로 위에 예정 파일명을 주석으로 표기:
```html
<!-- 이미지 예정: [설명적인_파일명.webp] -->
```

### 디자인 토큰 사용
- 색상: `var(--purple)`, `var(--ink)`, `var(--muted)`, `var(--light)`, `var(--gray)`, `var(--bg)`, `var(--white)`, `var(--border)`
- 간격: `var(--spy)` (섹션 패딩), `var(--r)` (border-radius)
- 폰트: `var(--font)` (Pretendard)

### Scroll Reveal
모든 주요 블록(서브 제목, 설명, 그리드, 카드 등)에 `.rv` 클래스 부여. 딜레이가 필요한 경우 `.d1`, `.d2` 클래스 활용 (기존 방식 동일).

### 반응형
1024px 이하에서 2열 레이아웃은 1열로 전환.
`@media(max-width:1024px)` 블록에 필요한 반응형 CSS 추가 (기존 스타일 블록 안에 삽입).

### 섹션 간 구분
블록 1~4는 `<div class="imp-block">` 으로 각각 감싸고, 블록 사이에 충분한 여백(`margin-top: clamp(4rem, 6vw, 7rem)`) 적용. `.imp-block` 클래스를 신규 추가.

---

## 체크리스트 (작업 완료 기준)

- [ ] 595~674줄만 변경되었는가
- [ ] 674줄 이후 코드가 그대로인가
- [ ] 4개 블록이 모두 존재하는가 (Monetize / Place / Digitize / Complete)
- [ ] 모든 이미지에 onerror 처리 + 파일명 주석이 있는가
- [ ] 신규 CSS 클래스가 `.imp-` prefix를 사용하는가
- [ ] `.rv` 클래스가 주요 블록에 부여되었는가
- [ ] 반응형 CSS가 추가되었는가
