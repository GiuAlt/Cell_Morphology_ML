# Cell Morphology ML

**End-to-end pipeline from confocal microscopy to ML classification of cytoskeletal drug treatments**

Cells respond to pharmacological perturbations by reorganising their cytoskeleton in characteristic ways. This project asks whether those morphological signatures — captured in high-content confocal images — are discriminative enough to classify drug treatment conditions without any manual feature engineering. The answer is yes: a CNN trained on CellPose-segmented cell patches achieves clean class separation, and GradCAM reveals which subcellular regions drive each classification decision.

---

## Pipeline overview

```
Confocal images (.czi)
        │
        ▼
 CellPose segmentation          ← CellPose.ipynb
 (cell instance masks)
        │
        ▼
 Patch extraction               ← 04_patch_extraction.ipynb
 (single-cell crops)
        │
        ├──► Feature-based classifier    ← 01_tensors.ipynb → 03_classifier.ipynb
        │    (morphological features,
        │     PCA, traditional ML)
        │
        └──► Deep learning classifier    ← 02_unet.ipynb → 05_cnn_classifier.ipynb
             (CNN on PyTorch)
                    │
                    ├──► GradCAM interpretability   ← 06_gradcam.ipynb
                    │    (which regions drive predictions?)
                    │
                    └──► UMAP embedding             ← 07_umap.ipynb
                         (latent space visualisation)
```

---

## Notebooks

| Notebook | Description |
|---|---|
| `CellPose.ipynb` | Instance segmentation of cells from confocal microscopy images using CellPose. Generates per-cell masks for downstream patch extraction. |
| `01_tensors.ipynb` | Data loading and tensor construction from `.czi` Zeiss confocal files using `aicsimageio`. Morphological feature extraction per cell. |
| `02_unet.ipynb` | Exploration of U-Net-based segmentation as an alternative to CellPose; comparison of segmentation quality. |
| `03_classifier.ipynb` | Feature-based classification of drug treatment conditions (Random Forest / SVM on extracted morphological features). PCA for condition separation and feature importance analysis. |
| `04_patch_extraction.ipynb` | Extraction of single-cell image patches from CellPose masks. Patch normalisation and dataset preparation for CNN training. |
| `05_cnn_classifier.ipynb` | CNN classifier (PyTorch) trained on single-cell patches to predict drug treatment condition. Includes training loop, validation, and confusion matrix evaluation. |
| `06_gradcam.ipynb` | GradCAM visualisation of class activation maps: highlights the subcellular regions most informative for each drug treatment classification. |
| `07_umap.ipynb` | UMAP embedding of CNN-derived feature representations. Visualises how treatment conditions cluster in learned latent space. |

---

## Results

Representative outputs already in the repository:

- **`confusion_matrix.png`** — CNN classification performance across drug treatment conditions
- **`feature_importance.png`** — top morphological features from the feature-based classifier
- **`pca_conditions.png`** — PCA projection separating treatment groups by morphological features
- **`pca_loadings.png`** — PCA loadings identifying which morphological descriptors drive condition separation

---

## Methods

**Segmentation:** CellPose (pre-trained cyto model) for robust instance segmentation across variable cell densities and morphologies.

**Feature-based approach:** Morphological descriptors (area, eccentricity, solidity, perimeter, intensity statistics) extracted per cell → PCA for dimensionality reduction → Random Forest / SVM classification.

**Deep learning approach:** Single-cell patch crops resized to fixed resolution → custom CNN (convolutional blocks + fully connected head) trained end-to-end in PyTorch → softmax classification over drug treatment conditions.

**Interpretability:** GradCAM (Gradient-weighted Class Activation Mapping) applied to the trained CNN to produce per-class saliency maps, identifying cytoskeletal structures driving each prediction.

**Dimensionality reduction:** UMAP on CNN penultimate-layer activations to visualise the latent space and confirm treatment-condition clustering.

---

## Setup

```bash
git clone https://github.com/GiuAlt/Cell_Morphology_ML.git
cd Cell_Morphology_ML
pip install -r requirements.txt
```

Key dependencies: `torch`, `torchvision`, `cellpose`, `scikit-image`, `aicsimageio`, `numpy`, `pandas`, `matplotlib`, `scipy`, `umap-learn`

> **Note:** Confocal image data is not included in this repository. Notebooks are structured to run on `.czi` files from a Zeiss AiryScan confocal. Adapt the file loading cell in `01_tensors.ipynb` to your data format if needed.

---

## Context

This project was developed independently during my PhD in Biophysics at ETH Zurich as a companion to wet-lab work on cytoskeletal drug treatments. The full pipeline — from raw confocal images to interpretable ML classification — was designed, implemented, and evaluated without supervision, as a demonstration of end-to-end computational image analysis.

---

*Giulia Ammirati · [github.com/GiuAlt](https://github.com/GiuAlt) · ETH Zurich, 2024*
