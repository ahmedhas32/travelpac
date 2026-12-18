# UK Travel Flows 2009–2019: a dbt + DuckDB analytics project

An end-to-end analytics engineering project on the ONS **Travelpac** dataset: raw survey extract → tested dbt models → analysis marts, built locally on DuckDB, with a companion [interactive Power BI dashboard](https://community.fabric.microsoft.com/discussions/DataStoriesGallery/uk-inbound-tourism-2009%E2%80%932019-who-visits-why-and-how-much-they-spend/5432095).

The project models eleven years of UK inbound and outbound travel (visits, nights, spend) by country, purpose, mode, age, sex and length of stay, and uses it to answer concrete questions: which markets grew, what drove that growth, how much a visitor is really worth, and how migration shows up in travel flows.

---

## Contents

- [Dashboard](#dashboard)
- [Stack](#stack)
- [Data](#data)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Data quality and testing](#data-quality-and-testing)
- [Findings so far](#findings-so-far)
- [Methodological notes](#methodological-notes)
- [Roadmap](#roadmap)

---

## Dashboard

**[UK Inbound Tourism 2009–2019: who visits, why, and how much they spend](https://community.fabric.microsoft.com/discussions/DataStoriesGallery/uk-inbound-tourism-2009%E2%80%932019-who-visits-why-and-how-much-they-spend/5432095)**, published in the Microsoft Fabric Community Data Stories Gallery.

![UK inbound tourism dashboard](docs/dashboard.png)

- Year slicer and a metric switch (visits, spend, nights, average stay, spend per night) that updates every chart
- Quarterly trend across the full 2009–2019 period, top markets, purpose and region breakdowns
- Star schema with a date table, field parameters for metric switching, DAX time intelligence for year-on-year changes
- Ratio-of-sums measures for average stay and spend per night, matching the convention used in the dbt models
- The 2019 headline figures (40.9 million visits, £28.4 billion spend) match the totals ONS published in [Travel trends 2019](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/articles/traveltrends/2019)

## Stack

| Layer | Tool |
|---|---|
| Transformation | dbt 2.x (Fusion engine), VS Code dbt extension |
| Warehouse | DuckDB (single local file) |
| Loading | Python (pandas, duckdb) |
| Packages | dbt_utils |
| Consumption | Power BI ([published dashboard](https://community.fabric.microsoft.com/discussions/DataStoriesGallery/uk-inbound-tourism-2009%E2%80%932019-who-visits-why-and-how-much-they-spend/5432095)) |

## Data

**Source:** [Travelpac](https://www.ons.gov.uk/), Office for National Statistics (UK), 2009–2019 labelled extract, derived from the International Passenger Survey (IPS). Published under the UK Open Government Licence.

Each row is a published cell: a combination of year, quarter, residence group (UK residents / overseas residents), mode, country, purpose, package, age, sex and length of stay, with weighted **visits**, **nights**, **spend (GBP)** and the unweighted **sample** count.

The raw files are not committed. Download the labelled Excel file from ONS and place it in the parent folder of the project before running the load script.

## Architecture

```mermaid
flowchart LR
    raw[(raw.travelpac)] --> stgin[stg_model__first<br/>overseas residents]
    raw --> stgout[stg_model__outbound<br/>UK residents]
    seed[/country_regions seed/] --> dim[dim_country]
    stgin --> inb[marts_inbound_by_country]
    stgout --> outb[marts_outbound_by_country]
    inb --> bal[marts_tourism_balance_per_country]
    outb --> bal
    dim --> bal
    inb --> travel[mart_travel]
    dim --> travel
    travel --> trends[mart_market_trends]
    stgin --> cagr[marts_cagr_per_country]
    dim --> cagr
```

| Layer | Purpose | Materialization |
|---|---|---|
| **Sources** | Raw Travelpac table, loaded once by Python, never edited | table (`raw` schema) |
| **Staging** | Column selection, split by direction: `stg_model__first` (overseas residents, inbound) and `stg_model__outbound` (UK residents) | view |
| **Seeds** | Reference data maintained in the repo (62 countries mapped to UN Tourism regions) | table |
| **Marts** | Inbound and outbound totals by year, country, mode and purpose; the bilateral tourism balance; regional trends; market CAGR; `dim_country` | table |
| **Analyses** | Exploratory SQL, compiled but not materialized; promoted to marts once stable | – |

**Conventions**

- Staging never joins or aggregates.
- Joins between aggregated tables use the full grain (year, country, mode, purpose) with a `full outer join`, so flows that exist in only one direction are kept; reconciliation and key tests check every such join.
- Ratios are computed as ratios of sums (`sum(spend) / sum(visits)`), never as averages of row-level ratios.
- Residual groups ("Other …") are excluded from market rankings through the seed's `is_residual_group` flag.

## Project structure

```
travelpac/
├── analyses/                 exploratory SQL
│   ├── cagr_per_top_market.sql        growth of the top 5 markets, by purpose
│   ├── spend_per_trip.sql             spend per trip and nights per trip, with sample thresholds
│   ├── mexico_outlier.sql             median-based screen for anomalous spend cells
│   ├── romania_brexit_effect.sql      Romania, Bulgaria and Poland indexed to 2013
│   ├── tourism_balance_chronical.sql  inbound vs outbound flows indexed to 2013
│   └── missing_trips.sql              Channel Islands rows with null visits
├── models/
│   ├── staging/
│   │   ├── _sources.yml
│   │   ├── _models.yml
│   │   ├── stg_model__first.sql
│   │   └── stg_model__outbound.sql
│   └── marts/
│       ├── _models.yml
│       ├── dim_country.sql
│       ├── marts_inbound_by_country.sql
│       ├── marts_outbound_by_country.sql
│       ├── marts_tourism_balance_per_country.sql
│       ├── marts_cagr_per_country.sql
│       ├── mart_travel.sql
│       └── mart_market_trends.sql
├── seeds/
│   ├── _seeds.yml
│   └── country_regions.csv   62 Travelpac countries mapped to UN Tourism regions
├── scripts/
│   └── load_raw.py           Excel → raw.travelpac in DuckDB
├── tests/
│   ├── assert_balance_reconciles.sql
│   ├── assert_valid_merging.sql
│   └── assert_valid_year.sql
├── dbt_project.yml
├── packages.yml              dbt_utils
└── profiles.yml              DuckDB connection (no credentials)
```

## Getting started

**Prerequisites:** Python 3.10+, dbt 2.x (Fusion), and the Travelpac labelled Excel file in the folder above the project. On Fusion, `dbtf` and `dbt` are the same command.

```bash
# 1. Python dependencies for loading
pip install pandas openpyxl duckdb

# 2. Load the raw extract into DuckDB
python scripts/load_raw.py

# 3. Install packages, check the connection, then build seeds, models and tests in dependency order
dbt deps
dbt debug
dbt build
```

> **DuckDB version note.** `pip install duckdb` currently installs DuckDB 2.0, which writes a newer storage format than the DuckDB driver bundled with dbt can read. `load_raw.py` therefore opens the file with `storage_compatibility_version = "v1.0.0"`. If you see `version number 999` from `dbt debug`, delete `travelpac.duckdb` and rerun the load script.

**Rebuilding from scratch** is a single sequence, which doubles as a check that the database is fully reproducible from code:

```bash
rm travelpac.duckdb          # PowerShell: Remove-Item travelpac.duckdb
python scripts/load_raw.py
dbt build
```

## Data quality and testing

| Test | Where | What it protects against |
|---|---|---|
| `accepted_values` on residence group | source | Unexpected values in the raw `ukos` column |
| `not_null` | staging, marts | Missing years, countries and modes |
| `accepted_values` on mode | marts | Labels other than Air, Sea and Tunnel |
| `unique`, `not_null` on `country`; `unique` on `iso3`; `not_null` on `region` | seed | Duplicate mapping rows that would silently double totals in joins, and typos in a hand-edited file |
| `relationships` country → seed | staging | Countries in the data with no region mapping |
| `assert_balance_reconciles` | singular | Totals after the inbound/outbound join must equal totals before it, catching both fan-out (too high) and dropped rows (too low) |
| `assert_valid_merging` | singular | Null keys or missing regions after the `full outer join` |
| `assert_valid_year` | singular | Years outside the possible range |

The reconciliation test exists because the problem happened during development: a join on too few keys multiplied totals by the number of travel modes, and the inflated figures looked plausible. The test makes sure it cannot happen silently again.

## Findings so far

These are descriptive results from survey estimates. They are framed as "consistent with", not as causal claims; see the methodological notes.

### 1. Fastest-growing inbound markets, 2009–2019

Compound annual growth in visits, computed from the two endpoint years (`marts_cagr_per_country`):

| Market | CAGR | Visits 2009 → 2019 |
|---|---|---|
| China (excl. Hong Kong) | ~18% | ~190k → ~1.0m |
| Romania | ~16% | ~210k → ~900k |
| Thailand | ~10% | |
| Hong Kong | ~9% | |
| United Arab Emirates | ~9% | |

Residual groups ("Other Asia", "Other Middle East") are excluded from rankings. A more robust version using three-year averages at each end is in progress (see roadmap).

### 2. What drove that growth

Decomposing each market's added visits by purpose shows very different engines:

- **China:** holiday travel accounts for roughly two thirds of the added visits.
- **Romania:** business travel accounts for just over half, visiting friends and relatives (VFR) for about a quarter.

### 3. Migration shows up in travel flows

After work restrictions for Romanian and Bulgarian citizens were lifted in January 2014, the data shows a pattern consistent with a growing diaspora, with Poland (whose diaspora dates from 2004) as a comparison:

- **Bulgaria:** inbound business visits rose 72% in 2014 alone (vs 2013), while inbound VFR stayed flat until 2015 and then rose to +56% (2016) and +80% (2017): a lag of about two years.
- **Poland:** business and VFR moved together, peaking in 2016 and dipping in 2017, which is what a mature diaspora would look like.
- **Romania, measured from the other direction:** VFR trips by UK residents *to* Romania grew from ~180k (2013) to ~860k (2017), almost fivefold, starting immediately in 2014. Inbound VFR grew 2.5× over the same period, so family travel runs mostly from the diaspora back home, not the other way.
- **Asymmetric business travel:** inbound business from Romania rose ~2.5× by 2016 while outbound business barely moved until 2016, which fits labour mobility better than growing trade links.

### 4. Spend per trip is mostly length of stay

Study trips top every spend-per-trip ranking, largely because they are long. Spend per trip is decomposed as

```
spend per trip = nights per trip × spend per night
```

and `analyses/spend_per_trip.sql` reports both components. Ranking markets by spend per night, which compares visitor value without the length-of-stay effect, is on the roadmap.

### 5. Data quality observations

- **Mexico, holiday, 2010:** spend per trip of ~£7,500 against ~£400–560 in other years. Nights per trip are normal, so the anomaly is in spend (~£1,140 per night vs ~£65–125). Found with a median-based screen (`analyses/mexico_outlier.sql`), which flags cells more than 5× or less than ⅕ of the median for the same country and purpose.
- **Small samples:** high spend-per-trip values for China study trips in 2016–2017 disappear once cells with 50 or fewer respondents are excluded.
- **Channel Islands:** visits are null while spend is populated; to be checked against the Travelpac manual.

## Methodological notes

- **Survey estimates, not counts.** All figures are weighted IPS estimates. Small cells (a single market in a single quarter) can rest on a few dozen interviews, so thresholds use the unweighted `sample` column, and small markets should be compared on multi-year averages rather than year-on-year changes.
- **Base-year effects.** 2009 was the trough of the financial crisis, which inflates growth measured from it.
- **Nominal values.** Spend is in current GBP. Comparisons across years should be deflated with the UK CPI (planned as a seed).
- **Spend definition.** Travelpac spend excludes fares to and from the UK; check the Travelpac manual before comparing with sources that include transport.
- **Purpose categories are survey definitions.** "Business" may include short-term work, and visitors staying 12 months or more are migrants and fall outside the visitor estimates (which is why long-term students barely appear under "Study").
- **Residual groups.** "Other …" categories are flagged in the seed (`is_residual_group`) and excluded from market rankings.

## Roadmap

- [ ] Consolidate staging into one model at the original cell grain (renaming and type casting only), move the inbound/outbound filter into the marts, and build a `fct_travel` table on it
- [ ] Grain tests (`dbt_utils.unique_combination_of_columns`) on every joined mart
- [ ] Turn the median-based outlier screen into a `severity: warn` test
- [ ] Keep rounding out of the marts and unify naming on the `mart_` prefix
- [ ] Export script for Power BI (Parquet), then point the dashboard at the dbt marts and declare it as a dbt exposure
- [ ] Reconciliation test against ONS published totals (2019: 40.9 million visits, £28.4 billion spend)
- [ ] `mart_market_trends`: CAGR on three-year averages, visits added and share of growth
- [ ] `mart_value_volume`: visits vs spend per night, pooled 2017–2019
- [ ] Ramadan and Gulf seasonality: quarterly share of Gulf visitors as Ramadan moves from Q3 (2009–2011) to Q2 (2017–2019)
- [ ] Brexit and sterling: 2013–2015 vs 2017–2019, with an exchange-rate seed
- [ ] CPI seed for real-terms spend
- [ ] `mart_diaspora_flows`: Romania, Bulgaria and Poland in both directions
- [ ] Sort-order seeds for age and duration bands
- [ ] CI: run `dbt build` on every push with GitHub Actions

---

**Author:** Ahmed, data analyst and statistician working on tourism and survey data.
