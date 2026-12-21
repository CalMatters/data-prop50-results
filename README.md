# Latino voters shifted towards Prop. 50. Here’s how we analyzed it

An analysis of 2025 election results for Prop. 50 using precinct-level data. This repository contains the **code and processing pipeline** used to build precinct-level datasets. For the full narrative methodology and findings framing, see [Show Your Work](https://calmatters.org/show-your-work/2026/05/latino-voters-shifted-towards-prop-50-heres-how-we-analyzed-it).

Published story: [Latinos in California are mad at Trump. Their votes for Democrats’ gerrymandering show it](https://calmatters.org/politics/2026/05/california-latino-voters-prop50-analysis)

**Start here**

- **To check the published findings**, open [`05_fact_check.py`](05_fact_check.py). It recomputes each claim in the story from the processed data.
- **To use the precinct-level data**, run the pipeline and use `outputs/partner_export.csv`. Its columns are described in the [data dictionary](#partner_exportcsv-from-04_analysispy).
- **To rerun the full analysis**, follow the [Quick start](#quick-start).

## Data sources

- Precinct results, geographic, and voter demographics files from the [Statewide Database](https://statewidedatabase.org/).
- [Citizen Voting Age Population](https://www.census.gov/programs-surveys/decennial-census/about/voting-rights/cvap.html) (CVAP) disaggregated by the [Redistricting Data Hub](https://redistrictingdatahub.org/dataset/california-cvap-data-disaggregated-to-the-2020-block-level-2024/).

### Filepaths

- `./inputs/census/CVAP_2020-2024_ACS_csv_files.zip`
  - Census CVAP special tabulation zip consumed by `00_census.py` (`CVAP_ZIPPED_DATA_FP`)
  - Data used for validation and experimentation
- `./inputs/rdh/ca_cvap_2024_2020_b_csv/ca_cvap_2024_2020_b.csv`
  - Redistricting Data Hub 2024 CVAP block-level extract consumed by `00_census.py` (`RDH_CVAP_DATA_FP`)
  - Data used for interpolating precinct demographics
- `./inputs/statewide_db/` General Election 2024 files
  - Expected core files used by `02b_results_2024.py`:
    - Election results: `state_g24_sov_data_by_g24_srprec.zip`
    - Voter demographics: `state_g24_voters_by_g24_srprec.zip`
    - Precinct geographic boundaries: `srprec_state_g24_v01_shp.zip`
- `./inputs/statewide_db/S25/` Special Election 2025 files
  - Expected county-level 2025 election results, voter demographics, and precinct boundaries inputs used by the 2025 results workflow

### Network-dependent data

If the files below are missing locally, the notebooks will try to download them. The first two are excluded from version control because of file size limits. The 2025 county files are included in the repo, and are downloaded only if you delete them or add a county.

- `00_census.py`
  - Local expected file: `./inputs/census/tl_2020_06_tabblock20.zip`
  - Fallback URL: `https://www2.census.gov/geo/tiger/TIGER2020/TABBLOCK20/tl_2020_06_tabblock20.zip`
- `02b_results_2024.py`
  - Local expected file: `./inputs/statewide_db/srprec_state_g24_v01_shp.zip`
  - Fallback URL: `https://statewidedatabase.org/pub/data/G24/state/srprec_state_g24_v01_shp.zip`
- `02a_results_2025.py` (three files per county)
  - Local expected files, where `<county>` is the snake_case county name (for example, `los_angeles`) and `<fips>` is the three-digit county FIPS code (for example, `001` for Alameda):
    - `./inputs/statewide_db/S25/<county>/c<fips>_s25_sov_data_by_s25_srprec.csv`
    - `./inputs/statewide_db/S25/<county>/c<fips>_s25_voters_by_s25_srprec.csv`
    - `./inputs/statewide_db/S25/<county>/srprec_<fips>_s25_v01.gpkg.zip`
  - Fallback URLs: the same file names under `https://statewidedatabase.org/pub/data/S25/c<fips>/`

## Quick start

This project uses [Marimo](https://marimo.io/) (an interactive Python notebook) and [uv](https://github.com/astral-sh/uv) (a fast Python package manager). This project uses [just](https://github.com/casey/just) to quickly run project scripts.

### Setup (first time only)

1. **Install uv and just** (if not already installed):

   ```bash
   brew install uv
   brew install just
   ```

2. **Install dependencies**:

   ```bash
   uv sync
   ```

### Run the pipeline

After required inputs are in place under `./inputs/` (see above), run stages in order or use the combined recipe:

| Step                 | Command                              | Purpose                                                                                                   |
| -------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| CVAP / county bounds | `just generate-cvap-file`            | `00_census.py`                                                                                            |
| Precinct geometries  | `just generate-precincts-file`       | `01_geography.py`                                                                                         |
| Standardized results | `just generate-results-file`         | `02a_results_2025.py`, `02b_results_2024.py`                                                              |
| Interpolation        | `just interpolate-cvap`              | `03_interpolation.py`                                                                                     |
| Analysis exports     | `just generate-analysis-exports`     | `04_analysis.py`                                                                                          |
| Full sequence        | `just generate-all-data`             | All of the above (also updates `vis/static/county_precincts.json`)                                        |
| Rerun without census | `just update-election-data`          | Same as the full sequence, but skips `00_census.py` and does not clear `outputs/`                         |
| Map tiles (optional) | `just generate-demographics-pmtiles` | Converts the `04_analysis.py` GeoJSON into `vis/static/precinct_results_plus_demographics_blocks.pmtiles` |

> [!WARNING]
> `just generate-all-data` deletes the entire `outputs/` folder (`rm -rf outputs`) before it runs. Copy anything you want to keep out of `outputs/` first.

`just update-election-data` reuses the existing census outputs (`county_bounds.geojson`, `cvap_tracts.gpkg`, `cvap_blocks.gpkg`), so run `just generate-cvap-file` or `just generate-all-data` at least once before using it.

`just generate-demographics-pmtiles` has extra requirements:

- It must run after `just generate-analysis-exports` (or `just generate-all-data`), because it reads `outputs/precinct_results_plus_demographics_blocks.geojson`.
- It needs [Node.js](https://nodejs.org/) (for `npx mapshaper`) and [tippecanoe](https://github.com/felt/tippecanoe) (`brew install tippecanoe`).
- It deletes the intermediate GeoJSON files from `outputs/` when it finishes.

Individual notebooks can be opened interactively with `uv run marimo edit <notebook>.py`. This opens the notebook in your browser and saves your changes back to the `.py` file, which is the notebook itself. You can also edit the files in any text editor.

### Limitations and practical notes

- **Large inputs**: Census zips and statewide database files are large; allow plenty of disk space under `./inputs/` and `./outputs/`.
- **Runtime**: Full runs are heavy geospatial work; expect long runtimes on a laptop for the whole pipeline.
- **Redactions**: Some precincts have suppressed counts in source data; the pipeline preserves blanks where administrative redactions apply.
- **Interpolation**: Cross-year precinct boundary and areal-interpolation steps introduce assumptions; see our [Show Your Work](https://calmatters.org/show-your-work/2026/05/latino-voters-shifted-towards-prop-50-heres-how-we-analyzed-it).

## Data processing workflow

Each notebook reads files written by earlier notebooks:

- `00_census.py` and `01_geography.py` don't depend on each other.
- `02a_results_2025.py` needs `01_geography.py`. `02b_results_2024.py` needs neither.
- `03_interpolation.py` needs `00_census.py`, `02a` and `02b`.
- `04_analysis.py` and `05_fact_check.py` need `03_interpolation.py`.

### `00_census.py` — Census ETL

Produces three layers in NAD83/California Albers (EPSG:3310): California county boundaries, [CVAP](https://www.census.gov/programs-surveys/decennial-census/about/voting-rights/cvap.html) by census tract, and CVAP by block.

- Output: `outputs/county_bounds.geojson`, `outputs/cvap_tracts.gpkg`, `outputs/cvap_blocks.gpkg`
- Run with: `just generate-cvap-file`

### `01_geography.py` — Precinct geographic data cleaning

Reprojects the voting precincts from each county into NAD83/California Albers.

- Output: `outputs/precincts.gpkg`
- Run with: `just generate-precincts-file`

Each precinct is normalized to these attributes:

- `county` — The county containing the precinct
- `precinct_id` — The precinct ID from the county
- `precinct_name` — The human-readable name included by the county, otherwise `None`

### `02a_results_2025.py` and `02b_results_2024.py` — Precinct-level results standardization

Standardizes statewide election results into a consistent schema for downstream geospatial analysis.

- Output: `02a` → `outputs/precinct_results.gpkg`; `02b` → `outputs/precinct_results_2024.gpkg`
- Run with: `just generate-results-file` (runs both)

### `03_interpolation.py` — Merge and interpolate CVAP to precinct geography

Interpolates Census CVAP demographics to 2025 precincts, and 2024 presidential votes from 2024 precincts to 2025 precincts.

- Input: `outputs/precinct_results.gpkg`, `outputs/precinct_results_2024.gpkg`, `outputs/cvap_tracts.gpkg`, `outputs/cvap_blocks.gpkg`
- Output: `outputs/precincts_results_cvap_tracts.gpkg`, `outputs/precincts_results_cvap_blocks.gpkg`, `outputs/precincts_2024_results_cvap_blocks.gpkg`
- Run with: `just interpolate-cvap`

The notebook also includes:

- Geometry/data validation and reprojection checks
- Merge audits and county-level mismatch diagnostics (written to `debug/`)

### `04_analysis.py` — Demographics and precinct-level results analysis

Runs exploratory and comparative analysis on the merged precinct datasets, including statewide and county-level majority-group summaries, vote-shift calculations, and dataset-specific breakouts.

- Input: the GeoPackages from `03_interpolation.py`
- Output: `outputs/precinct_results_plus_demographics_*.gpkg`, `outputs/partner_export.csv`, `outputs/county_precincts.json`, and the GeoJSON used for the optional map tiles
- Run with: `just generate-analysis-exports`

### `05_fact_check.py` — Fact checks for editorial claims

Recomputes the facts published in the story from the merged precinct datasets and shows each claim as text generated from the data. If you want to trace the data and analysis behind our published report, start here. It doesn't export any files.

- Input: `outputs/precincts_results_cvap_blocks.gpkg`, `outputs/precincts_2024_results_cvap_blocks.gpkg`, `inputs/statewide_db/state_g24_sr_blk_map.csv`
- Run with: `uv run marimo edit 05_fact_check.py`

## Output files

Generated files land in `outputs/` (gitignored except as noted). Typical artifacts:

| File                                                  | Produced by           | Description                                                                                      |
| ----------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------ |
| `county_bounds.geojson`                               | `00_census.py`        | California counties (EPSG:3310)                                                                  |
| `cvap_tracts.gpkg`, `cvap_blocks.gpkg`                | `00_census.py`        | CVAP layers by tract / block                                                                     |
| `precincts.gpkg`                                      | `01_geography.py`     | Combined precinct polygons (`county`, `precinct_id`, `precinct_name`, `geometry`)                |
| `precinct_results.gpkg`                               | `02a_results_2025.py` | 2025 Prop. 50 results joined to geometry                                                         |
| `precinct_results_2024.gpkg`                          | `02b_results_2024.py` | 2024 presidential results (Harris/Trump votes, total votes, registered voters) on 2024 precincts |
| `precincts_results_cvap_*.gpkg`                       | `03_interpolation.py` | Interpolated CVAP + votes                                                                        |
| `precinct_results_plus_demographics_blocks.gpkg`      | `04_analysis.py`      | Analysis-layer export (blocks / Prop 50)                                                         |
| `precinct_results_plus_demographics_blocks_2024.gpkg` | `04_analysis.py`      | Analysis-layer export (blocks / 2024 presidential comparison)                                    |
| `partner_export.csv`                                  | `04_analysis.py`      | Tabular partner export (see data dictionary below)                                               |
| `precinct_results_plus_demographics_blocks.geojson`   | `04_analysis.py`      | Optional map/interactive intermediate                                                            |

**Note**: Most output files are gitignored (see `.gitignore`).

## Data dictionary (primary exports)

### `partner_export.csv` (from `04_analysis.py`)

Percent columns in the CSV are stored as **fractions** between 0 and 1 (for example, 0.5 for 50%), suitable for spreadsheets that format as percent.

| Column                         | Description                                                                                                                                                                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `county`                       | County name                                                                                                                                                                                                                     |
| `precinct_id`                  | Precinct identifier (joined key)                                                                                                                                                                                                |
| `total_votes_25`               | Total votes counted for Prop. 50 in the precinct                                                                                                                                                                                |
| `yes_votes`, `no_votes`        | Vote counts for Yes / No on Prop. 50                                                                                                                                                                                            |
| `yes_pct`, `no_pct`            | Yes / No shares of two-party vote (fractions 0–1)                                                                                                                                                                               |
| `registered_voters`            | Registered voters where available from source data                                                                                                                                                                              |
| `turnout`                      | Turnout measure used in analysis (fraction 0–1)                                                                                                                                                                                 |
| `total_votes_24`               | Total votes in 2024 presidential contest (interpolated to 2025 precinct where applicable)                                                                                                                                       |
| `dem_votes_24`, `rep_votes_24` | Democratic / Republican presidential votes (interpolated baseline)                                                                                                                                                              |
| `dem_pct_24`, `rep_pct_24`     | Democratic / Republican share of all 2024 presidential votes, including third-party votes (fractions 0–1)                                                                                                                       |
| `vote_shift`                   | One-party shift: Prop. 50 Yes % minus 2024 Democratic presidential %. Positive means Yes outperformed Harris in the precinct. Stored as a fraction (0.052 = 5.2 percentage points).                                             |
| `vote_shift_net`               | Net shift, the metric used in our analysis: (Prop. 50 Yes % − No %) minus (2024 Dem % − Rep %). Positive means the Yes margin was larger than Harris's margin over Trump. Stored as a fraction (0.052 = 5.2 percentage points). |
| `majority_racial_group`        | CVAP-based majority racial/ethnic group label for the precinct                                                                                                                                                                  |
| `plurality_racial_group`       | Plurality group where coded                                                                                                                                                                                                     |
| `largest_racial_group_pct`     | Share for the largest single CVAP group (fraction 0–1)                                                                                                                                                                          |

### Key GeoPackage layers

- **`precincts.gpkg`** — Attributes: `county`, `precinct_id`, `precinct_name`; geometry in EPSG:3310.
- **`precinct_results.gpkg`** / **`precinct_results_2024.gpkg`** — Standardized vote and registration fields for 2025 and 2024 respectively; see notebook export lists in `02a_results_2025.py` and `02b_results_2024.py` for exact column names per vintage.
- **`precinct_results_plus_demographics_*.gpkg`** — Enriched analysis layers from `04_analysis.py` combining votes with interpolated CVAP demographics; column sets follow the analysis dataset configuration inside `04_analysis.py`.

For interpretation of demographic groupings, net shift, and limitations, rely on our [Show Your Work](https://calmatters.org/show-your-work/2026/05/latino-voters-shifted-towards-prop-50-heres-how-we-analyzed-it)

## Data use

While the contents of this repo are shared under an Apache 2.0 license, CalMatters/The Markup would appreciate any credit or attribution you're willing to give. We're also interested to learn how you used it, so feel free to [send us a message](mailto:data@calmatters.org). If you have any questions, feel free to [contact us](mailto:data@calmatters.org) or open an issue.

CalMatters is a nonpartisan, nonprofit journalism venture committed to explaining how California’s state Capitol works and why it matters.

## Contact and issues

For bugs, unclear documentation, or questions about the pipeline, use [GitHub Issues](https://github.com/CalMatters/data-prop50-results/issues) or send us an [email](mailto:data@calmatters.org).

## Note on AI-assisted work

> We used AI coding tools to assist with the analysis. All results were manually reviewed by a member of our team.

## License

Code in this repository is licensed under the Apache License, Version 2.0; see [LICENSE](LICENSE). Dependency licenses are managed by PyPI packages; see [NOTICE](NOTICE).
