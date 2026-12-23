# Habitat-Classification-with-Tessera-and-AlphaEarth-Geo-Foundation-Models
Random Forest classification performance for 14 habitat classes across Finland using three sets of predictors: the 47-layer Datacube, 2025 Tessera embeddings, and 2025 AlphaEarth embeddings and in total of 22 413 ground refrence points of 14 different habitat classes. The baseline uses datacube a 47-layer, multi-source geospatial dataset that combines satellite-derived features, LiDAR-derived features, modelled flooding variables, and distances to water bodies. This baseline is compared against classifiers that use 2025 embeddings from Tessera and AlphaEarth. The aim is to identify which habitat classes, if any, are classified more accurately using these embeddings.
## Notebooks
Datacube.ipynb

The notebook prepares the field reference points for 14 habitat classes. For each point, it reads the values of all 47 Datacube layers from the raster pixel containing that point. It then groups the points into 50 × 50 km spatial blocks, keeping points with the same site identifier (CID) together. The blocks are split into five test folds. In each round, the Random Forest is trained on points from four folds and tested on the remaining fold. The predictions from all five test folds are combined to evaluate the Datacube baseline.

Main output is one GeoParquet file with one row per field reference point. Each row contains the point ID, location, habitat class codes, and values sampled from all 47 Datacube layers at that location. The export also records the row and column of the sampled raster pixel, the assigned 50 × 50 km spatial block, and the test fold used for cross-validation. The notebook separately exports the baseline Random Forest evaluation results, including held-out predictions, class-level performance metrics, and a confusion matrix


Tessera.ipynb

The notebook locates each field reference point on the Tessera raster grid and extracts the 128 embedding values for 2025 from the pixel containing that point. It retains all reference points and marks the Tessera values as missing wherever a complete set of values is unavailable. For each habitat class, it reports how many reference points have all 128 values and how many lack a complete set.

Main output is one GeoParquet row per field reference point. Each row contains the point ID, location, reference habitat class, and 128 Tessera embedding values sampled at that location. The export also records the source UTM zone and the row and column of the sampled raster pixel. Points without valid Tessera embedding values are retained with missing values.


AlphaEarth.ipynb

The notebook locates each field reference point on the AlphaEarth raster grid and extracts the 64 embedding values for 2025 from the pixel containing that point. It reads the raster blocks needed to sample those locations from Source Cooperative and converts the stored integer values to floating-point embedding values. It retains all reference points and marks the AlphaEarth values as missing wherever a complete set is unavailable. For each habitat class, it reports how many reference points have all 64 values and how many lack a complete set.

Main output is one GeoParquet row per field reference point. Each row contains the point ID, location, reference habitat class, and 64 AlphaEarth embedding values sampled at that location. The export also records the source raster tile, its coordinate reference system, and the row and column of the sampled pixel within that tile. Points without valid AlphaEarth values are retained with missing values.


Datacube_Tessera_AlphaEarth.ipynb

The notebook reads the GeoParquet files exported by the Datacube, Tessera, and AlphaEarth notebooks and matches the records by field reference point ID. It keeps points with at least one valid Datacube value and complete sets of Tessera and AlphaEarth embedding values. The evaluation uses the same five spatial folds for all three datasets. In each round, the notebook trains a separate Random Forest for each dataset using identical model settings and the same training points, then evaluates all three models on the same held-out points. It combines the held-out predictions across the five rounds to assess how Tessera and AlphaEarth perform relative to the Datacube baseline for each of the 14 habitat classes.

Main output is one held-out prediction table per model, with the predicted habitat class and class scores for each reference point in the shared test sample. It also reports precision, recall, F1, and average precision for all 14 habitat classes and provides a confusion matrix for each model. For each habitat class, the notebook reports the F1 difference between models and a 95% confidence intervals.

## Methods
