# Data Cleaning and Analysis — Study Notes

Conceptual overview of Exploratory Data Analysis (EDA) and the data-cleaning workflow covered in this module.

## The EDA Framework (7 steps)

1. **Understand the problem** — define the business case, scope, and assumptions before
   touching data. State assumptions explicitly and confirm them.
2. **Acquire and consolidate data** — gather sources, note delimiters/line separators, and
   combine sources if needed.
3. **Inspect the data** — profile for common quality issues.
4. **Address issues** — clean and prepare based on what inspection found.
5. **Prepare for analysis** — encoding, feature engineering, and scaling.
6. **Analyze** — descriptive, visual, and predictive.
7. **Communicate findings** — objective, assumptions, visuals, insights, limitations, next steps.

This project covers **steps 1–4**.

## Combining Data Sets

- **Concatenate** — stack data along rows (`axis="rows"`) or columns (`axis="columns"`).
- **Merge** — join on keys, like a database join:
  - `inner` — only matched rows.
  - `left` — all rows from the left frame; nulls where the right has no match.
  - `right` — all rows from the right frame.
  - `outer` (full) — all rows from both.
- Delimiters (`,` `;` `\t` `|`) separate values; line separators separate rows.

## Data Inspection

| Question | Command |
|----------|---------|
| What are the dtypes / non-null counts? | `df.info()` |
| Where are the nulls? | `df.isnull().sum()` |
| Are there duplicates? | `df.duplicated().sum()` |
| What do the distributions look like? | `df.describe()` |
| How big is it? | `df.shape` |

**Common issues to look for:** incorrect data types, duplicate values, missing values,
erroneous values, outliers, unwanted observations, and unwanted features.

- **Unconventional missing values** hide as `.`, `*`, `N.A.`, or sentinels like `999999` —
  not every missing value shows up as `NaN`.
- **Erroneous values** don't make contextual sense (a 226-year-old student; misspellings that
  fragment a category).
- **Outliers** fall far outside typical values.

## Data Cleaning

- **Missing values** — drop, or impute (zero, mean, mode, another feature's value, or a
  researched value). Dropping every row with a missing value is usually *not* the best move.
- **Outliers** — trimming (remove), winsorizing (cap to a threshold), robust scaling,
  transforming (a math function), or a domain-knowledge decision to keep them.
- **Duplicates** — `df.drop_duplicates()`.

## Preparing Data for Analysis

- **Ordinal encoding** — ordered categories → ranked integers (e.g. poor < fair < good).
- **One-hot encoding** — unordered categories → binary columns. Trade-offs: higher
  dimensionality, sparse data, and overfitting risk.
- **Feature scaling** — MinMax, normalization, standardization.
  - Scale-**sensitive** algorithms: regression, neural networks, PCA, KNN, K-means, SVM.
  - Scale-**insensitive** algorithms: decision trees, random forests, gradient-boosted trees.

## Analysis and Communication

- **Descriptive** — `df.describe()` (means, quartiles, spread).
- **Correlation** — linear relationship between two variables, ranging from -1 to +1.
- **Specialized aggregations** — `groupby` (group rows and apply a function) and `pivot`
  (reshape by pivoting on columns).
- **Communicate** — state the objective and scope, disclose assumptions, use visuals, highlight
  key insights, disclose limitations, and suggest next steps.
