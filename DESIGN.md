---
name: Citizen Infrastructure Builders Club
description: The club's front door and the legal home of its product policies, in the shared Open Index identity.
colors:
  index-yellow: "#F4F44D"
  reference-blue: "#2545EF"
  reference-blue-hover: "#1832CA"
  reference-blue-active: "#122695"
  signal-coral: "#FF744E"
  fresh-mint: "#8EF6D0"
  notice-paper: "#FFFDD4"
  white: "#FFFFFF"
  index-ink: "#14233A"
  ink-secondary: "#253749"
  ink-muted: "#3C4B5E"
  control-slate: "#53667B"
typography:
  display:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(3rem, 1.9rem + 4vw, 5.5rem)"
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2.25rem, 1.75rem + 2vw, 4rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  heading:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2rem, 1.75rem + 1vw, 2.25rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.75rem, 1.625rem + 0.3vw, 1.875rem)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  lead:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.625rem, 1.25rem + 1vw, 1.875rem)"
    fontWeight: 400
    lineHeight: 1.25
  body:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.375rem, 1.25rem + 0.5vw, 1.5rem)"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Public Sans, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.25rem, 1.2rem + 0.2vw, 1.375rem)"
    fontWeight: 600
    lineHeight: 1.4
  mono:
    fontFamily: "ui-monospace, SFMono-Regular, Consolas, monospace"
    fontSize: "inherit"
rounded:
  none: "0"
spacing:
  "1": "0.25rem"
  "2": "0.5rem"
  "3": "0.75rem"
  "4": "1rem"
  "6": "1.5rem"
  "8": "2rem"
  "12": "3rem"
  "16": "4rem"
  "24": "6rem"
components:
  button-primary:
    backgroundColor: "{colors.reference-blue}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.6875rem 1.25rem"
    height: "3.5rem"
  button-primary-hover:
    backgroundColor: "{colors.reference-blue-hover}"
    textColor: "{colors.white}"
  button-primary-active:
    backgroundColor: "{colors.reference-blue-active}"
  button-outline:
    textColor: "{colors.index-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.6875rem 1.25rem"
    height: "3.5rem"
  button-outline-hover:
    backgroundColor: "{colors.notice-paper}"
  project-index-entry:
    backgroundColor: "{colors.reference-blue}"
    textColor: "{colors.white}"
    typography: "{typography.title}"
    padding: "0.5625rem 0 0.75rem"
  route-row:
    backgroundColor: "{colors.signal-coral}"
    textColor: "{colors.index-ink}"
    typography: "{typography.label}"
    padding: "1rem 0"
  policy-table-cell:
    backgroundColor: "{colors.notice-paper}"
    textColor: "{colors.index-ink}"
    typography: "{typography.label}"
    padding: "0.75rem 1rem"
---

# Design System: Citizen Infrastructure Builders Club

## Overview

**Creative North Star: "The Open Index"**

The site reads like a public index: a short statement of who the club is, then a list you scan and pick from, then the ways in. Each part sits on its own full-width coloured field (yellow for the club, blue for the tools, coral for taking part, mint for the footer), so the page's structure is visible before a word is read. Type is large everywhere, including small print, and words do the work that icons and illustrations do elsewhere.

This file records how cibc-website composes the shared **Open Index** foundation from `Citizen-Infra/design-system`, pinned at revision `6df5682` (`0.2.0-draft.1`). The pinned `tokens.css` is the executable source of every value; the frontmatter above mirrors the light-mode values this site uses at that revision. When the pin moves, refresh this file. Upstream's `guides/foundations.md` governs roles and contrast; this file covers the website's own composition.

The site rejects startup SaaS gloss (gradients, glassy cards, soft shadows, hero illustrations, icon feature grids), card-everything layouts, small print, and the earlier earthy CIBC brand kit (clay, cream, sage) that Open Index replaced.

**Key Characteristics:**
- Full-bleed colour fields as the section system; no cards, no shadows.
- Ruled lists (a 1px rule in the current text colour) for every index of items.
- Large type throughout: nothing below the 20px-equivalent floor.
- Blunt, plain controls: square corners, solid fill or one outline, underlined links.
- Everything works without JavaScript; disclosures are native `details`/`summary`.

## Colors

A loud, saturated primary set (yellow, blue, coral, mint) carried by one dark ink, used as whole fields rather than accents.

### Primary
- **Index Yellow** (index-yellow): the page ground and the club's own field: header and introduction. Also the hover colour of inverse links on the blue field.
- **Reference Blue** (reference-blue): the "What we build" field, the primary button and ordinary links. Hover and active deepen it (reference-blue-hover, reference-blue-active).

### Secondary
- **Signal Coral** (signal-coral): the participation field ("Where to go next") and text selection. Text on it is always Index Ink, never white.

### Tertiary
- **Fresh Mint** (fresh-mint): the footer field. Text on it is Index Ink.

### Neutral
- **Index Ink** (index-ink): all body text and headings on yellow, coral, mint and paper; the default focus ring.
- **Ink Secondary** (ink-secondary): secondary text such as a policy's "Last updated" line.
- **Ink Muted** (ink-muted): reserved for muted text; use sparingly at this type size.
- **Control Slate** (control-slate): table cell borders and scrollbars.
- **Notice Paper** (notice-paper): the ground of policy and other reading pages, and the hover fill of the outline button.
- **White** (white): text, links and rules on the blue field; table header cells.

### Named Rules
**The Field Pairing Rule.** Every coloured field uses its own tested text and focus pairing: white text, white links and a yellow focus ring on blue; Index Ink text and the dark vivid-field focus on coral and mint. Never put the ordinary blue link, or white text, on coral or mint.

**The Whole Field Rule.** Brand colours fill whole sections edge to edge. They are not used as small accents, borders, badges or tints of themselves.

## Typography

**Display Font:** Public Sans (with ui-sans-serif, system-ui)
**Body Font:** Public Sans
**Label/Mono Font:** system monospace stack, for hostnames, code and technical values only

**Character:** One plain, civic grotesque at three weights (400, 600, 700) does everything. Tight tracking on big headings, open leading on reading text.

### Hierarchy
- **Display** (700, clamp 3rem–5.5rem, 1.02): the club's full name on the front page, one line per word group.
- **Headline** (700, clamp 2.25rem–4rem, 1.1): a reading page's title, such as a policy name.
- **Heading** (700, clamp 2rem–2.25rem, 1.1): section titles ("What we build", policy sections).
- **Title** (600, clamp 1.75rem–1.875rem, 1.15): project names in the index.
- **Lead** (400, clamp 1.625rem–1.875rem, 1.25): the front-page statement, held to about 29ch.
- **Body** (400, clamp 1.375rem–1.5rem, 1.4): reading text, held to 68ch.
- **Label** (600 for controls, 400 for supporting text; clamp 1.25rem–1.375rem, 1.4): navigation, buttons, project purposes, route descriptions, table text, footer.

### Named Rules
**The No Small Print Rule.** The smallest text on any page, legal text and footers included, is the label size (20–22px equivalent). Sizes are rem-based so browser text settings scale them.

## Layout

A single centred column, `min(100% − 8rem, 90rem)` wide, narrowing its side margins to 4rem below 64rem and 2.5rem below 44rem. Coloured fields run full-bleed behind that column.

Two-column grids (the introduction, the project index, the participation section) collapse to one column below 44rem; the route rows collapse earlier, below 64rem. Reading pages hold prose to 68ch on Notice Paper. Vertical rhythm comes from the spacing scale (0.25rem to 6rem), mostly 1.5rem, 2rem and 3rem between blocks.

Long words wrap rather than overflow. A genuinely two-dimensional table scrolls inside a labelled, keyboard-focusable region; the page itself never hides overflow.

## Elevation & Depth

Flat. Depth comes only from the change of field colour between sections and from 1px rules. There are no shadows on this site; the design system's overlay shadow is reserved for real overlays, and the site has none.

### Named Rules
**The Flat Field Rule.** If something needs separating, give it a rule or its own field, never a shadow or a raised card.

## Shapes

Square. Buttons have no corner radius, overriding the design system's modest control radius. Structure is drawn with straight 1px rules in the current text colour: under the header, above each project and route row, and as table borders. No rounded containers, pills or decorative shapes.

## Components

### Buttons
Blunt and plain: a rectangle that says what it does.
- **Shape:** square corners (0), 1.5px border, at least 56px tall.
- **Primary:** Reference Blue fill, white label at label size and weight 600 ("Join the club").
- **Hover / Focus:** fill deepens to reference-blue-hover and the label underlines; active deepens again. Focus is a 3px solid ring offset 3px, in the colour that suits the field.
- **Outline:** transparent with a 1.5px border in the current text colour ("Support"); hover fills with Notice Paper and underlines.

### Navigation
- **Header:** the "CIBC" wordmark (700) at left, then the two actions, outline then primary, at right, separated from the page by a 1px ink rule. It wraps under the wordmark on narrow screens.
- **Links:** underlined with a 1.5px line offset 0.2em; hover thickens the underline to 3px and deepens the colour.

### Project index (signature)
The "What we build" list on the blue field: a two-column ruled list. Each entry is a project name as an underlined link at title size, then its purpose as a native disclosure that opens the project's own full description. No icons, logos or cards.

### Route rows
On the coral field, each way in (Telegram, Events, Recordings, Code) is a ruled row: the link at weight 600 and a one-line description beside it, stacking below 64rem.

### Policy pages
Notice Paper ground, a headline title, a "Last updated" line in Ink Secondary, prose at 68ch, and section headings at heading size. Tables use 1px Control Slate borders, white header cells and label-size text, inside a scroll region when wide.

### Footer
Mint field, label-size text, with credits behind a native disclosure.

## Do's and Don'ts

### Do:
- **Do** take every value from the pinned `@citizen-infra/design-system` tokens (`--cibc-*`), and change values upstream, not here.
- **Do** give each new section its own full-bleed field with that field's text and focus pairing.
- **Do** list items as ruled rows with a 1px rule in the current text colour.
- **Do** keep every control at least 56px tall, with square corners and a visible 3px focus ring.
- **Do** use native HTML (`details`/`summary`, links, buttons) so everything works without JavaScript.
- **Do** check forced-colours mode: buttons and rules fall back to `CanvasText`, focus to `Highlight`.

### Don't:
- **Don't** use gradients, glassy cards, soft shadows, hero illustrations or icon feature grids.
- **Don't** box items in rounded cards; use ruled lists and fields.
- **Don't** set any text below the label size (20px equivalent), including legal text and captions.
- **Don't** bring back the earlier clay, cream and sage brand kit.
- **Don't** put white text or the ordinary blue link on coral or mint.
- **Don't** add a dark theme unless the design system defines one for the website.
