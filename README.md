# Replication: Balsakhi Remedial Education Programme

A partial replication in R of Banerjee, Cole, Duflo and Linden (2007), using the Bombay Year 1 data.

## Question

Does assignment to a Balsakhi remedial tutor raise test scores for primary school pupils in Mumbai?

## Main result

With baseline controls, assignment to the programme is linked to a gain of **0.116 SD** in test scores. With standard errors clustered by school, this is **weak evidence (p<0.10)**.

| | No controls | With controls (main) | With controls, no clustering |
|---|---|---|---|
| Effect of Balsakhi (SD) | 0.162 | **0.116** | 0.116 |
| Standard error | 0.119 | **0.069** | 0.021 |
| Significance | not significant | **p<0.10** | p<0.001 |
| Pupils | 4,429 | **3,544** | 3,544 |

**Why the main column uses clustering:** whole schools were assigned to the programme, and pupils in the same school have similar results. The last column does not account for this, so its small standard error makes the result look much more certain than it is. It is shown only for comparison.

## Data

- Source: [Harvard Dataverse, doi:10.7910/DVN/UV6IXY](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/UV6IXY)
- File: `finalbombayyr1_1obs.dta` (one row per child). The data are not included here.
- Starting sample: 4,774 pupils
  - 345 have no endline score, which leaves 4,429
  - 885 more have missing baseline controls, which leaves 3,544

## Method

- **Balance:** baseline score, gender and age compared across groups
- **Attrition:** missing endline scores regressed on assignment
- **Main model:** intention-to-treat regression with baseline score, gender and age as controls, and standard errors clustered by school (`fixest`)
- **Gender:** whether the effect differs between boys and girls

## Other findings

- **Attrition:** no sign that dropout differed between the groups (difference -0.004, p=0.76).
- **Gender:** no significant difference in the effect (0.013, standard error 0.046).
- **Comparison with the paper:** the paper reports average gains of 0.14 SD in year one and 0.28 SD in year two, across more data. The main estimate here is a little lower than the year-one figure.

## Limitations

1. This covers one city and one year, not the full study.
2. It estimates the effect of being assigned to the programme, not of attending it.
3. The estimate is not precise. The standard error is large compared with the effect.
4. A quarter of the starting sample is not in the main model because of missing scores or controls.
5. The gender model does not include a separate term for gender, so that result needs care.

## Files

- `01_load.R`: loads the data and runs all models
- `02_balance.R`: balance table
- `regression_tables.docx`: full regression results

Requires R 4.5+ and the packages haven, tidyverse, fixest, modelsummary and gtsummary. Save the data file in a folder called `data` before running.

## Revision note

An earlier version said that the p<0.001 result strengthened confidence in the finding. That result ignores clustering by school, so the clustered estimate is now the main result.

**Last updated: December 27, 2026**
