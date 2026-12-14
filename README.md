# Breast Histopathology Image Classification

A deep-learning research project for binary classification of breast histopathology images (benign and malignant) using ResNet101, WGAN-GP-based synthetic image augmentation, and Macenko stain normalization.

## Project Overview

This project investigates the effects of synthetic image augmentation and stain normalization on the classification of breast histopathology images. The experiments use the BreaKHis dataset and focus on the 400x magnification subset.

The workflow is organized into two main stages:

1. **WGAN-GP augmentation** — train a Wasserstein Generative Adversarial Network with Gradient Penalty (WGAN-GP) using real benign images and generate synthetic benign images to address the class imbalance in the selected 400x subset.
2. **ResNet101 classification** — train and evaluate a ResNet101-based classifier under experimental settings that compare the use of Macenko stain normalization and WGAN-GP-based augmentation.

This repository is intended to document the research workflow and make the implementation easier to inspect and reproduce.

## Dataset

The experiments use the **BreaKHis** breast histopathology image dataset. The notebooks select images at **400x magnification**.

The original 400x subset identified by the WGAN-GP notebook contains:

| Class | Number of real images |
|---|---:|
| Benign | 547 |
| Malignant | 1,146 |
| **Total** | **1,693** |

The dataset files are not included in this repository. Users must obtain the dataset from its official distribution source and follow the applicable terms of use. Configure the dataset directory paths in the notebooks before running the experiments.

## Methods

### WGAN-GP

WGAN-GP is used to learn the image distribution of the benign class and generate synthetic benign histopathology images. The training notebook includes the dataset preparation, generator and critic training, gradient-penalty calculation, and synthetic image generation workflow.

### Stain Normalization

The classification notebook includes a custom HED-based normalization routine and compares the supplied Baseline and normalization experiment configurations. The implementation should be interpreted according to the code in the notebook; it should not automatically be assumed to be a canonical implementation of the original Macenko algorithm.

### ResNet101

ResNet101 is used as the image-classification backbone. The implementation uses a two-phase training strategy and evaluates the binary classes: benign and malignant.

## Repository Structure

```text
breast-histopathology-classification/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_wgangp_training_generation.ipynb
│   └── 02_resnet101_classification.ipynb
├── results/
│   ├── figures/
│   └── evaluation/
└── paper/
    └── publication_link.md
```

## Getting Started

1. Clone or download this repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies listed in `requirements.txt`.
4. Obtain the BreaKHis dataset separately.
5. Update the dataset paths in the notebooks to match your local environment.
6. Run the notebooks in numerical order.

The notebooks may require a CUDA-enabled GPU for practical training times. PyTorch installation should be selected to match the operating system and CUDA environment.

## Experimental Results

The `results/` directory contains the supplied training/validation plots, two test-set confusion matrices, and a CSV summary calculated from those confusion matrices. The accompanying `RESULTS.md` documents the values and their limitations. These calculated metrics are not a substitute for the original evaluation logs.

## Research Publication

**Research title:** *ResNet101-Based Breast Cancer Histopathology Classification with Macenko Normalization and WGAN-GP Augmentation*

**Journal:** Jurnal Nasional Teknik Elektro dan Teknologi Informasi (JNTETI)

**Article page:** https://journal.ugm.ac.id/v3/JNTETI/article/view/26807

## Disclaimer

This repository is for academic and research purposes. The models are experimental and are not intended to replace professional medical judgment or provide a clinical diagnosis.
