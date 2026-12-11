# Application and model workflow

This diagram separates the notebook's offline model-training workflow from the Streamlit application's runtime paths. The coordinate page currently uses generated demo values; it is not connected to the notebook's spatial lookup or a trained coordinate model. The image page expects a locally saved Keras model file that is not included in this repository.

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
