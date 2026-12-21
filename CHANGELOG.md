# Changelog

## 2.4.1 — 2026-12-21

### Fixed

- Search and Listings menu item types no longer share the same Joomla menu group name. After 2.4.0, the Menu Item Type list showed only Search under DevArt Article Tools and hid Category, Multi-category, Tag and Multi-tag listing. Search now appears as DevArt Article Search, and the Listings types remain under DevArt Article Tools.

### Notes

- Requires Joomla 6.0+ and PHP 8.3+
- Install using the full `pkg_devartarticletools` package only
- Upgrade from 2.4.0 by installing `pkg_devartarticletools_v2.4.1.zip` over it
- Existing Search and Listings menu items keep working; this fix restores the missing Listings types when creating a new menu item
- SHA-256: `8561fc8da45a916c7fe6b07d637d31ecbe64db9864631ee7c18dfd2c4ed48299`

## 2.4.0 — 2026-12-21

First public release after 2.3.11. The main addition is Article Search. This package also includes a large amount of unpublished suite work from 2.3.12 through 2.3.69: access control, security, translations, Joomla 7 support, and fixes across the existing apps.

### Added

- Article Search child component `com_devartarticletools_search` and site module `mod_devartarticletools_search`
- Local search on the existing `#__content` table, plus Google mode that opens Google with a `site:` query
- Search menu item and site module
- Visitor match mode: exact phrase, all words or any word
- Optional visitor limit to the latest articles; the site-wide latest-article limit stays off by default
- Category exclusions, including child categories, through the Joomla fancy-select picker
- ID lookup such as `id:7`, Clear, bounded pagination, and result cards
- Local Search protection: Proof of Work, reCAPTCHA v2 or Cloudflare Turnstile, plus login, length, token, honeypot, hourly IP quota and pagination limits
- Search quota table `#__devartarticletools_search_quota`, created on install and on update from 2.3.11
- Search statistics table `#__devartarticletools_search_stats`, created on install and on update
- Search dashboard top 10 local search terms, stored without visitor IP addresses
- Search statistics keep at most 500 terms and drop terms older than 90 days
- Optional FULLTEXT indexes on the existing content table; indexes are never created during install
- Administrator Tools hub for Schema, Listings and Search
- Search language strings, and remaining suite translations, for all packaged locales

### Changed

- Publisher and other admin groups can be granted only selected child apps, without Super User and without suite Settings
- Dashboard hubs appear only when the user has Access Administration on the matching child component
- Article Photo temporary files stay outside the public path; jobs are isolated per form and limited per administrator session
- Recent Articles permanent delete no longer quarantines or deletes article image files
- Recent Articles and Authors optional `#__content` indexes are created from the admin screen, not during package install
- Authors article and category links use native Joomla content SEF routes
- Schema JSON-LD emits default `datePublished` and `dateModified`
- Joomla target platform covers Joomla 6 and Joomla 7
- Search result pages redirect to a unique `datr` URL and send `no-store` cache headers
- Behind Cloudflare or another reverse proxy, Behind Load Balancer must be on so each visitor keeps a separate search limit
- One Search request shares a 15-second deadline; a timeout does not return partial results
- Each FULLTEXT field is searched in its own query so separate indexes stay usable
- On a large content table, FULLTEXT create in the browser runs only when the estimate is known and at most 10000 rows; otherwise Search shows the SQL
- A public Search query runs only after its quota hit is stored; a missing table, failed read or failed write blocks public Search
- Administrator error messages no longer expose raw exception text
- Remaining administrator and frontend strings are translated for the suite locales; product names and technical terms stay in English

### Fixed

- Listings native URLs stay on the native menu when SEF rebuilds a tainted or multilingual request
- Authors, Listings and VisibleArticleLoader keep current-language and All articles and hide other languages
- Authors dedicated menu lookup matches the exact profile, so profile 1 no longer uses the menu of profile 10
- Article picker and ItemSelect honour content edit rights and frontend article visibility
- Recent Articles Access Administration opens Recent without requiring Content administration
- Open Graph HTML scanning ignores fake markup in attributes, scripts and stray `<` text
- Social Cards preview keeps only the latest in-flight response
- Search hides articles whose category or ancestor is unpublished or ACL-restricted
- Search rejects shortcodes such as `{source}` and omits shortcode text from excerpts
- Search language filters follow Joomla Multilanguage, including category language
- The Tools hub Search card shows its icon

### Notes

- Requires Joomla 6.0+ or Joomla 7.0+ and PHP 8.3+
- Install using the full `pkg_devartarticletools` package only
- Upgrade from the public 2.3.11 package by installing `pkg_devartarticletools_v2.4.0.zip` over it
- The Search quota table and the Search statistics table are created during that update; back up the site before upgrading
- FULLTEXT indexes are optional. On a large content table, create them manually from the SQL shown in Search
- InnoDB FULLTEXT does not match tokens shorter than the server minimum word length. Default InnoDB FULLTEXT does not support Chinese or Japanese without the ngram parser; use Google mode or an ngram index for those languages
- Authoritative Cypress coverage is Joomla 6. Joomla 7 coverage is login and smoke
- SHA-256: `1ae0a4826d2d12bfe7de8178cb38f57b1ef174e0b0538c553a40f96e8acf6215`

## 2.3.11 — 2026-12-15

### Fixed

- Listings/Authors: read `after`/`before`/`limitstart` with RAW input filter so ISO keyset cursors keep colons (fixes Next → 404 from Joomla `cmd` filter)

### Note

- Requires Joomla 6.0+ and PHP 8.3+
- Install using the full `pkg_devartarticletools` package only
- SHA-256: `68433cdb0ff9c5805a7497720063d50176a755f862eac48315f91c04a04813ec`

## 2.3.10 — 2026-12-15

### Fixed

- Fresh install enables required content / Social Share / Schema / Listings plugins (Open Graph stays off); updates never re-enable plugins the admin disabled
- Dashboard warning when required plugins are disabled
- Listings and Authors: array query params no longer cause HTTP 500; array params fail closed for guest view-cache
- Schema rules: delete from list and edit form (token + `core.delete`); uses `Factory::getContainer()`; edit-form toolbar uses `listCheck(false)` on `item-form`
- Authors guest view cache cleared on profile/group save, delete and publish
- Listings menu save no longer purges site-wide page cache; lost-flag registry UPDATE only when Itemids change
- Authors/Groups: denied delete shows a message and redirects
- Social Cards generate/preview send `Cache-Control: no-store`; Photo preview requires CSRF token
- Listings uninstall drops `idx_devart_cat_state_created_id` without depending on the shell component
- VisibleArticleLoader rejects articles whose ancestor category is unpublished or ACL-restricted via nested-set path
- Native Listings router variable sync uses `Factory::getContainer()` (was protected `$app->getContainer()`)

### Changed

- Dashboard: Listings hub icon; Options and Schema hub cards
- Docs: architecture and current-state match the 2.3.x suite composition
- Manifest `creationDate` set to 2026-12-15

### Note

- Requires Joomla 6.0+ and PHP 8.3+
- Install using the full `pkg_devartarticletools` package only
- SHA-256: `edd7d8b6491bf15c51e75ab93fbf6de41d449ccf01e42ce20f6296729a1c3ce4`

## 2.3.9 — 2026-12-14

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every inner extension ZIP
- GitHub repository rename: update server / changelog / info URLs now use `devartgr/devart-articletools`
- Installer retargets the Article Tools update site to the new URL and removes orphan legacy rows
- Dashboard: GitHub, JED and Demo hub cards plus project support note

## Template 1.1.0 — 2026-08-04

- Restored generic documentation placeholders for new product bootstrap.
- Added Joomla production-series and workspace awareness to `scripts/validate.php`.
- Added PHP minimum, compatibility targets, and extension checks to validation.
- Added stronger package and extension naming validation.
- Made `scripts/build.php` validation-first with a source integrity guard.
- Preserved the original simple template architecture.

Product change history for bootstrapped repositories begins below this template
section.

## 1.0.6 — 2026-08-22

### Added

- French (fr-FR), German (de-DE), Spanish (es-ES), Italian (it-IT) and Portuguese (pt-PT) plugin language files
- Matching package language files for el-GR, fr-FR, de-DE, es-ES, it-IT and pt-PT

### Note

- Language expansion release
- Existing English (en-GB) and Greek (el-GR) plugin translations remain unchanged
- No runtime behaviour changes

## 1.0.5 — 2026-08-22

### Changed

- Migrated content plugin events to `SubscriberInterface` with `ContentPrepareEvent` and `AfterDisplayEvent`
- Removed legacy CMSPlugin listener registration to eliminate Joomla 6 deprecation notices

### Note

- Compatibility hardening release for Joomla 6 event architecture
- No intentional change to inside1, inside2 or intro styling behaviour

## 1.0.4 — 2026-08-22

### Fixed

- Intro styling fallback no longer applies font-size, font-weight and line-height to the entire article
- Intro matching now uses safe prefix detection instead of fragile `preg_replace`

### Changed

- Fallback intro wrapper uses CSS variables only so `:first-of-type` styles the first block
- Added `filter="cmd"` to the `module_style` plugin parameter

### Note

- Hardening release for intro styling and admin parameter safety
- No change to inside1 or inside2 module position behaviour

## 1.0.3 — 2026-05-14

### Changed

- Normalized repository to DevArt package architecture (plugin-only package)
- Migrated update ownership from standalone plugin to package-only
- Normalized manifest `creationDate` and `php_minimum` metadata

### Note

- Structural repository normalization release
- No plugin runtime behaviour changes

## Unreleased

Verification status belongs in `PROJECT_STATUS.md` and must record only
confirmed Joomla testing.

## 2.3.2 — 2026-10-26

### Added

- Native Category Blog/List → DevArt Fast Listing via `plg_system_devartarticletools_listings` (`onAfterRoute` swap; soft switch; namespaced menu params)
- Listings dashboard: native routing status, lost-flag diagnosis, operator setup steps, Cloudflare purge reminder
- Unit tests for `NativeRoutingResolver` and subcategory pagination route base

### Changed

- Public URLs / Itemid owned by native `com_content` menus; articles stay `ContentRouteHelper`
- Listings dashboard + menu-type copy (15 locales): native vs standalone DevArt menus
- Standalone Category / Multi-category / Tag / Multi-tag menus kept for special lists

### Fixed

- Subcategory under a flagged parent: pagination and canonical keep the child category path (not the parent list)

### Removed

- Interim 2.3.1 article SEF bridge (`ListingRouteHelper`, nested article forward, Schema build-rule rewrite)

### Note

- Soft-disable “Use DevArt on native menus” instead of disabling the listings system plugin when saving menus
- Plugin installs enabled; Tags list swap remains out of scope
- Artifact SHA-256: `1d9ed77175372f3f40c2ba2de6b5a9959479411767c5ff9ef743ca8cd3f2e0ec`

## 2.3.1 — 2026-10-26

### Note

- Interim Listings article SEF bridge only; superseded by 2.3.2 native renderer

## 2.3.0 — 2026-10-25

### Note

- Public suite release consolidating internal 2.2.6–2.2.41 (see package `changelog.xml`)

## 2.2.1 — 2026-09-24

### Added

- Social Share: Icons only display mode
- Social Share: Color theme (default network colours, or red/blue/green/orange/yellow/gray/black for all buttons)

### Changed

- Joomla 7 prep: Article Photo uses `getInput()`; Authors uses `UserFactoryInterface`
- Authors: list checkboxes for Edit/Delete; `delete()` return type aligned with AdminController
- Authors: missing `N_ITEMS_*` language strings for delete/publish messages
- Social Share hub: human-readable plugin status labels

### Note

- Requires Joomla 6+ and PHP 8.3+
- Install `pkg_devartarticletools_v2.2.1.zip` over 2.2.0
- See `changelog.xml` for the full JED-style release notes

## 2.1.0 — 2026-08-23

### Added

- First public **suite** release since the plugin-only line at **1.0.3**
- Package `pkg_devartarticletools` with shell component, five child components,
  four plugins, and administrator Recent Articles module
- Article Photo, Social Cards, Recent Articles, Social Share, Authors
- 15 packaged locales; hub summaries; production-readiness hardening (P1–P3)

### Changed

- Joomla native updates target the **package** at repository root `update.xml` /
  `changelog.xml` (Slider/Widgets/Exts pattern)
- Legacy plugin 1.0.3 sites install the package ZIP once; Positions/Intro params migrate
  to the suite component automatically

### Note

- Intermediate builds 1.0.4–1.0.6 and 2.0.x were not published to GitHub
- Administrator Recent Articles module is published on Control Panel on install/update by default
  (opt-out via Recent Articles → Options → Installer)
- Requires Joomla 6+ and PHP 8.3+
- See `changelog.xml` for the full JED-style release notes

