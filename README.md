# CoMPhy Lab — Design System

A shared visual language for the Computational Multiphase Physics Lab: the group site, per-paper microsites, seminar pages, and internal tools.

## Files

| File | Purpose |
|---|---|
| `CoMPhy Design System.html` | Living style guide — open this first. Light/dark toggle top-right. |
| `tokens.css` | **The single source of truth for colour, type roles, spacing, radius, shadow.** |
| `fonts/` | **Canonical self-hosted webfont pack.** Copy/link this directory + `tokens.css`. |
| `fonts/fonts.css` | `@font-face` sheet (latin + latin-ext, `font-display: swap`). |
| `fonts/OFL.txt` | SIL Open Font License texts for the shipped faces. |
| `SKILL.md` | Prompt to hand to an agent when working inside this system. |

## Install (consumers)

```html
<link rel="stylesheet" href="fonts/fonts.css">
<link rel="stylesheet" href="tokens.css">
```

Do **not** use `fonts.googleapis.com`, `fonts.gstatic.com`, Bunny, or other font CDNs. Vendor from this repo’s `fonts/` pack.

### Faces shipped

| Family | Role | Weights / styles |
|---|---|---|
| Cormorant Garamond | Hero / display | italic 500, normal 600 |
| Fraunces | Headings | normal 600 |
| IBM Plex Sans | Body / UI | normal 400, 500, 600 |
| IBM Plex Mono | Code | normal 400 |

Each face includes latin + latin-ext woff2. Provenance: fuller pack from `comphy-lab/club`; licence text from `comphy-lab/qr-codes`.

`fonts.css` also declares **Fraunces Fallback**, second in `--t-serif`. It downloads nothing: it is local Georgia (then Liberation Serif, then Times New Roman) with `size-adjust: 113%` (110% italic), so its advance width matches Fraunces. Its `unicode-range` lists only the code points the Fraunces woff2 files actually contain, so glyphs Fraunces lacks (Greek, maths, thin space) still fall through to Georgia/serif unscaled. Headings render in it while the Fraunces woff2 is in flight, which reduces the width change when Fraunces swaps in; a heading close to a line break can still rewrap. Load `fonts.css` with `tokens.css`; without it the name is skipped and the stack behaves as before.

## Direction at a glance

- **Paper before pixels.** Body surface is warm off-white `#f3efe8`, never pure white. Screens should feel like good editorial print.
- **One accent, not four.** Deep teal `#254c4a` is the only interactive accent: every link (prose, captions, thesis links), buttons, focus and hover. The brand purple / blue / coral are for non-interactive emphasis only and are never a link colour.
- **Four type families, one job each.**
  - **Cormorant Garamond** — hero headline only, clipped against the four-stop brand gradient.
  - **Fraunces** — every other heading.
  - **IBM Plex Sans** — body, UI, captions. Plex Mono for code, DOIs, emails.
- **Restraint beats density.** 28-px panel radius + 32-px background grid overlay give air. Do not fill it.

## Tokens to know

```css
/* The five you'll use every day */
--c-paper          /* #f3efe8 — body */
--c-surface-strong /* #fffdf9 — cards */
--c-accent-teal    /* #254c4a — CTAs, focus */
--c-brand-purple   /* #68236d — H1, logo */
--fg-strong        /* #0f0c08 — headings */
```

Flipping `<html data-theme="dark">` rewires paper/ink without touching components. Brand hues stay intact.

### Brand hues as text

The brand hues are too dark for type on dark surfaces. These tokens carry brand-coloured text in both themes; use them instead of raw hex in dark-mode rules.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--c-brand-purple-text` | `var(--c-brand-purple)` `#68236d` | `#d99adc` | Purple type: dark-mode headings, `.chip--brand` |
| `--c-brand-blue-text` | `var(--c-brand-blue)` `#0056b3` | `#8fb8ff` | Blue type: H2 on sites that colour it blue, `.chip--blue`. Not for links |
| `--c-eyebrow` | `var(--c-brand-purple)` `#68236d` | `#c09bc4` | `.eyebrow` |
| `--c-accent-coral-label` | `#b03c00` | `#ff9966` | `.chip--coral` label on its 10% tint |
| `--c-btn-fg` | `var(--c-accent-teal-fg)` `#ffffff` | `#0c1a19` | `.btn` label on teal |

The values are the ones these components already used, so adopting the tokens changes no pixels. Fills, borders and tints keep the base hue (`--c-brand-purple`, `--c-accent-coral`, …).

### Coral as text

`--c-accent-coral` (`#cf4900`) is the fill: swatches, chip grounds, avatar gradients. It is not body text. On 13 Oct 2026 it measured 3.97:1 on `#f3efe8` and 4.48:1 on `#fffdf9` (WebAIM, WCAG 2). Both fail AA for normal text. `#f3efe8` is `--c-paper`, and it is the panel colour named in that audit. This system's `.panel` is glass; its rendered light ground is `#fcfaf5`, which is a separate, lighter surface.

Text on those surfaces uses `--c-accent-coral-text`. In light mode that is `#c04400`, the same hue (about 21°) darkened until it clears 4.5:1. `<strong>` and other coral emphasis use this token. Coral is never a link colour and coral text is never underlined; thesis links and every other link are teal (`--c-accent-teal`). In dark mode the fill is too dark for text (3.84:1 on `--c-surface-strong` `#1c1915`, 4.17:1 on `--c-paper` `#12100d`), so the text token is `#ff6714`, the same hue lifted until it clears 4.5:1 with margin. The fill does not change in either theme.

The coral chip keeps the 10% fill tint. That tint renders darker than the surface under it (`#efddd0` on paper, `#f7e7db` on the light panel), so the light label is `#b03c00` (same hue). Dark chip text stays `#ff9966`. Both are `--c-accent-coral-label`.

| Pair | Before `#cf4900` | After (light) |
|---|---|---|
| On `#f3efe8` paper, the audited panel | 3.97:1 fail | `#c04400` 4.50:1 pass |
| On rendered light `.panel` `#fcfaf5` | — | `#c04400` 4.94:1 pass |
| On `#fffdf9` | 4.48:1 fail | `#c04400` 5.08:1 pass |
| Chip label on rendered tint `#efddd0` (over paper) | — | `#b03c00` 4.55:1 pass |
| Chip label on rendered tint `#f7e7db` (over the light panel) | — | `#b03c00` 4.98:1 pass |

| Pair (dark) | Before `#cf4900` | After |
|---|---|---|
| On `--c-paper` `#12100d` | 4.17:1 fail | `#ff6714` 6.51:1 pass |
| On `--c-paper-tint` `#1a1713` | 3.92:1 fail | `#ff6714` 6.12:1 pass |
| On `--c-surface-strong` `#1c1915` | 3.84:1 fail | `#ff6714` 6.01:1 pass |

Dark values were computed with the WCAG 2 contrast formula on 17 Oct 2026. Sites that redefine the dark surfaces lighter, as the comphy-lab.org shell does (`#1b1814` to `#2b251d`), still get at least 5.2:1.

## The three class names you need

```html
<section class="panel">          <!-- translucent scholarly surface, r-lg -->
  <span class="eyebrow">…</span>  <!-- uppercase tracked, purple -->
  <h2>…</h2>
  <p class="lede">…</p>
  <a class="btn" href="…">Read the paper</a>
  <a class="btn-ghost" href="…">PDF</a>
  <span class="chip chip--brand">Soft Matter · 2026</span>
</section>
```

Everything else in the guide (`paper-card`, `news-row`, `team-tile`, `bento-hero`) is a composition of these.

## Voice

Plain words, specific nouns, no marketing verbs. Write like a good methods section.

- ✅ *"We investigate non-Newtonian free-surface flows."*
- ❌ *"Unlocking the secrets of fluids."*

## Assets

- `assets/logos/` — primary mark, favicon, partner logos (Basilisk, Physics of Fluids, Durham). Partner marks are monochrome/white only.
- `assets/images/` — hero photography + figure placeholders.

## Source material

This system is a fusion of:
- `comphy-lab.github.io` — brand colors, gradient, Cormorant hero treatment.
- `sl25` (Science Line 2025 deck) — warm paper surface, deep teal accent, soft grid, 28-px panel radius.
- `app/YatraDeck` — component patterns (paper cards, news rows, team tiles).
- `comphy-lab/club` — self-hosted webfont pack adopted as SoT here.

— Maintained by V. Sanjay · Durham University
