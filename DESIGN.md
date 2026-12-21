---
version: alpha
name: NewKingdom-Studio-design-analysis
description: "A deep-pine studio canvas (#07100d) with stepped evergreen surfaces, hairline borders, and a single emerald accent (#34d399) lifted by a restrained gold (#e8c97a) for premium and print items. The look is a quiet, confident creator hub: editorial type, 16px cards with top-edge highlights, arrow-chip affordances top-right, and one soft radial glow from the top. Home (/) and the free daily sudoku game (/play/) share one token set (assets/design-system.css) and one component vocabulary (nk-*)."

colors:
  canvas: "#07100d"
  canvas-soft: "#0a1612"
  surface-1: "#0d1c17"
  surface-2: "#12261f"
  surface-3: "#17332a"
  hairline: "#ffffff14"
  hairline-strong: "#ffffff24"
  hairline-accent: "#34d39959"
  hairline-gold: "#e8c97a52"
  accent: "#34d399"
  accent-strong: "#10b981"
  accent-bright: "#6ee7b7"
  accent-soft: "#34d3991f"
  accent-soft-2: "#34d39933"
  accent-ink: "#04130d"
  gold: "#e8c97a"
  gold-soft: "#e8c97a1f"
  ink: "#eaf3ef"
  ink-muted: "#b7c9c1"
  ink-subtle: "#93aaa1"
  danger: "#f87171"
  danger-soft: "#f8717129"

typography:
  display:
    fontFamily: Pretendard, system sans
    fontSize: clamp(2.125rem, 6.4vw, 3.375rem)
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.03em
  h1-korean:
    fontFamily: Pretendard, system sans
    fontSize: clamp(1.0625rem, 3.2vw, 1.5rem)
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0.08em
  h2-section:
    fontFamily: Pretendard, system sans
    fontSize: clamp(1.125rem, 2.6vw, 1.3125rem)
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.01em
  h3-feature:
    fontFamily: Pretendard, system sans
    fontSize: 1.0625rem
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: -0.005em
  card-title:
    fontFamily: Pretendard, system sans
    fontSize: 0.9375rem
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: -0.005em
  body:
    fontFamily: Pretendard, system sans
    fontSize: 0.9375rem
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  body-small:
    fontFamily: Pretendard, system sans
    fontSize: 0.8125rem
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: Pretendard, system sans
    fontSize: 0.75rem
    fontWeight: 500
    lineHeight: 1.45
    letterSpacing: 0.01em
  eyebrow:
    fontFamily: Pretendard, system sans
    fontSize: 0.6875rem
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0.14em
  price:
    fontFamily: Pretendard, system sans
    fontSize: 1.25rem
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: -0.01em
  button:
    fontFamily: Pretendard, system sans
    fontSize: 0.8125rem
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.01em

rounded:
  xs: 6px
  sm: 8px
  md: 10px
  lg: 12px
  xl: 16px
  xxl: 20px
  pill: 999px

spacing:
  base: 4px
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  section: 48px
  hero: 76px

components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 0 18px
    minHeight: 42px
  button-primary-hover:
    backgroundColor: "{colors.accent-bright}"
  button-primary-small:
    rounded: "{rounded.sm}"
    padding: 0 14px
    minHeight: 36px
  button-secondary:
    backgroundColor: "{colors.surface-2}"
    borderColor: "{colors.hairline-strong}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 0 18px
  button-gold:
    backgroundColor: "{colors.gold-soft}"
    borderColor: "{colors.hairline-gold}"
    textColor: "{colors.gold}"
    rounded: "{rounded.md}"
  card:
    backgroundColor: "{colors.surface-1}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xl}"
    padding: 20px
    hoverBackground: "{colors.surface-2}"
    hoverBorder: "{colors.hairline-accent}"
  card-featured:
    borderColor: "{colors.hairline-accent}"
    background: "linear-gradient(155deg, rgba(52,211,153,.13), rgba(52,211,153,.02) 55%), {colors.surface-1}"
  chip-accent:
    backgroundColor: "{colors.accent-soft}"
    borderColor: "{colors.hairline-accent}"
    textColor: "{colors.accent}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.pill}"
    padding: 6px 14px
  tag:
    backgroundColor: "{colors.accent-soft}"
    borderColor: "{colors.hairline-accent}"
    textColor: "{colors.accent}"
    rounded: "{rounded.xs}"
    padding: 3px 8px
  icon-tile:
    backgroundColor: "{colors.surface-2}"
    borderColor: "{colors.hairline}"
    textColor: "{colors.accent}"
    rounded: "{rounded.lg}"
    size: 44px
  arrow-chip:
    backgroundColor: "rgba(255,255,255,.04)"
    borderColor: "{colors.hairline}"
    textColor: "{colors.ink-subtle}"
    rounded: "{rounded.pill}"
    size: 30px
    hoverBackground: "{colors.accent}"
    hoverTextColor: "{colors.accent-ink}"
  section-head-icon:
    backgroundColor: "{colors.accent-soft}"
    borderColor: "{colors.hairline-accent}"
    textColor: "{colors.accent}"
    rounded: 10px
    size: 34px
  comments-box:
    backgroundColor: "{colors.surface-1}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xl}"
    padding: 22px 24px
  footer:
    textColor: "{colors.ink-subtle}"
    linkColor: "{colors.accent}"
    borderTop: "1px solid {colors.hairline}"
    padding: 28px 0 44px
---

# NewKingdom Studio — DESIGN.md

> 뉴킹덤 스튜디오 공식 사이트의 **단일 디자인 기준**입니다. `/`(공식 링크 허브)와 `/play/`(오늘의 무료 스도쿠)가
> 같은 토큰·컴포넌트를 쓰도록 `assets/design-system.css`의 값과 이 문서를 항상 같이 맞춥니다.
>
> - 구현: `assets/design-system.css` (모든 토큰 접두사 `--nk-`)
> - 페이지: `index.html` (허브), `play/index.html` (게임 — 영어 기본판), `play/ko/index.html` (한국어판), `play/printable-sudoku/index.html`·`play/how-to-play-sudoku/index.html` (영문 롱테일 안내 페이지). 게임 페이지 전용 CSS는 인라인, 토큰은 공유
> - 외부 의존성 없음 · 빌드 단계 없음 · 폰트는 시스템 스택

## 1. Visual Theme & Atmosphere

**"Deep pine studio, quiet emerald."** 짙은 소나무빛 캔버스(`{colors.canvas}` `#07100d`) 위에 한 단계씩 밝아지는 상록 표면
(`{colors.surface-1}` → `{colors.surface-3}`)과 8% 흰색 헤어라인으로 카드를 쌓는다. 색은 단 두 갈래다 — 브랜드 **에메랄드**
(`{colors.accent}` `#34d399`)는 링크·아이콘·포커스·주요 버튼에, **골드**(`{colors.gold}` `#e8c97a`)는 프리미엄·프린트·굿즈처럼
"특별한 항목"에만 아껴 쓴다. 나머지는 전부 종이빛 텍스트(`{colors.ink}`)와 세 단계 회색뿐이다.

배경 분위기는 **위쪽에서 한 번** 번지는 부드러운 방사형 글로우(에메랄드 20% + 골드 7%) 하나로 끝낸다. 카드에는 아래쪽
그림자 대신 **상단 1px 하이라이트**(`inset 0 1px 0 rgba(255,255,255,.045)`)를 넣어 유리에 가까운 얇은 층을 만든다.
모든 상호작용 카드는 오른쪽 위 30px **화살표 칩(↗)** 을 가지며, 호버하면 칩이 에메랄드로 채워지고 카드가 2px 떠오른다.

**Key Characteristics**

- 캔버스 `#07100d` · 에메랄드 `#34d399` · 골드 `#e8c97a` — 이 3색이 브랜드 전부.
- 표면 사다리 4단계(`canvas → surface-1 → surface-2 → surface-3`)와 헤어라인으로 위계를 만든다. 그림자 의존 최소화.
- 카드 모서리 `16px`(`sm` 8 / `md` 10 / `lg` 12 / `xl` 16 / `xxl` 20 / `pill` 999).
- 헤드라인은 800 무게에 강한 음수 자간(-0.03em). 본문 15px/1.6.
- 한국어는 **단어 단위로 줄바꿈**(`word-break: keep-all`), 라틴은 일반 줄바꿈.
- 강조 요소는 하나씩: 페이지당 주인공 카드(무료 스도쿠 CTA), 스토어의 합본(Best Value), 골드 장식은 굿즈·프린트에만.
- 두 페이지 모두 같은 `--nk-*` 토큰과 `.nk-*` 컴포넌트를 쓴다.

## 2. Color Palette & Roles

### Canvas & surfaces

| Token | Hex | Role |
|---|---|---|
| `{colors.canvas}` | `#07100d` | 페이지 배경 (짙은 소나무) |
| `{colors.canvas-soft}` | `#0a1612` | 보조 배경 밴드, 스도쿠 보드 바탕(#091712 계열) |
| `{colors.surface-1}` | `#0d1c17` | 기본 카드 · 댓글 박스 · 입력 타일 |
| `{colors.surface-2}` | `#12261f` | 호버된 카드, 아이콘 타일, 보조 버튼 |
| `{colors.surface-3}` | `#17332a` | 눌림/인셋 (거의 안 씀) |
| `{colors.hairline}` | `#ffffff14` | 카드 테두리·구분선 (8% 흰색) |
| `{colors.hairline-strong}` | `#ffffff24` | 강조 테두리, 입력 포커스 보더 (14%) |
| `{colors.hairline-accent}` | `#34d39959` | 강조 카드·호버 테두리 (에메랄드 35%) |
| `{colors.hairline-gold}` | `#e8c97a52` | 골드 테두리 (32%) |

### Brand & accent

- **Emerald** `{colors.accent}` `#34d399` — 기본 액센트. 링크, 아이콘, CTA, 활성 상태, 사용자 입력 숫자.
- **Emerald Strong** `{colors.accent-strong}` `#10b981` — 그라디언트·글로우의 짙은 쪽.
- **Emerald Bright** `{colors.accent-bright}` `#6ee7b7` — 호버 텍스트, 포커스 링, 선택 칸 테두리.
- **Emerald Soft / Soft 2** `{colors.accent-soft}` `#34d3991f` / `{colors.accent-soft-2}` `#34d39933` — 칩·태그·활성 배경.
- **Accent Ink** `{colors.accent-ink}` `#04130d` — 에메랄드 채움 위의 글자색(거의 검은 초록).
- **Gold** `{colors.gold}` `#e8c97a` / **Gold Soft** `{colors.gold-soft}` `#e8c97a1f` — 크리에이터 이름, 프리미엄·프린트·굿즈,
  무료 샘플, 스도쿠 힌트 숫자.

### Text

- **Ink** `{colors.ink}` `#eaf3ef` — 제목·본문 기본 (캔버스 대비 17.0:1).
- **Ink Muted** `{colors.ink-muted}` `#b7c9c1` — 설명문·부제 (11.1:1).
- **Ink Subtle** `{colors.ink-subtle}` `#93aaa1` — 캡션·메타·푸터 (7.8:1).

### Semantic

- **Danger** `{colors.danger}` `#f87171` / `{colors.danger-soft}` `#f8717129` — 스도쿠 충돌 숫자·틀린 칸에만.
- **Selection** `rgba(52,211,153,.28)`.

## 3. Typography Rules

### Font family

```
Pretendard, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
"Apple SD Gothic Neo", "Noto Sans KR", "Malgun Gothic", "Helvetica Neue", Arial, sans-serif
```

외부 폰트 요청 없이(제로 의존성) 기기에 있는 가장 좋은 한글 UI 폰트를 쓴다. Pretendard가 설치돼 있으면 우선 사용하고,
아니면 OS 기본(애플 SD 고딕 네오 / Roboto·Noto Sans KR)으로 자연스럽게 떨어진다.

### Hierarchy

| Token | Size | Weight | Line height | Tracking | Use |
|---|---|---|---|---|---|
| `{typography.display}` | `clamp(34px, 6.4vw, 54px)` | 800 | 1.05 | -0.03em | 허브 히어로 "NewKingdom Studio" |
| `{typography.h1-korean}` | `clamp(17px, 3.2vw, 24px)` | 600 | 1.25 | 0.08em | "뉴킹덤 스튜디오" (에메랄드) |
| `{typography.h2-section}` | `clamp(18px, 2.6vw, 21px)` | 700 | 1.3 | -0.01em | 섹션 제목 (+ 34px 아이콘 타일) |
| `{typography.h3-feature}` | 17px | 700 | 1.35 | -0.005em | 스토어 히어로 카드 제목 |
| `{typography.card-title}` | 15px | 700 | 1.35 | -0.005em | 상품·링크 카드 제목 |
| `{typography.body}` | 15px | 400 | 1.6 | 0 | 기본 본문 |
| `{typography.body-small}` | 13px | 400 | 1.55 | 0 | 카드 설명, 안내문 |
| `{typography.caption}` | 12px | 500 | 1.45 | 0.01em | 메타·섹션 보조 라벨·푸터 |
| `{typography.eyebrow}` | 11px | 700 | 1.4 | 0.14em | 대문자 라벨(칩·카드 상단 eyebrow) |
| `{typography.price}` | 20px | 800 | 1.2 | -0.01em | 가격 (`$7.99`) — `tabular-nums` |
| `{typography.button}` | 13px (sm 12px) | 700 | 1 | 0.01em | 버튼 라벨 |

### Principles

- **무게는 5단계만**: 400 / 500 / 600 / 700 / 800. (기존의 650·660·750 같은 반값 무게는 정리했다.)
- **숫자는 표 형태로**: 가격·타이머·스도쿠 칸·진행률에는 `font-variant-numeric: tabular-nums`.
- **한국어 줄바꿈**: 설명문·요약문에 `word-break: keep-all; overflow-wrap: break-word` — "공/식"처럼 단어 안에서 끊지 않는다.
- **대문자 라벨**은 자간을 넓게(+0.1–0.16em), 한글 제목은 좁게(-0.01–0.03em).
- 스도쿠 숫자: 주어진 수(`.given`)는 `{colors.ink}` 700, 사용자가 넣은 수는 `{colors.accent}` 600, 힌트는 `{colors.gold}`.

## 4. Layout Principles

### Spacing

- 기본 단위 4px. 스케일: 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 64.
- 허브 컨테이너 `--nk-maxw: 960px`, 게임 컨테이너 `--nk-maxw-narrow: 560px`, 좌우 거터 `24px`(모바일 `16px`).
- 섹션 사이 리듬: `clamp(28px, 4.4vw, 48px)` (모바일 28px). 섹션 내부 제목→콘텐츠 14px.
- 카드 패딩 20px (모바일 16px), 카드 사이 12px (모바일 10px).
- 히어로 상단 여백 `clamp(44px, 7vw, 76px)`.

### Grid & container

- **허브 `/`**: 2열 그리드(`.products`, `.links`) → 640px 이하 1열. 넓은 카드(프린트 에디션)는 `grid-column: 1 / -1`.
- **게임 `/play/`**: 단일 열(최대 560px). 숫자 패드는 모바일 5열 × 2행(지우기 포함), 480px 이상 10열 1행.
- 스도쿠 보드는 정사각형(`aspect-ratio: 1`), 3×3 블록 경계만 2px 강조선.
- 댓글(Giscus)은 마지막 섹션, 카드 박스 안에 들어간다.

### Whitespace philosophy

여백이 장식이다. 카드 안에서는 8px 리듬, 섹션 사이에서는 28–48px. 그림자·글로우로 공간을 채우지 않고
**표면 단계 + 헤어라인 + 여백**으로 구분한다.

## 5. Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | 그림자·테두리 없음 | 본문, 히어로 텍스트, 푸터 |
| 1 (surface-1) | `{colors.surface-1}` + 1px `{colors.hairline}` + 상단 하이라이트 | 기본 카드, 댓글 박스, 패드 버튼 |
| 2 (hover) | `{colors.surface-2}` + `{colors.hairline-accent}` + `translateY(-2px)` + `0 18px 40px rgba(0,0,0,.45)` | 호버/포커스된 상호작용 카드 |
| 3 (featured) | 에메랄드 그라디언트(13%→2%) + `{colors.hairline-accent}` + `0 14px 36px rgba(16,185,129,.14)` | 무료 스도쿠 CTA, 합본(Best Value) |
| Focus | `outline: 2px solid {colors.accent-bright}; outline-offset: 3px` | 모든 링크·버튼 (키보드) |

- 호버 리프트는 `@media (hover:hover) and (pointer:fine)`에서만 — 터치 기기에 "들러붙는 호버" 없음.
- 글로우는 `body::before` 하나: 위쪽 중앙 에메랄드 20% + 우상단 골드 7%.

## 6. Shapes

| Token | Value | Use |
|---|---|---|
| `{rounded.xs}` | 6px | 태그, 포커스 폴백 |
| `{rounded.sm}` | 8px | 작은 버튼, 브랜드 "N" 마크 |
| `{rounded.md}` | 10px | 버튼, 스도쿠 액션 버튼 |
| `{rounded.lg}` | 12px | 아이콘 타일, 숫자 패드 버튼, 샘플 스트립 |
| `{rounded.xl}` | 16px | 카드, 댓글 박스, 스도쿠 보드(14px) |
| `{rounded.xxl}` | 20px | 히어로 크레스트, 무료 스도쿠 CTA, 스토어 CTA 패널 |
| `{rounded.pill}` | 999px | 칩, 태그라인, 세그먼트 탭, 화살표 칩 |

## 7. Component Stylings

### Buttons — `.nk-btn` (+ `--primary` / `--secondary` / `--gold`, `--sm`)

| Variant | Background | Border | Text | Notes |
|---|---|---|---|---|
| `.nk-btn--primary` | `{colors.accent}` | transparent | `{colors.accent-ink}` | min-height 42px · padding 0 18px · radius `{rounded.md}` · `0 8px 22px rgba(16,185,129,.22)` |
| `:hover` | `{colors.accent-bright}` | — | `{colors.accent-ink}` | `translateY(-1px)` |
| `.nk-btn--secondary` | `{colors.surface-2}` | `{colors.hairline-strong}` | `{colors.ink}` | 호버 보더 `{colors.hairline-accent}` |
| `.nk-btn--gold` | `{colors.gold-soft}` | `{colors.hairline-gold}` | `{colors.gold}` | 골드 계열 보조 CTA |
| `.nk-btn--sm` | (변형 유지) | (변형 유지) | (변형 유지) | min-height 36px · padding 0 14px · 12px · radius `{rounded.sm}` |

- 라벨은 한 줄(`white-space: nowrap`), 화살표는 `aria-hidden` span.
- 포커스는 전역 `:focus-visible` 규칙(2px `{colors.accent-bright}`).

### Cards — `.nk-card` (+ `--interactive`, `--featured`)

- `{colors.surface-1}` · 1px `{colors.hairline}` · radius `{rounded.xl}` 16px · padding 20px(모바일 16px) ·
  `box-shadow: inset 0 1px 0 rgba(255,255,255,.045)`.
- 호버(포인터 기기): 배경 `{colors.surface-2}`, 보더 `{colors.hairline-accent}`, `translateY(-2px)`, `0 18px 40px rgba(0,0,0,.45)`.
- `.nk-card--featured`: 에메랄드 그라디언트 13%→2% + `{colors.hairline-accent}` + `0 14px 36px rgba(16,185,129,.14)`.
- 카드 구성 3종:
  - **상점 히어로** `.store-hero` — 44px 아이콘 타일 + eyebrow + 17px 제목 + 설명.
  - **상품** `.product` — 태그(`.nk-tag`) → 제목 → 설명(flex:1) → 가격 행(가격 + `.cta` "Get … →"). 호버 시 `.cta` 간격 4→8px.
  - **링크** `.link-card` — 아이콘 타일 + eyebrow(11px 대문자) + 15px 제목 + 13px 설명.
- 모든 상호작용 카드 우상단 **`.nk-arrow-chip`**: 30px 원, `rgba(255,255,255,.04)` 바탕, `{colors.hairline}` 보더, `↗`.
  호버 시 `{colors.accent}` 바탕 + `{colors.accent-ink}` 글자 + `translate(2px,-2px)`.
- 카드 텍스트는 화살표와 겹치지 않게 오른쪽 패딩 34–36px.

### Icon tiles — `.nk-icon-tile` (+ `--accent` / `--gold`)

44px 정사각(모바일 44px 유지), radius `{rounded.lg}`, `{colors.surface-2}` 바탕 + 1px 헤어라인, 아이콘 22px stroke 1.8–1.9.
골드 변형은 `{colors.gold-soft}` 바탕 + `{colors.hairline-gold}` 보더.

### Chips, tags, eyebrows

- **`.nk-chip`** — 알약형 상태 라벨(11px 700 대문자, 자간 .14em, padding 6px 14px). `--accent`(에메랄드) · `--gold` · 기본(중립).
  `.dot` 6px 점에 `box-shadow: 0 0 8px currentColor`.
- **`.nk-tag`** — 카드 안 라벨(10px 700 대문자, radius `{rounded.xs}`, padding 3px 8px). `--gold`은 Best Value·프리미엄.
- **`.eyebrow-line`** — 카드 상단 작은 라벨(11px 700 대문자 자간 .1em). 링크 카드에서는 10px.

### Section header — `.nk-sec-head`

34px 에메랄드 아이콘 타일(radius 10px) + `{typography.h2-section}` 제목 + `· 한국어` (`{colors.ink-subtle}`, 0.8em, 500) +
오른쪽 보조 라벨(`.nk-sec-head__sub`, 12px `{colors.ink-subtle}`). 640px 이하에서는 보조 라벨 숨김.

### Comments (Giscus)

- `.comments-box` (허브) / `.comments` (게임): `{colors.surface-1}` 카드, radius `{rounded.xl}`, padding 22px 24px(모바일 16px).
- Giscus 테마는 **항상 `transparent_dark`** — 사이트가 항상 다크이므로 라이트 모드 브라우저에서도 글자가 읽힌다.
  (`preferred_color_scheme`는 라이트 브라우저에서 투명 배경 + 어두운 글자가 되어 사용 금지.)
- Giscus 스크립트 속성(repo, repo-id, category, category-id, mapping=pathname, lang=ko)은 **변경 금지** —
  댓글 스레드가 경로(`/`, `/play/`)에 매핑돼 있다.

### /play/ 게임 보드 & 컨트롤

- **보드**: `#091712` 바탕, 2px `rgba(255,255,255,.26)` 외곽, radius 14px, 칸 선 1px `rgba(255,255,255,.075)`,
  3×3 경계 2px `rgba(255,255,255,.26)`. 칸 글자 `clamp(17px, 5.4vw, 26px)` 600.
- **칸 상태**: `.given` `{colors.ink}` 700 · 기본 입력 `{colors.accent}` 600 · `.peer` 에메랄드 5.5% · `.same` 15% ·
  `.sel` 24% + inset 2px `{colors.accent-bright}` · `.hinted` `{colors.gold}` · `.bad` `{colors.danger}` + `{colors.danger-soft}`.
- **난이도 탭** `.levels`: 알약 세그먼트, 버튼 min-height 38px, 선택 시 `{colors.accent-soft-2}` + inset 1px `{colors.hairline-accent}`.
- **숫자 패드** `.pad`: 모바일 5열(버튼 약 66px, 정사각), ≥480px 10열 한 줄. `{colors.surface-1}` + 헤어라인, radius `{rounded.lg}`.
  남은 개수 캡션 10px 우하단.
- **액션** `.actions`: 6열(≤380px 3열), min-height 52px, 아이콘 16px + 12px 라벨.
- **샘플 PDF 스트립** `.sample`: 에메랄드 12% 바탕 + `{colors.hairline-accent}` 보더 + `.nk-btn--primary.nk-btn--sm` "PDF 받기".
- **스토어 CTA** `.cta`: 골드 10% 그라디언트 패널(radius `{rounded.xxl}`), `.buy a` 3행, `.best`는 에메랄드 강조.
- **인쇄 `@media print`**: 흰 배경, 보드 150mm, 숫자 `#000 !important`, 조작 UI 전부 숨김.

### Footer — `.nk-footer`

상단 1px `{colors.hairline}`, 가운데 정렬, 12px `{colors.ink-subtle}`, 브랜드명 14px 700(`{colors.ink}` + 에메랄드 강조),
링크 `{colors.accent}` + 아래 1px 밑줄(30% 에메랄드). 허브·게임 동일 컴포넌트.

## 8. Do's and Don'ts

**Do**

- 새 색은 `assets/design-system.css`의 `--nk-*` 토큰만 쓴다. 새 토큰이 필요하면 이 문서에 먼저 적는다.
- 강조색은 에메랄드 하나, 골드는 "프리미엄·프린트·굿즈·힌트"에만.
- 카드 간격·제목 리듬은 기존 값(12px / 14px / clamp 리듬)을 유지한다.
- 한국어 문장에는 `word-break: keep-all; overflow-wrap: break-word`.
- 새 링크를 추가할 때는 HTTP 200을 확인한 것만, `target="_blank" rel="noopener noreferrer"`로.
- Giscus 스크립트 속성과 `#comments` 앵커·`.giscus` 컨테이너 클래스는 그대로 유지한다.
- /play/의 `#board`, `#pad`, `#win`, `#hintMsg`, `#progress`, `#timer`, `#newBtn`, `#againBtn` 등 JS가 쓰는 id와
  `.cell`, `.levels button[data-level]`, `.actions button` 같은 클래스/구조는 바꾸지 않는다.

**Don't**

- 라이트 모드로 전환하지 않는다 (`color-scheme: dark` 고정, Giscus `transparent_dark` 고정).
- 무지개색·네온·과한 글로우·강한 드롭섀도 금지. 깊이는 표면과 헤어라인으로.
- 카드 안에 카드를 중첩하지 않는다. 링크 안에 또 다른 링크(`<a>`)를 넣지 않는다(아마존 링크는 별도 카드로).
- 400/500/600/700/800 외의 임의 font-weight(650·750 등)를 쓰지 않는다.
- 이모지를 섹션 제목 장식으로 쓰지 않는다 — 아이콘은 24px 격자 SVG(stroke 1.8, round).
- 10px 미만 폰트 금지. 캡션 최소 11px (태그 10px는 예외).
- `data-theme="preferred_color_scheme"`로 바꾸지 않는다.

## 9. Responsive Behavior

| Breakpoint | Range | Behavior |
|---|---|---|
| Mobile | ≤ 640px | 거터 16px, 카드 패딩 16px, `.products`/`.links` 1열, 섹션 보조 라벨 숨김, CTA 아이콘 46px, 화살표 칩 28px(14px inset) |
| Phone pad | < 480px | 숫자 패드 5열 × 2행 (지우기 포함) |
| Tiny | ≤ 380px | 스도쿠 액션 3열 × 2행 |
| Desktop | ≥ 641px | 카드 2열, 히어로 크레스트 68px, 최대 폭 960px(허브) / 560px(게임) · 480px 이상 숫자 패드 10열 1행 |

- 터치 타깃: 버튼 최소 36–42px, 스도쿠 패드 66px, 액션 52px, 난이도 탭 38px. (링크 카드는 카드 전체가 타깃)
- 호버 리프트·화살표 변형은 `(hover:hover) and (pointer:fine)`에서만 활성.
- `prefers-reduced-motion: reduce` → 모든 전환·애니메이션 0.01ms, 부드러운 스크롤 해제.
- 가로 스크롤 금지: 모든 뷰포트에서 `scrollWidth == clientWidth` (1280 / 390 검증).
- 인쇄: /play/만 해당 — 툴바·패드·CTA·댓글 숨기고 보드 150mm 흑백 출력.

## 10. Agent Prompt Guide

**색 빠른 참조**

```
canvas #07100d · surface-1 #0d1c17 · surface-2 #12261f · hairline #ffffff14
accent #34d399 · accent-bright #6ee7b7 · accent-ink #04130d
gold #e8c97a · ink #eaf3ef · ink-muted #b7c9c1 · ink-subtle #93aaa1 · danger #f87171
```

**새 섹션을 추가할 때**

> "NewKingdom Studio 사이트에 새 섹션을 추가해줘. `assets/design-system.css`의 `--nk-*` 토큰만 사용하고, `DESIGN.md`의
> `nk-sec-head` + `nk-card` 패턴을 따라줘. 카드에는 `nk-arrow-chip`을 넣고, 한국어에는 `word-break: keep-all`. 모바일 390px에서
> 가로 스크롤이 생기지 않게 해줘. Giscus 스크립트와 /play/의 JS는 건드리지 마."

**새 페이지를 만들 때**

> "`DESIGN.md`와 `assets/design-system.css`를 읽고 같은 다크 에메랄드 시스템으로 페이지를 만들어줘. 컨테이너 최대 폭은
> 560px(도구/게임) 또는 960px(허브), 상단에는 `.nk-chip--accent` eyebrow, 하단에는 `.nk-footer`."

**하지 말 것 요약**

> "라이트 테마 금지, 에메랄드 외 두 번째 강조색 금지(골드 예외 항목만), 650·750 같은 비표준 폰트 무게 금지,
> 이모지 섹션 제목 금지, Giscus `transparent_dark` 고정, /play/의 보드 id·클래스 변경 금지."
