# Design system for strategy doc and pitch deck

The output documents share one visual identity. The aesthetic is editorial-magazine, warm paper, hand-drawn-feel SVGs, offset hard shadows. Deliberately not the generic AI-purple-gradient look.

## Type stack

- **Display (headings, hero):** Fraunces (Google Fonts). Weight 500 for h2, 600 for h3, 800 for hero h1. Italic the words that should carry weight ("operator," "governance," "wedge").
- **Body:** Newsreader (Google Fonts). 17px body, line-height 1.7. Italic for emphasis. Use this for prose paragraphs.
- **Mono (labels, tags, captions):** JetBrains Mono. 11px with letter-spacing 0.2em for tag-style labels (section numbers, figure captions, table headers).

## Color tokens

```
--ink: #16140f        primary text
--ink-soft: #5c574a   secondary text
--ink-faint: #8a8270  tertiary text
--paper: #f4efe4      background
--paper-2: #ece5d4    surface 1
--paper-3: #e4dcc4    surface 2
--line: #d6cdb8       hairline
--rust: #b8452a       accent 1, the "broken present", warnings
--rust-deep: #8a3420  accent 1 deep
--rust-pale: #f1d8cc  accent 1 pale (high-severity pill)
--moss: #5a6b3f       accent 2, the "owned future", positive
--moss-deep: #3f4d2c  accent 2 deep
--moss-pale: #dbe2c8  accent 2 pale (low-severity pill)
--gold: #c08a2d       accent 3, medium emphasis
--gold-pale: #f0deb8  medium-severity pill
--plum: #5d3a52       accent 4, the enterprise/stage-two color
--plum-pale: #e8d6e0
--shadow: rgba(22,20,15,.08)
```

Use of color is meaningful, not decorative:
- **Rust** for the broken present, pain, warnings, "NOT US" markers
- **Moss** for the desired future, the chosen quadrant, positive outcomes
- **Plum** for the enterprise/stage-two story when it appears
- **Gold** for medium severity and accent emphasis only

## Background texture

A subtle dot grid on the body, fixed position, low opacity. Provides paper feel:

```css
body::before{
  content:""; position:fixed; inset:0;
  background-image: radial-gradient(var(--line) 0.5px, transparent 0.5px);
  background-size: 22px 22px;
  opacity: .32; pointer-events: none; z-index: 0;
}
```

## Card / frame style

Cards and figures use:
- Border: 1.5px solid var(--ink)
- Border-radius: 6px
- Box-shadow: 5px 5px 0 var(--shadow), offset hard shadow, no blur
- Padding: 30px 28px (figures), 22px (small cards), 28px 32px (TL;DR)

Never use blurred shadows or gradients on UI cards. The offset-hard-shadow + flat-fill aesthetic is the differentiator.

## SVG flowcharts

Four canonical figures, all 860px wide:

1. **Before/after** (figure 1), top half shows broken state (rust), bottom shows owned state (moss). Always vertical stack, divider line between them.
2. **Product architecture** (figure 2), three card boxes left-to-right showing the three layers, plus a wide bottom strip showing consumption.
3. **Competitive landscape** (figure 3), four quadrants with the company's own slot highlighted in moss and labeled "THE OPENING". Other three labeled "NOT US" in rust.
4. **Crawl-walk-run** (figure 4), three phase cards with arrows between. Final phase in plum (the enterprise stage).

Always include:
- Arrow markers in `<defs>`
- 14px JetBrains Mono for box labels
- 12px Newsreader italic for subtitles inside cards
- 11px JetBrains Mono with letter-spacing for section tags (e.g., "PHASE 01 · M0 to M3")

## Layout

- Page max-width: 920px (strategy doc), full-width with internal max-width 1080px (pitch deck)
- Page padding: 56px sides desktop, less on mobile via responsive rules
- Section spacing: h2 gets margin-top 80px, padding-top 36px, border-top 1.5px solid var(--ink)
- The section number tag sits in the margin above the heading (small monospace, rust color, on a paper background to break the border-top line)

## Severity pills (risk table)

Four colored pills:
- High → rust-pale background, rust-deep text
- Medium → gold-pale background, deep-gold text  
- Low → moss-pale background, moss-deep text
- Existential → ink background, paper text

Font: JetBrains Mono 11px, padding 3px 10px, border-radius 3px.

## Pull-quotes

For the highest-stakes claim in a long document. Once or twice per doc maximum.

```
.pullquote{
  font-family: 'Fraunces', serif;
  font-style: italic; font-weight: 500;
  font-size: 28px; line-height: 1.25;
  color: var(--rust-deep);
  border-left: 3px solid var(--rust);
  padding: 8px 0 8px 22px;
  margin: 30px 0;
  max-width: 64ch;
}
```

## Drop cap (lede paragraph)

The opening paragraph of a section can get a drop cap. Use sparingly, once per long document, maximum twice.

```
.lede .drop{
  float: left;
  font-family: 'Fraunces', serif;
  font-weight: 800; font-size: 64px; line-height: .85;
  padding: 8px 12px 0 0;
  color: var(--rust); font-style: italic;
}
```

## Print rules

Both documents must print to PDF cleanly. Include:

```css
@media print{
  body{ background: #fff; font-size: 11pt; }
  body::before{ display: none; }
  h2{ page-break-after: avoid; }
  .figure, .tldr, .callout, .pullquote, .aside{ page-break-inside: avoid; }
  tr{ page-break-inside: avoid; }
  .figure-frame, .tldr{ box-shadow: none; }
}
```

## What NOT to do (anti-aesthetic)

- **No purple gradients on white background.** The classic AI-generated look.
- **No blurred drop-shadows.** Use offset hard shadows.
- **No "Inter" or "Roboto" fonts.** Use Fraunces + Newsreader.
- **No Title Case in headings.** Sentence case.
- **No emoji.** Use Tabler icons or simple geometric primitives if marks are needed.
- **No purple-blue-pink rainbow gradient banners.** Solid fills only.
- **No "fancy" animations.** Just opacity fade-up on scroll for the pitch deck. Strategy doc is static.
