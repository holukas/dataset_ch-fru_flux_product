# Dataset plan

Working document: what the CH-FRU flux product is to contain, what exists today,
and what is still missing. It is the place to look when picking up the work again.

It lives at the repository root rather than in `docs/` because Quarto renders
every `.md` under `docs/` onto the public website, and this file is a working
document rather than part of the site.
When a section here settles it moves to the site — the variable inventory to
`docs/Variables.md`, the scope and coverage summary to `docs/Overview.md` — and
is deleted from this file so the two cannot drift apart.

Status vocabulary used throughout:

- **done** — exists, checked, and read by something downstream.
- **open** — planned, not started or not finished.
- **verify** — a fact this plan depends on that has not been established yet.
  Nothing marked `verify` may be quoted as settled in the published pages.


## 1. Releases

| release | period | gas analyser | state |
|---|---|---|---|
| | | | verify |


## 2. Record boundaries

| record | period | note |
|---|---|---|
| fluxes | | verify |
| meteorology | | verify |
| soil profile | | verify |


## 3. Meteorological variables

One product notebook per variable in `workflow/10_METEO/30_PRODUCTS/`, documented
on a page under `docs/Meteo_Data.md`. The list below is the set screened by the
archived 2021-2025 notebooks in `workflow/_archive/10_METEO/`.

| variable | notebook | page | state |
|---|---|---|---|
| `SW_IN` | | draft | open |
| `TA` | | draft | open |
| `PPFD_IN` | | draft | open |
| `RH` | | draft | open |
| `LW_IN` | | draft | open |
| `VPD` | | draft | open |
| `PREC` | | draft | open |
| `SWC` | | draft | open |
| `TS` | | draft | open |
| `G` | | draft | open |
| `SW_OUT` | | draft | open |
| `LW_OUT` | | draft | open |


## 4. Flux processing chain

| level | state |
|---|---|
| L0 | open |
| L1 | open |
| L2 | open |
| L3.1 | open |
| L3.2 | open |
| L3.3 | open |
| L4.1 | open |
| L4.2 | open |


## 5. Processing plan

Planned 3 Dec 2026. The steps follow the CH-LAE pipeline, stage by stage, and use
the same notebook numbers, so a CH-LAE notebook can be copied and adapted. Where
CH-LAE used a number for its second analyser (`IRGA72`), the `IRGA75` number is
kept. `<years>` stands for a period not yet known (section 6).

Two strands run in parallel and meet at the Level-1 run (step 9), which needs the
EddyPro biomet file:

```
meteo:  1 reference ─┐
        2 screening ─┴─ 3 products (01-13, 99) ─ 4 biomet export ─┐
EC:     5 bico ─ 6 L0 runs ─ 7 L0 checks ─ 8 setup table ─────────┴─ 9 L1 runs ─ 10 L1 merge
                                                                    ─ 11 post-processing ─ 12 finalize
site:   14 GIN fieldbook (read by 2, 3, 7, 8)
```

### 5.1 Meteo (`workflow/10_METEO/`)

The meteo record exists in two screenings of the same measurements:

- **`meteoscreening_mst`** (MeteoScreeningTool): 2005-2020, used as stored. It is
  downloaded by the product notebooks, not screened again.
- **`meteoscreening_diive`**: from 1 Jan 2021. Screened again from the raw data for
  every field the dataset needs, up to 30 Sep 2026.

The boundary (1 Jan 2021) is the one the archived notebooks used
(`_archive/10_METEO/12.2_…_2005-2020_…_mst`, `12.0_…_2021-2024_…_diive`). Check it per
field before merging (section 6).

| step | what | where | state |
|---|---|---|---|
| 1 | **Reference series.** MeteoSwiss stations near CH-FRU, downloaded through the open-data STAC API, one notebook per station, written as files. They serve as gap-filling drivers and for cross-checks. | `10_REFERENCE/MeteoSwiss_<station>_2005-2026.09` | open |
| 2 | **Screening, diive era.** One notebook per field and era, in a subfolder per variable, from the raw bucket to `meteoscreening_diive`, 2021-01-01 to 2026-09-30. Fields: `TA_T1_2_1`, `RH_T1_2_1`, `SW_IN_T1_1_1`, `SW_OUT_T1_1_1`, `LW_IN_T1_1_1`, `LW_OUT_T1_1_1`, `PPFD_IN_T1_2_1`, `PPFD_OUT_T1_2_1`, `PREC_TOT_GF1_1_1`, `PREC_TOT_T1_0.5_1`, `G_GF1_0.06_1`/`_2`, 14 `SWC_GF1_*` and 17 `TS_GF1_*` (the 42 fields of the archived screening). `TA`, `RH` and `SW_IN` are screened for Jan-Sep 2026; 2021-2025 is still to do for them too. | `20_SCREENING/<VAR>/<field>_<years>` | open |
| 3 | **Products.** One notebook per variable: download both screenings, merge them with `combine_first`, check that the series does not step at the boundary, apply the corrections, gap-fill where the product is gap-filled, and export one file with its provenance flag. Numbers as in CH-LAE: `01` `SW_IN`, `02` `TA`, `03` `PPFD_IN`, `04` `RH`, `05` `PA`, `06` `LW_IN`, `07` `VPD` (computed from `TA` and `RH`), `08` `PREC`, `09` `SWC`, `10` `TS`, `11` `G`, `12` `SW_OUT`, `13` `LW_OUT`. A variable CH-FRU does not have leaves its number unused. `99` merges all products onto one 30-min index and writes the `_INFO.md` beside it. | `30_PRODUCTS/NN_METEO_<VAR>_2005-2026.09`, `99_METEO_MERGED_2005-2026.09` | open |
| 4 | **EddyPro biomet file** from the products of step 3, the meteo input of the Level-1 run. | `40_EXPORTS/EDDYPRO_BIOMET_CH-FRU_2005-2026.09` | open |

### 5.2 Eddy covariance fluxes

| step | what | where | state |
|---|---|---|---|
| 5 | **Raw data conversion.** bico converts the binary raw files from sonicread to CSV files for EddyPro, per setup period. | outside the repo (location: section 6) | open |
| 6 | **Level-0 runs.** fluxrun runs EddyPro on the converted files with relaxed settings and a wide time-lag window, per setup period. The FLUXNET output files go to the data folder. | `00_DATA/OPENLAG-IRGA75-Level-0_fluxnet_<years>` | open |
| 7 | **Level-0 checks.** `11` merges the per-run output into one 30-min record (on the timestamps inside the files, not the file names); `13` checks the fluxes, `14` the wind direction, `15` the time lags. | `00_L0_CHECKS/IRGA75/11_…15_` | open |
| 8 | **EC setup table.** Setup periods, raw-data ranges, sonic and analyser, separations, time-lag settings and unusable periods, from the checks and the Swiss FluxNet site pages. | `docs/Yearly_Notes.md` | open |
| 9 | **Level-1 runs.** fluxrun with the settings refined from the Level-0 checks and the biomet file of step 4. The EddyPro project and metadata files of every run are kept. | `00_DATA/IRGA75-Level-1_fluxnet_<years>_noSHC`, `00_DATA/EDDYPRO_SETTINGS/IRGA75` | open |
| 10 | **Level-1 merge** of all runs into one file. | `20_L1_FLUXES/IRGA75/99_IRGA75_L1_MERGED_noSHC_<years>` | open |

### 5.3 Post-processing and release

| step | what | where | state |
|---|---|---|---|
| 11 | **Flux post-processing chain** with diive, Level-2 to Level-4.2: `00` input (Level-1 fluxes and the meteo of `99`), `01` open-path correction (approach: section 6), `05` `NEE`, `25` `LE`, `35` `H`, u\* threshold detection, `99` merge. | `30_FLUX_POST-PROCESSING_CHAIN/IRGA75/` | open |
| 12 | **Finalize.** `10` joins the Level-1 fluxes, the meteo products and the post-processed fluxes into one file; `20` cuts the release dataset from it. | `80_FINALIZE/` | open |
| 13 | **Overview and docs.** Overview notebooks and dashboards, a figure notebook per docs page, and the docs pages for each variable and level. | `90_OVERVIEW/`, `95_DOCS_FIGURES/`, `docs/` | open |

### 5.4 Site records

| step | what | where | state |
|---|---|---|---|
| 14 | **GIN fieldbook, full export**, once the year is complete and its data are in: the whole CH-FRU record exported from GIN, so it covers every period the dataset does. The screening (step 2), the products (step 3) and the Level-0 checks and setup table (steps 7, 8) read it to explain gaps and removals. Before anything is quoted from it, the name map `redact_names.csv` is built beside it (the export names the people who did the work, and the notebooks render to a public website); then `build_fieldbook_md.py` renders the redacted readable copy, and `check_no_names.py` can run. Until the full export exists, an export to date serves the work on the earlier years. | data folder: `fieldbook_gin/CH-FRU-<site>-export_<yyyymmdd>.csv`, `fieldbook_gin/redact_names.csv` | open |


## 6. Open questions

- **mst/diive boundary.** The archived notebooks switch on 1 Jan 2021. Is that the
  boundary for every field, and are both eras in the same units and from the same
  sensors? (`verify` per field in step 3, against the database's unit tag and
  the magnitude of the data.)
- **mst era kept as stored?** The plan uses `meteoscreening_mst` 2005-2020 as it
  is and screens only the diive era again. If parts of the mst era need a new
  screening, they get their own notebooks in step 2.
- **`PA`.** No pressure field is among the 42 screened fields, but the Level-1
  run needs air pressure. Is there a tower sensor, or does `PA` come from a
  reference station?
- **Reference stations.** Which MeteoSwiss stations are near enough to serve
  CH-FRU, for which variables?
- **Raw EC data.** Where are the binary files, which periods exist, and where do
  the bico CSV files go? They are too large for the data folder.
- **`IRGA75` periods.** Over which periods did the LI-7500 run, with which setup
  changes? This sets `<years>` in steps 6-12 and the release periods in section 1.
- **Open-path correction.** CH-LAE corrects its LI-7500 CO2 fluxes with `opco`,
  trained on two years of overlap with an LI-7200. CH-FRU has no closed-path
  analyser, so that training data does not exist here. Which correction applies?
