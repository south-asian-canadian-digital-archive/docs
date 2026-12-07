---
title: Repositories
description: Every repo that makes up SACDA, what it holds and whether it is public.
sidebar:
  order: 4
---

All repos are in the `south-asian-canadian-digital-archive` GitHub org unless noted.

## The site

| Repo | What |
|---|---|
| `isle` (private) | Main repo. Compose stack, Drupal image, `config/sync`, ops scripts, deploy machinery. A fork of upstream `isle-site-template` |
| `isle-theme` | The `sacda` Drupal theme. Submodule of `isle` |
| `isle-modules` | `sacda_modules` (heroes, place lookup, stored thumbnails, term-matches endpoint) and `sacda_ingest_audit`. Submodule of `isle` |
| `isle-ocr` | `sacda_ocr`: decides per item whether OCR runs and in which languages. Submodule of `isle` |
| `embedded_exhibits` | Drupal module that publishes GitHub-built exhibits into pages. Submodule of `isle` |
| `isle-fast-search` | Public copy of `sacda_fast_search`. Lives in `isle` at `web/modules/custom/sacda_fast_search` |
| `isle-buildkit` (fork) | SACDA image builds on GHCR: `houdini-vips` and `hypercube-vips` |
| `docs` | This site |

`authority_resolver` was removed on 2026-11-23 and is no longer a submodule.

### UFV IT mirror

`isle` is mirrored to **`UFV-ITS/sacda-islandora`** (internal to UFV's GitHub). It is
push-only from our side:

- `main` and `dev` are pushed from `isle` (fast-forward).
- `test` belongs to UFV IT (their test-server setup). Never overwrite it.

UFV IT's operations notes live in that repo's wiki.

## Ingest

| Repo | What |
|---|---|
| `islandora-workbench-ops` (private) | Workbench configs, `sacda.toml` and templates for `organise`, update scripts, ingest logs and rollbacks. Checked out as `g/` inside an upstream `islandora_workbench` clone |
| `workbench-preprocessor` | `organise`, the Rust TUI and CLI for the spreadsheet pipeline. Its manual is in the repo wiki |
| `islandora_workbench_gui` | A desktop wrapper around the Workbench CLI (paused) |

## Exhibits

| Repo | What |
|---|---|
| `exhibit-template` | Template for embedded exhibits |
| `hdsa-exhibit` | The HDSA timeline exhibit (embedded) |
| `timeline-ng` (fork) | TimelineJS rebuild; the SACDA player changes are on `fix/externalize-svelte-subpaths` |
| Six `*-exhibit` repos and `sacda-exhibits-common` | Legacy static exhibits; see [Exhibit hosting](/docs/islandora/exhibits/hosting/) |
| `matterport-dl` | Fork of the Matterport tour downloader behind `/cshm-tour/` |

## Authorities and research (DEV only)

| Repo | What |
|---|---|
| `islandora-skosmos` | `skos_export` module plus a Skosmos container |
| `islandora-vocbench` | VocBench 3 next to Drupal, with `vocbench_sync` |
| `sacda-ocr-lab` (private) | OCR, LLM-correction and transcription experiments |

These modules are kept out of shared config with `config_exclude_modules`. Never add them to
`core.extension.yml`: `cim` on PROD would fail.

## Submodule workflow

Commit and push in the submodule's repo first, then bump the pointer in `isle` and push.
New module directories also need a `!web/modules/custom/<name>` line in
`drupal/rootfs/var/www/drupal/.gitignore`, or they never reach the image.
