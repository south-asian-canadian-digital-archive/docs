---
title: Derivatives and Fedora
description: How thumbnails, service files, OCR and Fedora sync work, and the rules that keep them working.
tags: [fedora, islandora, java]
sidebar:
  order: 9
---

## How it works

When media is saved, Drupal fires context reactions, which put messages on ActiveMQ. Alpaca
consumes them and calls a microservice, which PUTs the result back to Drupal. Milliner
mirrors nodes and media into Fedora.

| Service | Produces | Notes |
|---|---|---|
| houdini | Image Service Files and thumbnails, PDF thumbnails | SACDA libvips build (`houdini-vips` on GHCR). Service Files are pyramid TIFF, JPEG Q85. Thumbnails are 500 px WebP **made from the Service File** |
| homarus | Video/audio Service Files | ffmpeg; serial and slow |
| hypercube | OCR (text and hOCR) | SACDA libvips build (`hypercube-vips`). Runs only where `sacda_ocr` says the item has text, in the item's languages |
| fits, crayfits | Technical metadata | |
| triplet | IIIF Image API (not a derivative) | Replaced Cantaloupe in November 2026. Reads `public://` read-only |

houdini and homarus are scyllaridae (Go) services, not Crayfish. Manifests are IIIF
Presentation 3 and only have canvases where a **Service File** exists.

Media-use terms (tids are PROD's; match by name elsewhere): Original File, Service File,
Thumbnail, Extracted Text.

## Throttling

Derivatives used to starve visitors on PROD's 2 cores. Since 2026-11-16 `main` has:

- **CPU caps** per derivative service, sized for PROD. Override per host in `.env`
  (`HOUDINI_CPUS`, `HOMARUS_CPUS`, `HYPERCUBE_CPUS`, `FITS_CPUS`, `CRAYFITS_CPUS`, `TRIPLET_CPUS`).
- **Synchronous Alpaca derivative queues**, houdini with one consumer.
- **Traefik `inFlightReq`**: pipeline traffic 12 at once (above what Alpaca sends, because a
  rejected PUT is retried with an empty body and the derivative is lost), Workbench 1 (extra
  requests get 429; Workbench configs retry 429).
- **A pause switch**: `ALPACA_DERIVATIVES_ENABLED=false` in `.env`, then
  `make up-workers`, stops every derivative consumer. Messages wait in ActiveMQ.

`make deploy` runs `up-workers`, so compose changes to these services apply on deploy.

## Expected gaps (not bugs)

- Audio has no thumbnail.
- PDFs / Digital Documents have no Service File.
- Compound Object and Paged Content parents have no media of their own.
- Items whose metadata says they have no text get no OCR.

## Rules

1. **Processing is serial.** Bulk-ingest video in the evening.
2. **Alpaca has no dead-letter queue.** The 15-minute `backfill-image-derivatives.sh` cron is
   the safety net ([Scheduled jobs](/docs/islandora/operations/scheduled-jobs/)).
3. **Re-saving media regenerates nothing** unless the file changed.
4. **filehash must keep `sha1: true`.** Islandora skips re-dispatch on a file re-save only when
   the sha1 is unchanged; without it every job ran 2–3 times. `autohash` is off;
   `scripts/backfill-file-hashes.php` fills missing hashes without saving files.
5. **Derivatives fired from plain `drush` run as anonymous** and the write-back 403s. Switch to
   uid 1 first (`account_switcher`). Use `scripts/rebuild-media-derivatives.php` or
   `scripts/backfill-fire-derivative.php`.
6. **Fedora needs the literal `fedoraadmin` role** in the JWT. `administrator` isn't enough.
   It's a user role (content), so grant it on each environment.
7. **JWT expiry is 24h**, because audio transcodes queue for hours.
8. **`conf/homarus/scyllaridae.yml` overrides the image's file.** Diff it before debugging A/V.
9. **Any JVM service that calls `https://${DOMAIN}` needs `CERT_PUBLIC_KEY` and
   `CERT_AUTHORITY`**, or its truststore is empty: curl works and Java fails.

## Fedora sync gaps

| Gap | Window | Size | Status |
|---|---|---|---|
| Milliner/FITS incident | 2026-09-22 → 09-28 | ~3.2k media RDF | `resync-fedora.sh` was scheduled for 09-30; completion not recorded |
| Ingest account lacked `fedoraadmin` | ~2026-08-04 → 08-18 | ~4,256 objects | Not backfilled |

Drupal is the source of truth for the public site. These gaps matter for preservation. The
fix is a Drupal-vs-Fedora count comparison, then re-firing the Index reactions as uid 1.

## Planned: originals in Fedora

Storing every original in Fedora is deferred to the storage rework. When it comes: have
Workbench create originals as `file` media (`fedora://`), **don't** switch
`field_media_image` to Fedora (it also holds Service Files and thumbnails that Triplet reads
from `public://`; every tile would 404). Existing originals need a per-environment conversion.
