README

Project Question

Across the English Premier League seasons between 2016-17 and 2025-26, how often did the home team win, draw and lose and how did the home win rate change over time?

Project Contents

\-`premprojectness.qmd` - Quarto report containing the analysis, code, tables and figures.

-`data/football_results_2016_2026.csv` - supplied data set

\- `PremProjectness.html` - Rendered HTML report, can be "Re-Rendered"

The report reads the csv from a relative path so it does depend on a users particular computer path.

Requirements

R, Quarto, R packages:\`dplyr`` and ` ``ggplot2\`

if packages are not installed, run in r console:

-install.packages(c("dplyr","ggplot2")

Running the report

1.  open this project folder in RStudio
2.  open `PremProjectness.qmd`
3.  click `render`
