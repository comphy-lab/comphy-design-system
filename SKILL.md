# CoMPhy Lab Design System — SKILL.md

Use this when producing ANY artifact (web page, microsite, slide deck, figure card) for the CoMPhy Lab.

## Start every file

1. Load the self-hosted webfont pack (canonical SoT in this repo’s `fonts/`):

```html
<link rel="stylesheet" href="fonts/fonts.css">
```

Copy or symlink the whole `fonts/` directory (css + woff2 + `OFL.txt`). Do **not** load Google Fonts, Bunny, or other third-party font CDNs.

2. Link `tokens.css`. Do not redefine tokens locally — reference the CSS variables.

3. On `<html>` add `data-theme="light"` (default) or `data-theme="dark"`. The token file handles the rest.

## The non-negotiables

- **Paper, not white.** `background: var(--c-paper)` on body. Never `#fff`.
- **Teal is the only interactive accent.** Every link (prose, captions, thesis links), buttons, focus rings and hover states resolve to `--c-accent-teal`, in both themes. Purple, blue and coral are never link colours. Do not introduce new hues.
- **Coral text is `--c-accent-coral-text`.** Light mode is `#c04400` (same hue as the `#cf4900` fill). It clears WCAG AA at 4.50:1 on `--c-paper` (`#f3efe8`, also the panel colour named in the 13 Oct 2026 audit), 4.94:1 on the rendered light `.panel` (`#fcfaf5`), and 5.08:1 on `--c-surface-strong` (`#fffdf9`). `<strong>` and other coral emphasis use the text token. Coral is non-interactive only: never a link, never underlined. Fills and swatches stay `--c-accent-coral`. Dark mode text is `#ff6714` (same hue, at least 6.0:1 on every dark surface; the fill measured below 4.5:1 there). The coral chip keeps its 10% fill tint; its light label is `#b03c00` (4.55:1 on the tint over paper, 4.98:1 on the tint over the light panel). Dark chip text stays `#ff9966`. Both are `--c-accent-coral-label`.
- **Brand-coloured text uses the text tokens.** `--c-brand-purple-text`, `--c-brand-blue-text` and `--c-eyebrow` equal their base hue in light mode; `--c-accent-coral-label` is `#b03c00` in light mode; `--c-btn-fg` aliases `--c-accent-teal-fg` in light mode. All five carry their own dark-mode value. Never write their dark hex in a component rule.
- **Hero gradient is for the hero only.** The four-stop gradient clips into Cormorant Garamond on the lab name / page title and nowhere else. Never on chrome, body text, or UI.
- **Four font roles:** Cormorant Garamond = hero / display. Fraunces = headings. IBM Plex Sans = body / UI. IBM Plex Mono = code / DOI / email. Do not rename these families or fall back to system-ui for body. `--t-serif` lists `'Fraunces Fallback'` second: a width-matched local Georgia from `fonts/fonts.css` that reduces heading reflow when Fraunces loads (it does not rule out every rewrap).
- **Panel radius stays at 28 px** (`--r-lg`). Do not shrink it to fit more content.
- **Eyebrows are always purple + uppercase + tracked.** Use `<span class="eyebrow">…</span>`.

## Composition rules

- Lead a section with an eyebrow, then an h2 in Fraunces, then a `.lede` paragraph. Body paragraphs sit max `--maxw-read` (68ch) wide.
- Use `<strong>` sparingly. It resolves to `--c-accent-coral-text` and is meant to mark the *one* noun that matters in a sentence (author last name, key term).
- Put DOIs, emails, numbers, and equation references in `<code class="copyable">…</code>` so they're clickable-to-copy.
- Wrap large content sections in `.panel` (translucent, blurred) and nest `.card` inside for inner items.

## Voice

Plain words, specific nouns. Write like a methods section, not a press release.

- ✅ "Bubble bursting seeds jet instability above Oh ≈ 0.03."
- ❌ "Discover the fascinating world of bursting bubbles."

## When in doubt

Open `CoMPhy Design System.html` and copy the closest pattern. The guide has: buttons, chips, inputs, paper cards (featured paper), news rows, team tiles, metric cards, bento hero, and header/nav chrome — all rendered from `tokens.css`.
