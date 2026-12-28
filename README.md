# Habitat-Classification-with-Tessera-and-AlphaEarth-Geo-Foundation-Models
Random Forest classification performance for 14 habitat classes across Finland using three sets of predictors: the 47-layer Datacube (Finnish Environmental Institute), 2025 Tessera embeddings (Z. Feng et alt. 2025) and 2025 AlphaEarth embeddings (Brown et alt. 2025) and in total of 22 413 ground refrence points of 14 different habitat classes. The baseline uses datacube a 47-layer, multi-source geospatial dataset that combines satellite-derived features, LiDAR-derived features, modelled flooding variables, and distances to water bodies. This baseline is compared against classifiers that use 2025 embeddings from Tessera and AlphaEarth. The aim is to identify which habitat classes, if any, are classified more accurately using these embeddings.
## Notebooks
### Datacube.ipynb

The notebook prepares the field reference points for 14 habitat classes. For each point, it reads the values of all 47 Datacube layers from the raster pixel containing that point. It then groups the points into 50 × 50 km spatial blocks, keeping points with the same site identifier (CID) together. The blocks are split into five test folds. In each round, the Random Forest is trained on points from four folds and tested on the remaining fold. The predictions from all five test folds are combined to evaluate the Datacube baseline.

Main output is one GeoParquet file with one row per field reference point. Each row contains the point ID, location, habitat class codes, and values sampled from all 47 Datacube layers at that location. The export also records the row and column of the sampled raster pixel, the assigned 50 × 50 km spatial block, and the test fold used for cross-validation. The notebook separately exports the baseline Random Forest evaluation results, including held-out predictions, class-level performance metrics, and a confusion matrix


### Tessera.ipynb

The notebook locates each field reference point on the Tessera raster grid and extracts the 128 embedding values for 2025 from the pixel containing that point. It retains all reference points and marks the Tessera values as missing wherever a complete set of values is unavailable. For each habitat class, it reports how many reference points have all 128 values and how many lack a complete set.

Main output is one GeoParquet row per field reference point. Each row contains the point ID, location, reference habitat class, and 128 Tessera embedding values sampled at that location. The export also records the source UTM zone and the row and column of the sampled raster pixel. Points without valid Tessera embedding values are retained with missing values.


### AlphaEarth.ipynb

The notebook locates each field reference point on the AlphaEarth raster grid and extracts the 64 embedding values for 2025 from the pixel containing that point. It reads the raster blocks needed to sample those locations from Source Cooperative and converts the stored integer values to floating-point embedding values. It retains all reference points and marks the AlphaEarth values as missing wherever a complete set is unavailable. For each habitat class, it reports how many reference points have all 64 values and how many lack a complete set.

Main output is one GeoParquet row per field reference point. Each row contains the point ID, location, reference habitat class, and 64 AlphaEarth embedding values sampled at that location. The export also records the source raster tile, its coordinate reference system, and the row and column of the sampled pixel within that tile. Points without valid AlphaEarth values are retained with missing values.


### Datacube_Tessera_AlphaEarth.ipynb

The notebook reads the GeoParquet files exported by the Datacube, Tessera, and AlphaEarth notebooks and matches the records by field reference point ID. It keeps points with at least one valid Datacube value and complete sets of Tessera and AlphaEarth embedding values. The evaluation uses the same five spatial folds for all three datasets. In each round, the notebook trains a separate Random Forest for each dataset using identical model settings and the same training points, then evaluates all three models on the same held-out points. It combines the held-out predictions across the five rounds to assess how Tessera and AlphaEarth perform relative to the Datacube baseline for each of the 14 habitat classes.

Main output is one held-out prediction table per model, with the predicted habitat class and class scores for each reference point in the shared test sample. It also reports precision, recall, F1, and average precision for all 14 habitat classes and provides a confusion matrix for each model. For each habitat class, the notebook reports the F1 difference between models and a 95% confidence intervals.

## Methods
### Five-fold spatial cross-validation

The Datacube notebook builds a 50 × 50 km grid in ETRS-TM35FIN (EPSG:3067). Reference points that share a CID (site identifier) are assigned together to the grid cell containing their mean location. The grid cells are assigned to five folds with grouped cross-validation, so all points assigned to a cell stay in the same fold. Each fold serves once as the test set. Points in the other four folds are used for training. Test predictions from the five folds are pooled for the nationwide evaluation.
The comparison of datasets reuses these fold assignments. In each fold, it excludes a training point if it shares a native raster pixel with any test point in any of the three predictor datasets. The same training exclusions are applied to all three classifiers.


### Numerical and categorical predictors

The Datacube supplies 42 numerical bands and five categorical bands (dc_29, dc_42, dc_43, dc_45, and dc_47). Numerical values enter the Random Forest directly, with missing values kept as NaN. The categorical codes are converted to binary indicator columns using one-hot encoding. The encoder learns the categories from the training points of each fold and applies that encoding to the held-out points. Tessera's 128 features and AlphaEarth's 64 features enter their respective classifiers as numerical predictors.


### Random forest classification

Each Random Forest combines 300 decision trees. A tree is trained on a sample drawn with replacement from the training points for that fold. At each split, the tree considers a random subset of the input features whose size is based on the square root of the total number of features (max_features="sqrt"). Each terminal node must contain at least three training samples (min_samples_leaf=3). Class weights are calculated separately for each tree from the class frequencies in its sample (class_weight="balanced_subsample"), giving more weight to underrepresented classes.

The Datacube, Tessera, and AlphaEarth classifiers use the same Random Forest settings, including a fixed random seed of 42. A separate forest is fitted for each dataset and fold. For every held-out point, the forest averages the class scores from its trees and assigns the habitat class with the highest score. The notebook retains all class scores for evaluation, including the calculation of average precision.

## Results & Discussion

Across all three datasets the performance was similar. The Datacube reached 61.9% accuracy, and Tessera and AlphaEarth both reached 61.5%. AlphaEarth had the highest marco F1, which was slightly higher than the Datacube (0.408 vs. 0.404). All three datasets use Sentinel satellite data as a base dataset, meaning that they probably capture some of the same habitat characteristics. The Datacube also includes LiDAR-derived features, modelled flooding variables, and distances to water bodies.

The results varied by habitat class. The Datacube achieved the highest overall accuracy. Tessera and AlphaEarth achieved higher F1 scores than the Datacube in several classes, although most of those differences had 95% confidence intervals that included zero. Tessera’s F1 gain for class 63 was the only improvement over the Datacube whose unadjusted 95% confidence interval lay entirely above zero. For classes 11 and 61, both Tessera and AlphaEarth had lower F1 scores than the Datacube, with confidence intervals for the differences entirely below zero.

The ground reference points are concentrated in flood-prone areas, where the Datacube’s modelled flooding variables may help distinguish between habitat types. The results are therefore most directly relevant to sites with similar flood conditions. Including reference points from less flood-prone areas would help assess whether the three datasets perform similarly across a wider range of habitats. A comparison of the Datacube with and without its flooding variables, using the same spatial test folds, would also help show how much those variables contribute to classification performance. Some classes (12, 37, 42) also had very few reference points, which makes their scores sensitive to individual predictions.

Overall based on these results Tessera and AlphaEarth offer embedding datasets that are easy and ready to use. They can be espeacially useful in areas where local Datacube datsets are not available. For nationwide habitat prediction these first results seem promising. Further model tuning and a larger, more balanced set of field reference points would help to clarify how well the models perform across of habitats and regions.

<img width="1004" height="819" alt="image" src="https://github.com/user-attachments/assets/0d145060-d306-471a-9906-e495f3572394" />



# References
Brown, C. F., Kazmierski, M. R., Pasquarella, V. J., Rucklidge, W. J., Samsikova, M., Zhang, C., Shelhamer, E., Lahera, E., Wiles, O., Ilyushchenko, S., Gorelick, N., Zhang, L. L., Alj, S., Schechter, E., Askay, S., Guinan, O., Moore, R., Boukouvalas, A., & Kohli, P. (2025). AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data. arXiv.org. https://arxiv.org/abs/2507.22291.

Z. Feng, C. Atzberger, S. Jaffer, J. Knezevic, S. Sormunen, R. Young, M.C. Lisaius, M. Immitzer, T. Jackson, J. Ball, D.A. Coomes, A. Madhavapeddy, A. Blake, S. Keshav (2025), TESSERA: Temporal Embeddings of Surface Spectra for Earth Representation and Analysis, To Appear, CVPR 2026. ArXiv reprint. https://arxiv.org/abs/2506.20380.

