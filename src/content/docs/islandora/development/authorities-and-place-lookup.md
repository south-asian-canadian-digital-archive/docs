---
title: Authorities and place lookup
description: How authority links reach terms, and the Getty TGN / CGNDB place lookup tool.
tags: [drupal, php]
sidebar:
  order: 5
---

## Subject authority links

Authority links (`field_authority_link`) are **content**, not config.

- They reach terms only through a separate Workbench `create_terms` task that runs
  **before** the items, never through `field_subject` on the item rows.
- `sacda_thesaurus` (the SACDA Thesaurus, `field_sacda_thesaurus`) is never matched
  against LCSH or any other external authority.
- The `authority_resolver` module and the `authority-reconcile.sh` /
  `extract-authority-pairs.py` scripts were removed on 2026-11-23. Links applied by the
  reconcile runs in September 2026 (about 1,240 of 1,953 subject terms on PROD) stay.

## Place lookup

An internal tool for research assistants: `/admin/content/places/lookup`, permission `use place lookup`. Type a place, get Getty TGN and CGNDB candidates plus whether a matching `geo_location` term exists, then copy the authority ID into the ingest sheet. The module README (`isle-modules`) explains the search layering and the data quirks in depth.

**On prod it's empty: 0 rows.** The dumps were only ever mounted in `docker-compose.dev.yml` (`./place-dumps:/opt/place-dumps`). Nothing mounts them on prod, and the original dump files are on the previous maintainer's machine.

To populate prod:

1. Download the dumps into a host dir, e.g. `place-dumps/` in the server checkout:
   - `tgn_xml_0126.zip` (3.2 GB) from `tgndownloads.getty.edu/VocabData/`
   - `cgn_canada_csv_eng.zip` (15 MB) from `ftp.maps.canada.ca/pub/nrcan_rncan/vector/geobase_cgn_toponyme/prov_csv_eng/`
2. Add a bind mount for the drupal service in `docker-compose.yml` (committed): `./place-dumps:/opt/place-dumps:z,ro`. Then deploy.
3. Import:

```
docker compose exec drupal drush sacda-place:sync-authority
docker compose exec drupal drush sacda-place:status
```

   About 5 minutes. Opening the TGN zip costs about 1.2 GB of RSS outside PHP's heap, so do it when the box is quiet.
4. Refresh quarterly. Run `sacda-place:sync-local` nightly if RAs are actively using it.

Known coverage gaps: TGN lacks some Punjab villages (e.g. Anandpur Sahib); nation-level records are excluded by design.

Getty attribution in the page footer is required (ODC-By). The CGNDB advisory about offensive historical terminology is inline on purpose. Keep both.

`geo_location` currently has 144 terms. Almost none carry authority links yet, which is why local matching is by name.
