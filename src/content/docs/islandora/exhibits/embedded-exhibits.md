---
title: Embedded exhibits
description: Exhibits built in their own GitHub repos and published into Drupal pages by a signed webhook.
tags: [svelte, drupal, github-actions]
sidebar:
  order: 0.6
---

Since December 2026, new exhibits are **embedded**: built in their own repository and shown
inside a normal Drupal page, between the site header and footer, without an iframe. The six
older exhibits are still static builds; see [Exhibit hosting](/docs/islandora/exhibits/hosting/).

## Pieces

| Piece | Repo | What |
|---|---|---|
| `embedded_exhibits` | `embedded_exhibits` (submodule of `isle`) | Drupal module: field type, webhook, release store, Drush commands |
| Exhibit template | `exhibit-template` | "Use this template" repo: Svelte pages rendered to HTML at build time, CI commits `dist/` to the `build` branch |
| First exhibit | `hdsa-exhibit` | The HDSA timeline exhibit, built from the template; vendors the player from `timeline-ng` |

## How it works

1. An Exhibit node has an **Embedded exhibit** field: a GitHub repo (`owner/name`) and its
   build branch (default `build`).
2. On save, the site creates a push webhook on the repo (needs the GitHub token), downloads
   the head of the build branch, checks it and publishes it.
3. Each push to the build branch calls `/embedded-exhibits/github`. The site checks the
   HMAC signature, then downloads and publishes the new head.
4. Each page is placed in a **declarative shadow root**, so the text is in the HTML (search
   engines and link previews see it) and the exhibit's CSS and the site's CSS can't affect
   each other. The exhibit's script then hydrates the page.
5. Pages after the first live under the node's alias: `/exhibits/<slug>` is the first page,
   `/exhibits/<slug>/chapter-1` the next.

Releases are stored in `public://embedded_exhibits/<repo>/<commit>/`; the last few (default 3)
are kept for rollback.

## Start a new exhibit

1. Create a repo from `exhibit-template` in the SACDA org.
2. Set `tag`, `title` and `description` in `exhibit.config.js`. The tag must be unique.
3. Replace the pages in `src/pages/`. Use `href()` and `asset()` from `src/lib/exhibit.ts`;
   never write `/exhibits/...` or root-absolute asset paths.
4. Push to `main` and check the **Build exhibit** action passes.
5. On the site, create an Exhibit node, fill the Embedded exhibit field and set the URL alias.

## Operate it

```bash
drush embedded-exhibits:status                 # (exs) what is live
drush embedded-exhibits:deploy owner/name      # (exd) publish the head of the build branch
drush embedded-exhibits:provision owner/name   # (exp) create or update the webhook
drush embedded-exhibits:rollback owner/name    # (exrb) one release back; --to=<commit>
drush embedded-exhibits:purge owner/name       # delete releases of an unlinked exhibit
drush embedded-exhibits:run-queue              # run queued deploys now
```

Settings: `/admin/config/services/embedded-exhibits` (allowed GitHub accounts, token,
releases kept). A rollback lasts until the next push; to stay on an old version, revert in
the exhibit repo.

## Per environment

- The **GitHub token and the webhook secret are stored in state, not config**, so `cim`
  never carries them. Set them on each environment's settings page, or in `settings.php`
  from environment variables. Use a fine-grained token limited to the exhibit repos with
  *Webhooks: read and write* and *Contents: read*.
- Exhibit nodes are content: create them on each environment.

## Security

The exhibit's HTML and JavaScript run on the site's own origin with the visitor's session.
Treat push access to an exhibit repo like permission to add JavaScript to the site:
allow only org accounts, and add an **organisation ruleset** that blocks force pushes and
deletion on the default and `build` branches (the module no longer creates branch rules).
