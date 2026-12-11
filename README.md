# Socionova Technologies WordPress Theme

**Socionova Technologies**: World-Class Digital Solutions. A WordPress theme with a full-screen WebGL gallery front page, built for search (SEO), generative engines (GEO) and answer engines (AEO).

Version 2.1.0 · WordPress 6.0+ · PHP 7.4+ · Node 18+ (build only) · GPL-2.0-or-later

---

## Contents

1. [What you get](#what-you-get)
2. [Install](#install)
3. [Pages created on activation](#pages-created-on-activation)
4. [How the front page works](#how-the-front-page-works)
5. [SEO, GEO and AEO features](#seo-geo-and-aeo-features)
6. [Performance and mobile](#performance-and-mobile)
7. [Editing content](#editing-content)
8. [Repository layout](#repository-layout)
9. [Build, test and release](#build-test-and-release)
10. [Contact details and social links](#contact-details-and-social-links)
11. [Troubleshooting](#troubleshooting)
12. [Before you launch](#before-you-launch)
13. [Licence](#licence)

---

## What you get

- **Front page**: a full-screen WebGL gallery of ten sections on a curved "smile" band, with a glass-rim edge and red, green and blue edge lights that drift around the screen. The giant title scrambles while you scroll, then settles on the centre card's name.
- **Main heading**: *Socionova Technologies*, with *World-Class Digital Solutions* beneath it.
- **73 inner pages** in the same mono type, over a lightweight edge-light background.
- **74 pages in total**: services, AI agents, industries, locations, guides, blog, pricing, testimonials, FAQ, insights, sitemap and contact. Each has its own clean URL.
- **Built-in SEO files**: `/sitemap.xml`, `/llms.txt` and a `/robots.txt` that allows search and AI crawlers.
- **Dashboards and high-end CRM** service page, plus social links (Instagram, Facebook, Reddit, Google, X) with logos.

## Install

1. Download `socionova-technologies-theme.zip` (from the repository's Releases page, or build it yourself; see [Build, test and release](#build-test-and-release)).
2. In WordPress: **Appearance → Themes → Add New → Upload Theme**, choose the zip, **Install Now**, then **Activate**.
   When updating, choose **Replace current with uploaded**.
3. Activation creates all pages, sets the home page as the front page and sets permalinks to `/%postname%/`.
4. **Settings → Reading**: make sure *Discourage search engines* is off.
5. Open `/sitemap.xml`, `/llms.txt` and `/robots.txt` to confirm they load. If a physical copy of `robots.txt` or `sitemap.xml` exists in your site root, delete it so the theme can serve its own.
6. Submit `/sitemap.xml` in Google Search Console and Bing Webmaster Tools.
7. Clear any caching plugin or CDN cache.

## Pages created on activation

| Section | Pages |
| --- | --- |
| Home | Gallery front page (About opens the home text) |
| Services | Websites and growth (from $900), AI automation (from $1,800), AI voice and chat agents (from $2,500), Dashboards and high-end CRM (custom quote) |
| AI agents | Front desk, review response, lead qualification, customer support, voice, workflow |
| Industries | Real estate, hospitality and hotels, car dealerships, furniture and retail, brand building, startups, export and trade, manufacturing, travel and tourism, mobile and spare parts retail |
| Locations | India, USA, UK, UAE, Canada, Australia, Singapore, Germany |
| Guides | 24 long-tail how-to guides for 2027 |
| Blog | 6 articles |
| Company | About, Process, Pricing, Testimonials, FAQ, Ask AI, 2027 search insights, Sitemap, Contact |

Existing pages with the same URL are kept. Pages created by the theme are refreshed whenever the theme version changes.

## How the front page works

- **Move**: scroll the wheel, drag or swipe, or use the arrow keys. There is no idle drift; motion follows your input with eased inertia, and a quick swipe keeps gliding briefly.
- **Open a card**: click or tap it for a detail view with a button to the matching page.
- **List/Grid**: re-arranges the strip into a grid.
- **Palette** (desktop): switches the background tint. **SFX** toggles small sound blips.
- **About**: opens the home page text and a list of all main pages.
- **Spinning cross**: click it to jump several cards ahead.
- Every card is also a normal link in the page source, so crawlers and keyboard users can reach all sections.
- If WebGL is unavailable, the front page falls back to a plain, readable layout.

## SEO, GEO and AEO features

- Per-page title, meta description, Open Graph tags, and canonical URL (from WordPress).
- JSON-LD schema: Organization (with `sameAs` social links), WebSite, Service, Article, FAQPage and BreadcrumbList.
- Answer-first opening paragraph and a visible Q and A block on key pages.
- Internal linking: every page links to related services, industries, agents, locations and guides.
- `/llms.txt` lists every page with a short description; `robots.txt` allows GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Bingbot, Applebot, Meta and others.
- An **Ask AI** page with one-click prompts for ChatGPT, Claude, Perplexity, Copilot, Google AI Mode, Grok and Gemini.

No tool can guarantee rankings or AI citations. Check keyword competition in Search Console, Ahrefs or Semrush before investing in a topic.

## Performance and mobile

- Inner pages use raw WebGL for the background (no libraries); three.js r128 loads only on the front page, deferred, and is bundled (no CDN).
- Fonts (JetBrains Mono) are bundled and the main weight is preloaded.
- Card images load in stages; phones get smaller images. The video loads about a second after the gallery starts and is skipped on data-saver or reduced-motion settings.
- The gallery renders at about 30 fps when idle, pauses while a panel is open or the tab is hidden, uses fewer samples on phones and lowers its own resolution if it detects slow frames.
- Unused WordPress block styles and head clutter are removed; long pages draw sections as you scroll to them.
- Touch: 44px tap targets, safe-area support for notched phones, pull-to-refresh disabled on the gallery.

## Editing content

All page content is in `src/content/content.json`. Each item has:

| Field | Meaning |
| --- | --- |
| `path` | URL path, e.g. `/services/ai-automation/` |
| `title`, `desc` | search title and meta description |
| `name`, `h1`, `sub` | admin title, page heading and subheading (`\|` splits lines) |
| `content` | page HTML (use `{{home}}` at the start of internal links) |
| `ld` | JSON-LD schema (use `{{home}}` for the site URL) |

After editing: run `npm run ci`, raise `Version` in `src/theme/style.css` and `SOCIO_VER` in `src/theme/functions.php`, build, and upload the new zip. You can also edit a page in the WordPress editor; the theme will overwrite theme-created pages on the next version change, so keep long-term edits in `content.json`.

The ten gallery cards are defined in `socio_cards()` in `src/theme/functions.php`.

## Repository layout

```
src/theme/            PHP templates, style.css (theme header), assets/js/hub.js, assets/js/rim.js
src/content/          content.json (all 74 pages)
scripts/check.js      quality gate (syntax, theme header, content, internal links)
tests/smoke.js        jsdom smoke test of the front-page gallery
build.js              builds dist/socionova-technologies-theme.zip
.github/workflows/    build.yml (CI and releases), deploy.yml (optional SSH deploy)
DEPLOY.md             release and deployment guide
```

## Build, test and release

```bash
nvm use            # Node 20
npm ci
npm run ci         # checks + smoke test + build
```

Output: `dist/socionova-technologies-theme.zip`.

- Push to `main`: CI builds and stores the zip.
- Tag `v2.1.0` and push the tag: a GitHub Release is created with the zip.
- Optional SSH deploy: see [DEPLOY.md](DEPLOY.md).

## Contact details and social links

- Phone and WhatsApp: **+91 94596 97172**
- Email: socionovaaa@gmail.com
- Social links are in the footer and in the schema: Instagram `socionovatechnologies`, Facebook, Reddit, Google and X `@socionovatech`.

To change them, edit `src/content/content.json` (contact page and schema) and `src/theme/footer.php` and `src/theme/front-page.php` (icon links), then rebuild.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Pages show a 404 | Settings → Permalinks → Save once. Your server needs pretty permalinks (mod_rewrite or nginx `try_files`). |
| `/sitemap.xml` or `/robots.txt` shows an old file | Delete the physical file from the site root. |
| Old design after update | Clear your caching plugin or CDN; hard-refresh the browser. |
| Cards look like dark panels | The card images could not load (blocked or slow). The theme falls back to generated panels; check `socio_cards()` image URLs. |
| Spinning cross missing | Its video URL is blocked or you have data-saver or reduced motion on. It is optional. |
| Front page is plain text | WebGL is unavailable in the browser; the fallback layout is intentional. |
| Gallery stutters on a phone | Close other tabs; the theme lowers its resolution automatically. Tell us the device and browser so we can tune it. |

## Before you launch

- **Testimonials** in `content.json` are drafts. Get each client's approval or replace them with their own words.
- **Third-party assets**: the gallery card art and the spinning-cross video load from the URLs in `functions.php`. Confirm you have the rights to use them, or replace them with your own.
- **Prices** on the pricing and service pages are taken from the old site; confirm they are current.
- Test on a real phone and in WordPress before pointing the live domain at it.

## Licence

GPL-2.0-or-later. See `LICENSE`.
