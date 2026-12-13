# zezoworkplace.github.io
AUREUS Secure Backup — OAuth information pages

## Site check

`.github/workflows/site-check.yml` opens each page in a headless browser and fails if a page
has an error, a broken link, sideways scrolling on a phone, or is missing the text Google's
OAuth review relies on. It runs on every change and every Monday against the live site.
You can also start it from the Actions tab ("Site check" → "Run workflow").

Run it yourself: `pip install playwright && python -m playwright install chromium && python tests/site_check.py`

Based on the webapp-testing skill from [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0, © Anthropic, PBC).

## Search engine basics

`robots.txt` and `sitemap.xml` tell search engines (and Google Search Console) which pages exist.
Each page also has link-preview tags (`og:` and `twitter:`). Checklist taken from the SEO skills in
[kostja94/marketing-skills](https://github.com/kostja94/marketing-skills) (MIT, © 2025 kostja94).
If you add a page, add it to `sitemap.xml` and to `PAGES` in `tests/site_check.py`.

## Design

The rules for how pages look are in [DESIGN.md](DESIGN.md). Read it before changing any page.

Both pages are styled with [Basecoat](https://github.com/hunvreus/basecoat) (MIT, © 2025 Ronan Berder),
shadcn/ui-style components for plain HTML. It loads as one pinned CSS file from the jsDelivr CDN, with no build step
and no JavaScript. The `integrity` hash makes the browser refuse the file if it ever changes. To upgrade, change the
version in `index.html` and update the hash. The layout uses direction-aware CSS, so it also works right-to-left (`dir="rtl"`).

Interface review (December 2026) used the `better-interface` and `better-layout` skills from
[jakubkrehel/skills](https://github.com/jakubkrehel/skills) (MIT, © 2026 Jakub Krehel): darker focus rings,
readable footer contrast, body line height 1.6, the privacy page moved onto the same layout, and an RTL check.
