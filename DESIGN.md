---
name: Faiz Dzulfikar
description: Personal portfolio of a doctor who builds clinical tools, set like a quiet night-shift notebook.
colors:
  night-navy: "#121a26"
  night-navy-raised: "#182233"
  paper: "#e7e3da"
  slate-muted: "#98a2b0"
  rule-navy: "#2a3648"
  arterial-rose: "#e9a196"
  day-ground: "#f3f4f6"
  day-raised: "#ffffff"
  day-ink: "#18202b"
  day-muted: "#586373"
  day-rule: "#d5d9e0"
  day-arterial: "#a3362e"
typography:
  display:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(2.5rem, 7vw, 4.5rem)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(2rem, 5vw, 3.25rem)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.035em"
  title:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  subtitle:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  lede:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(1.2rem, 2.2vw, 1.4rem)"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  meta:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Instrument Sans Variable', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    letterSpacing: "0.08em"
  quote:
    fontFamily: "'Instrument Serif', Georgia, 'Times New Roman', serif"
    fontSize: "clamp(1.75rem, 4vw, 2.6rem)"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "-0.01em"
rounded:
  hairline: "2px"
  image: "4px"
  screenshot: "6px"
  pill: "999px"
spacing:
  gutter: "1.25rem"
  measure: "38rem"
  wide: "62rem"
  block: "3.5rem"
  page-head: "3.5rem"
components:
  nav-link:
    textColor: "{colors.slate-muted}"
    typography: "{typography.meta}"
  nav-link-current:
    textColor: "{colors.paper}"
  theme-toggle:
    textColor: "{colors.slate-muted}"
    rounded: "{rounded.pill}"
    padding: "0.1rem 0.7rem"
  project-row:
    textColor: "{colors.paper}"
    padding: "1.4rem 0"
  project-row-hover:
    textColor: "{colors.arterial-rose}"
  pull-quote:
    textColor: "{colors.paper}"
    typography: "{typography.quote}"
  image-placeholder:
    backgroundColor: "{colors.night-navy-raised}"
    textColor: "{colors.slate-muted}"
    typography: "{typography.label}"
    padding: "1rem"
  skip-link:
    backgroundColor: "{colors.arterial-rose}"
    textColor: "{colors.night-navy}"
    padding: "0.4rem 0.75rem"
---

# Design System: Faiz Dzulfikar

## Overview

**Creative North Star: "The Night-Shift Notebook"**

The site reads like the notebook a junior doctor keeps on a night shift: a dark, quiet page, warm paper-coloured text, and one arterial rose pen used sparingly for what matters. It is editorial and slightly academic, closer to a well-set personal journal than a product landing page. Structure comes from type, hairline rules and generous white space, never from cards, boxes or decoration.

The one signature mark is the ECG trace on the home page, drawn once on load, which ties the identity to cardiology without illustrations or icons. Everything else steps back so the work (projects, writing, design and video) carries the page. Dark is the default; a light "day shift" theme mirrors every token.

**Key Characteristics:**
- Dark navy ground with warm paper text; a light theme mirrors every role.
- A single accent (arterial rose) for links, markers, focus and the trace.
- One sans family for nearly everything; an italic serif only for pull quotes.
- Hairline rules and spacing build structure; no shadows, no cards.
- Narrow reading measure inside a wider frame.

## Colors

A night palette: one deep navy, one warm off-white, one muted slate, and a single rose accent, each mirrored in a light theme.

### Primary
- **Arterial Rose** (#e9a196 dark, #a3362e light as Day Arterial): link underlines and hover text, list markers, the active nav underline, focus outlines, the ECG trace, pull-quote rules, the skip link background. Never a large fill.

### Neutral
- **Night Navy** (#121a26): page ground in dark mode; also the ink on rose fills.
- **Night Navy Raised** (#182233): image wells and placeholders that sit one step above the ground.
- **Paper** (#e7e3da): body and heading text in dark mode.
- **Slate Muted** (#98a2b0): metadata, captions, idle nav links, labels.
- **Rule Navy** (#2a3648): hairline dividers and borders.
- **Day Ground / Day Raised / Day Ink / Day Muted / Day Rule** (#f3f4f6 / #ffffff / #18202b / #586373 / #d5d9e0): the same roles in light mode.

### Named Rules
**The One Pen Rule.** Rose is the only chromatic colour on the page. If something new needs emphasis, use weight, size or position before adding a second hue.

**The Mirror Rule.** Every colour is a role token (`--bg`, `--bg-raised`, `--text`, `--muted`, `--rule`, `--accent`, `--accent-ink`, `--trace`) defined for both themes. Components use the role, never a hex value.

## Typography

**Sans (everything):** Instrument Sans Variable, falling back to Helvetica Neue and Arial. Faiz prefers sans serif; it carries headings, body, navigation and metadata, with hierarchy from weight and size rather than a second family.
**Quote serif:** Instrument Serif italic, falling back to Georgia. Reserved for pull quotes and closing lines on the About page.

### Hierarchy
- **Display** (600, clamp 2.5 to 4.5rem, 1.15, -0.04em): the one page-level h1.
- **Headline** (600, clamp 2 to 3.25rem, -0.035em, max 18ch): About section titles.
- **Title** (600, 1.5rem, -0.015em): h2 blocks such as "Now" and "Selected projects".
- **Subtitle** (600, 1.1875rem): h3, project names in lists.
- **Lede** (400, clamp 1.2 to 1.4rem, 1.5, max 38rem): the home intro and section deks.
- **Body** (400, 1.0625rem, 1.6, measure 38rem): all long-form text.
- **Meta** (400, 0.875rem, 1.45, muted): dates, roles, stacks, captions at 0.8125rem.
- **Label** (400, 0.75 to 0.8125rem, uppercase, 0.08 to 0.1em tracking, muted): section numbers, quick-fact keys, placeholder tags. Use sparingly.
- **Quote** (Instrument Serif italic 400, clamp 1.75 to 2.6rem, or 2.1 to 3.75rem for large, balanced wrapping).

**The Serif Is a Voice Rule.** The serif appears only when Faiz is speaking in a pull quote or closing line. It never sets headings, navigation or body text.

## Layout

- Frame: `.wrap` is `min(100% - 2 × 1.25rem, 62rem)`, centred. Long-form text sits in a 38rem measure inside it.
- Pages open with a page head (3.5rem top, 2.5rem bottom); the home hero opens at 4.5rem. Blocks are separated by 3.5rem; `main` ends with 5rem.
- Lists are rows divided by hairlines, not grids of cards. Project rows use a two-column grid (title up to 15rem, summary) that collapses to one column below 44rem.
- About page: a 12-column grid at 52rem and up, with an indent column for body text, image-left/right splits, staggered galleries, and a left-margin section rail at 88rem and up; below that a sticky section bar.
- Breakpoints in use: 30rem, 40rem, 44rem, 52rem, 88rem.

## Elevation & Depth

Flat. There are no box shadows anywhere. Depth comes from tonal layering only: Night Navy Raised for image wells, and hairline Rule Navy borders. The one translucent surface is the About page's sticky section bar (ground at 92% with an 8px backdrop blur) so content scrolls under it legibly.

**The Paper Has No Shadows Rule.** If a surface needs separation, use a 1px rule or the raised tone, never a shadow or glow.

## Shapes

Mostly square. Images get a slight 4px radius (6px for project screenshots); focus outlines use 2px. The only round shape is the pill theme toggle. Dividers are 1px hairlines; the pull-quote marker is a 3rem × 2px rose bar instead of a quotation-mark glyph.

## Components

**Site header.** Name on the left (1.25rem, 500), nav on the right in meta size; a hairline below. Idle links are muted, hover and current turn Paper, and the current page gets a rose underline offset 0.35em. Below 40rem the nav spans the full width.

**Theme toggle.** A quiet pill: muted text, 1px rule border, 999px radius, 0.1rem × 0.7rem padding. Hover lifts text to Paper and the border to muted. Label reads "Light" or "Dark".

**Links.** Inherit text colour with a 1px rose underline at 0.2em offset; hover turns text rose. Focus: 2px rose outline, 3px offset.

**Project row.** Full-width link row between hairlines, 1.4rem vertical padding. Title (subtitle style) spans two rows on the left; summary and a meta line (status in Paper, then years and stack in muted) on the right. Hover turns the title rose over 0.15s.

**Pull quote.** Instrument Serif italic, balanced, max 44rem, with a short rose bar above and a muted 0.875rem caption.

**Figure and placeholder.** Images fill a set aspect ratio on the raised tone with a muted caption below. Missing images show a hatched placeholder (45° hairline stripes, 1px rule border) with an uppercase label in the corner, so gaps are honest rather than faked.

**ECG trace (signature).** A single SVG line in the trace colour, 1.6px stroke, 5.5rem tall, drawn once on load over 2.6s with an ease-out curve; shown fully drawn under reduced motion.

**Skip link.** Off-screen until focused, then a rose block with navy text at the top left.

## Do's and Don'ts

### Do:
- **Do** use role tokens (`var(--accent)`, `var(--muted)`, `var(--rule)`) so both themes stay correct.
- **Do** separate content with 1px `--rule` hairlines and spacing (3.5rem between blocks).
- **Do** keep long-form text within the 38rem measure.
- **Do** keep motion quiet: the one-time trace draw, 0.15 to 0.2s colour hovers, a 1.02 screenshot zoom on hover, and the About page's 16px fade-up reveal (0.8s, `cubic-bezier(0.2, 0.7, 0.2, 1)`). Honour `prefers-reduced-motion`.
- **Do** show missing images as the hatched placeholder until real assets exist.

### Don't:
- **Don't** add a second accent hue, gradients, glows or gradient text.
- **Don't** use box shadows, cards with backgrounds, or rounded corners beyond 6px (the pill toggle excepted).
- **Don't** set headings or body in Instrument Serif; it is for pull quotes and closing lines only.
- **Don't** use emoji or icon sets as labels; words and the ECG trace carry the identity.
- **Don't** hard-code hex values in components.
