# Multi-Modal Solar Forecasting

A prototype exploring how geospatial solar-resource data and satellite imagery can support early-stage solar-site assessment. The project contains a GeoTIFF analysis and CNN experiment in a Jupyter notebook, alongside a Streamlit interface with image-based and coordinate-based demo pages.

> **Project status:** Research prototype. The notebook, saved-model dependency, and Streamlit pages are not yet packaged as a reproducible end-to-end application. The coordinate page currently generates demonstration values rather than querying a trained model.

## Project objective

The aim is to help people explore solar-resource potential for a location before deciding where solar panels might be installed. Solar-resource information can support site screening, but a real installation decision also needs factors such as panel orientation, shading, system losses, local regulations, and a proper photovoltaic yield assessment.

## Repository contents

| Path | Purpose |
|---|---|
| `Notebook/SolarPrediction.ipynb` | GeoTIFF exploration, preprocessing, CNN regression experiment, evaluation and explainability experiments |
| `App/main.py` | Streamlit home page and navigation |
| `App/pages/image_pred.py` | Satellite-image upload and CNN inference interface |
| `App/pages/cord_pred.py` | Map-based coordinate selection and demonstration visualisations |
| `App/images/` | Image and video assets used by the interface |
| `docs/architecture.md` | Application and model workflow diagram |

## Architecture

The diagram separates the notebook's offline training workflow from the two runtime paths in the Streamlit app.

```mermaid
flowchart TD
    U["User"] --> UI["Streamlit home page"]
    UI --> CHOICE{"Choose input path"}

    subgraph IMAGE["Image-based path"]
      IMG["Upload JPG / PNG / JPEG satellite image"] --> PRE["Decode image, convert to grayscale"]
      PRE --> RESIZE["Resize to 64 × 64 and scale pixels to 0–1"]
      RESIZE --> LOAD["Load saved TensorFlow / Keras CNN"]
      LOAD --> INF["CNN regression inference"]
      INF --> IMGOUT["Display scalar output in kWh/m²"]
    end

    subgraph LOCATION["Coordinate-based path"]
      MAP["Select a point on the Folium map"] --> COORD["Read latitude and longitude"]
      COORD --> MOCK["Generate random demo value (3–6)"]
      MOCK --> INSIGHT["Show demo suitability message and synthetic charts"]
    end

    CHOICE --> IMG
    CHOICE --> MAP
    IMGOUT --> UIRESULT["Streamlit displays the result"]
    INSIGHT --> UIRESULT

    subgraph OFFLINE["Separate notebook workflow (not run by the dashboard)"]
      TIF["Global Solar Atlas PVOUT GeoTIFF"] --> RASTER["Read raster and extract 64 × 64 patches"]
      RASTER --> TARGET["Set each patch target to its own mean pixel value"]
      TARGET --> TRAIN["Train CNN regressor in notebook"]
      TRAIN --> ARTIFACT["Save model as solar_forecasting_model.h5"]
    end
    ARTIFACT -. "Expected local model file" .-> LOAD
```

A standalone copy is also available in [docs/architecture.md](docs/architecture.md).

## Notebook workflow

The notebook currently demonstrates these steps:

1. Read a Global Solar Atlas PVOUT GeoTIFF using Rasterio.
2. Inspect raster metadata and visualise the solar-resource raster.
3. Convert raster values and geographic coordinates into a tabular dataset.
4. Handle missing values and explore the distribution of solar-potential values.
5. Extract overlapping 64 × 64 raster patches.
6. Build a TensorFlow/Keras CNN regressor with convolution, pooling and dense layers.
7. Train the model and run evaluation and SHAP/LIME explainability experiments.
8. Save a model artifact as `solar_forecasting_model.h5`.

### Important modelling limitation

In the notebook, each patch's target value is calculated as the mean of that same patch's pixel values:

`y_train = mean(X_train)`

This means the current experiment learns to reproduce a summary of its input patch. It is not yet a validated forecast of future solar generation, and the notebook's train/test split occurs after an earlier model fit. The evaluation should therefore be treated as exploratory, not as an independent estimate of real-world predictive performance. A stronger next version would define an independent target and split the data before training.

The GeoTIFF used in the notebook is named `PVOUT.tif` and comes from the Global Solar Atlas download. The notebook refers to the long-term average daily PVOUT raster. Confirm the exact product metadata and units for the particular downloaded file before interpreting a model output.

## Streamlit application

Run from the repository root after resolving the local file paths described below:

```bash
streamlit run App/main.py
```

The interface offers two paths:

- **Image-based:** accepts JPG, JPEG and PNG uploads, decodes the image, converts it to grayscale, resizes it to 64 × 64, scales pixel values to 0–1, and passes it to a TensorFlow/Keras model.
- **Coordinate-based:** lets the user click a point on a Folium map. The current page generates a random value between 3 and 6 and synthetic historical/nearby comparison charts. These are mock demonstration values, not measured or model-predicted results.

### Model file and local paths

The image page expects `solar_forecasting_model.h5` at a hard-coded local path, and the home page and navigation also contain machine-specific absolute paths. The model file and GeoTIFF dataset are not included in this repository. Consequently, a fresh clone will need those paths made portable and the model artifact supplied before the image-inference path can run. Do not interpret the interface as a hosted or production-ready service.

## Data

The notebook uses a Global Solar Atlas PVOUT GeoTIFF. The source for obtaining Global Solar Atlas data is:

[Global Solar Atlas data download](https://globalsolaratlas.info/download)

The raw raster and generated intermediate files are not committed to this repository. Keep large source datasets and trained model files outside Git unless their size and licensing make repository storage appropriate.

## Main technologies visible in the implementation

- Python
- Jupyter Notebook
- Rasterio and NumPy for raster processing
- Pandas and Matplotlib for data handling and exploration
- scikit-image for patch extraction and resizing
- TensorFlow / Keras for the CNN experiment
- OpenCV for image preprocessing in the Streamlit page
- Streamlit, Folium and streamlit-folium for the interface
- Plotly for demonstration charts
- SHAP and LIME experiments in the notebook

## Current limitations and next steps

- Replace machine-specific absolute paths with paths relative to the repository or configurable settings.
- Add a reproducible environment file with only the dependencies actually required.
- Provide a documented way to obtain the trained model, or make the model artifact reproducibly from the notebook.
- Replace the coordinate page's random values and synthetic charts with a real, validated data lookup or prediction workflow.
- Define an independent prediction target, split data before training, and report metrics from a held-out test set.
- Confirm the raster's exact units and product definition before labelling outputs as annual or daily energy.
- Add genuine screenshots after the application can be run reproducibly.

## Disclaimer

This repository is an educational/research prototype. Its current outputs should not be used alone to make financial, engineering, or solar-installation decisions.
