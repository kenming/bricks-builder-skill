# Changelog

## v1.2.0 - 2026-12-22

### Changed

- Refreshed the Academy snapshot to 851 documents, 760 local images, and 78 external embeds, including the new media-folder provider and tag-specific Dynamic Data hook pages.
- Reviewed Bricks 2.5.1 source and updated development guidance for draft/shared-live safeguards, global data revisions, Global Filters and Geolocation, component properties, Custom CSS selector scope, form validation, and tag-specific rendering. Active-version and runtime checks remain required.
- Defined optional interoperability with official Bricks Skills while preserving standalone operation, local-first knowledge lookup, and independent maintenance.
- Clarified capability-aware Abilities routing, runtime version checks, safe fallback boundaries, and reuse of verification results.
- Documented the relationship with official Bricks Skills in both English and Traditional Chinese READMEs.

## v1.1.6 - 2026-11-29

### Changed

- Refreshed the Academy snapshot to 849 documents, 758 local images, and 79 external embeds. The upstream snapshot includes Bricks 2.5 documentation; it does not establish 2.5 runtime compatibility.
- Reviewed newly detected hook call sites against Bricks 2.4.6 and clarified version gating, form registration role checks, submitted Dynamic Data protection, and global-history verification.

- Added a concise README callout linking the 50-page Bricks Builder Skill Handbook on Agensi in both English and Traditional Chinese.
- Earlier in this release cycle, refreshed the Academy snapshot for Bricks 2.4.2 while retaining `824`
  documents, `632` local images, and `51` external embeds. The updated corpus
  covers Map iframe/API render modes, responsive class-style imports,
  interaction target copy actions, Media Browser upload management, clipboard
  and HTTPS requirements for HTML/CSS paste, and the corresponding 2.4.2 schema
  adjustments for Map, Form, Filter Select, and Theme Styles.

## v1.1.0 - 2026-09-20

### Added

- Added a Bricks 2.4+ AI Abilities workflow covering runtime discovery,
  permission-aware preview/apply operations, verification, revisions, global
  data backups, and PHP execution boundaries.
- Added Academy documentation for Bricks 2.4 AI Abilities, Builder and Media
  Browser features, WooCommerce advanced modular elements, new File and Form
  Checkbox schemas, and the expanded WooCommerce v2 schema set.

### Changed

- Refreshed the Academy snapshot to the 2026-09-20 metadata baseline with
  `824` documents, `632` local images, and `51` external embeds.
- Updated the development route to prefer authorized Bricks Abilities runtime
  schemas and preview/apply workflows over direct storage mutation when those
  operations are available.

## v1.0.2 - 2026-08-23

### Added

- Added Academy documentation for the File element, Media Browser, Remote
  Components, and the `bricks/wpml/translatable_control_types` filter.

### Changed

- Refreshed the Academy snapshot to the 2026-08-23 metadata baseline with
  `768` documents, `631` local images, and `51` external embeds, including
  the current Bricks 2.4 beta documentation updates.

## v1.0.1 - 2026-08-06

### Fixed

- Narrowed the Skill activation metadata to require a substantive Bricks site
  outcome and exclude repository maintenance, naming, versioning,
  documentation, and release tasks.

## v1.0.0 - 2026-08-06

### Added

- Added a concise development-guidance layer for Bricks data models, element
  workflows, custom elements, responsive/global design data, Dynamic Data,
  hooks, Query Loop, Forms, validation, and mutation safety.
- Added version-aware source and verification policies that keep licensed
  Bricks source and private installation paths outside the public skill.

### Breaking

- Renamed the installable skill from `bricks-academy` to `bricks-builder` and
  moved it from `skills/bricks-academy/` to `skills/bricks-builder/`.

### Changed

- Renamed the GitHub repository from `bricks-academy-skill` to
  `bricks-builder-skill` and updated installation URLs.
- Established `bricks-builder-skill` as the single maintained public Skill
  repository after retiring the separate legacy fork.
- Reworked the README visuals around the current `bricks-builder` invocation
  and three-layer evidence workflow, and removed outdated duplicate screenshots.
- Expanded the skill from documentation lookup to Bricks-specific research,
  implementation, and audit workflows while retaining the synchronized Academy
  corpus as its official documentation layer.
- Refreshed the 764-page Academy snapshot to the 2026-08-04 metadata baseline
  and incorporated the expanded `bricks/helpers/get_posts_args` example; the
  corpus remains at 764 documents, 614 local images, and 51 external embeds.

- Renamed the GitHub repository from `bricks-academy-preview-skill` to
  `bricks-academy-skill` and updated the installation examples.
- Migrated the Agent Skill from the retired Bricks Academy preview domain to
  the official `academy.bricksbuilder.io` documentation.
- Renamed the skill to `bricks-academy` and aligned its corpus, index, sync
  scripts, references, screenshots, and installation paths.
- Refreshed the Academy snapshot to `764` documents, `614` local images, and
  `51` external embeds.

## v0.1.1

Maintenance update for checking whether the official Bricks Academy preview
knowledge base has changed without downloading the full corpus.

### Added

- Added `skills/bricks-academy-preview/scripts/check_preview_updates.py`
  for lightweight upstream update checks using official `.md` endpoint ETags.
- Added `skills/bricks-academy-preview/index/preview_remote_etags.json`
  as the cached ETag baseline for the current preview corpus snapshot.
- Documented the lightweight update-check workflow in
  `skills/bricks-academy-preview/references/sync-maintenance.md`.

### Changed

- Updated README installation guidance to distinguish Codex/Copilot,
  Claude Code, and other agent skill directories.

## v0.1.0

Initial public release of the `bricks-academy-preview` Agent Skill.

### Highlights

- Added a local-first Bricks Academy preview corpus packaged as an Agent Skill.
- Included `691` synced documentation pages from `academy-preview.bricksbuilder.io`.
- Downloaded and localized `569` referenced images.
- Preserved external embeds as links where local download is not appropriate.
- Added corpus lookup scripts for search and document display.
- Added sync scripts for refreshing the preview corpus as upstream docs evolve.
- Added English and Traditional Chinese repository documentation.
- Added explicit and implicit invocation examples with screenshots.

### Skill Capabilities

- Search Bricks Builder preview docs from a local corpus.
- Resolve hooks, elements, guides, schema docs, controls, and integrations.
- Prefer local documentation before falling back to live browsing.
- Support explicit invocation with `$bricks-academy-preview`.
- Support implicit invocation for clearly Bricks-specific queries.

### Notes

- This release tracks the Bricks Academy preview site, not a final stable
  documentation release.
- Upstream structure and content may continue to change.
- Future releases may rename the repository or skill once the official docs move
  beyond preview.
