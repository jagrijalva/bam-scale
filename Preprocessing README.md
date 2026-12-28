# How to use the earlier BAM analysis

This folder documents a historical analysis of the 2006 Latino National Survey. It contains code only. The repository excludes the original survey, imputed respondent data, and saved cluster assignments.

## Choose a workflow

1. **Starting with the original ICPSR survey.** Use [the standalone comparison](https://github.com/jagrijalva/acculturation-cluster). It passes the five completed indicators directly to the estimation code. The historical [Phase 1 outline](Phase_1_Preprocessing.qmd) records part of the earlier procedure and omits some recodes. Its chunks are disabled.
2. **Checking the original groups.** Use the [saved-assignment check](https://github.com/jagrijalva/acculturation-pgi/blob/main/lns-2006.R) with an authorized copy of the study's preserved analytical file. The original four groups had 433, 705, 378 and 3,269 respondents. Use the numerical assignments in that file to reproduce group summaries.
3. **Refitting the earlier comparison.** With a compatible processed input, follow the instructions below. This estimates new partitions. Neither matching the sample size nor using the same seed guarantees that a new fit assigns the same respondents to each group.

## Refit from a supplied input

Use R, Quarto and XeLaTeX. In R, install the packages if needed.

```r
install.packages(c("pacman", "tidyverse", "mclust", "cluster", "factoextra",
                   "e1071", "dbscan", "fpc", "knitr", "rmarkdown"))
```

Place exactly one authorized input in `data/processed/` or set the environment variable `BAM_INPUT` to its file path. The report recognizes three historical names, `lns_with_clusters_k4.rda`, `lns_clean.rda` and `clean_data.rda`. These filenames can refer to different data structures. The report checks for exactly one data frame named `lns_subset` or `lns_clean`, 4,785 rows, and five complete numeric indicators. A saved assignment column, when present, is tabulated separately from the new estimates.

From the repository root run

```sh
quarto render Phase_2_Comparative_Cluster_Analysis.qmd --to pdf
```

The report standardizes AMERICAN, CULTURAL_IDENTITY, KEEPSPAN, DISTINCT and LEARNENG. It compares k-means, Gaussian mixtures, fuzzy c-means, Ward clustering and DBSCAN. The Gaussian mixtures use EEV covariance and seed 2500. Initializations and software versions can affect the fitted partition. Cluster numbers are arbitrary across fits. Keep the original assignments intact.

The report produces a PDF without exporting respondent data or overwriting any assignment file. The scripts here cover the comparison only. They do not reproduce the working paper's bootstrap or cross-validation analyses.

## Sources

- [Latino National Survey, 2006, ICPSR 20862](https://www.icpsr.umich.edu/web/ICPSR/studies/20862)
- [Working paper, version 2](https://doi.org/10.33774/apsa-2026-3lm69-v2)
- [Harvard Dataverse record cited by the working paper](https://doi.org/10.7910/DVN/0ST9RC)
