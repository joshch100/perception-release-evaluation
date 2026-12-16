# Perception release evaluation

Practice project: evaluating a new object detector against the current one.

## Data
Synthetic perception data (not real vehicle data):
- `objects.csv`: one row per ground-truth object, with whether the baseline and the release candidate (RC) detected it
- `drives.csv`: one row per drive (city, weather, km, label version, whether RC trained on it, simulated hard brakes)
- `false_positives.csv`: detections with no matching ground-truth object, per model and drive

## Question
Should a release-candidate (RC) object detector replace the baseline?

## Approach
- Data audit: duplicates, nulls, value ranges and units, consistency over time, train/eval overlap
- Paired comparison: both models scored the same objects (McNemar)
- Drive-clustered intervals: whole drives are resampled, because objects within a drive are correlated
- Slice analysis: where RC is worst relative to the baseline, and whether that is real or noise

The analysis is in `perception_release_evaluation.ipynb`. It runs top to bottom with pandas, NumPy, SciPy and statsmodels.

## Results and recommendation
To be added.
