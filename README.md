
# Cross-Site Analysis of Indus Valley Civilization Bull Motifs and Symbols Using Deep Learning Features and Clustering

## Project Overview

This research project applies deep learning-based feature extraction and clustering techniques to study visual similarities between bull motifs and symbols found across six Indus Valley Civilization archaeological sites.

The objective is to identify visual patterns and compare their distribution across archaeological sites using computer vision and unsupervised machine learning.

## Archaeological Sites

- Banawali
- Chanhudaro
- Harappa
- Kalibangan
- Lothal
- Mohenjodaro

## Dataset

- Total segmented objects: 2,268
- Bull motifs: 392
- Seal symbols: 1,876

## Methodology

1. Data collection from archaeological sources.
2. Image preprocessing using CLAHE.
3. Object annotation and YOLOv11 instance segmentation.
4. Manual verification of segmented objects.
5. Deep feature extraction using ImageNet-pretrained EfficientNetB0.
6. K-Means clustering of extracted features.
7. PCA-based visualisation of feature distributions.
8. Cross-site comparison using cluster distributions and similarity analysis.

## Technical Stack

- Python
- TensorFlow / Keras
- OpenCV
- YOLOv11
- EfficientNetB0
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## Research Results

- Bull motifs were grouped into 3 visual clusters.
- Seal symbols were grouped into 12 visual clusters.
- Cross-site similarity was analysed separately for bull motifs and symbols.
- Comparative tables, similarity matrices, heatmaps, and PCA visualisations are included in the results folder.

## Repository Structure

- `01_Data/` – Extracted feature arrays and metadata.
- `02_Notebooks/` – Project notebooks.
- `03_Results/` – Clustering outputs, tables, figures, and research findings.
- `04_Reports/` – Project report and literature survey.
- `05_Presentation/` – Academic project presentation (PPTX).

## Important Note

The clustering results represent visual similarities in extracted image features. They do not establish the linguistic meaning of Indus symbols or claim to decipher the Indus script.

The complete original image collection is not included in this repository. Dataset sources, permissions, and access conditions should be checked before reuse.

Some notebook paths may need to be adapted to the user's own Google Drive or local environment before rerunning.

## Research Focus

This project demonstrates how computer vision, deep learning, and unsupervised machine learning can support archaeological image analysis and cross-site comparative research.
