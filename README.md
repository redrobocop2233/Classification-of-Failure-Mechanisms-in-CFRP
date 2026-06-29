# Classification of Failure Mechanisms in Carbon Fiber-Reinforced Polymer (CFRP) Composites Using an Ensemble Machine Learning Framework

## Overview

Carbon Fiber-Reinforced Polymer (CFRP) composites are widely used in aerospace, automotive, and renewable energy due to their exceptional strength-to-weight ratio. Despite these advantages, damage within CFRP structures often develops internally without visible warning, making early failure detection an important challenge in Structural Health Monitoring (SHM).

This project presents an ensemble machine learning framework for classifying five CFRP failure mechanisms using Acoustic Emission (AE) signals. The proposed methodology combines physics-informed feature engineering with ensemble learning to improve classification performance while maintaining model interpretability.

---

## Abstract

The framework extends the six conventional Acoustic Emission parameters with eleven physics-informed features derived from the RA-AF methodology, producing a 17-dimensional hybrid feature vector. Rather than relying on synthetic oversampling techniques such as SMOTE, class imbalance is handled using class weighting and per-sample weighting to preserve the physical integrity of the dataset.

A weighted soft-voting ensemble of Random Forest and XGBoost achieves:

* Macro F1 Score: **0.91**
* Test Accuracy: **~87%**
* Stable performance across 5-fold stratified cross-validation

---

## Key Contributions

* Development of a physics-informed 17-feature representation for Acoustic Emission signals.
* Classification of five CFRP failure mechanisms.
* Ensemble learning using Random Forest and XGBoost.
* Real-data class imbalance handling without synthetic sample generation.
* Feature importance analysis consistent with established Acoustic Emission physics.
* Reproducible machine learning pipeline for Structural Health Monitoring.

---

## Failure Mechanisms

The framework classifies the following damage mechanisms:

* Matrix Cracking
* Delamination
* Fiber-Matrix Debonding
* Transverse Cracking
* Fiber Breakage

---

## Dataset

This study uses the publicly available dataset introduced by Almeida et al.

| Property      | Value                     |
| ------------- | ------------------------- |
| Total Samples | 4,969                     |
| Classes       | 5                         |
| Type          | Supervised Classification |
| Source        | Mendeley Data             |

---

## Methodology

### Data Preprocessing

* Removal of invalid Acoustic Emission records
* Z-score standardization
* Stratified 80/20 train-test split

### Physics-Informed Feature Engineering

The final feature space consists of 17 attributes.

#### Raw Features

* Amplitude
* Rise Time
* Duration
* Counts
* Energy
* Frequency

#### Engineered Features

* RA Value
* Average Frequency (AF)
* AF/RA Ratio
* Rise Fraction
* Log Energy
* Energy per Count
* Peak Power
* Frequency × Amplitude
* Count Density
* Tail Duration
* Rise Slope

### Class Imbalance Strategy

Instead of generating synthetic samples through SMOTE, the framework employs:

* Balanced class weights for Random Forest
* Per-sample weights for XGBoost

This preserves the statistical and physical properties of the original Acoustic Emission dataset.

---

## Machine Learning Models

### Random Forest

* 300 Trees
* Maximum Depth: 20
* Balanced Class Weighting

### XGBoost

* 300 Estimators
* Learning Rate: 0.05
* Maximum Depth: 6

### Ensemble

Weighted Soft Voting

* 35% Random Forest
* 65% XGBoost

---

## Results

| Metric             |       Performance |
| ------------------ | ----------------: |
| Test Accuracy      |              ~87% |
| Macro F1 Score     |          **0.91** |
| Cross Validation   | 5-Fold Stratified |
| Generalization Gap |      Less than 5% |

The feature importance analysis indicates that the AF/RA Ratio, Average Frequency, RA Value, Amplitude, Peak Power, and Rise Slope are among the most discriminative features, aligning well with established Acoustic Emission damage physics.

---

---

## Authors

* Arnav Patel
* Biswa Ranjan Mohanty
* Disha Walia
* Kuna Tarun Sai

Department of Artificial Intelligence & Data Science
Amrita Vishwa Vidyapeetham
Faridabad, Haryana, India

---



