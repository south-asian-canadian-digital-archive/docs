---
title: Config management
description: config/sync, drush cim on every deploy, and what config does not carry.
tags: [drupal]
sidebar:
  order: 2
---

## Rules

- Drupal config lives in `drupal/rootfs/var/www/drupal/config/sync` and is **baked into the image**.
- **Every deploy runs `drush cim -y`.** It overwrites the database and **deletes** config that
  isn't in `config/sync`. UI changes on PROD are reverted on the next deploy.
- Run `drush config:status` before and after any work. It must end at "No differences".
- To change config: change it on DEV in the UI, export it at once (`drush cex`, or
  `drush config:get <name> --format=yaml > config/sync/<name>.yml` for one item), review the
  YAML, commit. Don't hand-write YAML and import it.
- Commit unrelated drift separately from your own change.
- `cex` strips YAML comments, so document decisions in these docs, not in config files.
- If someone changed PROD through the UI, capture it before the next deploy:

```
docker compose exec drupal drush config:status
docker compose exec drupal drush cex -y --destination=/tmp/prod-config
docker compose cp drupal:/tmp/prod-config ./prod-config
```

## Settings that come from the environment

`iiif_server`, the broker URL, the Solr connector and the JWT key path are overridden in
`settings.php` from the container environment (`assets/patches/default_settings.txt`). The
values stored in config are placeholders. Don't "fix" them in `config/sync`; check the
effective value with `drush cget <name> --include-overridden`.

## Modules that must stay out of config

DEV-only modules (`skos_export`, `vocbench_sync`, debugging modules) are excluded with
`config_exclude_modules`, fed by `DRUPAL_CONFIG_EXCLUDE_MODULES_*` variables that each DEV
overlay sets. **Never put a DEV-only module in `core.extension.yml`**; `cim` on PROD fails.

## Deleting a content type or field

Deleting a bundle or field storage **cascade-deletes every config entity that depends on it**,
silently. On 2026-08-04 deleting one content type wiped the search view, all facets and 43
blocks. Before deleting, run `grep -rl field_<name> config/sync/`. Afterwards run
`drush config:status`: many "Only in sync dir" rows mean collateral damage. Restore it with a
partial import of only those files, not a full `cim`.

## What `cim` does NOT carry

These are **content or state**. Recreate them per environment.

| Thing | How it gets onto an environment |
|---|---|
| Hero background media | `sacda_modules` deploy hook `pin_hero_media` (runs in `drush deploy:hook`) |
| Exhibit nodes | By hand on each environment |
| Embedded exhibit GitHub token and webhook secret | State, set on `/admin/config/services/embedded-exhibits` per environment |
| `fedoraadmin` on uid 1 | `make fedora-grant` (runs on every deploy) |
| Roles for other users (`fedoraadmin` for ingest accounts) | `drush user:role:add` |
| Team members, media items, supplement pages, `/about` and `/newsletter` nodes | Seed script in the theme, Workbench, or by hand |
| Main menu links, URL aliases, redirects | By hand or Workbench |
| Place lookup table | `drush sacda-place:sync-authority` (needs dumps) |
| Thesaurus term migration | `scripts/thesaurus-migrate.php` |
| Collection → archival component conversion | `scripts/migrate-collections.sh` (done on PROD 2026-11-16) |
| Missing file hashes | `scripts/backfill-file-hashes.php` |
| Bundle field map | Derived state; `make rebuild-bundle-field-map` (runs on every deploy) |

Fixes of this kind go in `scripts/`, with a note that they must run on each environment.

## Deploy steps that exist because of past breakage

- **`legacy-modules-uninstall`** uninstalls the old `sacda_hero`/`sacda_exhibits`/`sacda_search`
  modules and, since 2026-11-24, `authority_resolver`, before the new image removes their code.
  It is idempotent. Keep it until every environment has deployed past the removal.
- **`rebuild-bundle-field-map`** clears ghost bundles from the persistent field map.
- **`custom-modules-enable`** is belt-and-braces; on PROD it should no-op.
- **`fedora-grant`** runs `drush user:role:add fedoraadmin admin`.
