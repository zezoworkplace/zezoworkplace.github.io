# DESIGN.md: zezoworkplace.github.io

How these pages look, written down so any person or AI agent keeps them consistent.
It describes the site as it is (December 2026). It changes no page.

Section outline after [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
(MIT, © 2026 VoltAgent). Nothing else was taken from it, and no other brand's look is copied here.

## 0. Rules that come first

- **Never change page wording.** The text on `index.html` and `privacy.html` is what Google's OAuth
  review checks. `tests/site_check.py` fails if required phrases go missing.
- **Plain HTML on Basecoat.** No second CSS framework, no React kit, no JavaScript, no build step.
- **Both pages share one `<style>` block.** If you change it on one page, copy it to the other.
- **Do not look like another company.** No borrowed brand colours, logos or paid fonts.

## 1. Look and feel

Quiet, official, text-first. One white card on a light grey page, black text, no images, no
gradients, no motion. The page should read like a clear notice, not like a product launch.

## 2. Colours

All colours come from Basecoat 1.1.0 variables (`basecoat.cdn.min.css`, light theme). Never hard-code a colour.

| Variable | Value | Used for |
|---|---|---|
| `--muted` | `oklch(0.97 0 0)` light grey | Page background, `code` background |
| `--card` | `oklch(1 0 0)` white | The main card |
| `--foreground` | `oklch(0.145 0 0)` near black | Body text, footer text, focus ring |
| `--muted-foreground` | `oklch(0.556 0 0)` mid grey | `.lead` and `.small` text on the white card only |
| `--primary` / `--primary-foreground` | near black / near white | Step number circles |
| `--border` | `oklch(0.922 0 0)` | Card edge, line joining the steps |

Contrast: keep grey text (`--muted-foreground`) on white only. On the grey page background it is
too faint, which is why the footer uses `--foreground`. Dark mode is not used.

## 3. Type

- Font: the reader's system font (`system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif`).
  No web font is loaded. Code uses Basecoat's `--font-mono`.
- Sizes:

| Element | Size | Weight | Line height |
|---|---|---|---|
| `h1` | `clamp(30px, 4vw, 42px)` | 800 | 1.2 |
| `h2` | 21px | 650 | 1.3 |
| `p`, list items | 16px | 400 | 1.6 |
| `.lead` | 19px | 400 | 1.6 |
| `.small` | 14px | 400 | 1.6 |
| footer | 13px | 400 | page default |

- Headings use a small negative letter spacing (`-.02em` on `h1`, `-.01em` on `h2`). Never on Arabic text.

## 4. Components

Only Basecoat components, written as Basecoat's plain HTML:

- **Nav:** two `a.btn` with `data-variant="ghost"`; the current page carries `aria-current="page"`.
- **Card:** one `article.card` holding one `section` (padding `clamp(24px, 5vw, 52px)`).
- **Badge:** `span.badge data-variant="outline"` above the `h1` (page type, or effective date).
- **Alert:** `div.alert role="note"` for the "Not a public service" notice.
- **Steps:** `ol.steps`, numbered circles drawn in CSS with a thin line between them.
- **Links in text:** underlined, offset 3px.
- **Focus:** 2px outline in `--foreground`, offset 3px. Basecoat's grey ring was too faint (WCAG 1.4.11).

## 5. Layout

- One column, max width 840px (`--page`), side padding 22px.
- Order on every page: header nav, the card, footer line.
- Use logical properties only (`margin-inline`, `padding-block`, `inset-inline-start`), never
  `left`/`right`, so the same CSS works right to left.

## 6. Depth

Flat. Only the card styling Basecoat gives `.card`. No extra shadows or layers.

## 7. Do and don't

| Do | Don't |
|---|---|
| Reuse the shared `<style>` block | Add a second stylesheet or framework |
| Keep one card per page | Add hero images, icons or illustrations |
| Add any new page to `sitemap.xml` and `PAGES` in `tests/site_check.py` | Rewrite or "improve" OAuth wording |
| Check focus rings and phone width after any change | Hard-code colours or copy a brand's look |

## 8. Phone and screen sizes

No breakpoints. `clamp()` scales the heading and card padding. The nav wraps. The site check fails
on sideways scrolling at phone width. Nav links are Basecoat buttons, so their tap size comes from Basecoat.

## 9. Arabic and right-to-left (for any future Arabic page)

No Arabic page exists yet. If one is added:

- Set `<html lang="ar" dir="rtl">`. The layout already mirrors because it uses logical properties.
- Font: IBM Plex Sans Arabic or Noto Sans Arabic (SIL OFL 1.1). Both were checked in azad-brain
  research `2026-11-26-licensed-arabic-web-fonts-checked-for-official-pages`.
- Arabic body text at least 16px, line height 1.6 to 1.8, never justified, no letter spacing.
- Latin words, URLs and code inside Arabic text: wrap in `<span dir="ltr">` or `<bdi>`.
- Review with the `better-layout` skill from [jakubkrehel/skills](https://github.com/jakubkrehel/skills)
  (MIT, © 2026 Jakub Krehel) before merging.

## 10. Prompt for an AI agent

> Read DESIGN.md first. Keep the page plain HTML on Basecoat 1.1.0 with the shared `<style>` block.
> Do not change any wording. Use only Basecoat colour variables and logical CSS properties.
> Keep one white card on the grey page. Run `python tests/site_check.py` before opening a PR.
