# CLAUDE.md

## What this repo is

Methods documentation for the **CH-FRU flux product** — an eddy-covariance
ecosystem-flux dataset for the grassland site CH-FRU (Früebüel). The actual flux
computation and meteo screening happen in a separate offline pipeline; this
repo's job is to **narrate the methods** used to produce the shared dataset and
publish them as a website.

**Sibling repo.** This repo is set up exactly like the CH-LAE flux product
(`F:\dev\datasets\dataset_ch-lae_flux_product`), and both are expanded in
parallel. Keep the machinery (Quarto config shape, `build_notebooks.py`, the
PowerShell wrappers, the `workflow/` stage layout, the uv environment) identical
in both; a change to the machinery in one repo belongs in the other too. Only the
site-specific bindings differ — site code, titles, URLs, the external data path,
the docs content and the site mark. CH-LAE's
`.claude/skills/site-template/SKILL.md` lists them.

## Layout

- `docs/` — the published Quarto website, with a single config file
  `docs/_quarto.yml`. This is the reader-facing artifact and is kept clean. Only
  pages listed in `_quarto.yml`'s `website.sidebar.contents` are in the nav.
  Build output lands in `docs/_build/html/` (gitignored). The site mark has one
  source, `docs/logo.svg`. Its drawing is inlined into the sidebar brand by
  `docs/_logo-sidebar.html`; that copy is written by hand, so it must be updated
  whenever `logo.svg` changes. `favicon.*` is the tab icon, generated together
  with `logo.png` by `uv run python docs/_raw/render_mark.py`, whose 16 px `.ico`
  frame is hand-drawn in that script and must be edited with the SVG. `logo.png`
  is no longer referenced by the site; the script still generates it as a
  raster of the mark for reuse outside the site.
- `workflow/` — the real working notebooks and scripts, organized by numbered
  stage. This is research scratch space: `build_notebooks.py` stages the
  notebooks onto the site as an appendix behind the generated notebook index, but
  they are not part of the curated narrative. Two reserved folders: `_archive/`
  (dead/experimental, mirrors the stage layout) and `_templates/` (reusable
  notebook templates).
  - `workflow/_archive/10_METEO/` holds the notebooks of the earlier Jupyter Book
    version of this repo (meteoscreening 2021-2025, the meteo downloads, merge and
    gap-filling). They are kept for reference and are not rendered.
- `PLAN.md` — what the dataset is to contain, what exists, and what is missing.
  Read it before starting new work and update it when a stage's state changes. It
  sits at the root rather than in `docs/` because Quarto would publish it; settled
  sections move to `docs/Overview.md` and `docs/Variables.md` and are deleted
  from `PLAN.md`, so the two never state the same thing twice.
- `ROADMAP.md` — features and corrections planned for flux product releases
  after the current one, and what waits for outside data. Each entry points to the
  `PLAN.md` item that holds the background; the work for the current release stays
  in `PLAN.md`. An entry leaves the file once it is scheduled. Also at the root,
  for the same reason.

## Where the detailed guidance lives

The bulk of this project's conventions are scoped to one part of the tree and
live in a `CLAUDE.md` beside the work, so they load when that area is opened
rather than in every session. Read the relevant one before working there.

- `workflow/00_L0_CHECKS/CLAUDE.md` — Level-0 preliminary flux calculation.
- `workflow/10_METEO/CLAUDE.md` — the meteo stage and its three substages.
- `.claude/rules/docs.md` — the Quarto website: build mechanics, notebook
  staging, markup conventions, and how the narrative and per-variable pages are
  organized. (It lives here rather than as `docs/CLAUDE.md` because Quarto
  renders every `.md` under `docs/` onto the public website.)

`.claude/` is **not in git**. It lives in the external data folder,
`F:\Sync\luhk_work\dev-data\datasets-data\dataset_ch-fru_flux_product-data\.claude\`,
and is linked into the repo root as a directory junction (gitignored), so Claude
Code still finds it here. On a new machine, recreate the link from the repo root:
`New-Item -ItemType Junction -Path .claude -Target <that folder>`.
**Commits older than the move still track `settings.local.json` under `.claude/`.**
Git writes and deletes through the junction like any other folder, so checking
out, rebasing across or resetting to such a commit changes the files in the
external folder, and leaving it again deletes them (a rebase on 2026-10-18 emptied
the CH-LAE folder this way). Avoid it, or copy the external folder first.

## Code/data layout and conventions

Code lives in this repo under `workflow/`. The **data files it produces live in a
separate, untracked folder** (not in git — too heavy):
`F:\Sync\luhk_work\dev-data\datasets-data\dataset_ch-fru_flux_product-data\workflow\`.
(The `notebooks\` folder beside it holds the outputs of the archived notebooks.)

The two `workflow/` trees are **kept mirrored 1:1** — same stage folders, same
`IRGA75/` instrument subfolders.

- **Numbering:** a data file carries the **same numeric prefix and relative path
  as the notebook/script that produces it**. Code vs data is told apart by which
  tree it is in, not by the number. (There is no odd/even offset.)
- **Instruments:** CH-FRU has one gas analyser, `IRGA75` (the open-path LI-7500).
  The stages that process fluxes still keep it in an `IRGA75/` subfolder on both
  sides, so the layout matches CH-LAE, which has `IRGA72/` and `IRGA75/`.
- **Filenames:** no spaces. `+` is allowed (e.g. `2017_1+2` for a run over two setup
  periods). A year that is not complete is written with its last month, as in
  CH-LAE: `TA_T1_2_1_2026.09`.
- **Figures stay in the repo** (`docs/images/` for published figures, a
  `figures/` subfolder under the relevant `workflow/` stage for working plots);
  only heavy data (`*.parquet`/`*.csv`/`*.pkl`) goes to the external data folder.
- **Every plot shown in the docs is drawn by a notebook**, never by a script or by
  hand (the CH-LAE rule). The notebooks live in `workflow/95_DOCS_FIGURES/`, one
  per docs page, named after the page (`L3.1_STORAGE_DRIFT.ipynb` serves
  `docs/L3.1.md`). Each shows the figure inline under its `📊 Plot:` heading and
  saves the same figure to `docs/images/`, and the figure caption on the page links
  the notebook (`notebooks/95_DOCS_FIGURES/<name>.html`). A notebook elsewhere in
  `workflow/` that already draws the figure may save it instead; the caption then
  links that notebook. Photos and screenshots are exempt. The folder has no mirror
  in the data tree, because it writes no data.
- Raw inputs and `tests/` outputs live only in the external data folder and are
  gitignored. `workflow/00_DATA/` in the external folder holds the files that no
  notebook produces: the EddyPro output of the Level-0 and Level-1 runs, and the
  EddyPro project and metadata files of every Level-1 run
  (`00_DATA/EDDYPRO_SETTINGS/IRGA75`).
- **The external data folder cannot be assumed present.** Where a notebook depends
  on a value that lives there — a calibration constant, a date — declare the value
  in the notebook with its source file named, use that declaration everywhere
  downstream, and let the external file only **verify** it, behind an availability
  guard. Results must never depend on whether the folder happened to be there.
- **Stages are split per instrument where they process fluxes.** `00_L0_CHECKS/`,
  `20_L1_FLUXES/` and `30_FLUX_POST-PROCESSING_CHAIN/` each have `IRGA75/`. The
  last notebook of a stage or instrument folder is numbered `99` and writes the
  file the next stage reads. `IRGA75` fluxes without the self-heating correction
  carry `noSHC` in their names. `80_FINALIZE/` collects everything into one file.

## Writing register

- **Register: this is scientific documentation. Headings and prose stay neutral
  and professional.** No colloquialisms, no jokes, no second-person warnings
  dressed up as banter. Write `## Known limitations`, not
  `## What will bite you`; `reads approximately 25 % low`, not `reads a quarter
  low`; `their gaps are retained`, not `their gaps stay gaps`. The register is
  that of a data-product manual a stranger will cite, not that of a commit
  message. This applies to the published `docs/` pages **and** to notebook
  markdown, since the notebooks render as site pages too. Direct imperatives
  addressed to the reader (`Filter on the flag before …`) are fine and are not
  what this rules out.

## Notebook headings

- **Every plot and every table gets its own subheading**, so a reader can jump
  to it from the page's table of contents: `📊 Plot: <what it shows>` for a
  figure, `📋 Table: <what it shows>` for a table, one level below the section
  it sits in and never deeper than `####`, which is the depth the site's
  "On this page" sidebar lists (`toc-depth: 4` in `docs/_quarto.yml`). A code cell
  that produces two of them is split so each has its heading. A helper that always
  draws a figure and prints a table together gets one `📊 📋 Plot and table:`
  heading. This is in addition to the caption that `figcap()`/`tabcap()` writes,
  not instead of it.

## Hard rules

- **Never commit or push without being asked.** `git commit` and `git push` run
  only on an explicit request; never as the closing step of a task, and never to
  tidy up a working tree. Staging, diffing and reading the log need no request.
- **Never build the docs** (`quarto render`/`quarto preview`, or
  `build_notebooks.py`) unless explicitly asked. A full site build is
  `build_notebooks.py` (stage) **then** `quarto render docs` **then**
  `build_notebooks.py --clean`, in that order (or just run `deploy.ps1`).
- **Never write a real person's name into this repo.** A site fieldbook and the
  logger programs are personnel records and these notebooks render to a public
  website, so every quoted string is redacted through `redact_people()`, and
  names in prose and code comments count too — use a pseudonym or an invented
  name. `python check_no_names.py` scans the repo and exits non-zero; run it
  before publishing. It reads the redaction map from
  `...\dataset_ch-fru_flux_product-data\fieldbook_gin\redact_names.csv` and
  raises while that map does not exist yet.
