<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="860" alt="Aster for Obsidian"></picture></h1>

**Aster for Obsidian** brings the [Aster](https://github.com/aster-theme/aster) palette — originally crafted for [Orbit](https://github.com/reicursion/orbit) and [Comet](https://github.com/reicursion/comet) — together with an Underwater-inspired floating card workspace, expressive study formatting, 32 minimal-icon callouts, and customizable tables.

## Highlights

- **4 Paired Light & Dark Background Surfaces:**
  - **Petal & Velvet** *(default)* — warm airy blush porcelain (`#fffdfc` / `#fcf7f6`) & deep plum-velvet (`#1f1820` / `#281f2a`)
  - **Cloud & Midnight** — airy warm off-white (`#fffdf9`) & soft twilight indigo (`#181a24`)
  - **Oat & Umber** — warm almond linen (`#f9f6f0`) & earthy dark umber (`#1b1917`)
  - **Paper & Charcoal** — original Orbit & Comet crisp white (`#ffffff`) & warm charcoal (`#1c1c1b`)
- **4 Color Feels (Style Settings):**
  - **Mist** *(default)* — muted, dusty, calm accents with a sage-pill **H6**
  - **Gleam** — livelier, brighter accents with a sage-pill **H6**
  - **Halo** — underlined berry-rose **H1**, borderless pastel pill halos on **H2–H5**, plain sage-green **H6**
  - **Still** — quiet monochrome Orbit & Comet ink
- **Flexible Typography (Zero Installs Required):** Defaults to crisp **Inter** for UI & notes with embedded variable **JetBrains Mono** (`100–800`) for code — plus 6 embedded sans-serif reading candidates (**Plus Jakarta Sans**, **IBM Plex Sans**, **Figtree**, **Source Sans 3**, **Geist**, **DM Sans**) and full **JetBrains Mono** switchable live in Style Settings.
- **Expressive Study Formatting:**
  - Dusty berry **Bold**, soft teal *Italic*, sleep lavender ***Bold + Italic***, solid `2px` rose <u>Underline</u>, honey-gold ~~Strikethrough~~, organic `10px 5px` pastel `==Highlights==` (7 selectable colors), soft-pill `[[Internal Links]]`, and blush-filled checkboxes.
  - **Colorful Depth-Coded Nested Bullets:** `●` rose → `○` gold → `◆` pine → `›` iris → `✦` foam → `–` sage, paired with matching tinted indentation guides and depth-colored numbered lists.
  - **Crisp Outlined Tables:** Full-row alternating shading (no dot-grid bleed), selectable header highlight modes (`Top row`, `Top + Left`, `Left only`, or `None`), and per-table overrides.
- **32 Minimal-Icon Callouts + Custom Layout Callouts:** Every built-in Obsidian callout plus `[!aster]`, `[!orbit]`, `[!comet]`, `[!study]`, `[!exam]`, `[!case]`, `[!table]`, and `[!multi-column]` (`[!cols]`), paired with exact `1.75px`-stroke minimal Orbit & Comet SVG icons and bold accent-colored titles.
- **Notion 10-Color Subject Dots:** Solid filled circles for Iconic (`lucide-circle`) and zero-plugin `cssclasses: [subject-<color>]` frontmatter dots (`pink`, `blue`, `green`, `orange`, `purple`, `red`, `yellow`, `brown`, `gray`, `lightgray`).

## Custom Layout Callouts

### `[!case]` — Case Study Card with Split Bottom Boxes
```markdown
> [!case|35-65] Clinical Case 01
> A 7-year-old boy shows repetitive hand-flapping and avoids eye contact during group play.
>
> | Key Points | Analysis / Notes |
> | --- | --- |
> | Repetitive motor behaviors | Meets DSM-5 Criterion B |
```
*Adjust column widths with `|20-80`, `|25-75`, `|30-70`, `|35-65`, `|40-60`, `|60-40`, `|65-35`, `|70-30`, `|75-25`, `|80-20`, or `|auto`.*

### `[!table]` — Titled Table with Per-Table Header & Stripe Controls
```markdown
> [!table|both 30-70] DSM-5 Comparison
> | Disorder | Core Criteria |
> | --- | --- |
> | ASD | Social communication + restricted/repetitive behaviors |
> | ADHD | Inattention and/or hyperactivity-impulsivity |
```
*Header modes: `top`, `both`, `left-col` (left header, keep top row plain), `left-only` (hide top row), `plain`. Stripe modes: `striped`, `no-stripe`. Combine freely with column splits!*

### `[!multi-column]` *(or `[!cols]`)* — Side-by-Side Callouts
```markdown
> [!multi-column]
>
> > [!note] Sympathetic
> > Fight-or-flight response, dilates pupils, increases heart rate.
>
> > [!tip] Parasympathetic
> > Rest-and-digest response, conserves energy, slows heart rate.
```
*Supports 2–4 columns, optional custom 2-column ratios (`|30-70`, `|40-60`, `|60-40`, `|70-30`), optional pink uppercase header (`|titled`), and auto-stacks on narrow screens.*

## Style Settings

If you use the **Style Settings** plugin, Aster exposes options under **Aster**:

- **Color Feel:** `Mist` *(default)*, `Gleam`, `Halo`, or `Still`
- **Background Surface:** `Petal / Velvet` *(default)*, `Cloud / Midnight`, `Oat / Umber`, or `Paper / Charcoal`
- **Highlight Color:** `Blush Rose` *(default)*, `Sunbeam Yellow`, `Warm Peach`, `Sage Mint`, `Seafoam Teal`, `Sky Blue`, or `Sleep Lavender` *(plus inline `<mark class="hl-yellow">` etc. for multi-color notes)*
- **Font Pairing:** `Inter` *(default)*, `Plus Jakarta Sans`, `IBM Plex Sans`, `Figtree`, `Source Sans 3`, `Geist`, `DM Sans`, or `JetBrains Mono (Orbit & Comet)`
- **Tables:**
  - **Table Header Highlight:** `Top row only` *(default)*, `Top row + Left column`, `Left column only`, or `None (plain cells)`
  - **Table Row Shading:** `Alternating rows (full row)` *(default)* or `Solid (no alternating rows)`
- **Workspace & Flourishes:** Left-align inline note titles, Classic flat workspace layout, Subtle dotted paper in notes, Hide empty-tab Aster sparkle, Compact file explorer, Use plain rose bullets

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

## App Icons

Custom **Blush Crystal** Obsidian app icons are included in [`assets/`](assets/) in **SVG**, **512×512 PNG**, and multi-size Windows **`.ico`** formats:

| Petal Light | Velvet Dark |
| :---: | :---: |
| <img src="assets/obsidian-aster-light.svg" width="88" alt="Obsidian Aster Light Icon"><br>[SVG](assets/obsidian-aster-light.svg) · [PNG](assets/obsidian-aster-light.png) · [ICO](assets/obsidian-aster-light.ico) | <img src="assets/obsidian-aster-dark.svg" width="88" alt="Obsidian Aster Dark Icon"><br>[SVG](assets/obsidian-aster-dark.svg) · [PNG](assets/obsidian-aster-dark.png) · [ICO](assets/obsidian-aster-dark.ico) |
