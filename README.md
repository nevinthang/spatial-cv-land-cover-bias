<div align="center">

# Spatial Cross-Validation for Land Cover Classification

**How wrong is your cross-validation score when training samples are clustered?**
A controlled comparison of random and spatial CV estimators on Sentinel-2 land cover classification in tropical Indonesia.

![Python](https://img.shields.io/badge/Python-notebooks-3776AB?logo=python&logoColor=white)
![Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-data%20source-4285F4?logo=googleearth&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-runtime-20BEFF?logo=kaggle&logoColor=white)
![Status](https://img.shields.io/badge/status-research%20code-lightgrey)

</div>

---

## Overview

Field samples are rarely spread evenly: they cluster near roads, accessible sites and existing study areas. Random cross-validation then reports an accuracy that the final map does not deliver, because the model is validated by interpolation but applied by extrapolation.

This repository measures that gap directly. The true map accuracy is known by design, so the **bias** of each CV estimator can be computed exactly:

> **bias = CV estimate − true map accuracy** (positive means optimistic)

📄 Manuscript (Indonesian): *Bias Estimator Cross-Validation Acak dan Spasial pada Klasifikasi Tutupan Lahan Tropis*

## Study design

| | |
| --- | --- |
| **Reference labels** | ESA WorldCover v200 (2021), reclassified to 5 classes |
| **Predictors** | 26 Sentinel-2 features at 10 m, cloud-filtered with Cloud Score+ |
| **Study windows** | 6 windows of 50 × 50 km in Jawa Barat (fragmented) and Kalimantan Tengah (homogeneous, forested) |
| **Training samples** | 200 points per class, 6 clustering levels (L0 random to L5 most clustered), 30 replications per window and level |
| **Model** | Random Forest, 100 trees, `max_features = "sqrt"`, no tuning |
| **True accuracy** | Model trained on all 1,000 points, evaluated on 20,000 independent random pixels per window, weighted by class area |
| **Estimators** | Random k-fold · Block CV · Buffered leave-one-out (BLOO) · kNNDM (geographic) · kNNDM (feature space) |
| **Analysis** | Random-effects meta-analysis across windows (DerSimonian–Laird, Hartung–Knapp intervals); bootstrap intervals for the equivalent distance *d_eq* |

> [!NOTE]
> The reference is a land cover product, not field data, so the experiment is semi-synthetic. Treat the results as exploratory.

## Pipeline

```mermaid
flowchart LR
    A["01 · Data prep<br/>window selection"] --> B["02 · Sampling<br/>and spatial EDA"]
    B --> C["03 · CV experiment<br/>5 estimators vs truth"]
    C --> D["04 · Statistical<br/>analysis"]
```

| Notebook | What it does | Output |
| --- | --- | --- |
| `01-data-prep-and-window-selection` | Downloads labels and 26 features from Earth Engine on one shared 10 m grid, reclassifies to 5 classes, screens 50 × 50 km candidates, selects 6 final windows by fragmentation (lowest, median, highest) | GeoTIFFs, `dataset_manifest.json` |
| `02-sampling-and-spatial-eda` | Estimates the autocorrelation range from variograms, generates clustered samples (6 levels × 30 replications × 6 windows), checks clustering order and sample integrity | Sampling registry, per-window `.npz`, manifest |
| `03-cv-experiment-final` | Trains the model on every sample, computes the true accuracy and each estimator's estimate, builds the bias table | `results_merged`, manifest |
| `04-statistical-analysis` | Meta-analysis of bias by estimator and clustering level, paired comparisons with random CV, BLOO radius analysis, *d_eq*, sensitivity analyses, figures and tables | Tables and figures for the manuscript |

Every notebook opens with an assumptions register and closes with integrity gates. Each one verifies the previous notebook's manifest (file hashes, shapes, ready flags) and stops on a mismatch. All randomness derives from one master seed through named keys, so results do not depend on loop order.

## Getting started

The notebooks were developed on Kaggle (paths under `/kaggle/working` and `/kaggle/input`).

1. **Run in order:** 01, 02, 03, 04. Each notebook takes the previous one's output as an input dataset.
2. **Earth Engine access (notebook 01).** Add two Kaggle secrets:
   - `GEE_PROJECT_ID`
   - `GEE_SERVICE_ACCOUNT_JSON`
3. **No raster data in the repository.** Notebook 01 regenerates it from Earth Engine; one window raster is on the order of 1 GB.

> [!WARNING]
> Never commit a service account key file. If you run outside Kaggle, replace the `UserSecretsClient` lines in notebook 01 with your own authentication.

<details>
<summary><b>Main dependencies</b></summary>

`earthengine-api`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `rasterio`, `geopandas`, `shapely`, `pyproj`, `pylandstats`, `matplotlib`.

Notebook 03 follows the defaults of the R package CAST for kNNDM (`knndm_maxp = 0.5`, `nk_len = 100`, `ks_alpha = 0.05`), implemented here in Python.

</details>

## Selected results

Values from the manuscript, with random-effects 95% intervals across the six windows.

| Finding | Value |
| --- | --- |
| Random k-fold on random samples (L0) | bias +0.0003 |
| Random k-fold on strongly clustered samples (L5) | bias **+0.109** (0.063 to 0.155) |
| Block CV, 5 km (L5) | bias −0.001 |
| kNNDM, geographic (L5) | bias −0.028 |
| kNNDM, feature space (L5) | bias +0.103 |
| BLOO at the autocorrelation range *R* | bias −0.014 (−0.181 to +0.152), very wide |
| Equivalent distance *d_eq* | about 1 to 2 km, intervals up to about 15 km, defined in 22 of 36 window–level cells |

BLOO ran on only 10 replications with 30 validation points per realisation, which explains its wide interval. *d_eq* is not a precise rule.

## Limitations

- "True accuracy" is accuracy against WorldCover, not against field observations.
- Six windows in two regions are too few to test between-window heterogeneity.
- kNNDM in feature space extends the original method, which uses geographic distance only (Linnenbrink et al., 2024).

## Key references

- Linnenbrink, J., Milà, C., Ludwig, M., & Meyer, H. (2024). kNNDM: k-fold Nearest Neighbour Distance Matching Cross-Validation for map accuracy estimation. *Geoscientific Model Development, 17*(15), 5897–5912.
- Milà, C., Mateu, J., Pebesma, E., & Meyer, H. (2022). Nearest neighbour distance matching Leave-One-Out Cross-Validation for map validation. *Methods in Ecology and Evolution, 13*(6), 1304–1316.
- Roberts, D. R., et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography, 40*(8), 913–929.
- Wadoux, A. M. J.-C., Heuvelink, G. B. M., de Bruin, S., & Brus, D. J. (2021). Spatial cross-validation is not the right way to evaluate map accuracy. *Ecological Modelling, 457*, 109692.

## Author and supervisors

**Author:** Nevin Thang

**Supervisors (Dosen Pembimbing):**
- Dr.Eng. Laksmita Rahadianti, S.Kom., M.Sc.
- Aruni Yasmin Azizah, S.Kom., M.Comp.Sc.