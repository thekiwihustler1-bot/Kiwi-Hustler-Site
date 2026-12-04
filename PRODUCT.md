# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Everyday adults in New Zealand who want to earn a bit extra, cut their costs, have fun for less, or claim government money they may be missing. Most arrive on a phone, often from a social link, and browse in short sessions.

## Product Purpose
The Kiwi Hustler is a free, searchable index of ways to earn more, spend less and claim what you're owed in New Zealand, plus "The Hustle Files" (guides and experiments, not yet published). Success means visitors find ideas that are genuinely useful to them. Newsletter signups (with a free income tracker) and referral clicks follow from that; they are not the primary goal.

## Positioning
A single person's curated, dated and personally annotated list ("My experience and tips", "Last checked" dates) specific to New Zealand, with referral links openly marked and disclosed.

## Operating Context
- Index entries live in the page's `DATA` array: section (Income, Expenses, Fun for Less, Government money), name, category, difficulty (Income only), description, personal tips, eligibility/how to claim, link(s), referral flag + disclosure, last-checked date.
- Visitors search, filter by section, category and difficulty, sort, and expand an entry to read details and follow its link.
- Newsletter via Mailchimp (opens in a new tab); idea form via Tally; tracker file on Google Drive, unlocked locally after subscribing.
- Hash routes: `#index`, `#hustle-files`, `#file-<slug>`, `#privacy`, `#join`, `#disclosures`.

## Capabilities and Constraints
- Single static `index.html`; no build step, no framework.
- No cookies or analytics (stated in the privacy policy); only localStorage for theme and subscribed state.
- Referral links must stay visibly marked and carry `nofollow sponsored`.

## Brand Commitments
- Name: The Kiwi Hustler.
- Wording and entries stay as the owner wrote them (copy, index entries, disclosures, privacy policy), except for changes the owner asks for. Owner-approved edits so far: the affiliate disclaimer now refers to the "Referral link" badge, and headings and idea titles use sentence case (brand and official programme names keep their own capitals).
- Colours pinned by the owner: black and sage green; other colours only where needed for referral marking or section/category distinction.
- Professional, sharp, clean.
- Standing preference: the familiar, standard look done very well rather than a themed concept. Craft and calm bar: a soothing pilates/yoga studio website (airy, unhurried, quiet confidence).

## Evidence on Hand
- 60+ real index entries with dates and personal notes (in `index.html`).
- No articles published yet; no testimonials, logos, or audience numbers. None may be invented.

## Product Principles
1. The index is the product: finding a useful idea fast beats everything else.
2. Honesty is visible: referral links, disclaimers and check dates are never hidden or softened.
3. Kiwi-specific and personal, not a generic money blog.
4. Phone first: every control works one-handed on a small screen.
