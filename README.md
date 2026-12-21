# NewKingdom Studio · 뉴킹덤 스튜디오

Official links & portfolio hub for **NewKingdom Studio (뉴킹덤 스튜디오)** — creator **NewKing (뉴킹)**.

- Live site: https://imnewking-lab.github.io/
- Free daily sudoku (English): https://imnewking-lab.github.io/play/
- Free daily sudoku (한국어): https://imnewking-lab.github.io/play/ko/
- Printable sudoku guide: https://imnewking-lab.github.io/play/printable-sudoku/
- How to play sudoku guide: https://imnewking-lab.github.io/play/how-to-play-sudoku/
- Free tool — 어디뒀지 (Stow), 물건 위치 기억: https://imnewking-lab.github.io/where/
- Free tool — QR 비품 알림판: https://imnewking-lab.github.io/qr-supply/
- Repository: https://github.com/imnewking-lab/imnewking-lab.github.io

## What's inside

Static site, no build step, no external dependencies (system font stack, inline SVG icons).

| Path | Purpose |
|---|---|
| `index.html` | Official links hub — free sudoku CTA, Digital Store, Character Goods, Creator Channels, Giscus comments |
| `play/index.html` | Free Daily Sudoku — **English default** (`lang="en"`): playable 9×9 board (easy / medium / hard), print sheet, store CTA, FAQ (English FAQPage JSON-LD), Giscus (`data-lang="en"`) |
| `play/ko/index.html` | Free Daily Sudoku — **Korean version** (`lang="ko"`, same game, Korean UI + FAQ JSON-LD, Giscus `data-lang="ko"`) |
| `play/printable-sudoku/index.html` | English long-tail page: printable Sudoku PDF sample + book CTA |
| `play/how-to-play-sudoku/index.html` | English long-tail page: Sudoku rules, first-puzzle steps, tips, board guide (HowTo + FAQ JSON-LD) |
| `where/index.html` | 무료 도구 — 어디뒀지 (Stow) · 물건 위치 기억 (초성 검색, 사진 로컬 저장, JSON 백업). Single file, no external deps |
| `qr-supply/index.html` | 무료 도구 — QR 비품 알림판 (자체 QR 생성, 직원 원터치 신고 `#r=…`, A4 8칸 라벨 인쇄). Single file, no external deps |
| `assets/design-system.css` | Single source of design tokens (`--nk-*`) + shared primitives (`.nk-btn`, `.nk-card`, `.nk-chip`, `.nk-footer`, …) |
| `DESIGN.md` | Design system document (colors, type scale, components, do's & don'ts, responsive rules) — read before changing any UI |
| `sitemap.xml` | `/`, `/play/`, `/play/ko/`, `/play/printable-sudoku/`, `/play/how-to-play-sudoku/`, `/where/`, `/qr-supply/` (with hreflang alternates for `/play/` ↔ `/play/ko/`) |

Page-specific CSS stays inline in each page's `<style>` block and only consumes the shared `--nk-*` tokens.

### Design system (quick version)

- Canvas `#07100d` · surfaces `#0d1c17` / `#12261f` · emerald accent `#34d399` · gold premium `#e8c97a`
- 4px spacing base, radii 6–20px + pill, cards `16px` radius with hairline border and top highlight
- Weights 400 / 500 / 600 / 700 / 800 only; Korean copy uses `word-break: keep-all`
- Hover lift only on `(hover:hover) and (pointer:fine)`; `prefers-reduced-motion` respected
- Always dark: Giscus theme stays `transparent_dark` (see below)

## Official links listed

| Channel | Link |
|---|---|
| Gumroad Digital Store | https://newkingdom3.gumroad.com/ |
| Daily Sudoku Challenge Vol. 1 & 2 Bundle ($7.99) | https://newkingdom3.gumroad.com/l/daily-sudoku-vol-1-2-bundle |
| Daily Sudoku Challenge Vol. 1 ($4.99) | https://newkingdom3.gumroad.com/l/daily-sudoku-vol-1 |
| Daily Sudoku Challenge Vol. 2 ($4.99) | https://newkingdom3.gumroad.com/l/daily-sudoku-vol-2 |
| 25 Photorealistic Stock Photos Pack ($4.99) | https://newkingdom3.gumroad.com/l/25-photorealistic-stock-photos |
| Daily Sudoku Challenge Vol. 1 — Paperback (Amazon KDP) | https://www.amazon.com/dp/B0HWPCCNKG |
| Character Goods — MarppleShop (뉴킹덤스튜디오) | https://marpple.shop/kr/newkingdom |
| Character Goods — Fourthwall Shop (Cheese & Mint tees) | https://newkingdom-studio-shop.fourthwall.com |
| Pinterest — Printable Games | https://kr.pinterest.com/pin/608971180914309841/ |
| Naver Blog — 뉴킹의 도전 기록 | https://blog.naver.com/badayaa |
| Naver Clip — 숏폼 | https://naver.me/5GcCJaph |
| Miricanvas DesignHub — @Richlucky | https://www.miricanvas.com/v2/design?panel=ELEMENTS&q=@Richlucky |

> No personal address, phone number, or private email is published on this page.

## Deployment

GitHub Pages is served from the `main` branch root (`/`).
Updates: edit the pages, commit, and push to `main`.

After pushing, confirm the Pages build (`gh api repos/imnewking-lab/imnewking-lab.github.io/pages/builds/latest`) shows
`"status": "built"` for the new commit, then check `/` and `/play/` return HTTP 200.

## Comments (Giscus)

Both `index.html` (home) and `play/index.html` (Free Daily Sudoku) embed [giscus](https://giscus.app) at the bottom, backed by GitHub Discussions in this repository (category **Announcements**, `DIC_kwDOWX9m_s4DNw_e`).

- Mapping: `pathname` — home page → discussion titled `/`, English sudoku page → `/play/`, Korean sudoku page → `/play/ko/`.
- The giscus bot creates the discussion automatically the first time someone leaves a comment or reaction.
- Read and reply to comments on GitHub: https://github.com/imnewking-lab/imnewking-lab.github.io/discussions
- Theme: `transparent_dark` (site is always dark; `preferred_color_scheme` made the widget text unreadable in light-mode browsers).
- Do not rename the `#comments` anchors or the `.giscus` containers, and keep the script attributes as-is.

## Sudoku page notes (`/play/`)

- Language split (2026-12-21): `/play/` is the 100% English default (`x-default`), `/play/ko/` keeps the Korean UI. Both carry
  reciprocal `hreflang` links (`en`, `ko`, `x-default`). Korean copy only lives in the Korean file — keep `/play/index.html` free of
  Korean UI strings except the top-bar `한국어` language-switch link (`lang="ko"`).
- Relative paths differ by one level: `/play/` uses `../assets/…` and `free-sudoku-sample.pdf`; `/play/ko/` and the two long-tail
  pages use `../../assets/…` (and `../free-sudoku-sample.pdf`).
- Puzzle data and game logic live in the inline `<script>` block (`/*==CORE-START==*/` …). When restyling, keep the ids and
  classes that JS touches: `#board`, `#pad`, `#win`, `#againBtn`, `#hintMsg`, `#progress`, `#timer`, `#dateLabel`, `#printMeta`,
  `#notesBtn`, `#undoBtn`, `#hintBtn`, `#checkBtn`, `#printBtn`, `#newBtn`; `.cell` (+ `given/peer/same/sel/bad/hinted/done`),
  `.levels button[data-level]`, `.actions button`, `.pad button[data-n]`.
- Print: the `@media print` block produces a 150mm black-and-white board; controls/CTA/comments are hidden.
