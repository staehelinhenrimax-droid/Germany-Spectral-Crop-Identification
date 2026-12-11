# Data

This directory holds local inputs and generated datasets for the 2023 Germany crop classification workflow. Paths below are relative to the repository root. See the [project README](../README.md) for notebook order and results.

## Before processing data

Create the `spectralcrops-geoai` Conda environment from the root `environment.yml` by following the [setup instructions](../README.md#how-to-run). The environment includes `pyarrow` for the EuroCropsV2 Parquet files, `omnicloudmask` for Sentinel-2 cloud masking, and `earthengine-api` for the optional AlphaEarth exports. Authenticate with Earth Engine and configure a Google Cloud project if you plan to run those exports.

## Source data

| Source | What to obtain | Local use |
| --- | --- | --- |
| [EuroCropsV2, European Commission Joint Research Centre](https://jeodpp.jrc.ec.europa.eu/ftp/public/JRC-OpenData/DRLL/EuroCropsV2/) | The 2023 Parquet file or files for the German study region used in the notebook | Place the reference polygons under `data/raw/vectors/` and point the notebook at the downloaded file |
| [Sentinel-2 L2A, Copernicus via Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/sentinel-2-l2a) | March–October 2023 scenes for the selected study areas | The notebook queries the catalogue and creates monthly GeoTIFFs |
| [AlphaEarth Foundations, Google Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) | Optional annual 2023 embeddings for the same study areas | Place exported GeoTIFFs in `data/raw/alphaearth_downloads/` for validation and alignment |

## Generated data

| Path | Contents |
| --- | --- |
| `data/processed/sentinel2_monthly_2023/images/` | Monthly Sentinel-2 reflectance stacks by area |
| `data/processed/sentinel2_monthly_2023/clear_counts/` | Monthly counts of clear observations by pixel |
| `data/processed/sentinel2_monthly_interpolated/images/` | Interpolated, 80-band Sentinel-2 stacks by area |
| `data/processed/masks_80band_expanded_29class/` | Aligned reference crop masks by area |
| `data/processed/tiles_80band_expanded_29class/` | Paired `images/` and `labels/` under `train/`, `val/`, and `test/` |
| `data/processed/alphaearth_2023/images/` | Validated AlphaEarth embeddings aligned to Sentinel-2 for the optional workflow |

The reference masks use crop IDs **1–29** and **255** for ignored pixels. Keep the crop-ID mapping and geographic split consistent across preprocessing, training, and evaluation. Overlapping training tiles can contain repeated ground pixels.

Keep downloaded datasets, generated rasters, and model checkpoints local. Cite the providers listed above and consult their terms for redistribution and attribution.
