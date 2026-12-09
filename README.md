# Deep Learning-Based Automated Industrial Surface Defect Classification

Code for my M.Sc. thesis at Imam Abdulrahman Bin Faisal University, published in *Computers* (MDPI), 2026.

📄 **Paper:** [doi.org/10.3390/computers15070417](https://doi.org/10.3390/computers15070417)

## Overview

Manual inspection of industrial surfaces is slow and error-prone. This project compares two deep learning approaches for classifying surface defects automatically:

- **VGG16** with transfer learning (convolutional neural network)
- **YOLOv8** classification

## Results

| Model  | Accuracy | Notes |
|--------|---------:|-------|
| YOLOv8 | **98.5%** | Stable across folds, suited to real-time inspection |
| VGG16  | 92.5%    | Mean over folds; larger variation between folds |

Both models were evaluated with **stratified 10-fold cross-validation** (mean ± std over folds: YOLOv8s-cls 0.9857 ± 0.0037, VGG16 0.9255 ± 0.0146). Per-fold results are in [`results/`](results/).

Two supplementary strategies are also included in the notebook: standard 10-fold cross-validation and a fixed train / validation / test split.

## Dataset

Eight defect classes combined from two public datasets:

- NEU Surface Defect Database
- Phase 5 Capstone Corrosion dataset

The datasets are not included in this repository. Download them from their original sources.

## Training setup

| | YOLOv8s-cls | VGG16 |
|---|---|---|
| Approach | Fine-tuned from pretrained weights | Transfer learning from ImageNet weights, frozen base |
| Image size | 224 × 224 | 224 × 224 |
| Batch size | 32 | 32 |

## Repository structure

```
├── k_fold_cross_validation.ipynb   # data preparation, training and evaluation of both models
├── results/                        # per-fold accuracy and F1 from the original runs (CSV)
├── YOLOv8-3.webp                   # YOLOv8 architecture figure
├── vgg16.png                       # VGG16 architecture figure
└── README.md
```

## How to run

1. Download the NEU Surface Defect and Phase 5 Capstone Corrosion datasets from their original sources.
2. Open `k_fold_cross_validation.ipynb` in Jupyter or Google Colab.
3. Use a GPU runtime, update the dataset paths in the data preparation section if needed, then run the cells in order.

## Citation

```bibtex
@article{alrayes2026defect,
  author    = {Alrayes, Rana and Rahman, Atta},
  title     = {Deep Learning-Based Automated Industrial Surface Defect Classification},
  journal   = {Computers},
  volume    = {15},
  number    = {7},
  pages     = {417},
  year      = {2026},
  publisher = {MDPI},
  doi       = {10.3390/computers15070417}
}
```

## Author

**Rana Alrayes** · [Personal website](https://rana-alrayes.github.io)
