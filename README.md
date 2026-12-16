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
On the 160 drives RC never trained on:

| | Baseline | RC | RC minus baseline (95% CI) |
|---|---|---|---|
| Recall | 86.2% | 88.2% | **+2.07 pts** (+1.61 to +2.52) |
| False positives per km | 0.473 | 0.374 | **-0.099** (-0.135 to -0.063) |
| Pedestrians, rain, beyond 40 m: recall | 55.7% | 43.4% | **-12.3 pts** (-17.5 to -7.6) |
| Hard brakes per 100 km (simulation) | 7.65 | 7.13 | -0.52 (-1.13 to +0.12), not proven |
| Latency, objects both detected | 45.4 ms | 52.5 ms | +7.1 ms (+6.5 to +7.7) |

![Key results](figures/key_results.png)

**Recommendation: no-ship as is.** RC finds more objects and raises fewer false alarms, but it loses 26 far-away pedestrians in rain that the baseline finds (and gains none). That slice stays significant after correcting for the 341 slices tested, and holds when a suspicious vehicle (V07) is dropped or rescaled and under both label versions. Ship once that regression is fixed or explicitly scoped out, and the latency budget is confirmed.

Things the audit found: 29 duplicate objects, a `-1` range sentinel, a vehicle whose ranges look about 3x too large, a labeling change on 2026-11-15, and 20 drives that RC trained on (which inflate its gain from +2.07 to +2.8 pts if included).

The latency budget (5 ms) and hard-brake tolerance (0.5 per 100 km) in the ship rule are assumptions, not facts from the data.
