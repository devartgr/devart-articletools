# DevArt Article Tools — Architecture

## Repository Layout

`source/` is the only development source:

- `source/package/` — outer Joomla package manifest, install script, package languages.
- `source/extensions/component/com_devartarticletools` — suite shell (dashboard, settings, shared helpers).
- `source/extensions/component/com_devartarticletools_*` — extracted child apps (Photo, Social Cards, Recent, Social Share, Authors, Schema, Listings).
- `source/extensions/modules/mod_devartarticletools_recent` — administrator Recent Articles widget.
- `source/extensions/plugins/plg_content_devartarticletools` — Positions / Intro runtime.
- `source/extensions/plugins/plg_content_devartarticletools_socialshare` — Social Share buttons.
- `source/extensions/plugins/plg_system_devartarticletools` — Schema JSON-LD.
- `source/extensions/plugins/plg_system_devartarticletools_opengraph` — optional Open Graph (disabled by default).
- `source/extensions/plugins/plg_system_devartarticletools_listings` — native Category Blog → Fast Listing HTML swap.

Generated packages belong only under `builds/`.

Public update metadata:

- Repository root `update.xml` / `changelog.xml` (canonical)
- `source/package/update.xml` and `source/package/changelog.xml` mirror the root files

Design documents:

- [suite-roadmap.md](suite-roadmap.md)
- [feature-architecture.md](feature-architecture.md)
- [api-policy.md](api-policy.md)
- [audit-triage.md](audit-triage.md)
- [jed-github-archive-flow.md](jed-github-archive-flow.md)
- [listings-orphan-catid.md](listings-orphan-catid.md)
- [og-cloudflare.md](og-cloudflare.md)
- [unused-image-delete-policy.md](unused-image-delete-policy.md)
- [listings-cache-groups.md](listings-cache-groups.md)
- [listings-routing.md](listings-routing.md)
- [current-state.md](current-state.md)

## Package Composition (2.3.x)

Package: `pkg_devartarticletools` / packagename `devartarticletools`

Declared extensions:

- `com_devartarticletools` (suite shell)
- `com_devartarticletools_photo`
- `com_devartarticletools_socialcards`
- `com_devartarticletools_recent`
- `com_devartarticletools_socialshare`
- `com_devartarticletools_authors`
- `com_devartarticletools_schema`
- `com_devartarticletools_listings`
- `plg_content_devartarticletools`
- `plg_content_devartarticletools_socialshare`
- `plg_system_devartarticletools`
- `plg_system_devartarticletools_opengraph` (optional; stays disabled on fresh install)
- `plg_system_devartarticletools_listings`
- `mod_devartarticletools_recent` (administrator)

Outer ZIP: `pkg_devartarticletools_v{version}.zip`

Fresh install enables the four required plugins via package `postflight` (`install` / `discover_install` only). Updates never change admin plugin `enabled` choices.

## Product Architecture

DevArt Article Tools is a Joomla 6 utility suite for article-related tools:

- Shell component: Dashboard, Article Settings, feature hubs, legacy migration notice
- Child components: each with own Options, ACL, and (where applicable) site views
- Content plugins: module positions / intro styling; Social Share buttons
- System plugins: Schema JSON-LD; optional Open Graph; Listings native-menu swap
- Administrator module: Recent Articles cpanel widget

Namespace examples:

- `DevArt\Component\Devartarticletools`
- `DevArt\Component\Devartarticletoolslistings`
- `Devart\Plugin\Content\Devartarticletools`
- `Devart\Plugin\System\Devartarticletoolslistings`
- `DevArt\Module\DevartarticletoolsRecent`
