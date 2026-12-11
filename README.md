# Crop Classification Using Spectral Satellite Data

## Short summary

This SDS 320 project maps crop types in selected areas of Germany in 2023. It combines monthly Sentinel-2 imagery with EuroCropsV2 field labels to train a class-weighted U-Net. The main experiment uses 80 input bands and a ResNet34 encoder. An exploratory AlphaEarth workflow is documented separately.

## Research question

How accurately can crop types be distinguished from their Sentinel-2 spectral reflectance across the growing season?

## Data sources

| Dataset | Provider and access | Project use |
| --- | --- | --- |
| EuroCropsV2 | European Commission Joint Research Centre, [EuroCropsV2 catalogue](https://jeodpp.jrc.ec.europa.eu/ftp/public/JRC-OpenData/DRLL/EuroCropsV2/) | 2023 field polygons and crop labels for the German study areas, distributed in Parquet format |
| Sentinel-2 Level-2A | Copernicus, accessed through the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/sentinel-2-l2a) | March–October 2023 surface reflectance, processed into GeoTIFF composites |
| AlphaEarth Foundations | Google, accessed through [Google Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) | Annual 2023 satellite embeddings exported as GeoTIFFs for exploratory experiments |

See [data/README.md](data/README.md) for local paths, formats, and preparation notes.

## Methods

1. Select 112 study areas and split them geographically into 97 training, 8 validation, and 7 test areas. Each area's tiles stay in the same split.
2. Retain the 30 most common crop categories and merge temporary and permanent grassland into one class, yielding 29 classes.
3. Select up to five Sentinel-2 scenes per month from March through October. Mask clouds with OmniCloudMask, create monthly composites, interpolate gaps, and stack ten bands from each of the eight months.
4. Rasterize the crop labels on the imagery grid and generate 128 × 128-pixel tiles with a stride of 64 pixels.
5. Train class-weighted U-Nets with ResNet18 and ResNet34 encoders. Use validation areas for model selection and held-out test areas for final evaluation. Assign each reference field its most frequent predicted crop for field-level scoring.

## Repository structure

| Path | Contents |
| --- | --- |
| `notebooks/Functionalized_workflow.ipynb` | Main Sentinel-2 workflow, including preprocessing, training, evaluation, and figures |
| `notebooks/` | Main workflow and separate AlphaEarth experiment |
| `scripts/` | Reusable preprocessing, training, and evaluation functions |
| `environment.yml` | Conda environment and pip dependencies for the notebooks |
| `data/README.md` | Input sources and local data layout |
| `docs/` | Interactive comparison map published through GitHub Pages |

## How to run

Clone this repository and run these commands from its root:

```bash
conda env create -f environment.yml
conda activate spectralcrops-geoai
```

Conda installs the packages in the nested `pip:` list as part of setup. If the environment already exists, run `conda env update -f environment.yml` to apply dependency changes.

1. Open `notebooks/Functionalized_workflow.ipynb` in VS Code or Jupyter and select `spectralcrops-geoai` as the kernel.
2. Set `project_dir` to the root of your checkout and prepare the inputs listed in [data/README.md](data/README.md).
3. Run the notebook in order from area selection through imagery preprocessing, mask generation, tiling, training, and evaluation. To reproduce the reported scores, use the original geographic split and the matching checkpoint. If those files are unavailable locally, rebuild the data and retrain before evaluating.

The optional AlphaEarth export workflow also requires Earth Engine authentication and a configured Google Cloud project.

## Results

On the seven held-out test areas, the 80-band ResNet34 model achieved **85.38% pixel accuracy**, **85.53% field accuracy**, **53.70% field-level macro F1**, and **42.88% field-level macro IoU**. Grassland and maize performed well, and asparagus reached a field-level F1 of 81.63% despite representing only 0.32% of labeled training pixels.

[Interactive comparison of reference labels and model predictions](https://staehelinhenrimax-droid.github.io/Germany-Spectral-Crop-Identification/)

## Limitations

Evaluation covers selected German study areas in one year. Some classes have very few reference test fields, making their per-class scores sensitive to individual errors. Broad or spectrally similar classes can be difficult to distinguish. A single annual reference label can also differ from the field cover visible at particular points in the growing season.

## AI use

ChatGPT assisted with coding, debugging, evaluation and visualization workflows, and drafting documentation.

## Licence and citation

Check the repository for a code licence and consult each provider's terms before reusing source imagery or field data. To reference this work, cite Henri Staehelin's SDS 320 project, *Crop Classification Using Spectral Satellite Data*, and link to the [project repository](https://github.com/staehelinhenrimax-droid/Germany-Spectral-Crop-Identification). Cite the relevant data providers separately.
