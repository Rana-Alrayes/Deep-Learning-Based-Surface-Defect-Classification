Deep Learning-Based Automated Industrial Surface Defect Classification

Code for my M.Sc. thesis at Imam Abdulrahman Bin Faisal University, published in Computers (MDPI), 2026.

📄 Paper:[doi.org/10.3390/computers15070417](https://doi.org/10.3390/computers15070417)

Overview

Manual inspection of industrial surfaces is slow and error-prone. This project compares two deep learning approaches for classifying surface defects automatically:

VGG16 with transfer learning (convolutional neural network)
YOLOv8 classification
Results
Model	Accuracy	Notes
YOLOv8	98.5%	Stable across folds, suited to real-time inspection
VGG16	92.5%	Mean over folds; larger variation between folds

Both models were evaluated with stratified 10-fold cross-validation.

Dataset

Eight defect classes combined from two public datasets:

NEU Surface Defect Database
Phase 5 Capstone Corrosion dataset

The datasets are not included in this repository. Download them from their original sources.

Training setup
	YOLOv8	VGG16
Epochs	30	50
Approach	YOLOv8 classification	Transfer learning from ImageNet weights
Repository structure
├── k_fold_cross_validation.ipynb   # training and stratified 10-fold evaluation of both models
├── YOLOv8-3.webp                   # YOLOv8 architecture figure
├── vgg16.png                       # VGG16 architecture figure
└── README.md
How to run
Download the NEU Surface Defect and Phase 5 Capstone Corrosion datasets from their original sources.
Open k_fold_cross_validation.ipynb in Jupyter or Google Colab.
Update the dataset path in the notebook to where you saved the data, then run the cells in order.
Citation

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
Author

Rana Alrayes · [Personal website](https://rana-alrayes.github.io/)
