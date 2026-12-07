---
title: Exhibit hosting
description: The six static exhibit sites, how they are routed and built, and the /static drop folder.
tags: [nginx, sveltekit, php]
sidebar:
  order: 0.5
---

There are two kinds of exhibit:

- **The six legacy exhibits** below: static builds served by the `exhibits` nginx container
  straight off `/data/exhibits`. Drupal doesn't render them.
- **Embedded exhibits** (from December 2026): built in their own repo and published into a
  Drupal page. All new exhibits use this. See [Embedded exhibits](/docs/islandora/exhibits/embedded-exhibits/).

`/exhibits` (the listing page) is Drupal: a View of `exhibit` nodes.

## The six

Slugs are frozen: they match the legacy `sacda.ca/exhibits/*` links.

| URL | Repo | Build |
|---|---|---|
| `/exhibits/km` | `komagata-maru-exhibit` | legacy PHP, flattened (keeps `.php` filenames) |
| `/exhibits/disenfranchisement` | `disenfranchisement-exhibit` | legacy PHP, flattened |
| `/exhibits/union-zindabad` | `union-zindabad-exhibit` | SvelteKit `adapter-static` |
| `/exhibits/legal-history` | `legal-history-exhibit` | SvelteKit |
| `/exhibits/sacmbc` | `muslims-in-bc-exhibit` | SvelteKit |
| `/exhibits/emergence` | `emergence-movie-exhibit` | SvelteKit (SPA fallback); builds `sacda-exhibits-common` from source |

Builds are post-processed so they keep working after the `sacda.ca` cutover (`34e59c4`,
`scripts/fix-exhibit-assets.sh`).

## Routing

- `conf/traefik/exhibits.yml` matches **each slug explicitly** at priority 1100. A blanket
  `PathPrefix(/exhibits)` would swallow the Drupal listing and the embedded exhibits.
- nginx (`conf/exhibits/nginx.conf`) serves `/data/exhibits` read-only and serves `.php` as `text/html`.

## Update a legacy exhibit

Push to the exhibit repo's `main`, then on the server:

```
./scripts/deploy-exhibits.sh union-zindabad
./scripts/deploy-exhibits.sh
```

The first form rebuilds one exhibit; the second rebuilds all six.

**Don't add new exhibits this way.** Use [Embedded exhibits](/docs/islandora/exhibits/embedded-exhibits/).

## Exhibit nodes

- They're content, so `cim` doesn't carry them. `restore-exhibits.sh` was removed on
  2026-11-09 (the one-time restore was done; it is in git history). Create or fix exhibit
  nodes by hand on each environment.
- DEV has no static builds. Its exhibit nodes link out to PROD with `field_external_url`
  (`https://sacda.ufv.ca/exhibits/<slug>`).
- The homepage "Featured Exhibits" block shows promoted exhibit nodes that have a thumbnail.
  Thumbnails must use the `media_thumbnail` formatter.

## Dead code to remove

`isle-modules` still ships the abandoned Shadow DOM exhibit viewer
(`src/Controller/ExhibitController.php`, `js/sacda-exhibit.js`,
`templates/sacda-exhibit.html.twig`, `exhibits/`, and the `/exhibits/{node}` and
`/exhibits/{node}/assets/{path}` routes). `embedded_exhibits` replaced it with *declarative*
shadow DOM rendered at build time, which avoids the hydration problem that killed the old one.

## `/static/`

A drop folder served verbatim from the server checkout's `static/` (for example
`/static/update.ps1` and `/static/update.sh`, the ingest machines' updaters). Since
2026-11-24 git ignores everything in `static/` except those update scripts.
