# Land use classification in Veliky Novgorod

`Novgorod_EN.ipynb` is a Google Colab notebook for classifying current urban land use and exploring potential uses of urban voids in Veliky Novgorod, Russia. It compares Logistic Regression, SVM, Random Forest and CatBoost using spatial cross-validation and SHAP feature importance. Two series of models are evaluated, with and without building morphology features.

## Input data and execution

- Required file: `ZU_with_all_predictors_EN.gpkg` (layer `ZU_with_all_predictors`), containing parcel geometries, land use labels and spatial predictors.
- Place the file in `MyDrive/sentinel2/output/`, then open the notebook in Google Colab and mount Google Drive. Adjust the input and output paths if using a different directory.
- Run the preprocessing cells before training the models. The notebook includes saved preprocessing outputs.

## Outputs

- `ml_datasets.pkl` contains the prepared training, test and urban void datasets, feature lists, class labels, spatial folds and fitted scaler.
- `train_set.gpkg`, `test_set.gpkg` and `vacant_set.gpkg` contain the corresponding spatial subsets.
- Diagnostic outputs include class distributions, the spatial split, correlation plots, VIF and Moran's I tables.
- Subsequent model training and analysis generate fitted models, evaluation metrics, SHAP results, and GeoPackages with predictions, including `vacant_analysis_full.gpkg` and `full_dataset_predictions.gpkg`.

Most outputs are saved to `MyDrive/sentinel2/output/ml_data_en/`.
