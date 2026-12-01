# Did a pre-visit e-questionnaire shorten first consultations?

English | [한국어](README.ko.md)

An outpatient operations study (single-center gynecology clinic, May 2022 – Dec 2025) on whether an electronic pre-visit questionnaire shortens first consultations. A first comparison showed no effect, which did not match what staff saw, so the metric itself was rebuilt.

![Cohort, metric and results](docs/images/study-figure.png)

## What the code does

1. **Prepare the cohort** (`scripts/01`): from 31,033 first visits, keep patients whose route before consultation was check-in and apply exclusion rules, leaving 13,950 patients across three periods (before launch, manual re-entry, automatic entry).
2. **Redefine the metric**: the consultation start is the later of check-in and the previous patient's consultation end. In about 70% of pre-filled cases, the wait for the previous patient had been hidden inside the old measure.
3. **Plot visit times** (`scripts/02`) and **compare periods** (`scripts/03`), splitting patients by whether they completed the questionnaire before the visit or after arrival.
4. **Sensitivity analysis** including obstetrics visits (`scripts/04`).

## Key finding

Completing the questionnaire **before** the visit mattered more than having it: 11.6 vs. 16.1 minutes with manual entry and 11.5 vs. 16.6 minutes with automatic entry (both P < 0.001).

## Data availability

Patient data are not included and cannot be shared. Paths are read from `OBGYN_DATA_ROOT` and `OBGYN_OUTPUT_ROOT` (see `scripts/00_setup.R`).

## Running

Run order is in the [Korean README](README.ko.md). R packages are listed in `r-packages.txt`.

**Built with:** R · dplyr · data.table · lubridate · ggplot2
