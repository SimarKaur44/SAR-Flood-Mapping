# SAR Flood Mapping

### Deep Learning-Based Flood Extent Mapping Using Sentinel-1 SAR Imagery

**U-Net Segmentation | Otsu Baseline | Geographic Generalisation | Geospatial Analysis**

[Explore the Interactive Research Dashboard](https://sar-flood-mapping-qaoe.vercel.app/)

---

## Overview

This project investigates the effectiveness of deep learning for satellite-based flood extent mapping using Sentinel-1 Synthetic Aperture Radar (SAR) imagery.

A U-Net semantic segmentation model trained from scratch is evaluated against conventional Otsu thresholding to examine segmentation performance, false flood detections and geographic generalisation.

The experimental workflow is subsequently applied to a Sentinel-1 scene covering Morigaon, Nagaon and Pobitora in Assam, India, with terrain and permanent-water masking used to refine the estimated inundation extent.

The project includes an interactive research dashboard for exploring flood predictions, comparing methods, examining evaluation metrics and investigating the effects of post-processing decisions.

## Research Motivation

Optical satellite imagery can be obstructed by cloud cover during flood events, limiting its usefulness for timely disaster assessment. SAR imagery provides an alternative means of observing affected regions under cloudy conditions.

However, flood identification from SAR backscatter remains challenging because terrain, permanent water, vegetation and other surface characteristics can produce ambiguous responses.

This project investigates whether a learned segmentation approach can improve flood mapping compared with conventional threshold-based methods.

## Research Objectives

- Evaluate U-Net segmentation against an Otsu thresholding baseline.
- Examine omission and commission errors rather than relying solely on pixel accuracy.
- Investigate model generalisation to a geographically unseen flood event.
- Apply the trained model to a full Sentinel-1 scene covering flood-affected areas of Assam.
- Explore the influence of terrain and permanent-water masking on estimated flood extent.
- Communicate experimental findings through an interactive geospatial dashboard.

## Dataset and Experimental Design

The experiment uses 446 dual-polarisation Sentinel-1 GRD image chips with corresponding pixel masks.

| Dataset property | Configuration |
|---|---|
| Sensor | Sentinel-1 SAR |
| Polarisations | VV and VH |
| Pixel spacing | 10 m |
| Chip dimensions | 512 × 512 pixels |
| Total chips | 446 |
| Training chips | 252 |
| Validation chips | 89 |
| Held-out test chips | 90 |
| Out-of-distribution Bolivia chips | 15 |

The data is split by flood event to reduce leakage between training and evaluation samples.

The Bolivia event is retained as an out-of-distribution evaluation set to investigate geographic generalisation.

## Methodology

### 1. U-Net Semantic Segmentation

A four-stage U-Net architecture is trained from random initialisation for binary flood segmentation.

| Training parameter | Configuration |
|---|---|
| Architecture | Four-stage U-Net |
| Filter range | 32–256 |
| Model parameters | Approximately 1.9 million |
| Initialisation | Random |
| Loss function | 0.5 BCE + 0.5 Dice loss |
| Loss evaluation | Valid pixels only |
| Optimiser | AdamW |
| Learning rate | 0.001 |
| Batch size | 8 |
| Training epochs | 25 |

The best reported validation IoU is 0.6277.

### 2. Otsu Thresholding Baseline

Otsu thresholding is applied to VH backscatter as a conventional, training-free flood segmentation baseline.

The same terrain and permanent-water refinement masks are applied to the full-scene outputs to support comparison.

### 3. Full-Scene Inference

The trained U-Net is applied to a Sentinel-1 scene covering Morigaon–Nagaon–Pobitora, Assam.

- Acquisition: 19 June 2024, 23:47 UTC.
- Local acquisition time: 20 June 2024, 05:17 IST.
- Inference tile dimensions: 512 × 512 pixels.
- Boundary handling: Reflect padding.
- Processing: Tile-wise GPU inference.
- Output: Full-scene flood probability array.

A probability threshold of 0.50 is used for the reported default flood extent.

### 4. Geospatial Refinement

Two auxiliary datasets are used to refine the initial flood predictions:

**SRTM Digital Elevation Model**

A slope mask retains areas with slopes below 5° to reduce terrain-related false detections.

**JRC Global Surface Water**

Areas with water occurrence above 80% are excluded to reduce the inclusion of permanent water in the estimated seasonal inundation extent.

These thresholds are fixed experimental choices and have not yet undergone a formal sensitivity analysis.

## Quantitative Evaluation

### Held-Out Test Set — 90 Chips

| Metric | Otsu | U-Net |
|---|---:|---:|
| Intersection over Union | 0.2299 | **0.6581** |
| Pixel accuracy | 70.1% | **95.1%** |
| Omission error | 28.6% | **24.2%** |
| Commission error | 74.7% | **16.6%** |

U-Net improves IoU by 0.4282 and reduces commission error by 58.1 percentage points relative to the Otsu baseline.

The reduction in commission error indicates substantially fewer false flood detections on the held-out test set.

### Geographic Generalisation — Unseen Bolivia Event

| Metric | Otsu | U-Net |
|---|---:|---:|
| Intersection over Union | 0.4261 | **0.5342** |
| Pixel accuracy | 81.5% | **91.5%** |
| Omission error | **13.5%** | 38.7% |
| Commission error | 54.3% | **19.4%** |

U-Net maintains a higher IoU and lower commission error than Otsu on the unseen Bolivia event.

However, its omission error increases to 38.7%, indicating that the model may underestimate flood extent in geographical regions that differ from its training distribution.

This highlights the importance of evaluating geographic generalisation and error trade-offs rather than relying on aggregate accuracy alone.

## Assam Flood Extent Mapping

The trained model is applied to the June 2024 Sentinel-1 scene covering Morigaon, Nagaon and Pobitora.

### Estimated Inundation Extent

| Processing configuration | Estimated area |
|---|---:|
| Raw U-Net prediction | 500.5 km² |
| Area removed by slope mask | 20.5 km² |
| Area removed by permanent-water mask | 3.7 km² |
| Refined U-Net inundation | **477.2 km²** |
| Refined Otsu inundation | 441.2 km² |

The mask removal categories overlap and therefore cannot be directly summed to calculate the final removed area.

An exploratory error-adjusted range of approximately 398–525 km² is reported by applying held-out test error rates to the mapped area.

This range is heuristic, not a statistically validated confidence interval.

**The Assam inundation estimates have not yet been independently validated against local reference flood maps or ground observations. They should be interpreted as preliminary model-derived estimates rather than confirmed flood extent.**

## Interactive Research Dashboard

The deployed dashboard provides an interface for exploring the experimental results and geospatial outputs.

### Flood Map

- Refined and raw U-Net predictions.
- Otsu-based flood mapping.
- VH backscatter visualisation.
- Adjustable probability threshold.
- SRTM slope-mask controls.
- JRC permanent-water-mask controls.
- Flood overlay opacity and swipe comparison.
- Dynamic estimated inundation area.

### Benchmark

- Comparison of U-Net and Otsu across evaluation sets.
- Intersection over Union and pixel accuracy.
- Omission and commission error analysis.
- Geographic generalisation assessment.

### Method and Training

- Dataset configuration.
- Model architecture and training parameters.
- Training and validation curves.
- Full-scene inference methodology.
- Quantitative effects of geospatial refinement.

### Limitations and Next Steps

- Documented methodological assumptions.
- Known model failure modes.
- Proposed independent validation.
- Future experimental improvements.

[Open the Live Dashboard](https://sar-flood-mapping-qaoe.vercel.app/)

## Scientific Limitations

- The dataset is relatively small, particularly the 15-chip out-of-distribution evaluation set.
- The model exhibits increased omission error on the unseen Bolivia event.
- Assam flood extent has not yet been validated against independent local reference data.
- The slope mask may remove genuine flooding in steep valleys.
- Permanent-water masking may exclude flooding occurring over existing water bodies.
- Flooded vegetation and urban double-bounce scattering may be under-detected by the binary segmentation approach.
- The 5° slope and 80% water-occurrence thresholds have not undergone sensitivity analysis.
- Transferring held-out test error rates to the Assam scene introduces additional uncertainty.

## Future Research Directions

- Independent validation against NRSC Bhuvan-Flood and NDEM reference layers.
- Expansion of training data across additional geographical regions.
- Probability threshold calibration for out-of-distribution events.
- Incorporation of pre-flood SAR imagery for change detection.
- Separate treatment of flooded vegetation.
- Sensitivity analysis of geospatial refinement thresholds.
- Investigation of attention-gated U-Net architectures.
- Village-level inundation and exposure analysis.

## Repository Scope

This repository presents the interactive research dashboard, experimental methodology, evaluation results and documented findings.

The original model training and inference experiments were conducted using Google Colab. The training notebooks and original experimental implementation are not included in this public repository.

The dashboard enables exploration of existing research outputs and should not be interpreted as an operational real-time flood forecasting system.

## Methodological References

- [U-Net: Convolutional Networks for Biomedical Image Segmentation — Ronneberger et al., 2015](https://arxiv.org/abs/1505.04597)
- [A Threshold Selection Method from Gray-Level Histograms — Otsu, 1979](https://doi.org/10.1109/TSMC.1979.4310076)
- [Sentinel-1 Mission — European Space Agency](https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1)
- [JRC Global Surface Water](https://global-surface-water.appspot.com/)

## Portfolio and Contact

- [Interactive Flood Mapping Dashboard](https://sar-flood-mapping-qaoe.vercel.app/)
- [Research and Professional Portfolio](https://resume-website-g8v1.vercel.app/)
- [LinkedIn](https://www.linkedin.com/in/simarpreet-kaur-284032303/)
- [GitHub](https://github.com/SimarKaur44)

---

*Investigating the reliability, limitations and geographic generalisation of satellite-based flood segmentation.*
