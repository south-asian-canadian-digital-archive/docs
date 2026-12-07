---
title: Workbench
description: How SACDA uses Islandora Workbench, where its configs live, and where to read the upstream docs.
tags: [python]
sidebar:
  order: 0
  label: Overview
---

[Islandora Workbench](https://github.com/mjordan/islandora_workbench) creates, updates and
deletes Islandora content from CSV files through Drupal's REST API. SACDA uses it for every
bulk change. Most ingests now go through `organise`, which writes the Workbench configs and
runs Workbench for you ([Spreadsheet pipeline](/docs/islandora/ingest/sheet-pipeline/)).

## Upstream documentation

- [Workbench docs](https://mjordan.github.io/islandora_workbench_docs/)
- Task types SACDA uses: `create`, `update`, `delete`, `add_media`, `create_terms`,
  `create_redirects`, plus `secondary_tasks`.

## SACDA's setup

- Workbench is a plain upstream clone. SACDA's configs, `sacda.toml`, templates, scripts, logs
  and rollbacks are the private repo `islandora-workbench-ops`, checked out **inside** it as
  `g/`. Always run from the Workbench root.
- Ingest machines are set up and kept current by `update.ps1` (Windows) or `update.sh`,
  served from `https://sacda.ufv.ca/static/`. They install uv, Workbench, `g/` and
  `organise`, then run `organise doctor`.
- Credentials are per-site files in `g/` (`credentials-*.yml`), never committed. Get them
  from the SACDA admin.

## Settings every config needs

| Setting | Value | Why |
|---|---|---|
| `http_retry_on_status_codes` | `[429, 500, 502, 503, 504]` | Traefik allows Workbench one request at a time and answers 429 beyond that |
| `http_max_retries` | `8` | With the 429 limit, 0 retries fails whole batches |
| `max_upload_mb` (in `sacda.toml`) | DEV 100, PROD 2048 | The DEV tunnel rejects bodies over 100 MB; PROD's cap is the campus proxy |
| `remind_user_to_run_check` | `false` on secondary tasks | Otherwise EOFError and every item is skipped with exit 0 |

Retries can duplicate a create whose first attempt timed out but succeeded. `organise`
(v0.2.18+, extended to media-replacing bundles in v0.2.19) re-reads the site before every ingest and never creates items that already exist;
after large runs, check with the [Ingest audit](/docs/islandora/ingest/ingest-audit/).

## Before any run

1. The account has `fedoraadmin` (and `administer redirects` for redirects).
2. Ingest into **test** first; PROD only after checking the result on test.
3. Don't run during a deploy. Ingest video in the evening.
4. Verify on the site and with the [Ingest audit](/docs/islandora/ingest/ingest-audit/), not by
   the exit code.
5. Terms with authority links: run a `create_terms` task **before** the items. Items never
   carry authority URIs through `field_subject`.

The full list of traps is on [Workbench gotchas](/docs/islandora/workbench/gotchas/).
