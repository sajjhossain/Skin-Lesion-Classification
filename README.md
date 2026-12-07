
# Skin Cancer Classification from Dermoscopic Images Using Deep Learning

A comparative experimental study of transfer learning, progressive fine-tuning, and model interpretability for binary skin lesion classification.

## Project Overview

This project investigates deep learning approaches for classifying dermoscopic images into benign and malignant categories using the HAM10000 dataset. The study examines the effects of data preprocessing, class balancing, model architecture, and fine-tuning depth on classification performance.

## Methodology

- Metadata cleaning and binary label formulation
- Lesion-level dataset splitting to reduce data leakage
- Offline data augmentation for class balancing
- Transfer learning with EfficientNet-B3, EfficientNet-B4, and DenseNet121
- Progressive fine-tuning across multiple configurations
- Exploratory multimodal learning using images and metadata
- Grad-CAM visualization and error analysis

## Experimental Results

The following results were obtained on the held-out test set using a classification threshold of 0.5.

| Model | Accuracy | Precision | Recall | F1-score | AUC |
|---|---:|---:|---:|---:|---:|
| EfficientNet-B3 | 0.8392 | 0.5799 | 0.5799 | 0.5799 | 0.8658 |
| EfficientNet-B4 | 0.8392 | 0.5706 | 0.6458 | 0.6059 | 0.8774 |
| DenseNet121 | 0.8392 | 0.5788 | 0.5868 | 0.5828 | 0.8704 |
| Multimodal Late Fusion | 0.8484 | 0.6686 | 0.4077 | 0.5065 | 0.8736 |

EfficientNet-B4 with partial fine-tuning of the top 30 layers achieved the strongest overall balance of recall, F1-score, and AUC among the evaluated configurations.

## Model Interpretability

Grad-CAM visualizations and qualitative error analysis were used to examine model behavior and investigate representative correct and incorrect predictions.

## Project Report

The complete technical report includes the dataset analysis, preprocessing pipeline, model architectures, experimental configurations, ablation study, quantitative results, and qualitative analysis.

[Read the Full Project Report (PDF)](./Skin_Lesion_Classification_Report.pdf)

## Technologies

- Python
- TensorFlow / Keras
- EfficientNet
- DenseNet121
- Grad-CAM
- Google Colab

## Authors

- Abdullah Al Ahad Khan
- Md Sajjad Hossain
- Nourin Zaman
- Hemnarayan Sah
- Xishuang Dong

## Academic Context

Prairie View A&M University

ELEG 6318 — Deep Learning

This repository documents a collaborative academic course project. The experimental results are intended for educational and research purposes and do not establish clinical diagnostic validity.
