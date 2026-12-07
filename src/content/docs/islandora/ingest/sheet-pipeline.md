---
title: Spreadsheet pipeline
description: Ingesting a collection from an archivist spreadsheet with organise.
tags: [rust, python]
sidebar:
  order: 2
---

New collections are catalogued in a spreadsheet (Excel, ODS, CSV or a Google Sheet) and
ingested with **`organise`** (repo `workbench-preprocessor`), a terminal app for Linux and
Windows. It checks the sheet against the site, writes a Workbench bundle, runs Workbench and
can roll the ingest back. Its step-by-step manual, with screenshots, is the
[workbench-preprocessor wiki](https://github.com/south-asian-canadian-digital-archive/workbench-preprocessor/wiki);
this page only says how it fits the site. Current release: **v0.2.19** (2026-12-07). The updater (`update.sh` / `update.ps1` in `g/scripts/`,
also served from `/static/`) installs it from the GitHub releases; `g/` no longer tracks its source as a submodule.

## What it creates

- The top-level node is an **`archival_component` at level Collection** (matched by name; tids
  differ per environment), with series, sub-series and files below it.
- Items are `islandora_object` nodes. Derivatives fire from the **model** term (Image etc.),
  not from `field_resource_type`.
- New thesaurus terms go to `sacda_thesaurus`. New terms with authority links are created by a
  `create_terms` task before the items.

## Configuration

In `g/`: `sacda.toml` (sites, `max_upload_mb`, protected vocabularies, the PROD firewall
check `waf_reencode = auto`), the generated `schema.toml` and `templates/`. Regenerate
`schema.toml` when site fields change.

## What it checks on the site

On sites with `sacda_modules`, term values are matched on the site in one request
(`POST /api/organise/term-matches`; basic auth, *administer taxonomy*, read-only). Other sites
download the vocabularies. LCSH headings are ingested as written; an `lcsh_identifier` only
adds an authority link when its heading matches exactly. The SACDA Thesaurus is never matched
against external authorities.

## Steps (summary)

1. Run the updater, then `organise doctor`. Each site must show `ok`.
2. Put the access files in `access/` next to the sheet (or pick a folder with `f`).
3. Start `organise`, pick the sheet and the site (`test` first), press Enter to check.
4. Resolve every `[?]` on the review screen; fix errors in the sheet and re-read with `r`.
5. Press `i`: the plan screen first shows what the ingest creates and what it leaves alone;
   press `i` again to start. For PROD, type the site name in full. (`organise ingest
   <bundle>` prints the same plan and asks y/N.)
6. When it ends, open the collection with `o` and check it. Logs, checksums and update
   backups are saved under `g/logs/organise/`.
7. To undo, press `r` on the ingest screen: it deletes items, then components, then new terms.

## Duplicate safeguards (v0.2.18, extended in v0.2.19)

- Before every ingest, organise reads the site again. If any collection, series or item the
  bundle would create already exists (an old bundle run again), it stops before creating
  anything ("STOPPED - nothing was ingested"). It also stops if it can't read the site or
  the bundle.
- Items that already have media are left out of the add-media jobs, so no item gets a
  second copy.
- The check screen counts items ALREADY ON THE SITE (skipped) and items to be created.
- Items already on the site: `u` adds missing media, updates chosen fields (current values
  are backed up to a CSV first) or replaces media (new file first, old media deleted only
  if every step worked). Added in v0.2.15.

Since v0.2.19 the duplicate check also runs in bundles that replace media: only media other than the ones the bundle replaces count, and an item that is left out keeps its old media. A site that is down (5xx, Cloudflare 530) is now reported as down, not as "JSON:API off" or "login refused", and `repair-media` honours `--no-firewall-check`.

## Firewall check (v0.2.17)

The F5 WAF in front of PROD blocks some JPEG uploads (a 200 HTML page with a "support ID").
Before an ingest, organise sends each JPEG once, without credentials, to the upload
endpoint. A blocked JPEG is saved again at quality 95, then 92, then 90, metadata kept,
into `<bundle>/reencoded/`; the CSVs point at the copy and `reencoded/manifest.csv`
records the md5s. Originals are never changed. Setting: `waf_reencode = auto | probe-only |
off` (auto on PROD, off elsewhere); `--no-firewall-check` skips it for one run. A blocked
non-JPEG, or a JPEG still blocked at quality 90, stops the ingest and shows the support IDs
to send to UFV IT for a firewall exclusion. `organise repair-media <bundle>` finds media that
failed in the logs; `organise ingest <bundle>/repair-media` adds them.

## Traps

- Strip commented rows from the sheet; they are ingested as real nodes.
- Windows paths: bundles must use `/` (fixed in v0.2.15). Keep `organise` current.
- Firewall: see above. Keep `organise` at v0.2.17 or later for PROD.
- Workbench configs need `http_max_retries: 8` and
  `http_retry_on_status_codes: [429, 500, 502, 503, 504]`; see [Workbench](/docs/islandora/workbench/).
