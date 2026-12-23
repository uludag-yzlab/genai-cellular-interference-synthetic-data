# Synthetic KPI data for cellular interference classification

This repository provides synthetic cellular interference data in two representations: hourly KPI observations generated with TabDiff and 8-hour window summaries generated with ForestDiffusion. Each representation includes one CSV per interference class.

## Article and citation

Gizem Kıymet Sancaktar, İrem İçöz, Ramazan Bozkır, and Murtaza Cicioğlu. “Generative Artificial Intelligence Based Synthetic Data Generation for Interference Class Classification in Heterogeneous Cellular Networks.” *Computer Communications* (accepted for publication).

**DOI** — Pending.  
**Elsevier article reference** — `COMCOM_108774`

If you use these data, please cite the article above. [Find the article by title](https://scholar.google.com/scholar?q=%22Generative+Artificial+Intelligence+Based+Synthetic+Data+Generation+for+Interference+Class+Classification+in+Heterogeneous+Cellular+Networks%22)

## Download the data

Choose a class and representation below. On GitHub, open the CSV and select **Download raw file**.

| Interference class | Hourly · TabDiff · 3,987 rows per file | 8-hour sliding window · ForestDiffusion · 3,565 rows per file |
|---|---|---|
| Hardware / passive intermodulation (PIM) | [Hourly CSV](data/hourly/Hourly_TabDiff_Hardware_PIM.csv) | [8-hour CSV](data/sliding_window/Rolling8h_ForestDiffusion_Hardware_PIM.csv) |
| External interference | [Hourly CSV](data/hourly/Hourly_TabDiff_External.csv) | [8-hour CSV](data/sliding_window/Rolling8h_ForestDiffusion_External.csv) |
| Inter-cell interference (ICI) | [Hourly CSV](data/hourly/Hourly_TabDiff_ICI.csv) | [8-hour CSV](data/sliding_window/Rolling8h_ForestDiffusion_ICI.csv) |

## What a row represents

- **Hourly.** One row contains 30 synthetic key performance indicator (KPI) values for an hourly observation and one class label, for 31 columns in total.
- **8-hour sliding window.** One row contains 60 synthetic features summarizing an eight-hour window and one class label, for 61 columns in total. Each of the 30 KPIs contributes a window mean (`mean__`) and a sample standard deviation (`std__`, computed with `ddof=1`). Row order has no chronological meaning.
- **Class label.** The `Interference_Tag` column contains one value per file: `Hardware Interference`, `External Interference`, or `Inter-Cell Interference`.

## How the samples were generated

For each representation, we trained a separate generator on the real training records of each interference class. Within each representation, all three classes have the same number of synthetic samples.

| Representation | Generator settings |
|---|---|
| Hourly | TabDiff, learning rate 0.001, batch size 16. Each class used its own model weights at the same checkpoint step (3,000) selected for the study’s hourly ICI experiment. |
| 8-hour sliding window | ForestDiffusion in flow mode, with `n_t=20`, `duplicate_K=200`, `seed=42`, and `n_jobs=4`. |

The release contains synthetic records only. The original operator measurements are commercially confidential.
