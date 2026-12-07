---
title: Scripts
description: Reusable scripts in isle and islandora-workbench-ops that are useful beyond the migration, with links to their source.
tags: [python]
sidebar:
  order: 2
---

Both repos are private, so the links work for org members. One-off migration repairs
are listed in the [migration archive](/docs/migration/scripts-and-commits/) instead.

## Workbench ops (`g/scripts/`)

Source: [`islandora-workbench-ops/scripts`](https://github.com/south-asian-canadian-digital-archive/islandora-workbench-ops/tree/main/scripts).

| Script | What it does |
|---|---|
| [`workbench-preprocessor`](https://github.com/south-asian-canadian-digital-archive/workbench-preprocessor) (`organise`, v0.2.19) | Rust terminal app: checks an archivist sheet (CSV, XLSX, ODS or Google Sheet) against the site, writes a Workbench bundle, runs the ingest and can roll it back. Installed from its GitHub releases by `g/scripts/update.sh` / `update.ps1`; `g/` no longer carries its source as a submodule (removed 2026-12-07). See [Spreadsheet pipeline](/docs/islandora/ingest/sheet-pipeline/) |
| `access-cleaner/` | Rust tool that normalises batch folder and file names to the `yyyy_nn_nn` pattern, pads numbers, swaps hyphens for underscores and resolves duplicates, with a dry-run report first |
| `migrate_access_identifiers.py` | Moves `field_accessidentifier` values into `field_identifier` with a reviewable `scan` → `apply` split. The pattern to copy for any bulk field move |
| `post_action_commit.py` | Workbench shutdown hook: commits and pushes `g/logs` and rollbacks after a run |
| `update.ps1`, `update.sh` / `publish-update.ps1` | Keep the ingest machines (Windows and Linux) current: commit pending logs and rollback files, rebase both repos and drop in the pinned `organise` binary. Served from `https://sacda.ufv.ca/static/` |
| `gen_schema.py` | Regenerates `schema.toml` from the site's fields |

The `ca-migration/` scripts (`prepare_ingest.py`, `edtf_normalize.py`, parent checks, the
task runner) and `prepared/` (with `dup_audit.py`, `media_audit.py`) were deleted on 2026-11-16; they are in the
repo's git history. See the [migration archive](/docs/migration/scripts-and-commits/).

## Server and site (`isle/scripts/`)

Source: [`isle/scripts`](https://github.com/south-asian-canadian-digital-archive/isle/tree/main/scripts).
Run from the server checkout unless noted.

| Script | What it does |
|---|---|
| `backfill-fire-derivative.php` | Fire one named derivative action for one node as uid 1 |
| `backfill-image-derivatives.sh` | Re-dispatch missing image service files and thumbnails (runs every 15 minutes) |
| `backfill-document-thumbnails.sh`, `backfill-service-files.sh`, `rederive-missing-service-files.sh` | Other derivative backfills |
| `resync-fedora.sh` | Re-push RDF to Fedora since a cutoff, resumable |
| `fix-exif-orientation.sh` | Repair images that render rotated |
| `rebuild-media-derivatives.php` | Re-fire derivatives for media as uid 1 |
| `merge-terms.php`, `thesaurus-migrate.php` | Merge duplicate terms; move subject links into the SACDA Thesaurus |
| `migrate-collections.sh` | Converted legacy `collection` nodes (done on PROD 2026-11-16) |
| `backfill-file-hashes.php`, `storage-report.sh` | Fill missing sha1 hashes; read-only storage report |
| `deploy-exhibits.sh` | Build static exhibits into `/data/exhibits` |
| `create-legacy-redirects.sh` | Create redirects from a CSV of old paths |
| `rebuild-bundle-field-map.sh` | Clear ghost bundles from Drupal's field map |
| `generate-certs.sh` (`make traefik-certs`) | Regenerate the internal certificate |
| `check-reachability.sh` | Check the public hostname from wherever it runs |
| `search-stats.sh`, `traffic-export.sh` | Per-router request counts and latency; traffic reports from the monitor |
| `docker-image-cleanup.sh` | Nightly image and build-cache cleanup |
| `create-pr.sh` | Export config, branch, commit and open a PR |

Deleted and kept only in git history: `authority-reconcile.sh`, `extract-authority-pairs.py`,
`restore-exhibits.sh`, `heap-monitor.sh`, `consolidate-team-groups.sh`,
`prod-upgrade-d11.sh`, `migrate-buildkit-7.sh`.
