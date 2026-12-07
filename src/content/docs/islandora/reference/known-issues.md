---
title: Known issues
description: Open work and the handover checklist.
sidebar:
  order: 1
---

Compiled on 2026-09-29, updated at the end of the development phase (2026-12-07). Tick items
off in a pull request as they are done.

## Handover (blocking)

- [x] **Backups.** Snapshots of the `/data` drive (November 2026). Record the schedule and test a restore.
- [x] **Mirror for UFV IT.** `isle` is pushed to `UFV-ITS/sacda-islandora` (2026-12-07).
- [ ] **A second GitHub org owner.**
- [ ] **GHCR pull token** on the server replaced with a shared-account token, or the package made public.
- [ ] **Service account sudo.** Confirm who holds it, or have UFV IT take it over.
- [ ] **Record UFV IT contacts** in the team's internal notes.
- [ ] **Place-lookup dumps** onto the server.
- [ ] **DEV.** The developer instance is a personal machine. Hand it over, or move testing to TEST.
- [ ] **Slack webhook.** Confirm which workspace `SLACK_WEBHOOK_URL` posts to.
- [ ] **Embedded exhibits on PROD:** set the GitHub token, and add the org ruleset that
      protects the exhibit repos' default and `build` branches.

## Operations

- [ ] **Remove cron lines for deleted scripts** (`heap-monitor.sh`, removed 2026-11-09) and the
      one-off `resync-fedora.sh` window. → [Scheduled jobs](/docs/islandora/operations/scheduled-jobs/)
- [ ] Confirm the Fedora resync finished; the August gap (~4,256 objects) is still open.
- [ ] 129 documents missing thumbnails: run `backfill-document-thumbnails.sh`.
- [ ] Image-backfill cron reports "1 missing" forever.
- [ ] Delete the orphaned `isle-sacda-prod_*` volumes (13.5 GB), after backups exist.
- [ ] Log rotation for `logs/` in the server checkout.
- [ ] Push a per-commit image tag alongside `:latest` so rollback is easy.
- [ ] Confirm the static `/search` page exists on PROD, then remove the temporary `search-page` router.
- [ ] Milliner `/media/...` 500 (`alternate` Link header missing on the `/edit` URL).
- [ ] Legacy `sacda.ca`: decommission date, snapshot, 301 to `sacda.ufv.ca`, remaining hardcoded links.
- [ ] `/about` and `/newsletter` nodes missing on PROD (heroes render over a 404).

## Code and docs cleanup

- [ ] Remove the dead Shadow DOM exhibit viewer from `isle-modules`.
- [ ] Rename the `isle-modules` README ("SACDA Hero").
- [ ] `isle` README: it says two submodules; there are four. Its Deployment section should name `deploy-auto`.
- [ ] `docs/webhook-deploy.md` in `isle` says the webhook runs `make deploy`; it runs `make deploy-auto`.
- [ ] Delete `docs/supplement-pages-progress.md` in `isle`.
- [ ] Remove the stale `!web/modules/custom/authority_resolver` line from the drupal `.gitignore`.
- [ ] `hdsa-exhibit` README is still the template's README.
- [ ] Remove `legacy-modules-uninstall` from `make deploy` once every environment is past the `authority_resolver` removal.
- [x] Delete the legacy `collection` content type (2026-11-16).
- [x] Remove `authority_resolver` (2026-11-23).

## Content and data

- [ ] Two fonds share a title: 2024_19 and 2021_06.
- [ ] 2021_08 and 2023_13 partial; 2022_15 placeholder series; 2020_03 undecoded list IDs; 2020_06 media count.
- [ ] 873 leaf objects with no media.
- [ ] Five archival fields blank on every CollectiveAccess node.
- [ ] 520 sheet-vs-PROD text differences awaiting archivist review.
- [ ] Bad and unresolved parents (about 73 / 40 / 135).
- [ ] Subject terms without authority links: archivist decision (no automatic reconcile any more).
- [ ] Redirect loose ends. → [Redirects](/docs/migration/redirects/)
