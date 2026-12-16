# Analysis Methodology and Limitations

This document explains how to interpret the Bellabeat/Fitbit case study and the limits of the available tracker exports. The repository uses Fitabase Fitbit data covering 12 April 2016 to 12 May 2016 from 30 users.

## 1. Analysis context

- **Observation period:** 12 April 2016–12 May 2016.
- **Sample:** 30 tracker users in the available export.
- **Data type:** secondary, device-recorded activity and sleep data, supplemented by user-entered weight-log information where available.
- **Purpose:** descriptive exploration of activity, sleep, and fitness-tracking patterns to inform product and marketing questions.

The sample is small and the observation window is approximately one month. It should be treated as an exploratory case study, not as a representative estimate of all Bellabeat customers or wearable-device users.

## 2. Cleaning decisions and their implications

The repository's `scripts/clean_data.py` documents the current preparation workflow:

| Area | Documented treatment | Interpretation consideration |
|---|---|---|
| Duplicate records | Exact duplicates are removed from minute-sleep and sleep-day exports | Counts after cleaning may differ from raw row counts. |
| Weight log | `Fat` is dropped because 65 of 67 values are missing | Do not draw conclusions about body-fat trends from this field. |
| Date/time fields | Parsed to datetime; rows with invalid dates are dropped | State the cleaned date range when reporting results. |
| Raw versus cleaned data | Original exports remain separate from cleaned files | Use cleaned outputs for analysis and retain raw files for traceability. |

When extending the analysis, report the input file, cleaning step, and resulting row count for each dataset. Different tracker exports have different grains (daily, hourly, or minute-level); do not combine them without aligning the time unit and aggregation logic.

## 3. Coverage and missingness

Not every participant has every type of tracker record for every day. Missing observations may reflect device non-wear, syncing gaps, or unavailable exports; they should not automatically be interpreted as zero activity or zero sleep. Report the number of users and observed days contributing to each metric, and distinguish a genuine zero from a missing record.

## 4. Descriptive patterns are not causal effects

The dataset can describe co-occurring patterns, such as activity and sleep recorded during the observation window. It cannot establish that a particular activity level caused better sleep, weight change, or improved health. Confounding factors, participant routines, and device-use behaviour are not controlled by this observational dataset.

Use wording such as “was associated with” or “was observed alongside”. Avoid causal claims such as “increased”, “improved”, or “led to” unless supported by a suitable study design.

## 5. Product and marketing interpretation

The analysis may help generate hypotheses about which activity and sleep summaries could be useful in a wellness product. It does not establish customer preferences, willingness to pay, campaign effectiveness, or the likely behaviour of Bellabeat's full customer base. Validate product recommendations with representative customer research and prospective experiments before treating them as business conclusions.

## 6. Reporting checklist

Before sharing a chart or recommendation:

1. State the observation period and the number of users contributing to the metric.
2. Identify the source table's grain (daily, hourly, or minute-level).
3. Distinguish missing records from measured zero values.
4. Disclose cleaning choices and any dropped records or columns.
5. Avoid generalising the 30-user sample to all consumers.
6. Describe observed relationships as associations, not causes.
7. Present product or marketing suggestions as hypotheses requiring validation.

---

*Documentation-only guide based on the repository README and cleaning script description. It does not change source data, cleaning code, notebooks, Power BI outputs, or application behaviour.*