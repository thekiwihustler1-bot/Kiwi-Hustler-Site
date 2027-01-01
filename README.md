# The Kiwi Hustler

The website at https://kiwihustler.com/: a Kiwi guide to side hustles, everyday savings, cheaper fun and government money.

## What's here

- `public/index.html` is the home page and index. The index entries are in the `DATA` list inside it; Hustle Files posts are listed in its `ARTICLES` list. To mark a new entry with a "New" badge, give it `nw` set to the date it goes live (`YYYY-MM-DD`). The badge disappears by itself 30 days later (`NEW_DAYS`).
- `public/site.css` holds the styles shared by every page.
- `public/hustle-files/<slug>/index.html` is one page per Hustle Files post, so Google can find each post. For a new post, copy `hello-world`, add it to `ARTICLES` (with `href`), `sitemap.xml` and `feed.xml`.
- `public/mortgage-calculator/index.html` is the mortgage payoff calculator. Everything runs in the visitor's browser. The table of bank limits on extra repayments has a "Last checked" date to keep current.
- `public/back-to-work-calculator/index.html` is the "Is going back to work worth it?" calculator. The "Back to work" tab under Income opens it. Everything runs in the visitor's browser. All the tax, childcare and Working for Families rates are in the `R` list at the top of its script. Update them, the notes on the page and the "Last checked" date each April, plus the `until` date in `R`. If they get out of date, the page shows a warning.
- `public/sitemap.xml`, `public/robots.txt` and `public/feed.xml` help search engines and feed readers find the site.
- `public/og-image.png` is the picture shown when the link is shared on Facebook and other apps.
- `netlify.toml` tells Netlify to publish the `public` folder.
- `PRODUCT.md`, `DESIGN.md` and `.impeccable/` record who the site is for and how it is designed, for the Impeccable design skill. They are not part of the website.

## Making changes with Claude

Start a Claude Code session with this repository and the Skills repository selected, so the Impeccable design skill is available.
