# AGENTS.md — rules for any coding agent working on this repo

These rules apply to every agent (Claude Code, Codex, Grok Bot, others). Read them fully before changing anything.

## Architecture

```
Visitor → Cloudflare (DNS only) → GitHub Pages ← auto-deployed from `main`
```

- Anything merged/pushed to `main` goes live on https://sundaybolt.com. Work on a branch and open a PR; never push untested changes to `main`.
- Lightweight static site: plain HTML, CSS and a little inline JS. **No build step, no bundlers, no unnecessary dependencies.**
- Layout:
  - `index.html` — English site (`/`)
  - `zh/index.html` — Simplified Chinese site (`/zh/`)
  - `styles.css` — shared styling for both languages (linked as `styles.css` from `/`, `../styles.css` from `/zh/`)
  - `CNAME` — custom domain for GitHub Pages
- Use relative paths so pages work from both `/` and `/zh/`.

## Must always be preserved

- `CNAME` containing exactly `sundaybolt.com`
- Cookiebot script (`data-cbid="9234b283-b9b3-4880-b4c3-abe3d1deaedc"`) and the consent-mode snippet that precedes it (on every page)
- GA4 (`G-B9940L9FXR`), loaded only after consent (`type="text/plain" data-cookieconsent="statistics"`)
- Pinterest verification tag `<meta name="p:domain_verify" ...>`
- Existing outbound links, including:
  - Gumroad: https://sundaybolt.gumroad.com/l/52-little-adventures
  - itch.io: https://sundaybolt.itch.io/52-little-adventures-printable-checklist
- The warm, hand-drawn SundayBolt look (colours, fonts, SVG sun, sticker, ticker, cards).

## Rule #1 — Bilingual: English + 简体中文 (mandatory)

- Every page, interactive element/content, and future product showcase MUST exist in both English (`/`) and Simplified Chinese (`/zh/`) and be kept in sync. **Never change only one language.** This includes JS content (e.g. the Spark Machine ideas array).
- Chinese copy must be natural, idiomatic mainland Simplified Chinese with the same warm, playful tone — not stiff machine translation. The brand name "SundayBolt" stays in Latin letters.
- The top navigation MUST keep a clear `EN / 中文` switcher, visible and tappable on mobile too (no hiding it in a hamburger; must fit at 390px width without overflow). The current language carries `aria-current="page"`.
- Every language version MUST carry `hreflang` alternate links for `en`, `zh-Hans` and `x-default` (all pointing to the absolute https://sundaybolt.com/ URLs; `x-default` → English). Any new page needs its own matching set.
- `<html lang>` is `en` on English pages and `zh-CN` on Chinese pages; each has its own localized `<title>` and `<meta name="description">`.
- Shared styling lives in `styles.css` so EN/ZH never drift. Keep section ids (`#top`, `#play`, `#little-things`, `#ideas-at-home`) identical across languages.

## Temporary: English homepage language switcher hidden

- Per Lincoln's request (English-first publicly), the `EN / 中文` switcher on the English homepage (`index.html`) is temporarily hidden inside an HTML comment. `/zh/` keeps its switcher, and `hreflang` links stay in `<head>`.
- Rule #1 bilingual parity remains in full effect: every content change must still be made in both `/` and `/zh/`.
- The switcher will be re-enabled once Lincoln says so: remove the comment markers around `<div class="lang">` in `index.html`. The `styles.css` rule `.navright:has(.lang) .pill` then hides the pill on narrow screens again automatically. Until then, the switcher requirement and checklist item below apply to `/zh/` and to the English page once re-enabled.

## Pre-merge checklist

- [ ] Bilingual parity: every content/JS change exists in both `/` and `/zh/`
- [ ] `EN / 中文` switcher present, correct current-language marking, works on mobile (390px, no overflow)
- [ ] `hreflang` en / zh-Hans / x-default present on every page
- [ ] `CNAME`, Cookiebot + consent snippet, GA4, Pinterest tag intact on every page
- [ ] Gumroad and itch.io links (and other outbound links) intact
- [ ] Relative paths resolve from both `/` and `/zh/`
- [ ] Layout checked on mobile and desktop; no new build tooling or heavy dependencies
