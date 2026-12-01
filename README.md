# Fatal Outcomes of Two- and Three-Wheeler Crashes in Dhaka

Analysis code for the study "Spatial Assessment and Explainable Ensemble Modelling of Factors Associated with Fatal Versus Severe Non-Fatal Outcomes in Two-Wheeler and Three-Wheeler Crashes in Dhaka, Bangladesh".

Department of Urban and Regional Planning, Khulna University of Engineering & Technology (KUET).

## Contents

| File | Description |
|---|---|
| `Dhaka_Crash_Results_Analysis_Final.ipynb` | Complete analysis code (Google Colab notebook) |

## Methods

1. Network kernel density estimation, global Moran's I and Getis-Ord Gi* on the road network.
2. Firth logistic regression for factors associated with a fatal outcome.
3. Random Forest, XGBoost, CatBoost and a soft-voting ensemble, compared with grouped cross-validation; SHAP for variable importance.
4. Empirical Bayes maps of the observed and predicted probability of a fatal outcome on the road network.

## Data

The crash records are not included in this repository. The notebook reads the file `Merged_Crash_Data_Dhaka_Ready.xlsx` from the Google Drive folder `Dhaka_Crash_Project/01_Data`. Road network data come from OpenStreetMap.

## How to run

1. Place the data file in `My Drive/Dhaka_Crash_Project/01_Data/` in Google Drive.
2. Open the notebook in Google Colab.
3. Select **Runtime > Run all** and allow Google Drive access.
4. The results are saved in `Dhaka_Crash_Project/02_Outputs_Final` and in `Dhaka_Crash_Outputs_Final.zip`.

A full run takes about 2 to 3 hours. If the session stops, run all cells again. Completed steps are loaded from saved checkpoints.

## Reproducibility

All random processes use a fixed seed (2026). The reported results were produced in November 2026. OpenStreetMap data and package versions change over time, so a later run may give slightly different spatial results.

## Authors

Group 11, Transportation Planning Studio, Department of Urban and Regional Planning, KUET.

## License

This code is shared for academic use under the MIT License.
