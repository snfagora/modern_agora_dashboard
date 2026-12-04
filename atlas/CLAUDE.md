# CLAUDE.md

Guidance for Claude Code when working in `atlas/` (the Civic Opportunity Atlas inside the modern_agora_dashboard repo). Run all commands from `atlas/`.

## Project direction

### Audiences (design for them from the first screen)

Four primary audiences: **foundations** (where/how to invest), **universities** (community partnerships and engagement), **state and local governments** (strategic tool for civic engagement offices), **organizers** (understand their community, bring others in). **Community members** are reached through these audiences via shared links, QR codes and printed profiles; they are not a separate path on the landing page. See the README table for each audience's goals and outputs.

### Landing page

1. One-sentence statement of what the tool is, then a search box: "Enter a ZIP code, town, or county".
2. Four audience doors ("I work at a foundation / university / government agency" / "I'm an organizer"), each with one line on what they'll get, leading to a pre-set view: foundations → compare places / region profile; universities → area around campus; governments → jurisdiction view; organizers → place page (print / share / QR).
3. "What you'll learn" strip: the four kinds of opportunity and the organization types, shown with one real example.
4. "What the data can and can't tell you" up front (de-identified, one snapshot, website-based, about 38% of providers untyped).
5. Footer: methods, data source and citation, about.

### Overview

A static civic engagement tool that meets people where they are: its audiences learn the structure of civic opportunity in their county and ZIP code (what kinds of opportunity exist, to what extent, and provided by what kinds of organizations), compare with similar places, and use that to start conversations. Built on the MapAgora datasets (SNF Agora Institute, Johns Hopkins).

Maintainer: Jae Yeon Kim, UNC Chapel Hill (https://jaeyk.github.io/, jaekim@unc.edu). Use this affiliation and email in the site's About and Contact sections, stated plainly (never "now at"). Keep crediting the MapAgora data to the SNF Agora Institute at Johns Hopkins, where it was built.

**Learning, not polling.** Voting is not part of the plan (user decision); don't emphasize or add it. **No moderator role:** the public never submits free text (no posts, comments or user listings). So the site is fully static: no accounts, no database, no Firebase.

Place page structure (reads top to bottom): plain-language findings → who provides what (org type × opportunity grid vs. peers) → compared with places like yours (10 peers) → observation cards (each with a discussion question) → print / share / QR.

**Observation cards, not action cards.** Claim only what the data supports. Each card has (1) a comparison with peers in plain words ("fewer youth organizations here list civic action on their websites than in 10 similar places"), (2) how confident we can be (number of organizations behind it, share untyped), (3) a discussion question that hands the "why" and "what next" to the community. Never say a gap is a "need", never suggest specific partners (data is de-identified, and 0 means "not described in its IRS tax return or website", not "doesn't offer it"), and never claim a strategy "worked" (MapAgora is one snapshot with no outcomes).

Planned features:
- Entry by ZIP code, town or county, plus the four audience doors on the landing page (see above).
- Area profiles: any set of ZIPs/counties (campus neighborhood, city, service region); selection lives in the URL.
- Equity view: opportunity against poverty, broadband, education, minority share.
- Gap ranking with filters; CSV and GeoJSON export.
- Organization types present locally that list no opportunity online: show as a fact with the website caveat, not as "potential partners".
- Optional, separate from the data: curated examples written and sourced by the team as repo files, labeled as examples, not evidence.
- Printable one-page profile, a QR code per place, and an embeddable widget. The conversation guide page was dropped (user decision); don't bring it back.
- Meeting people where they are: phone-first, small pages, works on slow connections, plain language, Spanish next.

- **Language:** Python for the data pipeline and site build. Don't add R.
- **Hosting:** GitHub Pages, which serves static files only. Python builds static pages and JSON; the browser handles interactivity.
- **Old dashboard (don't repeat):** exploration-first national map with a 1-5 index, primary-org-type map, sortable table, state/county compare pages, Civic Quest game. The new tool is answer-first and action-oriented instead.

## Commands

```bash
.venv/bin/pip install -r requirements.txt
./get_full_data.sh                      # fetch org/ZIP-level data into raw_data/mapagora_full/
.venv/bin/python -m pipeline.build      # build tables -> data/processed/ (~1 min)
.venv/bin/python -m pipeline.site_data # site data -> docs/data/ (place, state, search JSON; ~1 min)
.venv/bin/python -m pytest tests        # unit tests + checks on built tables + site-text rules
./preview.sh [--build]                  # local preview of docs/ at http://localhost:8000
```

## Pipeline (`pipeline/`)

- `providers.py` is the core: from the org-level file, compute place × org type × opportunity counts ("what kinds, how much, by whom").
- `metrics.py` (Empirical Bayes rates, percentiles), `peers.py` (10 nearest places on context: log population, RUCC, SVI measures; never on civic outcomes), `clusters.py` (LISA cold/hot spots), `geography.py` (ZIP→county crosswalk, rurality), `sources.py` (loaders + cached Census downloads), `build.py` (orchestration, writes parquet + `build_meta.json`).
- Civic deserts were deliberately removed (user decision). Don't reintroduce them.

## Website (`docs/`)

- Plain HTML + ES-module JS + one CSS file; no framework, no build step for the front end. Pages: `index.html` (landing, audience doors), `place.html?id=` (c+FIPS or z+ZIP), `state.html?st=` (jurisdiction view: map of counties or ZIP codes shaded vs. similar places, a plain-language poverty takeaway, sortable table, CSV), `area.html?ids=` (combine places), `about.html`.
- `pipeline/site_data.py` writes one JSON per place plus state files and a search index into `docs/data/`. All generated sentences (findings, observation cards, questions) are written there, and `tests/test_site_data.py` checks them for forbidden claims. Change wording in Python, not in JS.
- The shading rule (`compareClass` in `docs/assets/common.js`) mirrors `MIN_COUNT` and the ratio bands in `site_data.py`; keep them in sync.
- **Colors (user decision):** theme is the "Smith" palette from MoMAColors (orange #ef7923, teal #75bca9, periwinkle #7b89bb, sand #e9de97, charcoal #2a2e38; MIT, credited on about.html). Never red vs. blue (partisan in the U.S.). Comparisons use teal = more, orange = fewer, neutral = about the same, near-white = too few to compare; map teal deepened to #3fa88f so it never reads as gray; validated with the dataviz palette checker. Text/accent use darkened shades for contrast. Tokens live in the `:root` block of docs/assets/style.css.
- **Audience emojis:** 🌱 foundations, 🎓 universities, 🏛️ governments, 📣 organizers, 🏘️ community members (aria-hidden); keep them consistent across pages.
- **Wording:** opportunities come from IRS tax returns and websites ("in their tax returns or on their websites"); MapAgora covers formal organizations. Colors must be strong enough to see, but don't emphasize extremes.
- **State map:** three bands only (fewer / about the same / more, cut at 0.75 and 1.33) plus the MIN_COUNT evidence rule, so tiny places don't dominate. The place-page grid keeps five bands with ▲/▼ glyphs.
- **Defaults (user decision):** California and Alameda County. state.html opens on CA; place.html with no id shows Alameda County (c06001); the landing example and search hint use Alameda County / Oakland (94612).
- **Kinds-of-organization filter** (state.html and area.html, `typePicker` in common.js): a checkbox dropdown, "All kinds (total)" or any mix of types added together; kept in the URL as `?types=Youth,Education`. The state view lazily fetches `docs/data/s/t/{ST}-{type index}.json` (written by `site_data.type_rows`: per place, 5 opportunity counts + all orgs of the type + peer medians per 10,000) and compares the summed count with summed peer medians × population. Always show the untyped share when a kind is picked.
- "Combine places" (area.html) is the name for the multi-place view; don't call it "build an area" (user found it ambiguous).
- Map shapes: `site_data.write_shapes` writes simplified per-state GeoJSON to `docs/data/g/{ST}-c.json` / `{ST}-z.json`; drawn with d3 (cdnjs) in `state.js`, projection rotated to each state's centroid (Alaska crosses 180°). No point/scatter plots for general audiences: user found them too technical.
- Learning design follows Learning Patterns by Tim Klapdor (CC BY-NC-ND 4.0), applied per the patterns' own guidance (checked on the site): orientation (Look → Compare → Discuss, with why), teaser + aha moment ("Guess first" then the answer), reveal ("How these numbers are made": the hidden process), compare & contrast (similar places), open ended questions (a discussion question on every observation card). Don't relabel other features with these names. Credit it on about.html; name patterns and link, but never copy or adapt their text (ND license).
- Every chart/table shows a short source line; full references live on about.html#sources (MapAgora, ACS 2017–2021, USDA ERS RUCC 2013, Census 2020 ZCTA-county file, Census boundaries).
- `docs/data/` is committed (Pages needs it): about 146 MB raw, so every data rebuild adds history. Rebuild only when data or text rules change.
- Site name: "Civic Opportunity Atlas" (confirmed; the repo is named after it).

## Data

- `raw_data/cnty_counts_cov.csv` (one row per county) and `raw_data/mapagora_full/zcta_counts_cov.csv` (one row per ZIP) hold civic opportunity counts, per-capita measures (`*_normalized` = per 100,000 residents) and ACS/SVI covariates.
- `raw_data/cnty_civic_org_type.csv` / `zcta_civic_org_type.csv` hold organization-type breakdowns.
- `raw_data/mapagora_full/ind_org_df.parquet` holds 1.77M de-identified orgs. `predicted` is the ML type (15 classes, about 50% missing). Location is ZIP/county only.
- **Counting rule (reproduces the published count files: ZIP 100%, county 99%+):** drop `is_po == 1`, merge orgs sharing `grouping_value` within the place, and a merged unit offers an opportunity if ANY chapter does (`max`). The pipeline uses this one rule everywhere.
- The published type file used a different rule (no network merge: `opp_binary == 1 & is_po == 0 & predicted not NA`), so its type counts differ slightly from ours. Ours are internally consistent with the totals.
- Untyped providers are kept as "Type not identified" (about 38% of providers). Always show that share; never hide it.
- MapAgora's ZIP file has 3 ZCTAs duplicated with a stray one-org row in another state; `sources.zcta_counts()` merges them.
- Per-capita rates are unstable for small populations; smooth them (Empirical Bayes) before ranking or mapping.
- `raw_data/mapagora_full/`, `raw_data/geo/`, `data/processed/` and `outputs/` are git-ignored and regenerated.

## Deployment

- Lives in `atlas/` of https://github.com/snfagora/modern_agora_dashboard. The rest of that repo is the separate single-page MapAgora dashboard; don't mix the two.
- The site is static files in `atlas/docs/`; with Pages serving the repo root it is at `<pages-url>/atlas/docs/`.
- The original copy and current public version: https://github.com/jaeyk/civic_opportunity_atlas (https://jaeyk.github.io/civic_opportunity_atlas/).
