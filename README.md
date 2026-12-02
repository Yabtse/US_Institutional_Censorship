# Book Censorship in U.S. Schools vs. U.S. Prisons

A data analysis project comparing book bans in American schools and American prisons, written in R and Quarto.

**Authors:** Hajia Ibrahim, Yabtse Amente

**Date:** March 5, 2026

**View the report:** https://yabtse.github.io/US_Institutional_Censorship/

## Overview

Books are removed from shelves in both schools and prisons, but for different reasons. Schools usually pull titles after parents or community members object to their content. Prisons usually restrict reading material for security reasons or under institutional rules. This project puts the two side by side to see how the scale, geography and targets of censorship differ between the two settings.

## Research Questions

1. How does the number of banned books compare between U.S. schools and U.S. prisons?
2. Which states have the most bans, and does the pattern differ between schools and prisons?
3. Which titles are banned most frequently?

## Data

| Dataset | Source | Coverage | Entries |
|---|---|---|---|
| Banned books in prisons | [The Marshall Project](https://www.themarshallproject.org/2022/12/21/prison-banned-books-list-find-your-state) ([CSV](https://s3.amazonaws.com/tmp-gfx-public-data/banned-books20220819/banned_book_data_combined_lists.csv)) | 19 states, collected through public records requests to state departments of corrections | 55,278 |
| Banned books in schools | [PEN America Index of School Book Bans](https://pen.org/book-bans/pen-america-index-of-school-book-bans-2024-2025/) | 22 states, 2021 onward, collected by monitoring school board decisions and district policies | 6,719 |

The raw data files are **not included** in this repository. To run the analysis, download both datasets and save them in the project folder as:

- `Prison.csv`: The Marshall Project data
- `Grid view.csv`: PEN America data

### Data preparation

- The prison data uses two-letter state abbreviations and the school data uses full state names, so school states are converted to abbreviations before the datasets are joined.
- One school entry listed "Nation" as its state and is removed.
- The year is extracted from the school data's "Month YYYY" date strings.
- The state and title comparisons (Questions 2 and 3) are limited to 2021–2025 so the two datasets cover the same period.

## Key Findings

- **Prisons ban far more books than schools.** The prison dataset contains over 55,000 banned books, compared with about 6,700 in the school dataset, though part of the gap may come from how each dataset was collected.
- **A few states account for most bans.** Florida has the most banned books, followed by Texas and Missouri, and Florida and Texas rank near the top in both schools and prisons.
- **Young adult fiction is a frequent target.** *A Clockwork Orange*, *Sold* and *Breathless* top the 2021–2025 list, and many of the 15 most-banned titles are young adult novels with mature themes, such as *A Court of Mist and Fury*, *The Perks of Being a Wallflower* and *Crank*.

## Repository Contents

| File | Description |
|---|---|
| `Book Censorship in Schools vs Prisons.qmd` | Quarto source document containing the full analysis, R code and write-up |
| `index.html` | Rendered, self-contained HTML report (served on GitHub Pages) |

## Reproducing the Analysis

### Requirements

- [R](https://www.r-project.org/)
- [Quarto](https://quarto.org/docs/get-started/)
- The `tidyverse` R package

```r
install.packages("tidyverse")
```

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/Yabtse/US_Institutional_Censorship.git
   cd US_Institutional_Censorship
   ```

2. Download the two datasets listed above and save them in the project folder as `Prison.csv` and `Grid view.csv`.

3. Render the report:

   ```bash
   quarto render "Book Censorship in Schools vs Prisons.qmd" --output index.html
   ```

   You can also open the `.qmd` file in RStudio and click **Render**.

## Limitations

- **Incomplete prison coverage.** The prison data relies on public records requests, so states that did not respond are missing entirely.
- **Possible bias in school data.** PEN America's tracking depends on media reports and advocacy monitoring, which may over-represent high-profile cases in larger districts.
- **Missing values.** In the prison data, author is missing in about 57% of rows, the reason for the ban in about 45%, and the date in about 15%. Some dates go back to 1815, which likely reflects data entry errors.
- **Different collection methods and time periods.** The datasets were gathered differently and span different years, so direct comparisons should be read with care.

## Ethical Considerations

Incarcerated people are a marginalized group whose access to information is already heavily restricted, which raises questions of fairness and non-discrimination. Both datasets are publicly available and well documented.

## Future Work

- Analyze the stated reasons behind individual bans.
- Track how censorship trends change over time and across political climates.
