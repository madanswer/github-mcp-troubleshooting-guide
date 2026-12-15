# github-mcp-troubleshooting-guide
Quick fixes, JSON configs, and permission checklists for GitHub MCP Server.
# Question2Answer (Q2A) SEO & AdSense Optimized Base Theme

A modernized `qa-theme-base.php` drop-in replacement built for [Question2Answer](https://question2answer.org) communities.

This base theme extends Q2A's standard `qa_html_theme_base` class with built-in technical SEO metadata, JSON-LD structured data, and Cumulative Layout Shift (CLS)–safe Google AdSense placement helpers—without altering core Q2A database tables or AJAX handlers.

---

## Key Features Included

### 1. Technical SEO & Rich Results
* **Paginated Title Deduplication (`head_title`):** Automatically appends `(Page N)` on paginated listing views to eliminate duplicate `<title>` tags across archive pages.
* **Smart Meta Descriptions (`head_metas`):** Generates clean, entity-decoded fallback meta descriptions capped at 155 characters from category descriptions, question bodies, or top answers.
* **Utility Page Indexing Control:** Automatically applies `noindex, follow` to low-value utility templates (`search`, `login`, `register`, `forgot`, `reset`, `confirm`, `feedback`, `messages`, `favorites`, `updates`) while keeping Q&A pages indexable with rich snippet directives.
* **Open Graph & Twitter Cards:** Outputs dynamic `og:title`, `og:description`, `og:type` (`article` on question pages, `website` on hubs), `og:url`, and Twitter summary cards while stripping duplicate meta tags from plugins.
* **JSON-LD Schema (`head_structured_data`):** Injects `WebSite` structured data with a `SearchAction` target on the homepage.

### 2. Policy-Compliant & CLS-Safe AdSense Integration
* **Template-Level Policy Guard (`should_show_adsense`):** Suppresses ads automatically on authentication, error, feedback, admin, and 404 pages to stay compliant with AdSense content policies.
* **Per-Page Ad Cap & Reserved Heights (`render_adsense_slot`):** Enforces a maximum of **3 ad slots per page** (`$ma_max_ad_slots = 3`) with explicit `min-height` containers to prevent Cumulative Layout Shift (CLS) and protect Largest Contentful Paint (LCP).
* **High-Viewability Q&A Placements:**
  * Sidebar sticky container (`qa-ad-sidebar`)
  * Below-H1 banner on non-question listing pages (`qa-ad-top`)
  * Directly between the question and the first answer (`qa-ad-below-question`)
  * In-thread placement after every 2nd/5th answer on long discussions (`qa-ad-in-answers`)
  * Bottom-of-main-content slot (`qa-ad-bottom`)
* **Performance Hints:** Adds `preconnect` and `dns-prefetch` resource hints for `https://googlesyndication.com` and `googleads.g.doubleclick.net`, loading `adsbygoogle.js` once in `<head>`.

### 3. Frontend Performance & Accessibility
* **HTML5 Doctype & Language Attribute:** Outputs `<!DOCTYPE html>` and automatically injects the configured `lang` attribute on `<html>`.
* **Lazy-Loaded Avatars (`avatar`):** Automatically adds `loading="lazy"` and `decoding="async"` to user avatar `<img>` tags across question lists, answers, and comments.

---

## Installation

1. **Back up your existing theme:** Make a copy of your active theme's `qa-theme-base.php` inside `qa-theme/<your-theme-folder>/`.
2. **Replace or extend the base class:** Place this file in your theme directory (or rename it to `qa-theme-base.php` if your theme extends `qa_html_theme_base` directly).
3. **Update your AdSense Publisher & Slot IDs:**
   * Replace the placeholder Publisher ID in `render_adsense_slot()` and `head_script()` with your own Google AdSense Publisher ID (`ca-pub-XXXXXXXXXXXXXXXX`).
   * Replace the placeholder slot IDs in `sidepanel()`, `main()`, `main_parts()`, and `a_list_items()` with your dedicated AdSense Display Ad Unit IDs.
4. **Clear Q2A / Server Cache:** Reload your site and inspect the page source (`Ctrl + U`) to verify `<title>`, canonical tags, JSON-LD schema, and ad containers.

---

## License

Licensed under the **GNU General Public License v2.0** (matching Question2Answer core).
