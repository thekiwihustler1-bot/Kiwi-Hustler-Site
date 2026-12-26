---
name: The Kiwi Hustler
description: A calm, studio-quiet index of ways to earn more, spend less and claim what you're owed in New Zealand.
colors:
  # Primary: the action fill (light theme)
  primary: "#111412"
  on-primary: "#ffffff"
  hover-bg: "#4a6650"
  hover-ink: "#ffffff"
  # Secondary: sage, the working colour (light theme)
  sage: "#4a6650"
  sage-soft: "#a9c2a2"
  on-sage: "#ffffff"
  sel: "#cddbc6"
  focus: "#4a6650"
  # Tertiary: clay, referral marking only (light theme)
  clay: "#a4462a"
  clay-tint: "#f8e9e1"
  clay-line: "#efcfbf"
  # Neutral: ground, surfaces, ink, hairlines (light theme)
  bg: "#f3f5f0"
  surface: "#ffffff"
  tint: "#e8ede4"
  tint-2: "#dfe6da"
  ink: "#111412"
  muted: "#5b655c"
  line: "#dce2d8"
  line-2: "#c9d2c4"
  lvl-off: "#879284"
  # Promo band (light theme)
  band: "#111412"
  on-band: "#ffffff"
  band-muted: "#b9c3b7"
  band-btn: "#a9c2a2"
  on-band-btn: "#111412"
  # Section markers (light theme)
  section-income: "#4a6650"
  section-expenses: "#111412"
  section-fun: "#a98236"
  section-gov: "#55778a"
  # Dark theme: same roles, -dark suffix
  primary-dark: "#a9c2a2"
  on-primary-dark: "#0c0e0c"
  hover-bg-dark: "#ecefe9"
  hover-ink-dark: "#0c0e0c"
  sage-dark: "#a9c2a2"
  sage-soft-dark: "#7e9a78"
  on-sage-dark: "#0c0e0c"
  sel-dark: "#33452f"
  focus-dark: "#a9c2a2"
  clay-dark: "#e9b39a"
  clay-tint-dark: "#2a1d17"
  clay-line-dark: "#4a3127"
  bg-dark: "#0c0e0c"
  surface-dark: "#141814"
  tint-dark: "#1b211b"
  tint-2-dark: "#232b23"
  ink-dark: "#ecefe9"
  muted-dark: "#9ea89d"
  line-dark: "#252b25"
  line-2-dark: "#323a32"
  lvl-off-dark: "#5a6659"
  band-dark: "#a9c2a2"
  on-band-dark: "#0c0e0c"
  band-muted-dark: "#2c3a2b"
  band-btn-dark: "#0c0e0c"
  on-band-btn-dark: "#ecefe9"
  section-income-dark: "#a9c2a2"
  section-expenses-dark: "#ecefe9"
  section-fun-dark: "#d9b768"
  section-gov-dark: "#9fbccc"
typography:
  display:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "clamp(46px, 8.6vw, 92px)"
    fontWeight: 300
    lineHeight: 0.96
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "clamp(34px, 5vw, 52px)"
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "clamp(24px, 2.8vw, 30px)"
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  subhead:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  item:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "16.5px"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: "-0.005em"
  lede:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "clamp(17px, 2.1vw, 20px)"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  meta:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "\"tnum\""
  button:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  chip:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 500
  label:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.3
  badge:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 500
rounded:
  inset: "12px"
  container: "16px"
  panel: "20px"
  pill: "999px"
spacing:
  xxs: "4px"
  xs: "6px"
  sm: "8px"
  md: "16px"
  gutter: "20px"
  row: "22px"
  lg: "28px"
  xl: "36px"
  section: "56px"
  band: "72px"
components:
  header-bar:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    height: "64px"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.hover-bg}"
    textColor: "{colors.hover-ink}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-ghost-hover:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
  button-header:
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "0 16px"
    height: "40px"
  button-icon:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    size: "40px"
  view-tabs:
    backgroundColor: "{colors.tint}"
    rounded: "{rounded.pill}"
    padding: "4px"
  view-tab:
    backgroundColor: "transparent"
    textColor: "{colors.muted}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "0 18px"
    height: "40px"
  view-tab-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
  search-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0 20px 0 54px"
    height: "58px"
  chip-section:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.chip}"
    rounded: "{rounded.pill}"
    padding: "0 16px"
    height: "42px"
  chip-section-selected:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  chip-filter:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0 14px"
    height: "36px"
  chip-filter-hover:
    backgroundColor: "{colors.tint-2}"
  chip-filter-selected:
    backgroundColor: "{colors.sage}"
    textColor: "{colors.on-sage}"
  sort-select:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0 36px 0 14px"
    height: "36px"
  list:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.container}"
  list-column-head:
    textColor: "{colors.muted}"
    padding: "12px 22px"
  list-group-heading:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    padding: "22px 22px 10px"
  list-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.item}"
    padding: "18px 22px"
  list-row-hover:
    backgroundColor: "{colors.bg}"
  list-row-expanded:
    backgroundColor: "{colors.tint}"
  row-detail:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    padding: "6px 22px 26px"
  detail-label:
    textColor: "{colors.sage}"
    typography: "{typography.label}"
  category-tag:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    typography: "{typography.badge}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  category-tag-on-expanded:
    backgroundColor: "{colors.surface}"
  level-bar-on:
    backgroundColor: "{colors.ink}"
    width: "4px"
  level-bar-off:
    backgroundColor: "{colors.lvl-off}"
    width: "4px"
  referral-badge:
    backgroundColor: "{colors.clay-tint}"
    textColor: "{colors.clay}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  referral-disclosure:
    backgroundColor: "{colors.clay-tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.inset}"
    padding: "12px 16px"
  join-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "36px"
  join-aside:
    backgroundColor: "{colors.bg}"
    padding: "36px"
  field-input:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "10px 18px"
    height: "50px"
  promo-band:
    backgroundColor: "{colors.band}"
    textColor: "{colors.on-band}"
    typography: "{typography.title}"
    rounded: "{rounded.panel}"
    padding: "36px"
  promo-button:
    backgroundColor: "{colors.band-btn}"
    textColor: "{colors.on-band-btn}"
    rounded: "{rounded.pill}"
  promo-button-hover:
    backgroundColor: "{colors.on-band}"
    textColor: "{colors.band}"
  notes:
    textColor: "{colors.muted}"
    typography: "{typography.meta}"
  footer:
    textColor: "{colors.muted}"
    typography: "{typography.meta}"
---

# Design System: The Kiwi Hustler

## Overview

**Creative North Star: "The Studio-Quiet Index"**

The Kiwi Hustler is the standard search-filter-list product, made with the unhurried precision of a good pilates studio's website. A sage-misted off-white ground, white surfaces, near-black ink and one working green. One grotesque family carries the whole page: large and light where it introduces, medium and exact where you operate. Nothing competes with the list. The header is a quiet bar, the hero is a light display title and a one-sentence lede with the live count, and within the first phone scroll the visitor is searching, tapping a section and opening an entry.

Density is moderate. Rows are generous (18px block padding, a hairline between each) and the page breathes in long vertical gaps (56px above the hero, 72px above the promo band). Depth comes from hairlines and three tonal steps, not shadows. Every control is a pill. Colour is rationed by job: black is for acting, sage is for state and structure, clay marks referral links and nothing else, and four small section dots are the only other hues. The direction explicitly refuses the busy, badge-heavy deal-site look, and this build replaced an older purple identity; neither returns.

The signature move is difficulty drawn as three calm rising level bars beside the word, instead of traffic-light pills.

**Key Characteristics:**
- Sage-tinted off-white ground, white surfaces, near-black ink; full light and dark token sets.
- One family, Hanken Grotesk (variable 300 to 700, self-hosted inline): weight 300 for display, 500 to 600 for UI.
- Hairline borders and tonal steps instead of shadows.
- Pill-shaped controls; 16px containers; 20px panels.
- Black primary actions (pale sage in dark); clay reserved for referral marking.
- Three-bar difficulty level as the reusable signature.
- One entrance animation (the row expand); all motion off under reduced motion.

## Colors

A near-monochrome sage-and-ink palette with one rationed warm accent, swapped wholesale between a light and a dark token set.

### Primary
- **Studio Black** (`primary`, near-black): the fill of every primary button and of the selected section chip. In dark theme the role inverts to **Pale Sage** (`primary-dark`) with near-black text, so the action is always the highest-contrast fill on the page.
- **Hover Sage / Hover Bone** (`hover-bg`, `hover-ink`): a primary button on hover turns deep sage with white text in light theme, and bone (`hover-bg-dark`) with near-black text in dark.

### Secondary
- **Working Sage** (`sage`): the colour of state and structure. Focus outlines (`focus`), field labels inside an expanded entry, the selected sub-filter chip, text links such as "Clear all", hover borders on chips and the sort select, list markers, `accent-color` and the text caret.
- **Soft Sage** (`sage-soft`): link underlines in body copy and the leaf in the wordmark tile. In the promo band it becomes the button fill (`band-btn`).
- **Selection Mist** (`sel`): text selection and the 4px focus halo around the search field and the email field.

### Tertiary
- **Referral Clay** (`clay`, `clay-tint`, `clay-line`): a burnt terracotta with its pale wash and hairline. Used on exactly two things: the "Referral link" badge in a list row, and the "Referral disclosure" box inside an expanded entry. Dark theme uses a peach-clay text on a deep brown wash (`clay-dark`, `clay-tint-dark`).

### Neutral
- **Header Sage** (`head` #d9e5d3, dark #1b261c, hairline `head-line` #c5d4be / #2b3a2c): the light sage band of the sticky header, the safe-area strip and the browser theme colour.
- **Sage Mist Ground** (`bg`): the page. Also the row hover fill and the quieter right-hand column of the join panel.
- **White Surface** (`surface`): the list, the search field, section chips, the sort select, file cards, the active view tab.
- **Pale Sage Tint** (`tint`, `tint-2`): the second tonal step. The view-tab track, category tags, unselected sub-filter chips (hover deepens to `tint-2`), the expanded row and its detail panel, empty states and in-article call-to-action panels.
- **Ink** (`ink`): all primary text, the "on" level bars, the wordmark tile.
- **Muted Moss** (`muted`): lede, counts, dates, section names in rows, column heads, notes, footer links, placeholder text. 5.1:1 or better on every light surface it sits on.
- **Hairlines** (`line`, `line-2`): `line` separates rows, the header from the page and the footer rule; `line-2` is the border of interactive things (chips, select, inputs, ghost buttons) and the heavier rule above each section group.
- **Level Off** (`lvl-off`): the unlit bars of the difficulty level.

### Promo band
- **Band** (`band`, `on-band`, `band-muted`, `band-btn`, `on-band-btn`): the one inverted block. Studio Black with white heading, grey-sage body and a soft-sage button in light theme; in dark it flips to a pale sage band with near-black text and a near-black button.

### Section markers
- **Income** (`section-income`, sage), **Expenses** (`section-expenses`, ink), **Fun for Less** (`section-fun`, ochre), **Government money** (`section-gov`, slate blue). Each has a `-dark` partner. These live in the page script's section list and are painted at runtime; they appear only as small dots.

### Named Rules
**The Clay Is Disclosure Rule.** Clay appears only where a referral is marked: the Referral link badge and the Referral disclosure box. Never for warnings, errors, prices, hovers or decoration. Its rarity is what makes a referral visible at a glance.

**The Black Acts Rule.** The filled primary fill (Studio Black in light, Pale Sage in dark) means "do this" or "this is chosen". Sage never becomes the resting fill of a primary action in light theme; it is the working colour, not the action colour.

**The Dot-Sized Section Rule.** Section colours appear only as 8 to 9px dots beside a section name, in chips, rows and group headings. They never fill a chip, tint a row or colour text.

## Typography

**Display Font:** Hanken Grotesk (with Helvetica Neue, Arial, system-ui, sans-serif)
**Body Font:** Hanken Grotesk (same stack)

**Character:** One variable grotesque does everything. At weight 300 and tight negative tracking it reads airy and composed, like a studio's welcome line; at 500 to 600 it becomes a precise, legible instrument for chips, rows and buttons. The font is embedded inline as a WOFF2 data URI with `font-display: swap`, so the page has no font request.

### Hierarchy
- **Display** (300, clamp(46px, 8.6vw, 92px), line-height 0.96, -0.035em): the site title in the hero only. Balanced wrapping.
- **Headline** (300, clamp(34px, 5vw, 52px), 1.05, -0.03em): view titles such as "The Hustle Files" and the privacy page; article titles use the same voice slightly larger (up to 56px).
- **Title** (400, clamp(24px, 2.8vw, 30px), 1.15, -0.02em): join-panel and promo-band headings; the empty-files message at 28px.
- **Subhead** (500, 19px, 1.2, -0.015em): section group headings in the list. File-card titles (22px) and policy subheads (21px) use the same weight.
- **Item** (600, 16.5px, 1.35, -0.005em): the entry name in each list row. The wordmark is the same voice at 17px.
- **Lede** (400, clamp(17px, 2.1vw, 20px), 1.5): the hero sentence with the live entry count, muted, max 52ch.
- **Body** (400, 16px, 1.6): detail text in expanded entries (max 76ch), policy (70ch), article body at 18px / 1.75 (68ch).
- **Meta** (400, 14px, tabular numerals): counts, "Last checked" dates, section names in rows, notes, footer.
- **Button** (600, 15px): buttons and view tabs; 14px in the header.
- **Chip** (500, 15px): section chips; sub-filter chips at 14px; counts inside chips at 13px muted.
- **Label** (600, 13px, 1.3): field labels inside an expanded entry, in sage; column heads at 12px muted. Sentence case, never uppercase.
- **Badge** (500, 13px): category tags; the referral badge is 12.5px at 600.

### Named Rules
**The Light Introduces, Medium Operates Rule.** Weight 300 is only for display and headline sizes (34px and up). Anything you read in passing or act on is 400 to 600. A light weight below 34px is a bug.

**The One Family Rule.** Hanken Grotesk is the only face. No second display face, no mono, no icon font.

## Layout

A single centred column, max 1120px wide, with at least 20px side gutters (more where the device has safe-area insets). The header is sticky, 64px tall, a light sage band (`head`) with a sage hairline beneath it: wordmark left, a ghost "Get the free tracker" pill and a ghost icon pill for the theme on the right.

The Index view stacks: hero (56px top padding), view tabs (32px below the lede), search (max 680px, 28px below), section chips (18px below), sub-filters when a section is chosen (16px below), then a tools line (count left, sort and "Clear all" right, 28px above the list). The list is one bordered container. On desktop each row is a six-column grid (name, section 150px, category 210px, difficulty 104px, referral 116px, chevron 20px; 16px gaps) with a column-head row above. When the view is unfiltered and in sheet order, rows are grouped under section headings with counts.

Below 760px the list reflows: column heads disappear, each row becomes the name with the chevron on the right and a wrapping meta line beneath (category, level, referral badge; section name hidden when grouped). Hero padding tightens to 36px, row padding to 16px 18px, panel padding to 24px, the promo gap to 56px. Below 860px the join panel stacks its two columns. On coarse pointers buttons, sub-filter chips, the sort select and text-link actions grow to at least 44px tall and the icon button to 44px square; section chips stay at 42px.

Vertical rhythm is loose between blocks (56 to 72px) and tight inside them (6 to 18px). Text measures stay capped: 52ch lede, 76ch detail, 68 to 70ch long-form, 80ch notes.

## Elevation & Depth

The system is flat. Depth is drawn with 1px hairlines and three tonal steps: ground (`bg`), surface (`surface`), tint (`tint`). An expanded entry sinks into the tint step; its category tag lifts back to surface so it stays readable. In dark theme the same steps run from near-black to deep green-grey.

### Shadow Vocabulary
- **Tab lift** (`box-shadow: 0 1px 2px rgba(17,20,18,.08), 0 2px 8px rgba(17,20,18,.05)`): only under the active view tab, so it reads as a raised key in its track.
- **Focus halo** (`box-shadow: 0 0 0 4px var(--sel)`): around the search field and email field on focus, paired with a sage border.

### Named Rules
**The Hairline-First Rule.** Separation is a 1px line or a tonal step. Cards, the list, panels and the promo band carry no shadow; the tab lift is the only resting shadow in the system.

## Shapes

Soft, consistent rounding with a clear split between controls and containers. Every control is a full pill (999px): buttons, chips, view tabs and their track, the search field, the sort select, the email field, category tags and the referral badge. Containers use 16px (the list, file cards, empty and call-to-action panels); the two large composed blocks (join panel, promo band) use 20px; notices nested inside them (the referral disclosure, the unlocked-tracker box) use 12px. Section markers are circles (8 to 9px). Focus outlines are 2px sage, offset 3px; they follow the pill on controls, round to 8px on bare text links, and sit inset with square corners on list rows. The wordmark is a dark rounded-square tile holding a pale sage leaf.

**The Pill-For-Controls Rule.** If it can be pressed or typed into, it is a pill. If it holds content, it is a 16px or 20px rounded rectangle.

## Components

### Header
- **Character:** a quiet, sticky bar that never takes attention from the list.
- **Style:** ground fill, 1px `line` bottom border, 64px tall. Wordmark at 600 17px with the leaf tile. Right side: a ghost pill (40px tall, 14px text, label shortens to "Free tracker" on phones) and a 40px ghost icon pill that swaps moon and sun.

### Buttons
- **Shape:** full pill (999px), 44px minimum height, 0 20px padding, 600 15px, 8px icon gap.
- **Primary:** Studio Black fill and border, white text (Pale Sage with near-black text in dark). Used for "Sign up with ..." links in entries, "Subscribe and get the tracker", "Download the tracker".
- **Hover / Focus / Active:** hover turns deep sage with white text (bone with near-black in dark); focus is the 2px sage outline; press scales to 0.98. Transitions 200ms on the system ease.
- **Ghost:** transparent with a `line-2` hairline and ink text; hover fills `tint` and the border turns sage. Used beside a primary ("Share your idea", a second offer link) and in the header.
- **Text link action:** sage, 600 14px, underlined ("Clear all", "Read the article"); hover turns ink.

### Segmented view tabs
- **Style:** a `tint` pill track with 4px padding holding two 40px pill tabs ("The Index", "The Hustle Files"), 600 15px muted text.
- **State:** the current tab is a white surface pill with ink text and the tab lift shadow. Hover on the other tab darkens its text to ink.

### Search
- **Style:** a 58px white pill, `line-2` border, 17px text, a 20px muted magnifier inset 20px from the left, max 680px.
- **Focus:** border turns sage and the 4px selection-mist halo appears; no outline.

### Chips
- **Section chips:** 42px white pills with a `line-2` border, 500 15px ink text, an 8px section dot before the label and a muted 13px count after it. Hover turns the border sage. Selected: Studio Black fill and border with white text; the count dims to 70% opacity.
- **Sub-filter chips:** 36px borderless pills on `tint`, 14px ink text, 6px gaps; hover deepens to `tint-2`; selected fills Working Sage with white text (near-black on pale sage in dark). Category chips come first; for Income a second line adds a 12px 600 "Difficulty" label and Easy / Medium / Hard chips.

### Sort select
- **Style:** a 36px white pill with a `line-2` border, 500 14px text and a 16px chevron drawn 12px from the right edge; hover turns the border sage. Sits right of the count with "Clear all" beside it when any filter is active.

### List table
- **Container:** one white surface with a 1px `line` border and 16px radius, clipped. Desktop shows a column-head row (12px 600 muted: Idea, Section, Category, Difficulty, Referral link).
- **Group headings:** a 9px section dot and the section name in Subhead, count right-aligned in muted meta; the rule above a group is the heavier `line-2`.
- **Rows:** a full-width button with the entry name in Item weight, the section dot and name in muted meta, a category tag (13px pill on `tint`), the difficulty level, the referral badge where it applies, and a muted chevron. Hover fills the ground colour (150ms). Rows separate with `line` hairlines.
- **Expanded:** the head and detail fill `tint`; the chevron rotates 180 degrees and turns ink; the category tag lifts to white. The detail stacks fields 18px apart: a sage 13px label ("What it is", "My experience and tips", "Who may qualify and how to claim") over body text, inline links in ink with a soft-sage underline, the referral disclosure if any, then a foot line of buttons and a muted "Last checked" date.
- **Empty:** centred muted text with a 500 22px ink line above it.

### Difficulty level (signature)
- **Style:** three 4px-wide bars with 1px corners, 2px apart, rising 6px, 10px and 14px, followed by the word (500 13px ink). Easy lights one bar, Medium two, Hard three; lit bars are ink, unlit bars `lvl-off`. The bars are decorative; the word carries the meaning.

### Referral badge and disclosure
- **Badge:** "Referral link" in 600 12.5px clay on a clay-tint pill with a clay-line hairline, 3px 10px padding. Shown in the row for every referral entry, before it is opened.
- **Disclosure:** inside the expanded entry, a full clay-line bordered box on clay-tint, 12px radius, 12px 16px padding, with a clay "Referral disclosure" label over ink body text. Referral link buttons carry `nofollow sponsored`.

### Join panel
- **Style:** a two-column panel (1.35fr / 1fr) with a 1px `line` border and 20px radius. Left column on white: Title heading, muted intro, the email field and primary button, fine print at 13px. Right column on the ground colour behind a 1px `line` divider: "Got an idea?" with a ghost button. Stacks below 860px with the divider moving to the top.
- **Field:** a 50px pill on the ground colour with a `line-2` border, 600 14px label above; focus turns the border sage with the 4px halo. After subscribing, an unlock box (tint fill, `line-2` border, 12px radius) offers the download.

### Promo band
- **Style:** the one inverted block: band fill, 20px radius, 36px padding (24px on phones), 72px above it. Title heading in `on-band`, body in `band-muted`, and a pill button in `band-btn`; on hover the button flips to `on-band` fill with band-coloured text.

### Notes
- **Style:** a muted 14px / 1.6 stack, 10px between paragraphs, max 80ch, under a 600 15px ink heading "Disclosures and disclaimers". No box, no fill.

### Footer
- **Style:** a 1px `line` rule, then muted 500 14px links (Privacy policy, Disclosures) with the site name pushed right (full-width beneath on phones). Hover turns ink and underlines.

### Motion
- **Easing:** one curve for everything, `cubic-bezier(.16,1,.3,1)`.
- **State transitions:** 200ms for colour, border, background and press scale; 150ms for row hover; 300ms for the chevron rotation.
- **Expand:** the only authored motion. A detail panel slides open (height, padding and opacity) over 320ms and closes over 240ms on the page easing, reversing smoothly from wherever it is if tapped again; instant under reduced motion.
- **Reduced motion:** all transitions and animations are switched off, and scroll-to-join jumps instead of smooth-scrolling.

## Do's and Don'ts

### Do:
- **Do** keep clay (`clay`, `clay-tint`, `clay-line`) for referral marking only: the Referral link badge in a row and the Referral disclosure box in an expanded entry.
- **Do** use the primary fill (Studio Black in light, Pale Sage in dark) for the main action in a view, with a ghost pill beside it for the secondary action.
- **Do** draw difficulty with the three rising level bars plus the word.
- **Do** separate with 1px hairlines (`line`, `line-2`) and the ground, surface and tint steps.
- **Do** make every pressable or typeable control a pill, at least 44px tall on touch screens.
- **Do** give every new colour a `-dark` partner and check both themes before shipping.
- **Do** set display and headline text in Hanken Grotesk 300 with negative tracking, and everything operable at 500 to 600.
- **Do** keep the row expand as the only entrance animation, on the system ease, and honour reduced motion.

### Don't:
- **Don't** use clay for warnings, errors, prices, hovers or decoration.
- **Don't** make sage the resting fill of a primary action in light theme; black is the action colour.
- **Don't** use coloured side stripes on cards, rows, notices or callouts; a notice is a full hairline box on a tint, like the Referral disclosure.
- **Don't** add eyebrows or kickers (small uppercase tracked labels above headings); headings stand alone and all labels are sentence case.
- **Don't** use traffic-light (green, amber, red) pills for difficulty or status.
- **Don't** add badges beyond the category tag and the Referral link badge; the busy, badge-heavy deal-site look is the anti-reference.
- **Don't** fill chips, tint rows or colour text with section colours; they stay as dots.
- **Don't** introduce hues beyond ink, sage, referral clay and the four section colours; the old purple look does not return.
- **Don't** add shadows to cards, the list, panels or the promo band.
- **Don't** use a second typeface, or weight 300 below 34px.

## Revision: logo banner, sticky finder, sharing (Dec 2026)

- **Logo banner** replaces the sticky header and the light display title. A non-sticky full-width `head` sage band holds the tracker and theme pills top-right, the owner's script logo centred (h1, width min(500px, 84vw), with visually hidden text "The Kiwi Hustler"), then the lede centred in `head-muted` (#46524a / #b4beb2). The logo is two CSS mask layers taken from the owner's artwork: the script is painted `ink` and the sprig is painted `leaf` (#8fa084 light, #a9c2a2 dark), so it recolours with the theme. Never redraw or retype the logo.
- **Finder (sticky):** the search field and section chips stick to the top of the Index view (`bg` ground, hairline and soft drop shadow once stuck). On phones the search is 50px tall and the chips sit on one horizontally scrolling row that fades out at the right edge. Changing a filter while stuck scrolls the results back to just under the finder.
- **Soon tag:** while `ARTICLES` is empty, The Hustle Files tab carries a small "Soon" pill. It disappears automatically once an article exists.
- **Shareable entries:** each entry has a stable link, `#idea-<slug>`, made from its name (up to 60 characters, cut at a word). Opening one switches to the Index, clears filters, expands and focuses the entry, and briefly flashes it in `sel`. A ghost **Share** button with a link icon in each entry's footer uses the phone's share sheet on touch devices, and otherwise copies the link and shows "Link copied" for 2.2s. Entries have `scroll-margin-top: 150px` so the finder never covers them.
- **Slimmer banner:** logo width min(380px, 84vw) on desktop and min(290px, 76vw) on phones. From 1000px wide, the tracker and theme pills float in the band's top-right corner; narrower screens keep them on their own 58–60px row above the logo. The lede is 16–18px with a 10–12px gap above it.
- **Social preview:** `og-image.png` (1200×630) is the owner's logo, original colours, centred on `head` sage #d9e5d3. It is referenced by og:image and twitter:image (`summary_large_image`) and must be uploaded next to index.html. Live at https://kiwihustler.com/og-image.png; canonical and og:url are https://kiwihustler.com/.

## Revision: section landing (Dec 2026)

- **Landing first:** the Index opens on the search field and four section tiles in a 2×2 grid (one column on phones), with no list. Each tile is a link (`#income`, `#expenses`, `#fun-for-less`, `#government-money`) showing a dot, the section name at 24–30px weight 400, "N ideas" plus an arrow, and the first three categories followed by "and N more". It is a white surface with a hairline border; on hover the border turns sage, the tile lifts 2px and the arrow nudges right.
- **Section view:** the finder chips become [All sections (grid icon)] plus the four sections. The subcategory chips and the list fade and drop in (`pop`, 0.4s) whenever the section changes. On phones the selected chip scrolls into view and the repeated section label on each row is hidden. The browser's Back button returns to the previous section, then to the landing.
- **Search from the landing** shows results across all sections, grouped by section. "All sections" keeps the search; the logo and The Index tab reset to the landing.
- **Capitalisation:** sentence case for headings, section names ("Fun for less") and idea titles. Brand and official names keep their own capitals (PriceSpy, ClassPass, DataAnnotation, AliExpress, Working for Families). "Brand – description" uses an en dash.
- **All option (added later):** a full-width "All" tile sits last on the landing, below the four sections (sage grid icon, "149 ideas", "Every idea from all four sections in one list") and links to `#all`. That view shows every idea grouped under section headings. In the finder, "All" is the first chip and replaces "All sections". Returning to the landing is now done with the logo, The Index tab or Back.


## Revision: mortgage calculator (Dec 2026)

- **Page:** `/mortgage-calculator/` shares `site.css` and keeps its own layout styles in the page. It uses the same banner, view tabs, panels (20px), pills, tiles and hairlines as the rest of the site.
- **Chart:** the plan with extra repayments is a 3px `sage` line over a 10% sage fill. The usual repayments are a 2px `lvl-off` line. Both are named in the key above the chart and repeated in the year-by-year table.
- **Privacy:** nothing typed into the calculator is saved or sent. Figures go into a link only when the visitor presses "Copy a link with my figures".
- **Phones:** a `band`-coloured bar at the bottom shows the answer whenever the result panel is off screen.
