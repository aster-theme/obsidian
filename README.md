<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="860" alt="Aster for Obsidian"></picture></h1>

**Aster for Obsidian** brings the [Aster](https://github.com/aster-theme/aster) palette — originally crafted for [Orbit](https://github.com/reicursion/orbit) and [Comet](https://github.com/reicursion/comet) — together with an Underwater-inspired floating card workspace.

## Highlights

- **Light & Dark modes (4 curated Background Surfaces):** Defaults to **Petal & Velvet** — warm airy blush porcelain (`#fffdfc` / `#fcf7f6`) and deep plum-velvet (`#1f1820` / `#281f2a`) — plus **Cloud / Midnight** (`#fffdf9` / `#181a24`), **Oat / Umber** (`#f9f6f0` / `#1b1917`), and **Paper / Charcoal** (`#ffffff` / `#1c1c1b`) selectable in Style Settings.
- **Flexible Typography:** Defaults to crisp **Inter** for UI & notes with embedded variable **JetBrains Mono** (`100–800`) for code — plus embedded variable **Lexend** (`300–800`) and hybrid mono/sans pairings selectable in Style Settings with zero system font installation needed.
- **Floating-card workspace:** Soft rounded sidebar, editor, and vault-switcher cards, floating pill tabs, dashed breadcrumb header, and a floating bottom-right status pill.
- **Expressive study formatting:**
  - Four built-in **Color Feels** selectable via Style Settings:
    - **Mist** *(default)* — muted, dusty, calm tones with a sage-pill **H6**
    - **Gleam** — livelier, brighter accents with a sage-pill **H6**
    - **Halo** — underlined berry-rose **H1**, soft pastel pill halos around **H2–H5**, plain sage-green **H6**
    - **Still** — quiet monochrome Orbit & Comet ink
  - Dusty berry **Bold**, soft teal *Italic*, sleep lavender ***Bold + Italic***, solid `2px` rose <u>Underline</u>, honey-gold ~~Strikethrough~~, organic `10px 5px` blush `==Highlights==`, soft-pill `[[Internal Links]]`, blush-filled checkboxes, blush-headed rounded tables, and **colorful depth-coded nested bullets** (`●` rose → `○` gold → `◆` pine → `›` iris → `✦` foam → `–` sage) with matching tinted indentation guides.
- **32 Minimal-Icon Callouts + `[!case]`, `[!table]`, `[!multi-column]`:** Every built-in callout plus custom study callouts (`[!aster]`, `[!orbit]`, `[!comet]`, `[!study]`, `[!exam]`, `[!case]`, `[!table]`, and `[!multi-column]` / `[!cols]`), paired with exact `1.75px`-stroke minimal Orbit & Comet SVG icons.
  - **`[!case]`** renders a pink uppercase header above a rounded pale card with split table boxes at the bottom — add any number of rows or columns, and adjust column widths with `[!case|30-70]`, `[!case|40-60]`, `[!case|60-40]`, `[!case|70-30]`, or `[!case|auto]`.
  - **`[!table]`** adds a matching pink uppercase table title above a centered-header rounded table, with `[!table|left]` (top + left headers), `[!table|left-only]` (left column as the sole header), and adjustable ratios like `[!table|left 30-70]`.
  - **`[!multi-column]`** *(or `[!cols]`)* places nested callouts or cards side-by-side in equal or custom ratios (`[!multi-column|30-70]`, optional `[!multi-column|titled]`) and auto-stacks on narrow screens.
- **Notion 10-Color Subject Dots:** Solid filled circles for Iconic (`lucide-circle`) and zero-plugin `cssclasses: [subject-<color>]` frontmatter dots (`pink`, `blue`, `green`, `orange`, `purple`, `red`, `yellow`, `brown`, `gray`, `lightgray`).

## Style Settings

If you use the **Style Settings** plugin, Aster exposes options under **Aster**:

- **Color Feel:** `Mist` *(default)*, `Gleam`, `Halo`, or `Still`
- **Background Surface:** `Petal / Velvet` *(default)*, `Cloud / Midnight`, `Oat / Umber`, or `Paper / Charcoal`
- **Highlight Color:** `Blush Rose` *(default)*, `Sunbeam Yellow`, `Warm Peach`, `Sage Mint`, `Seafoam Teal`, `Sky Blue`, or `Sleep Lavender` *(plus inline `<mark class="hl-yellow">` etc. for multi-color notes)*
- **Font Pairing:** `Inter` *(default)*, `Inter Notes + JetBrains Mono UI & Headings`, `Lexend`, `Lexend Notes + JetBrains Mono UI & Headings`, or `JetBrains Mono (Orbit & Comet)`
- **Left-align inline note titles**
- **Classic flat workspace layout** (turns off floating cards)
- **Subtle dotted paper in notes** (Comet scratchpad dot grid)
- **Hide empty-tab Aster sparkle**
- **Compact file explorer**
- **Table Header Highlight:** `Top row only` *(default)*, `Top row + Left column`, `Left column only`, or `None (plain cells)` *(override per table with `[!table|top]`, `[!table|both]`, `[!table|left-col]`, `[!table|left-only]`, or `[!table|plain]`)*
- **Table Row Shading:** `Alternating rows (full row)` *(default)* or `Solid (no alternating rows)` *(override per table with `[!table|no-stripe]` or `[!table|striped]`)*
- **Use plain rose bullets** (disables colorful depth-coded bullet shapes & indentation guides)

## Installation

### Via BRAT
1. Install the **BRAT** community plugin in Obsidian.
2. Open **Settings → BRAT → Add Beta theme**.
3. Paste `https://github.com/aster-theme/obsidian` and click **Add Theme**.
4. Select **Aster** under **Settings → Appearance → Themes**.

### Manual
1. Download [`manifest.json`](manifest.json) and [`theme.css`](theme.css).
2. Place both files inside `<your-vault>/.obsidian/themes/Aster/`.
3. Enable **Aster** in **Settings → Appearance → Themes**.
