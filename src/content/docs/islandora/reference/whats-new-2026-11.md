---
title: What changed, November to December 2026
description: Everything that changed on the site between the 2026-11-03 docs refresh and the end of the development phase (2026-12-07).
sidebar:
  order: 0
---

The rest of these docs were last brought up to date on 2026-11-03. This page lists what
changed after that, newest first, and which page now covers it. `main` at the end of this
period is `b7c86f6`.

## December 2026

- **Embedded exhibits** (2026-11-30 → 12-01). New module `embedded_exhibits` (own repo,
  submodule of `isle`) and an *Embedded exhibit* field on the Exhibit type. An exhibit
  built in its own GitHub repo is published into a Drupal page by a signed webhook.
  New exhibits start from `exhibit-template`; the first is `hdsa-exhibit`.
  → [Embedded exhibits](/docs/islandora/exhibits/embedded-exhibits/)
- **The theme hides the title and author line on embedded exhibit pages** and uses full width.

## Late November 2026

- **`authority_resolver` removed** (2026-11-23). Uninstalled, submodule and the
  `authority-reconcile.sh`, `taxonomy-backfill.sh` and `extract-authority-pairs.py`
  scripts deleted. `make deploy`'s `legacy-modules-uninstall` step uninstalls it on each
  environment. Existing `field_authority_link` values stay. Authority URIs now reach terms
  only through a Workbench `create_terms` task run before the items.
- **Term-matches endpoint** (2026-11-24). `POST /api/organise/term-matches` in
  `sacda_modules` (basic auth, *administer taxonomy*, read-only) lets `organise` match a
  sheet's term values on the site instead of downloading whole vocabularies. The short-lived
  `sacda_organise` module that first held it is gone.
- **`sacda_ocr`** moved to its own repo, `isle-ocr`, as a submodule (2026-11-23).
- **SACDA Thesaurus** (2026-11-17 → 11-23). `field_sacda_thesaurus` targets only the
  `sacda_thesaurus` vocabulary, with new terms created there; terms have a SACDA ID field.
  `scripts/thesaurus-migrate.php` (run as admin, `ALL=1` for everything) moves subject
  terms into the thesaurus and carries their authority links over. The thesaurus is never
  matched against LCSH or other external authorities.
- **OCR only where the metadata says there is text** (2026-11-17), in the item's languages
  (`sacda_ocr` swaps Islandora's OCR action class). hypercube runs a SACDA build with
  libvips, so OCR reads pyramid TIFF, 16-bit JP2 and HEIC.
- **`organise` v0.2.x** replaced the old spreadsheet steps: a TUI that checks a sheet
  against the site, writes a Workbench bundle, runs the ingest and can roll it back.
  v0.2.15 added rollback (`r`) and updates to items already on the site; v0.2.16 moved term
  matching to the site; v0.2.17 added the PROD firewall check (`waf_reencode`); v0.2.18
  (2026-11-30) added duplicate safeguards; v0.2.19 (2026-12-07) extended them to media-replacing
  bundles and reports a down site clearly. `g/` now installs `organise` from releases instead of a submodule.
  → [Spreadsheet pipeline](/docs/islandora/ingest/sheet-pipeline/)

## Mid November 2026

- **Legacy `collection` content type deleted** (2026-11-16, `7350109`). PROD's 57 collection
  nodes were converted to `archival_component` at level *Collection* by
  `scripts/migrate-collections.sh` the same day. `collection` was removed from
  `field_member_of`'s target bundles. → [Data model](/docs/islandora/research/data-model/)
- **Triplet replaced Cantaloupe, and houdini runs on libvips** (merged to `main` 2026-11-16).
  Manifests are IIIF Presentation 3. Image Service Files are pyramid TIFF (JPEG Q85);
  thumbnails are 500 px WebP made from the Service File.
- **Derivative throttling is on `main` and PROD**: per-service CPU caps sized for PROD's
  2 cores (override per host with `HOUDINI_CPUS` etc. in `.env`), Alpaca derivative queues
  synchronous, Traefik `inFlightReq` limits (pipeline 12, Workbench 1).
  `ALPACA_DERIVATIVES_ENABLED=false` in `.env` pauses all derivative consumers.
- **`make deploy` now runs `up-workers`**, which applies `docker-compose.yml` changes to the
  derivative and IIIF services (houdini, homarus, hypercube, crayfits, fits, triplet,
  alpaca) without touching MariaDB, Solr, ActiveMQ or Fedora.
- **filehash**: `sha1` stays on (Islandora only skips re-dispatch on file re-save when the
  hash is unchanged; without it every job ran 2–3 times); `autohash` is off and
  `scripts/backfill-file-hashes.php` fills missing hashes without saving files.
- **`scripts/merge-terms.php`** re-points references from one term to another, then deletes it.
- **Search**: archival components are rendered into the full-text field; an *Archival Level*
  facet on `/search`; collection pages use Twig facets with a patched searchbox widget.
  Term-ID facets must keep `min_count: 1` (Solr rejects 0 on point fields and the search 500s).
- **One-off scripts removed** (2026-11-09): `restore-exhibits.*`, `heap-monitor.sh`,
  `consolidate-team-groups.*`, `prod-upgrade-d11.sh`, `migrate-buildkit-7.sh`. Any cron
  line that still calls them on a server must go.

## Operations notes from this period

- PROD's public host is `sacda.ufv.ca` (was `islandora.ufv.ca`).
- The `isle` repo is mirrored to UFV IT's `UFV-ITS/sacda-islandora` (internal). See
  [Repositories](/docs/islandora/start/repositories/).
