# GIS & Remote Sensing Analysis: Topographic Wetness Index (TWI)

## 📌 Project Overview

This project demonstrates a practical **GIS and Remote Sensing workflow using Google Earth Engine (GEE)** for Topographic Wetness Index (TWI) analysis.

The project focuses on deriving terrain-based hydrological information from **MERIT Hydro** elevation and upstream drainage area data, calculating TWI, classifying it into wetness classes, visualizing the results on an interactive map, and exporting GIS-ready outputs for the selected study area.

## 🗺️ Study Area

The analysis was conducted using a study-area boundary imported from a **Google Earth Engine Asset**.

The boundary was used to clip the data and generate spatially focused TWI results.

## 🎯 Objectives

* Extract elevation and upstream drainage area using Google Earth Engine
* Calculate slope from the DEM
* Calculate the Topographic Wetness Index (TWI)
* Classify TWI into wetness classes
* Visualize the results on an interactive map with a legend
* Calculate TWI statistics and the area of each class
* Generate a TWI distribution chart
* Create export-ready GIS outputs (GeoTIFF)
* Demonstrate practical GIS and Remote Sensing skills

## 🧮 TWI Formula

```text
TWI = ln( a / tan(β) )
```

* **a** = specific catchment area (m²/m), derived from upstream drainage area
* **β** = slope angle (radians)

Higher TWI values indicate areas where water tends to accumulate, such as valleys and flat low-lying ground. Lower values indicate drier areas such as ridges and steep slopes.

## 🔬 Methodology

The project workflow includes the following steps:

1. Import the study-area boundary from a GEE Asset
2. Load MERIT Hydro (`MERIT/Hydro/v1_0_1`)
3. Extract elevation (`elv`) and upstream drainage area (`upa`)
4. Calculate slope using `ee.Terrain.slope()` and convert it to radians
5. Calculate specific catchment area from upstream area and cell size
6. Calculate TWI using `ln(a / tan β)`
7. Clip the result to the study area
8. Classify TWI into three wetness classes
9. Calculate statistics, class areas and a histogram
10. Export the TWI and TWI-class rasters to Google Drive

## 🧮 TWI Classification

| Class | TWI Value | Description |
|---|---|---|
| 1 | < 8 | Dry |
| 2 | 8 – 12 | Moderately wet |
| 3 | > 12 | Very wet |

*Thresholds are indicative and can be adjusted based on the TWI distribution of the study area.*

## 🛠️ Tools & Technologies

* **Google Earth Engine**
* **JavaScript**
* **GIS**
* **Remote Sensing**
* **MERIT Hydro**
* **Terrain & Hydrological Analysis**
* **Spatial Analysis**
* **Thematic Mapping**
* **Data Visualization**

## 📊 Results

The processed data was used to generate a continuous TWI map and a classified wetness map for the study area.

The outputs show the spatial pattern of potential water accumulation, the distribution of wetness classes, and the area covered by each class. They can support further GIS-based analysis and interpretation.

## 📈 Key Findings

* TWI highlights areas where water is likely to accumulate within the study area.
* Google Earth Engine enables efficient processing of large-scale terrain and hydrological datasets.
* Combining slope and upstream drainage area converts raw elevation data into meaningful hydrological information.
* The resulting outputs can be used for flood, soil moisture, agricultural and environmental analysis.

## 💡 Applications

The workflow can be adapted for:

* Flood risk and hazard assessment
* Soil moisture and wetness mapping
* Landslide susceptibility mapping
* Watershed and drainage analysis
* Groundwater potential zoning
* Agricultural and land-use planning
* Wetland and ecological studies
* Infrastructure and site suitability analysis

## ⚠️ Limitations

* MERIT Hydro has a resolution of about 90 m, which is coarser than SRTM (30 m).
* TWI is a terrain-based index and does not account for soil, rainfall or land cover.
* Class thresholds are indicative and should be calibrated for each study area.

## 🚀 How to Use

1. Sign in to the [GEE Code Editor](https://code.earthengine.google.com/).
2. Copy the contents of `gee/twi_analysis.js` into a new script.
3. Replace the asset path with your own study-area boundary:
   ```javascript
   var aoi = ee.FeatureCollection('users/yourname/your_asset');
   ```
4. Click **Run**.
5. Open the **Tasks** tab and click **Run** to start the exports.

## 📁 Project Structure

```text
GIS-TWI-Analysis/
│
├── README.md
├── results.md
└── gee/
    └── twi_analysis.js
```

## 🚀 Future Improvements

Future work can include:

* Higher-resolution TWI using a 30 m DEM and flow accumulation
* Comparison of multiple DEM and hydrography datasets
* Combining TWI with slope, rainfall and land cover
* Flood and landslide susceptibility modeling
* Accuracy assessment against reference data
* Machine Learning and GeoAI integration
* Interactive web mapping

## 👩‍💻 Author

**Zohra**

GIS & Remote Sensing | Geospatial Analysis | Google Earth Engine

---

⭐ If you find this project useful, feel free to explore the repository and connect with me for GIS and Remote Sensing projects.
