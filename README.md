
# Explainable Hybrid Deep Learning for Multi-Class Lung Cancer Classification from CT Scans

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-orange)
![Medical Imaging](https://img.shields.io/badge/Domain-Medical%20Imaging-blue)
![IEEE](https://img.shields.io/badge/Conference-IEEE%20COMPAS%202026-00629B)
![Explainable AI](https://img.shields.io/badge/XAI-Grad--CAM-green)

## Conference Recognition

This research paper was accepted and presented at the **IEEE 3rd International Conference on Computing, Applications and Systems (COMPAS 2026)**.

| Information | Details |
|---|---|
| Conference | IEEE 3rd International Conference on Computing, Applications and Systems (COMPAS 2026) |
| Date | 9–10 October 2026 |
| Venue | University of Dhaka, Dhaka, Bangladesh |
| Publisher | IEEE |
| ISBN | 979-8-3195-3773-7/26/$31.00 ©2026 IEEE |
| Conference Website | [COMPAS 2026](https://www.compasconf.org/) |

## Authors

1. **Most. Sumaiya Akter Sithi** — Department of CSE, Daffodil International University, Bangladesh
2. **Sumaiya Akter Sammi** — Department of CSE, Daffodil International University, Bangladesh
3. **Nadim Mahamud** — Master's in Computer Science, York St John University, London, UK
4. **S. M. Saidur Rahman** — Department of AI Convergence, Busan University of Foreign Studies, South Korea
5. **Sanzida Hossain** — Department of AI Convergence, Busan University of Foreign Studies, South Korea
6. **Md. Saymon Ahammad** — Department of CSE, Daffodil International University, Bangladesh

## About the Research

Lung cancer is one of the leading causes of cancer-related deaths worldwide. Early and accurate detection is essential for improving treatment outcomes. However, conventional diagnostic approaches involving manual medical image examination can be time-consuming and subject to inter-observer variability.

This study proposes an **explainable hybrid deep learning framework**, combining DenseNet201 and MobileNetV2, for automated multi-class lung cancer classification from Computed Tomography (CT) scan images.

The proposed model classifies CT images into three categories:

- **Benign**
- **Malignant**
- **Normal**

Three publicly available datasets were collected from Mendeley Data. Two datasets were combined to develop the training dataset, while an independent third dataset was used for external validation.

The proposed hybrid model achieved **98.90% test accuracy** and **98.36% external validation accuracy**. Grad-CAM was also incorporated to improve model interpretability by highlighting important image regions influencing predictions.

## Research Objectives

The primary objectives of this study are:

- Develop a hybrid deep learning architecture combining DenseNet201 and MobileNetV2.
- Perform multi-class classification of lung CT scan images into Benign, Malignant, and Normal categories.
- Investigate the effectiveness of image preprocessing and augmentation techniques.
- Compare the proposed architecture against five pretrained deep learning models.
- Evaluate generalization using an independent external dataset.
- Apply Grad-CAM to interpret model predictions and visualize relevant image regions.

## Dataset Overview

This research utilized three publicly available datasets obtained from Mendeley Data.

Two datasets were combined to construct the main dataset for model development, while the remaining dataset was reserved for independent external validation.

### Dataset Distribution

| Dataset | Normal | Benign | Malignant | Total |
|---|---:|---:|---:|---:|
| D1 (External) | 416 | 120 | 561 | 1,097 |
| D2 | 416 | 467 | 1,050 | 1,933 |
| D3 | 985 | 905 | 1,310 | 3,200 |
| Combined Training Dataset (D2 + D3) | 1,401 | 1,372 | 2,360 | 5,133 |

**Total images across all three datasets: 6,230.**

### Dataset Sources

The datasets were obtained from the following public repositories:

1. [IQ-OTH/NCCD Lung Cancer Dataset](https://doi.org/10.17632/bhmdr45bh2.4)
2. [An Image Dataset of Advanced Imaging Techniques for Lung Cancer Diagnosis](https://doi.org/10.17632/zr4fddh833.1)
3. [Lung Cancer CT Scan Image for Federated Learning](https://doi.org/10.17632/2tp26b6bzw.2)

## Data Preprocessing

Several preprocessing techniques were applied to improve image quality, standardize input dimensions, and support effective model training.

### 1. Image Resizing
All images were resized to 224 × 224 pixels to maintain a consistent input dimension across the deep learning architectures.

### 2. CLAHE
Contrast Limited Adaptive Histogram Equalization (CLAHE) was applied to enhance local image contrast and improve the visibility of important image details.

### 3. Bilateral Filtering
Bilateral filtering was used to reduce image noise while preserving important structural edges and diagnostic features.

### 4. Image Augmentation
Data augmentation techniques, including rotation, zoom, flipping, and shifting, were applied to introduce image variations and reduce the risk of overfitting.

## Proposed Hybrid Architecture: DenseNet201 + MobileNetV2

The proposed hybrid model combines the complementary feature extraction capabilities of DenseNet201 and MobileNetV2.

<img width="445" height="386" alt="image" src="https://github.com/user-attachments/assets/1f4b4298-9b58-44c4-a8eb-dc1bca51dee4" />


### Architecture Components

- **DenseNet201:** Extracts rich and discriminative deep image features through dense connectivity and feature reuse.
- **MobileNetV2:** Provides computationally efficient feature extraction using inverted residual blocks and depthwise separable convolutions.
- **Global Pooling:** Converts extracted feature maps into compact feature representations.
- **Gated Feature Fusion:** Adaptively weights and combines informative features from both backbones.
- **Fully Connected Layers:** Refine the fused representations.
- **Batch Normalization and Dropout:** Support stable learning and help reduce overfitting.
- **Softmax Classifier:** Produces predictions across the three target classes.

### Training Strategy

A two-stage transfer learning approach was employed:

1. Initial training with the pretrained backbone layers frozen.
2. Selective fine-tuning of the final backbone layers to improve classification performance.

## Comparative Deep Learning Models

The proposed hybrid architecture was evaluated against five pretrained deep learning models.

| Model | Description |
|---|---|
| DenseNet201 | Dense connectivity-based CNN |
| MobileNetV2 | Lightweight CNN architecture |
| ConvNeXt | Modernized convolutional neural network |
| VGG19 | Deep CNN with 3 × 3 convolutional filters |
| ResNet50 | Residual learning-based CNN |
| Proposed Hybrid Model | DenseNet201 + MobileNetV2 |

## Experimental Results

### Model Accuracy Comparison

The proposed hybrid architecture achieved the highest classification accuracy among all evaluated models.

| Model | Accuracy |
|---|---:|
| ResNet50 | 82.15% |
| ConvNeXt | 92.67% |
| VGG19 | 94.44% |
| MobileNetV2 | 97.78% |
| DenseNet201 | 98.15% |
| **Proposed Hybrid Model** | **98.90%** |

<details>
<summary><strong>Prediction Error Comparison</strong></summary>

| Model | MSE | RMSE | MAE |
|---|---:|---:|---:|
| ResNet50 | 0.2652 | 0.5150 | 0.2074 |
| ConvNeXt | 0.1289 | 0.3590 | 0.0919 |
| VGG19 | 0.0844 | 0.2906 | 0.0652 |
| MobileNetV2 | 0.0333 | 0.1826 | 0.0259 |
| DenseNet201 | 0.0385 | 0.1963 | 0.0252 |
| **Proposed Hybrid Model** | **0.0289** | **0.1700** | **0.0200** |

</details>

### Class-wise Performance of the Proposed Model

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Benign | 0.98 | 0.99 | 0.98 |
| Malignant | 0.99 | 0.98 | 0.99 |
| Normal | 1.00 | 1.00 | 1.00 |

### Key Findings

- The proposed hybrid model achieved **98.90% classification accuracy** on the main test dataset.
- It produced the lowest prediction errors among all evaluated models.
- Only 15 misclassifications were reported for the hybrid model.
- The model demonstrated strong class-wise precision, recall, and F1-scores.
- The Normal class achieved 1.00 precision, recall, and F1-score in the reported classification results.

## External Validation

To evaluate the generalization capability of the proposed architecture, an independent dataset (D1) containing 1,097 CT scan images was used for external validation.

<details>
<summary><strong>External Validation Results</strong></summary>

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Benign | 0.88 | 0.99 | 0.93 |
| Malignant | 1.00 | 0.97 | 0.98 |
| Normal | 1.00 | 1.00 | 1.00 |

**Overall External Validation Accuracy: 98.36%**

</details>

The external validation results indicate that the proposed model maintained strong classification performance on an independent dataset not used during model development.

## Explainable AI: Grad-CAM

To improve the interpretability of the proposed deep learning framework, Gradient-weighted Class Activation Mapping (Grad-CAM) was used.

Grad-CAM visualizations were generated for:

- MobileNetV2
- DenseNet201
- Fused Hybrid Model

The individual backbones and the fused model were examined to visualize the image regions contributing to their predictions.

The fused Grad-CAM visualization provides an interpretable view of the regions influencing the hybrid model's classification decisions.

## ROC and Precision-Recall Analysis

The proposed hybrid model demonstrated strong class discrimination.

### ROC-AUC Scores

| Class | ROC-AUC |
|---|---:|
| Benign | 0.9988 |
| Malignant | 0.9988 |
| Normal | 1.0000 |

### Average Precision Scores

| Class | Average Precision |
|---|---:|
| Benign | 0.9975 |
| Malignant | 0.9980 |
| Normal | 1.0000 |

## Future Research Directions

Future improvements may focus on:

- Evaluating the proposed architecture using larger and more diverse multi-center datasets.
- Improving generalization across different CT imaging sources and acquisition conditions.
- Integrating additional explainable AI techniques to enhance model interpretability.
- Optimizing the architecture for efficient real-time deployment.
- Exploring multimodal learning by combining CT images with clinical and genomic information.
- Conducting further validation to assess the model's suitability for clinical decision-support research.

## Limitations

Although the proposed model achieved promising experimental results, several limitations should be considered:

- The study relied on publicly available datasets, which may contain source-specific biases.
- Dataset diversity and variations in imaging conditions may affect real-world generalization.
- External validation results do not establish clinical readiness.
- Further multi-center validation and clinical evaluation are necessary before practical medical application.

## Publication Information

**Paper Title:** Explainable Hybrid Deep Learning for Multi-Class Lung Cancer Classification from CT Scans

**Conference:** IEEE 3rd International Conference on Computing, Applications and Systems (COMPAS 2026)

**Conference Date:** 9–10 October 2026

**Venue:** University of Dhaka, Bangladesh

**IEEE ISBN:** 979-8-3195-3773-7/26/$31.00 ©2026 IEEE

---

**Disclaimer:** This repository presents an experimental research framework for automated lung CT image classification. The proposed model is intended for research and educational purposes only and should not be considered a substitute for professional medical diagnosis or clinical decision-making.
