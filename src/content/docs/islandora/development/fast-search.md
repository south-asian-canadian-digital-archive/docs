---
title: Fast search (/search)
description: 'How the Svelte search page works, what you can change from the Drupal admin alone, and which files to edit for everything else.'
tags: [svelte, drupal, solr, nginx, traefik]
sidebar:
  order: 5
  label: Fast search (/search)
---

`/search` is the site's main search and browse page. It is built by the custom module
**`sacda_fast_search`**: a small JSON API over the Solr index plus a Svelte 5 app that
draws the page in the browser. This page explains how it works, what you can change in
the Drupal admin without touching code, and where to edit files for everything else.

For the operations side (why it was rebuilt, the measurements, thumbnails, rate limits)
see [Search](/docs/islandora/operations/search/).

:::note[Where the code lives]
The module is in the `isle` repository itself, **not** in a submodule:
`drupal/rootfs/var/www/drupal/web/modules/custom/sacda_fast_search/`. A copy is
published as the public repo `isle-fast-search`, but `isle` is the source of truth.
Paths below are relative to that module folder unless they start with `web/` or the
repository root.
:::

## 1. What it is and why

Before 2026-10-29, `/search` was the stock Islandora setup: a Search API view
(`solr_search_content`, display `page_1`) with Facets blocks and the advanced_search
module. Every uncached request built entities, facet blocks, render arrays and Twig,
about 0.13 CPU-seconds of PHP per request on DEV, while the Solr query itself took 2 to
4 ms. Crawlers walking facet combinations could fill all of PROD's php-fpm workers and
take the site down.

The fast search keeps the same index, the same URLs and the same look, but:

| | Stock view (now at `/search-legacy`) | Fast search (`/search`) |
|---|---|---|
| Page HTML | Rendered by Drupal per request | One static file for every anonymous visitor, served by nginx with no PHP |
| Results and facets | Views + Facets render arrays + Twig | `/api/search` JSON: Solr plus a few flat SQL queries, no entity loads |
| Drawing | Server-side Twig | Svelte in the browser, emitting the theme's own markup and classes |
| PHP CPU per request (DEV) | about 0.13 s | about 0.024 s |
| URL format | `f[n]=alias:value`, `a[n][c\|f\|i\|v]`, `sort_by`, `sort_order`, `items_per_page`, `display`, `page` | identical, so old links keep working |

The important design choice: **the fast search reads Drupal's existing configuration
instead of copying it.** The facets, their order and labels, the sorts, the pager and
the keyword fields all come from the same view, facet and block config that drove the old
page. That is why many changes need no code (section 3).

Deliberate differences from the old page: "or … is not" keyword rows work (the old view
answers them with a 500), the results header uses two rows on phones, and highlighted
excerpts are never fetched.

## 2. How it works

### The pieces

| Piece | What it does |
|---|---|
| Route `/search` (`sacda_fast_search.page`) | `FastSearchController::page()` returns an empty `<div id="sacda-fast-search">`, the JS library and `drupalSettings.sacdaFastSearch` (pager, sorts, keyword fields, display modes). The page title comes from the view |
| Block layout | Drupal renders the page with the theme's `page--search` template and the normal block layout. `hook_block_view_alter()` in `sacda_fast_search.module` swaps three kinds of blocks for empty mount points ("slots"): the advanced search block, the result pager block, and every facet block of the search view's facet source. Other blocks render as usual |
| Static shell | `drush sacda-fast-search:shell` (and Drupal cron) renders `/search` as an anonymous user and writes it to `/var/www/drupal/search-shell/index.html`, a Docker volume shared with the `exhibits` nginx |
| Traefik router `search-shell` | Sends anonymous `GET`/`HEAD /search` (no Drupal session cookie) to the `exhibits` nginx, which serves that file (`conf/exhibits/nginx.conf`, `location = /search`). If the file is missing, nginx proxies to Drupal instead |
| Traefik router `search` | Logged-in users' `/search`, and all `/api/search` calls, go to Drupal with the `ratelimit-fast-search` limit. Four or more stacked facets (`f[3]`) hit the stricter `search-deep` router |
| Route `/api/search` (`sacda_fast_search.api`) | `FastSearchController::api()`: one Search API query against `default_solr_index`, then flat SQL for titles, parents, models, descriptions, thumbnails and term names. Returns JSON |
| Svelte app (`ui/` → `dist/`) | Reads the URL, calls `/api/search`, mounts each part where its slot was, and keeps the URL in sync with `history.pushState` |

### Request flow

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant T as Traefik
  participant N as exhibits nginx
  participant D as Drupal (sacda_fast_search)
  participant S as Solr
  B->>T: GET /search?f[0]=resource_type:12
  alt anonymous (no session cookie)
    T->>N: router search-shell
    N-->>B: search-shell/index.html (same file for every query string)
  else logged in
    T->>D: router search
    D-->>B: live render of the same page
  end
  B->>B: fast-search.js mounts the app into the slots
  B->>T: GET /api/search?f[0]=resource_type:12
  T->>D: router search (ratelimit-fast-search)
  D->>S: Search API query (filters, facets, sort, page)
  S-->>D: result ids + facet counts
  D->>D: flat SQL: titles, parents, model, description, thumbnail, term names
  D-->>B: JSON {total, page, perPage, results, facets}
  B->>B: Svelte draws results, pager and sidebar
```

The shell contains no results: the app reads the query string in the browser, so one
file answers every `/search` URL.

### The API

`GET /api/search` takes the same query string as `/search` and returns:

```json
{
  "total": 1234, "page": 0, "perPage": 15,
  "results": [
    { "nid": 1, "title": "…", "url": "/islandora/object/…", "model": "Image",
      "memberOf": "Parent title", "description": "first 400 characters…",
      "descriptionTrimmed": true,
      "image": { "src": "/sites/default/files/styles/thumbnail/…", "alt": "", "width": 100, "height": 75 } }
  ],
  "facets": [
    { "alias": "resource_type", "block": "sacda_resourcetype", "label": "Resource Type",
      "widget": "checkbox", "active": false, "softLimit": 5, "more": 12,
      "showMore": "Show more", "showLess": "Show less", "showCount": true,
      "items": [ { "value": "12", "label": "Text", "count": 40, "active": false, "children": [] } ] },
    { "alias": "year", "widget": "year_range", "min": null, "max": null,
      "labels": { "min": "From", "max": "To", "apply": "Apply" } }
  ]
}
```

- `?facet=<alias>` returns only that facet's full value list and no results. The app
  uses it for "Show more" (with the current query) and for the per-facet filter box
  (with no query, to list every value in the repository; values outside the current
  results show a count of 0).
- The query always limits results to the `archival_component` and `islandora_object`
  bundles and to published nodes. Access is checked by Search API's `content_access`
  processor, as on the old page.
- Keyword rows (`a[n][…]`) are applied by advanced_search's own Solr event subscriber,
  so matching and relevance are the same as on the old page. `OrNotTermsSubscriber`
  then rewrites "or … is not" rows, which advanced_search itself rejects.
- Errors advanced_search raises (for example an unknown conjunction) come back as
  HTTP 400 with `{"error": "…"}`, which the app shows above the results.

### Caching

| Layer | What is cached | Cleared by |
|---|---|---|
| Static shell | The whole page layout and `drupalSettings` | `drush sacda-fast-search:shell`, `make deploy`, or Drupal cron (automated cron, at most every 3 hours) |
| nginx | `Cache-Control: public, max-age=60` on the shell | 60 seconds |
| Drupal page cache (`/api/search`) | One JSON response per query string and permission set | Cache tags: any index change (`search_api_list:default_solr_index`), the nodes in the results, their stored thumbnails, block, facet, view and advanced_search config |
| Browser (the app) | Every response for the life of the page, so Back/Forward is instant | Reloading the page |

### The sidebar (facets)

`FastSearchController::facetBlocks()` builds the list of facets:

1. Load the **enabled** blocks in the `sacda` theme's **`filters`** region, sorted by block
   weight.
2. Keep only `facet_block:*` blocks whose facet's source is the search view
   (`search_api:views_page__solr_search_content__page_1`). The `*_swc` facets in the same
   region belong to collection pages and are skipped.
3. Each facet is keyed by its **URL alias** and labelled with the **block title** (not the
   facet's own name).

For each facet the API reads these settings and the app follows them:

| Setting | Where it comes from |
|---|---|
| Order in the sidebar | Block weight in the `filters` region (the slot sits where the block sits) |
| Label | Block title |
| Values per request | Facet's hard limit; 0 means all |
| Minimum count sent to Solr | Facet's minimum count (values with 0 hits are dropped from the response anyway) |
| AND / OR between ticked values | Facet's query operator |
| Show counts | Widget setting "Show the amount of results" |
| How many values show before "Show more" | Widget soft limit; also turns on the "Filter…" box |
| "Show more" / "Show less" text | Widget soft-limit labels |
| Value order | The facet's sort processors (active first, count, display value, raw value), in their weight order and direction |
| Nesting | "Use hierarchy" on the facet (term parents) |
| Show only the selected value at a level | "Hide inactive siblings" processor |
| Term names instead of term IDs | The **`translate_entity`** processor. Any facet that has it is treated as holding term IDs, and the API looks the names up. Without it, the raw indexed value is shown |
| Long labels cut short | advanced_search's "facet truncate" setting (now 32 characters) |
| Year range widget | A facet whose widget is `year_range` (from `sacda_modules`) becomes the From/To box; its labels come from the widget settings. The URL value is `year:(min:1980,max:1990)` |

Any other widget type is drawn as a checkbox list. Processors not in the table above are
ignored.

When a box is ticked the server re-sorts the list (active first), but the app keeps each
value in the place it was first shown, so the list does not jump around. The whole sidebar
hides when no facet has values, and a "Clear all" link appears while any facet is
selected (`ui/src/lib/layout.svelte.js`).

### Results, sorting and paging

- **Result cards** show the title (linked to the node's path alias), the parent titles
  (`field_member_of`), the model term name, and the first 400 characters of
  `field_description` with a "more" link. Nodes whose model contains "Collection" get a
  folder badge. Grid and list are both rendered; the wrapper class decides which shows,
  as in the theme's Twig.
- **Thumbnails** come from the `sacda_thumbnail` table that `sacda_modules`'
  `StoredImageDiscovery` maintains (collections borrow a child's image), shown through
  the `thumbnail` image style. Nodes with no stored row are computed once on first view.
  Nodes with no image get an icon by model (`MediaPlaceholder.svelte`).
- **Sorting**: the dropdown lists every **exposed sort** on the view, each as ascending
  (↓) and descending (↑), labelled with the sort's exposed label. The default is
  relevance. The sort's ID is used as the index field to sort on.
- **Paging**: items per page, its options, the pager type (full, mini or none) and the
  number of page links all come from the view's pager settings.
- **Display modes and keyword fields**: grid/list switches and the default mode come from
  advanced_search's settings; the keyword field list comes from the advanced search block
  placed on the view (`sacda_solrsearchcontentadvancedsearchforsearchpage`), labelled with
  the index field labels, plus the "all fields" option.

### How it relates to the collection pages

Collection pages do **not** use the fast search. They use the view's `block_1` display
with the old server-side Twig facets: the `*_swc` facet blocks, which sit in the same
`filters` region, with the patched `searchbox_checkbox` widget. Their facets are a
separate set of facet entities (source `views_block__solr_search_content__block_1`), so
changing a `/search` facet does not change the collection pages, and the other way
round. Several `/search` facets share their URL alias with the matching `*_swc` facet (for
example `subject_topical_swc`), so a filter URL means the same thing on both.

## 3. Changes you can make in Drupal alone

:::caution[Make the change on DEV, then export and commit it]
Everything in this section is **configuration**. `make deploy` runs `drush cim`, which
overwrites the database from `config/sync`, so a change made only on PROD is lost at the
next deploy. Make it on DEV, run `drush config:status`, export (`drush cex` or a targeted
`config:get`), commit to `dev`, and let it reach PROD with the next release. See
[Config management](/docs/islandora/operations/config-management/).
:::

:::tip[Anonymous visitors see layout changes only after the shell is rebuilt]
The facet labels, values and counts come from `/api/search` and change at once. But
**which facets appear, their order, and the pager, sort and keyword settings** are baked
into the static shell. Until it is rebuilt, anonymous visitors keep the old layout (and a
new facet has no slot, so it does not appear). After any change below, run:

```bash
docker compose exec -T drupal drush sacda-fast-search:shell
```

Deploys do this automatically; on PROD the deploy after your config commit takes care of it.
Logged-in users always see the live page.
:::

### Add, remove or reorder facets

The sidebar **is** the block list of the `filters` region of the `sacda` theme.

- **Reorder**: `/admin/structure/block/list/sacda` → drag the facet block within
  **Filters** (or use "Show row weights") → Save blocks.
- **Remove** a facet from `/search`: on the same page, **Disable** its block (or move it to
  "None"). A disabled block is skipped by the API too.
- **Add an existing facet**: "Place block" next to **Filters** → choose the facet block →
  leave visibility empty → Save. The facet must belong to the search view's facet source
  (see below).
- **Create a new facet**: `/admin/config/search/facets` → **Add facet** → facet source
  **"View Solr search content, display Page"** (`views_page__solr_search_content__page_1`)
  → pick the index field → set a URL alias → Save. Then configure it (next section) and
  place its block in **Filters**.
  - If the field holds **taxonomy term IDs** (an integer field such as
    `field_resource_type`), enable the **"Transform entity ID to label"** processor
    (`translate_entity`) so names show instead of numbers, and keep the minimum count
    at **1**.
  - If the field is indexed as the term **name** (a string such as
    `field_subject:entity:name`), do not add `translate_entity`.
  - If the field is not in the index yet, add it first (below).

Do not place a `*_swc` facet here expecting it on `/search`: it belongs to the collection
pages' source and the fast search ignores it.

### Rename a facet

Edit the **block** title, not the facet: `/admin/structure/block/list/sacda` → the facet
block's **Configure** → **Title** → Save. (The facet's own name at
`/admin/config/search/facets` is only used if the block has no title.)

### Facet settings

`/admin/config/search/facets/<facet id>/edit`:

- **Widget settings**: "Show the amount of results" (counts), **soft limit** (values shown
  before "Show more"; 0 turns off both the limit and the filter box), the "Show more" and
  "Show less" labels.
- **Sort processors**: "Sort by active state", "Sort by count", "Sort by display value",
  "Sort by raw value". Enable, set direction, and drag their weights to set priority; the
  first one that tells two values apart wins.
- **Hard limit**, **minimum count**, **operator** (OR: any ticked value; AND: all).
- **Use hierarchy** and **Hide inactive siblings** (for hierarchical vocabularies).

:::danger[Minimum count: 0 only on string facets]
String facets (values indexed as names) use `min_count: 0`. **Facets on integer term-ID
fields must stay at 1.** Solr rejects `facet.mincount=0` on point (integer) fields and the
**entire search returns 500**, on both `/search` and `/api/search`. Today the integer facets
are `resource_type`, `archival_level` and `subject_name__person`. Check a field's type at
`/admin/config/search/search-api/index/default_solr_index/fields` before changing this.
:::

The facet's URL alias (`/admin/config/search/facets/<id>/settings`) is the `f[n]=alias:…`
key. Changing it breaks every saved or linked URL that uses the old alias, so avoid it.

Label truncation is global: `/admin/config/search/advanced` → facet truncate length.

### Add a field to the index (and reindex)

1. `/admin/config/search/search-api/index/default_solr_index/fields` → **Add fields** →
   pick the field (for a term reference, choose the term **Name** to get a string field, or
   the reference itself for term IDs) → Save.
2. Reindex. New fields are empty until every item is reindexed:

```bash
docker compose exec -T drupal drush search-api:reset-tracker default_solr_index
docker compose exec -T drupal drush search-api:index default_solr_index
```

   On a small DEV box this is a heavy job; run it when nothing else is processing. On PROD
   the reindex is a per-environment step after the deploy that adds the field (the index
   config arrives with `cim`, the data does not).
3. Create a facet on it, or add it to the keyword fields (below).

### Fields, boosts and result order

- **Keyword field list** (the "field" select in each search row):
  `/admin/structure/block/list/sacda` → **Configure** the "Advanced Search for search
  page" block (region Content above) → tick the fulltext fields. The labels come from the
  index field labels.
- **What "Keyword" (all fields) searches**: `/admin/config/search/advanced` → query
  fields. Empty (today) means every indexed field except booleans. The "Keyword" label
  and the all-fields option are set there too.
- **Boosts**: the index fields page has a **Boost** column (`title` is 8 today), but
  advanced_search builds its own Solr query-field list without boosts, so these weights do
  not reliably change keyword ranking on `/search`. Ranking changes need code (section 4).
- **Sort options**: `/admin/structure/views/view/solr_search_content/edit/page_1` →
  Sort criteria. Every **exposed** sort appears in the dropdown with its exposed label
  (relevance, title and year today). A new sort must be on an index field; its ID is the
  field it sorts by. Override the sorts for `page_1` only if you mean to.
- **Default order**: relevance, whenever no `sort_by` is in the URL. This is in code.

### Paging, display and title

On the view (`/admin/structure/views/view/solr_search_content/edit/page_1`), under
**Pager**: items per page (default), "Expose items per page" and its options (15, 60, 120
today), pager type (Full, Mini, or Display all / some for no links) and the number of
page links. The view's **title** is the page title.

At `/admin/config/search/advanced`: grid and list display on or off, and the default
display mode.

### Other blocks on the page

Any other block placed for the search page (for example in Content above or Content,
limited with the Context "view inclusion" condition to the `solr_search_content` page)
shows up on `/search` as normal Drupal content. The fast search counts `/search` as that
view for the condition.

## 4. What needs a file change

| You want to change | Edit |
|---|---|
| Result card markup: what fields show, badge, layout of grid and list cards | `ui/src/components/ResultCard.svelte` (and `MediaPlaceholder.svelte` for the no-image icons) |
| A new field on result cards | Add it to the SQL and the `rows()` output in `src/Controller/FastSearchController.php`, then show it in `ResultCard.svelte` |
| Description length (400) or thumbnail image style (`thumbnail`) | Constants `DESCRIPTION_LENGTH`, `THUMBNAIL_STYLE` in `FastSearchController.php` |
| Which bundles are searched (`archival_component`, `islandora_object`), the index, the view or facet source | Constants `BUNDLES`, `INDEX`, `VIEW`, `DISPLAY`, `FACET_SOURCE`, `THEME` in `FastSearchController.php` |
| Default sort when none is picked (relevance) | `order()` in `FastSearchController.php` and `get order()` in `ui/src/lib/search.svelte.js` |
| A new kind of facet widget (date slider, dropdown, tag cloud…) | New component in `ui/src/components/`, a branch in `FacetBlock.svelte`, and a matching branch in `facetsOut()` (and `api()` for filtering) in `FastSearchController.php`. The year range is the example to copy |
| Support for another facets processor | `facetsOut()`, `comparator()` or `tree()` in `FastSearchController.php` |
| Facet list behaviour: "Show more", filter box, stable order | `ui/src/components/CheckboxFacet.svelte`, `FacetItem.svelte`; `stableFacetItems()` in `ui/src/lib/search.svelte.js` |
| Facet block markup (the collapsible `<details>`) | `ui/src/components/FacetBlock.svelte` |
| Advanced search form (rows, and/or, is/is not, buttons) | `ui/src/components/AdvancedSearch.svelte` |
| Results header: per page, grid/list, sort select, phone layout | `ui/src/components/ResultPager.svelte` (its `<style>` block is the phone layout) |
| Page links | `ui/src/components/Pager.svelte`, `ui/src/lib/pager.js` |
| "Displaying 1 - 15 of N" | `ui/src/components/ResultSummary.svelte` |
| Loading and error messages | `ui/src/components/Results.svelte` |
| Sidebar hiding and "Clear all" | `ui/src/lib/layout.svelte.js` |
| URL format, state, fetching, client cache | `ui/src/lib/search.svelte.js` |
| Where parts mount | `ui/src/main.js` and `sacda_fast_search_block_view_alter()` in `sacda_fast_search.module` |
| API shape (JSON fields, `?facet=`) | `api()` and `facetsOut()` in `FastSearchController.php`, and every component that reads them |
| Keyword relevance (field weights in the Solr query) | advanced_search builds the query; adjust it with a Solr event subscriber like `src/EventSubscriber/OrNotTermsSubscriber.php` (which already runs after it) |
| Keyword query behaviour ("or … is not") | `src/EventSubscriber/OrNotTermsSubscriber.php` (the rest is advanced_search) |
| Which settings reach the browser | `settings()` in `FastSearchController.php`, `configure()` in `search.svelte.js` |
| Page frame: header, footer, sidebar column, region layout | The theme (submodule `isle-theme`): `templates/page/page--search.html.twig`, `templates/components/results-layout.html.twig`, `templates/layout/region--filters.html.twig` |
| Colours, spacing, fonts of results and facets | The theme's Tailwind CSS (`src/css/`) first; `ui/`'s scoped `<style>` only for deliberate departures |
| Year range widget's admin settings | `sacda_modules` (submodule `isle-modules`): `src/Plugin/facets/widget/YearRangeWidget.php` |
| Stored thumbnails | `sacda_modules`: `src/ImageDiscovery/StoredImageDiscovery.php` |
| Static shell location, routing, caching headers | `src/SearchShell.php`, `docker-compose.yml` (volume `search-shell`), `conf/exhibits/nginx.conf`, `conf/traefik/drupal.yml` (routers `search-shell`, `search`, `search-deep`) |

## 5. Making code changes

### Files map

| Path (in `web/modules/custom/sacda_fast_search/`) | Purpose |
|---|---|
| `sacda_fast_search.routing.yml` | `/search` and `/api/search` routes |
| `sacda_fast_search.module` | Page template suggestion, block-to-slot swap, condition and facet block overrides, layout preprocess, cron rebuild of the shell |
| `sacda_fast_search.libraries.yml` | The `app` library: `dist/fast-search.js`, `dist/fast-search.css` and the core/contrib CSS the old page had |
| `sacda_fast_search.services.yml` | Shell writer and the or-not subscriber |
| `src/Controller/FastSearchController.php` | Page, settings, API, facets, result rows |
| `src/SearchShell.php` | Renders `/search` as anonymous into the shell file |
| `src/Drush/Commands/FastSearchCommands.php` | `drush sacda-fast-search:shell` |
| `src/EventSubscriber/OrNotTermsSubscriber.php` | "or … is not" keyword rows |
| `src/Plugin/Block/FastSearchFacetBlock.php` | Facet blocks count `/search` as their source being visible |
| `src/Plugin/Condition/FastSearchViewInclusion.php` | Context's "view inclusion" counts `/search` as the view |
| `templates/sacda-fast-search-slot.html.twig` | The empty slot element |
| `ui/package.json`, `ui/bun.lock`, `ui/vite.config.js` | Svelte 5 + Vite build into `../dist` as one IIFE and one CSS file with fixed names |
| `ui/src/main.js` | Mounts components into the slots |
| `ui/src/lib/` | Shared state and URL handling, layout sync, pager window |
| `ui/src/components/` | One component per theme template (results, card, facets, pager, advanced search) |
| `dist/` | Built output, **committed** |

Each Svelte component copies the markup and classes of the theme template it replaces
(the comment at the top of each file names it), so the theme's stylesheet styles it.

### Local development (DEV)

On DEV, `web/modules/custom` is bind-mounted into the container
(`docker-compose.dev.yml`), so edits take effect without an image build.

```bash
cd drupal/rootfs/var/www/drupal/web/modules/custom/sacda_fast_search/ui
bun install
bun run dev      # vite build --watch: rebuilds dist/ on every save
# or once:
bun run build
```

- **Svelte change**: rebuild, then reload the page logged in (logged-in users get the live
  page). For anonymous visitors, also rebuild the shell (below).
- **PHP or YAML change**: `docker exec isle-sacda-drupal-1 drush cr`.
- **Anything that changes the page layout**: `docker exec isle-sacda-drupal-1 drush sacda-fast-search:shell`.

Check it builds the way CI does: `make check-fast-search` from the `isle` root.

### Commit, deploy, purge, verify

1. Build (`bun run build`) and **commit `dist/`** together with the source change. CI
   (`build-deploy.yml`) rebuilds `dist/` from source before building the image, and the
   image ships only `dist/` (`drupal/.dockerignore` excludes `ui/`), but DEV runs the
   committed `dist/` from the bind mount, and `make check` expects it to build cleanly.
2. Commit on `dev` in `isle`. The module is not a submodule, so there is no pointer to
   bump. If the same change also touches the theme (`isle-theme`) or `sacda_modules`
   (`isle-modules`), commit and push **the submodule first**, then commit the new pointer in
   `isle` alongside the fast search change.
3. Config changes (section 3) go in the same release: export them on DEV and commit
   `config/sync`.
4. PROD deploys when `main` is pushed (after the owner's OK). `make deploy` runs `cim`, `cr`
   and **`drush sacda-fast-search:shell`**, so the shell is rebuilt with the new asset URLs.
5. **Purge the CDN** where one fronts the site. `dist/fast-search.js` and
   `dist/fast-search.css` have fixed names. Drupal adds a cache-busting query string that
   changes on `drush cr`, but a CDN can still hold the old file. DEV sits behind
   Cloudflare: purge `/modules/custom/sacda_fast_search/dist/fast-search.js` and
   `fast-search.css` (or purge everything) after deploying a `dist/` change. PROD has no
   CDN: it sits behind UFV's own campus proxy and F5 WAF, which the SACDA team has no
   access to and which doesn't cache these files. If a CDN is ever added, this step applies there too.
6. **Verify**:
   - Open `/search` in a private window (anonymous, so you get the shell) and logged in.
   - The page source should reference `fast-search.js?<new string>`, and the shell file
     should have a fresh time stamp:
     `docker compose exec drupal ls -la /var/www/drupal/search-shell/`.
   - Tick a facet, page, sort and use "Show more" and the filter box. Watch
     `/api/search` responses in the browser's network tab (200, JSON).
   - `/search-legacy` gives the old page with the same URL for a side-by-side comparison
     (it is rate limited).
   - `drush config:status` ends at "No differences".

## 6. Gotchas and troubleshooting

| Symptom | Cause and fix |
|---|---|
| The whole search returns 500 after a facet change | A term-ID (integer) facet got minimum count 0. Set it back to 1 |
| A new or moved facet shows for you but not in a private window | The static shell is old. Run `drush sacda-fast-search:shell` (deploys and cron do it) |
| A facet shows numbers instead of names | It is on a term-ID field without the `translate_entity` processor |
| A placed facet never appears | Its source is not the search view (a `*_swc` facet), its block is disabled, its block has visibility conditions that hide it on `/search`, or the facet has no values for the current results (empty facets are hidden) |
| The new facet or field has no values | The index was not rebuilt after adding the field. Reindex |
| Changes made on PROD disappeared | The next deploy's `cim` overwrote them. Make config changes on DEV and commit them |
| Old JavaScript after a deploy | The CDN or browser holds the fixed-name file. Purge the CDN; hard-reload |
| A new Tailwind class in a Svelte component has no effect | The theme's Tailwind build only scans the theme's templates and JS and `sacda_modules`' templates, not `ui/`. Use classes the theme already emits, add the template path to the theme's `@source` list in `src/css/main.css`, or put the rule in the component's `<style>` |
| `drush sacda-fast-search:shell` fails with "without the app mount point" | Rendering `/search` as anonymous failed (an error, or the page has no `#sacda-fast-search`). The old shell is kept. Check `/search` logged in and the Drupal log |
| The shell file is missing | nginx proxies `/search` to Drupal, which works but bypasses Traefik's `search` rate limit and costs a full page render each time. Rebuild the shell |
| Lots of 429s on `/search` URLs with many facets | Four or more stacked facets (`f[3]`) use the strict `search-deep` limit by design. See [Traefik and rate limits](/docs/islandora/operations/traefik-and-rate-limits/) |
| Facet link from an item or collection page filters nothing | The URL alias in the link does not match the `/search` facet's alias. Aliases are the contract; do not rename them |
| Keyword search behaves differently from the old page | It should not: advanced_search applies the keywords. Compare against `/search-legacy` with the same URL |
| A result has no thumbnail | No stored thumbnail yet, or the media is unpublished. `drush sacda:thumbnails:rebuild` after a big ingest |
