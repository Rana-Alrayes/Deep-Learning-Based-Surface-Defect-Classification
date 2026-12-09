# Deep-Learning-Based-Surface-Defect-Classification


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

The datasets are not included in this repository. Download them from their original sources and place them in the data/ folder.

Training setup
	YOLOv8	VGG16
Epochs	30	50
Approach	YOLOv8 classification	Transfer learning from ImageNet weights
Repository structure
├── data/          # place the downloaded datasets here (not included)
├── notebooks/     # training and evaluation notebooks
├── results/       # figures and evaluation outputs
└── README.md
How to run
bash
pip install -r requirements.txt

Then open the notebooks in notebooks/ and run them in order.

Citation
bibtex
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
