# Indoor Localization Reliability Fusion

A project on degradation-aware training versus learned reliability weighting for Wi-Fi/BLE indoor localization. It studies how fingerprint-based positioning behaves when anchors disappear or received signal strength values shift, and compares fusion rules under matched degradation.

## Contents
- `unified_experiments.ipynb` — unified experiments: one fit for all headline methods on OpenHPS (24 methods, 10 scenarios, 10 degradation seeds), leave-one-family-out regimes, HDLC layout transfer, and mean±SD tables with reference-point-clustered bootstrap contrasts
- `baseline_comparison_experiments.ipynb` — standard learned-fusion baselines (stacking, mixture-of-experts gating, Bayesian model averaging), early-fusion MLP/LightGBM/XGBoost, per-sample oracle convex bound, repeated random reference-point splits, HDLC transfer, and TUJI1 leave-one-device-out device heterogeneity
- `modern_baseline_experiments.ipynb` — modern CNN and transformer-encoder fingerprinting baselines trained with matched degradation augmentation and clean-only, on OpenHPS and HDLC layout transfer
- `main_experiments.ipynb` — main framework experiments, structured degradation and learned gating, calibrated adaptive fusion
- `additional_experiments.ipynb` — spatial-block evaluation, calibration and conformal analysis, unseen-artifact leave-one-family-out, layout transfer, bootstrap contrasts, robust baselines
- `reliability_fusion_experiments.ipynb` — cross-fitted reliability fusion, abstention and risk-coverage, failure discrimination, deployment metrics
- `degradation_robustness_experiments.ipynb` — diverse degradation samplers including DD3, correlation-aware fusion, certified abstention
- `grouped_cross_validation_experiments.ipynb` — grouped five-fold cross-validation by reference point on OpenHPS: clean and degraded scenarios, fusion-rule and baseline comparison, no reference-point leakage
- `nearlink_analysis_experiments.ipynb` — real paired Wi-Fi/BLE scenes (classroom, helipad, parking lot): fusion-rule comparison under clean and degraded scenarios

## Datasets
- OpenHPS Single Floor Fingerprinting and Trajectory Dataset, DOI: [10.5281/zenodo.4744380](https://doi.org/10.5281/zenodo.4744380)
- HDLC Hybrid Wi-Fi/BLE multi-floor layout dataset, DOI: [10.5281/zenodo.7306455](https://doi.org/10.5281/zenodo.7306455)
- TUJI1 multi-device Wi-Fi fingerprint dataset, DOI: [10.5281/zenodo.7641701](https://doi.org/10.5281/zenodo.7641701)
- NearLink BLE/Wi-Fi RSSI fingerprinting dataset, [github.com/CQU-UISC/NearLink-RSSI-Fingerprinting-Dataset](https://github.com/CQU-UISC/NearLink-RSSI-Fingerprinting-Dataset)

## Summary
Degradation-aware training is the strongest robustness approach under matched degradation. A degradation-trained transformer is strongest overall on OpenHPS, while clean-trained CNN/transformer models collapse under dropout, so training rather than architecture drives robustness. Learned reliability weighting helps only conditionally; visible-count is safest by worst-case error under unseen degradation families, and degradation-aware Random Forest is safest under layout change. Modern models do not fix layout transfer. Real TUJI1 leave-one-device-out testing cuts the heterogeneity gap from 1.18 m (clean RF) to 0.25 m (degradation-aware RF), and real paired Wi-Fi/BLE scenes support the fusion ranking.

## Reproduce experiments
Run the notebooks in any order; each cell runs independently. Reliability training uses five-fold group out-of-fold predictions by reference point, augmented with dropout, missing-modality, RSSI-shift and combined degradation. Zero visible anchors force that modality weight to exactly zero; if neither radio is visible, the BLE model prediction is used as fallback. The notebooks fetch their data automatically and skip work that is already done.
