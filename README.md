<h1 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img src="docs/readme/banner-light.svg" width="860" alt="Aster for Obsidian"></picture></h1>

**Aster for Obsidian** brings the [Aster](https://github.com/aster-theme/aster) palette — originally crafted for [Orbit](https://github.com/reicursion/orbit) and [Comet](https://github.com/reicursion/comet) — to your Obsidian vault.

## Highlights

- **Light & Dark modes:** Crisp warm paper (`#ffffff` / `#f7f7f5` / `#37352f`) and warm soft charcoal (`#191919` / `#202020` / `#e6e5e2`).
- **Embedded JetBrains Mono:** Variable `JetBrains Mono` (`100–800`) is bundled directly in `theme.css`, so it renders identically across desktop and mobile without installing system fonts.
- **Study-first details:**
  - `==Key terms==` render as Comet's soft blush-rose highlight pills.
  - Checkboxes fill in blush pink (`#e6b3c0`) with dark ink checkmarks; bullet markers glow rose (`#cc7b91`); horizontal rules use subtle dashed dividers.
  - Callouts look like Comet's tinted cards with a crisp `4px` left accent bar.
  - Clean hairline rounded tables, floating modals, and a light/dark smiling star emblem on empty new tabs.
- **Plugin friendly:** Harmonizes with Iconic, Editing Toolbar, Recent Files, Pinned Files, Canvas, Mermaid, and Style Settings.

## Custom Study Callouts

In addition to all built-in Obsidian callouts (recolored with Aster's planet hues), Aster includes:

| Callout | Accent |
| --- | --- |
| `[!aster]`, `[!orbit]`, `[!comet]`, `[!remember]`, `[!key]` | Rose Pink |
| `[!study]` | Blue |
| `[!exam]`, `[!deadline]` | Warm Yellow |

## Notion Subject Dots

Match your subjects in Obsidian to the exact 10 Notion subject colors from Orbit & Comet (`pink`, `blue`, `green`, `orange`, `purple`, `red`, `yellow`, `brown`, `gray`, `lightgray`):

- **With Iconic:** Pick the `circle` (`lucide-circle`) icon on any folder or note and choose a color — Aster renders it as a solid filled subject dot in the file explorer, tab bar, and inline title.
- **Without plugins:** Add `cssclasses: [subject-blue]` (or `subject-pink`, `subject-green`, `subject-orange`, `subject-purple`, `subject-red`, `subject-yellow`, `subject-brown`, `subject-gray`, `subject-lightgray`) to a note's frontmatter to show the matching dot beside its title.

## Style Settings

If you use the **Style Settings** plugin, Aster exposes optional toggles under **Aster**:

- **Use system sans-serif for note body text** (keeps JetBrains Mono for UI, headings, and code)
- **Planet-colored headings** (tints H1–H6 using Aster's palette)
- **Hide empty-tab Aster star**
- **Subtle dotted paper in notes** (Comet scratchpad dot grid)
- **Compact file explorer**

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
