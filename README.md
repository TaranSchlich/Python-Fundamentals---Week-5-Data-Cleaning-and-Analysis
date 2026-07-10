# Python Fundamentals — Week 5: Data Cleaning and Analysis

## Repository Overview

This repository contains coursework for the Data Cleaning & Analysis module, centered on a
graded Exploratory Data Analysis (EDA) project that profiles the U.S. federal
space-procurement market using ~9,700 prime-contract awards from USASpending.gov.

**Live notebook:** [Google Colab](https://colab.research.google.com/drive/1Bel4W9QlUhb1B0L0p7JBLTR65Cyd8j9T) (view-only)

## File Structure

```
.gitignore
GB885_Assignment_5_Schlichtmann_T.ipynb
data/fsp_awards_clean.csv
NOTES.md
README.md
```

## Repository Contents

| File | Topic | Purpose |
|------|-------|---------|
| `GB885_Assignment_5_Schlichtmann_T.ipynb` | Graded assignment | EDA (steps 1–4) on federal space-procurement awards using Pandas |
| `data/fsp_awards_clean.csv` | Cleaned dataset | Analysis-ready output of the notebook (6,520 awards × 17 fields) |
| `NOTES.md` | Study notes | Conceptual overview of the EDA workflow and data-cleaning topics |

## Featured Assignment: Federal Space Procurement Analysis

**Business question:** How large is the U.S. federal space-procurement market, who wins it,
which agencies fund it, where does SpaceX sit, and how much of the market is openly competed
vs. sole-source?

Framed from the perspective of a business-operations analyst supporting leadership planning,
the notebook performs the first four EDA steps — problem definition, dataset design and
creation, data inspection, and data cleaning — and exports an analysis-ready table.

### Key results (FY2017+ base actions)

- **~$73.35B** in obligations across **6,520** prime awards after scoping and cleaning.
- Top primes by obligation: Caltech/JPL ($20.4B), **SpaceX ($13.4B, #2 overall)**, United Launch
  Alliance ($7.4B), Northrop Grumman ($5.3B), Lockheed Martin ($5.3B), Boeing ($3.5B).

### Data-quality issues identified and handled

- Dropped 269 unused columns (286 → 17).
- Parsed date fields from strings; cast `naics_code` from float to a clean string ID.
- Removed back-dated awards by scoping to FY2017+ base actions.
- Backfilled 2 missing parent-company names; 14 null NAICS codes resolved by scoping.
- Resolved contractor-name fragmentation: merged two Lockheed spellings, and distinguished
  SpaceX (`SPACE EXPLORATION TECHNOLOGIES CORP.`) from a same-prefix look-alike
  (`SPACE EXPLORATION ENGINEERING, LLC`) so market share is not misattributed.

## Key Concepts Covered

- The EDA framework: problem definition → acquisition → inspection → cleaning → preparation →
  analysis → communication (this project covers the first four steps).
- Data inspection: dtypes, duplicates, missing and unconventional-missing values, erroneous
  values, and outliers.
- Cleaning strategies with documented trade-offs (drop vs. impute; retaining outliers by
  domain knowledge).
- Categorical normalization and entity disambiguation on messy federal data.

## Installation & Execution

```bash
pip install pandas matplotlib jupyter
jupyter notebook GB885_Assignment_5_Schlichtmann_T.ipynb
```

As graded, the notebook is run in Google Colab and prompts for the raw `Awards.csv` upload.
The cleaned output it produces is provided here in `data/fsp_awards_clean.csv`.

## Data Source

[USASpending.gov](https://www.usaspending.gov/) — prime contract Award Search. Filter:
space-related Product/Service Codes (PSCs) covering space R&D, space vehicles/launchers, launch
services, and missile/space-defense R&D; award activity FY2017–2026. Raw extract: 9,716 awards
× 286 columns. Dollars reported are obligations (money committed), not award ceilings.
