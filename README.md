# Radiotherapy Patient Dashboard

A 6-year Power BI dashboard analyzing 10,739 anonymized patient records from a tertiary-care radiotherapy department (2020-2025); patient volume trends, case mix, treatment technique patterns, and recurrence analysis, backed by a full Python exploratory analysis with hypothesis testing.

![Dashboard overview](Images/dashboard-overview.png)
![Clinical deep-dive](Images/clinical-deep-dive.png)

## Overview

10,739 patients over 6 years, averaging ~149 per month. Breast is the largest single case group; roughly 13.6% of records reflect a repeat course, most commonly in the spine and brain.

## Pages

**Patient Dashboard** - KPI overview (total patients, recurrence rate, median age, gender split, monthly volume) with trend sparklines, plus monthly/yearly volume, case mix, treatment site, age & gender distribution, and recurrence trends.

**Clinical Deep-Dive** - A case-type × treatment-technique matrix with annotated clinical interpretation, and a recurrence-rate-by-case-type ranking with its own narrative breakdown (e.g. CyberKnife concentrated in focal lesions, 4DCT driven by lung motion management, TBI isolated to hematologic conditioning).

## Key insights

- **Lung has the highest recurrence rate (30.0%)** - nearly double Prostate or Head & Neck, consistent with more aggressive disease biology.
- **TOMO is the default workhorse technique**, used across nearly every case type, heaviest in Head & Neck.
- **CyberKnife (CK) concentrates in Liver/HCC and Brain Tumor** - its role as a focal SBRT/SRS technique, not a broad-field one.
- **TBI is used exclusively for Hematologic cases** - matching its specific role as pre-transplant conditioning.

## Exploratory data analysis (Python)

Before the dashboard, [`patient_data.ipynb`](patient_data.ipynb) runs a full statistical EDA on the cleaned dataset - univariate distributions, a data quality audit, and hypothesis testing (Wilson confidence intervals on recurrence rates, chi-square and Cramer's V for association strength) rather than relying on the dashboard's visual trends alone.

- **A clear multi-year technique shift**: TOMO rose from 33.1% to 44.3% of cases (2020-2025), 3DCRT fell from 48.5% to 27.6%, and CyberKnife rose from 15.7% to 26.4% - a real department-wide shift toward TOMO/CK and away from 3DCRT.
- **Recurrence by age is non-monotonic**: it peaks in Young Adult (18-40, 16.3%) and Adult (41-60, 15.0%), and is lower at both ends (Pediatric 10.4%, Elderly 75+ 11.2%).
- **No recurrence difference by sex** (14.3% F vs 13.5% M, p=0.27, Cramer's V=0.011 - negligible), but age differs significantly between sexes (median 56 F vs 63 M, p<0.001) - a case-mix difference, not a recurrence-risk one.
- **CECT, ABC (breath-hold), 4DCT and fiducial-tracking usage** extracted from free-text remarks and profiled by site group, directly answering which case types rely most on each simulation technique.
- **A small, declining CUP/MUO (cancer of unknown primary) cohort** - 57 cases (0.5% of all data), trending down from 16 (2020) to 5 (2025).

Limitations (small-n site groups, free-text parsing coverage) are documented in the notebook itself.

## Tech stack

Power BI Desktop · DAX measures · Power Query (M) · custom report theme
Python (pandas, NumPy, SciPy, Matplotlib, Seaborn) for the EDA notebook

## Data source & methodology

CT-simulation logs from a tertiary-care radiotherapy department, 2020-2025 (six annual sheets), cleaned and anonymized, patient names and MR numbers removed prior to analysis. Non-clinical QA/training entries were excluded and the `OTHER` site bucket was manually reclassified during cleaning; 2 further rows with no diagnosis text were dropped during EDA, leaving 10,739 records. Recurrence is inferred from sequential RT-number suffixes; treatment site and case type are derived from diagnosis and site text. Figures reflect a fixed export snapshot, not a live data feed.

## Author

**Vineeth Muraleedharan**  · [GitHub](https://github.com/Vineeth-Muraleedharan)
