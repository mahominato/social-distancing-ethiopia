# Residential crowding in Ethiopian cities

Code for the paper *Residential crowding in Ethiopian cities: spatial patterns, urban form and priority areas for airborne-disease preparedness* (Cholpon Khalibaeva, Saltanat Kydykbekova, Mekia Shigute Gaso).

## Contents

- `Social_Distancing_Ethiopia.ipynb`: the full analysis, run from top to bottom.
  - Task 1: exploratory analysis and maps (RQ1)
  - Task 2: spatial autocorrelation and models (RQ1, RQ2)
  - Task 3: clustering and priority areas (RQ3)
  - Task 4: robustness checks (threshold sensitivity, clustering without the index, current regions, town-level tests, spatial models)
- `requirements.txt`: Python packages.

## Data

The data are not included in this repository. Download them and place them next to the notebook:

1. **Ease of Social Distancing Index, Ethiopia, v1.0** (WorldPop, CC BY 4.0), DOI [10.5258/SOTON/WP00711](https://doi.org/10.5258/SOTON/WP00711): `ETH_SocialDistancing_v1_0_index.shp` with its `.shx`, `.dbf`, `.prj`, `.cpg` files.
2. **geoBoundaries ETH ADM1** (gbOpen): save as `boundaries/ETH_ADM1.geojson`.

## How to run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute Social_Distancing_Ethiopia.ipynb
```

A full run takes about 7 minutes on a laptop. Tables and figures are written to `outputs/`.

## Citation

If you use this code, please cite the paper and the dataset:
Chamberlain, H. R., Lazar, A. N. and Tatem, A. J. (2021). Ease of Social Distancing Index, mapped for urban areas in sub-Saharan Africa, version 1.0. WorldPop, University of Southampton. doi:10.5258/SOTON/WP00711.
