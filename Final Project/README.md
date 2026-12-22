# Predicting Seasonal Glacier Mass Balance in the European Alps

Final project for ML & AI for Climate (Fall 2026). Compares a random forest and a neural
network with persistence and degree-day baselines for predicting winter and summer mass
balance on 67 Alpine glaciers, using leave-glacier-out and leave-subregion-out validation.

## Data

Not included in the repo because of size. Download into the project folder:

- **WGMS Fluctuations of Glaciers, version 2026-02-10**
  ([wgms.ch](https://wgms.ch/data_databaseversions/)) →
  `DOI-WGMS-FoG-2026-02-10-Mass-Balance/data/`
- **RGI 7.0, region 11 Central Europe**
  ([NSIDC-0770](https://nsidc.org/data/nsidc-0770/versions/7)) →
  `RGI2000-v7-Glacier-Outlines/`
- **ERA5-Land monthly means**
  ([Copernicus CDS](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land-monthly-means)) →
  `era5land_alps_monthly_1950_2025.nc`. The download request is in Section 1 of the notebook.

## Run

```
pip install pandas numpy geopandas xarray netcdf4 matplotlib scikit-learn contextily
```

Open `FinalProject.ipynb` and run all cells.
