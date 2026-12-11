# L03 · Computer Vision with Classical Machine Learning (Face Recognition)

**Notebook:** [`L03_Musil_Jiri_ITAI_1378.ipynb`](L03_Musil_Jiri_ITAI_1378.ipynb) · **Lab report:** [`L03_JiriMusil_ITAI_1378.pdf`](L03_JiriMusil_ITAI_1378.pdf)

## Problem Statement
Recognise which of 40 people is in a face photo, with only 10 photos per person, using classical features and classical models instead of deep learning, and learn why a model with 100% training accuracy can still fail on new images.

## Approach
- Data: Olivetti faces, 400 images of 40 people (64 × 64 grayscale), split 60 / 20 / 20 → 240 train, 80 validation, 80 test (stratified).
- Features: **HOG** (9 orientations, 8 × 8 cells, 2 × 2 blocks → 1,764 features) and **LBP** (uniform, 8 points → 10-bin histogram).
- Models: SVM (RBF kernel, scaled features) and Random Forest, each with both feature types.
- "Training trap": an unrestricted Random Forest (500 trees, no depth limit) vs a "reasonable" one (max_depth 10, min_samples_leaf 2), plus 5-fold cross-validation.

## Results (validation set, 80 images)
| Model | Train | Validation | Gap |
|---|---|---|---|
| **SVM + HOG** | 1.000 | **0.963** | **0.037** |
| RF + HOG | 1.000 | 0.887 | 0.113 |
| SVM + LBP | 0.571 | 0.412 | 0.158 |
| RF + LBP | 1.000 | 0.388 | 0.613 |
| "Perfect" RF (500 trees, no limits) | 1.000 | 0.925 | 0.075 |
| "Reasonable" RF (depth 10, leaf 2) | 1.000 | 0.750 | 0.250 |

5-fold cross-validation of the "reasonable" RF: 0.646, 0.771, 0.875, 0.812, 0.792 → mean 0.779 ± 0.075.

**Chosen model: SVM + HOG** (highest validation accuracy, smallest gap).

## Key Findings
- Training accuracy was 100% for most models and could not tell a 96% model from a 39% model; only held-out data could.
- Features mattered more than the algorithm: switching LBP → HOG improved both models by 50–55 points; switching algorithms changed validation accuracy by at most 7.5 points.
- SVM + LBP is *underfitting* (57% even on training data): one global 10-bin histogram throws away where each texture is.
- The "reasonable" Random Forest did worse than the unrestricted one here: with only ~6 training images per person, `min_samples_leaf=2` is too restrictive. I report it as measured.
- Not done in this lab: the single final evaluation on the untouched test set (the test features were extracted but the evaluation cell was never run). This is the first thing I would add.

## Technologies Used
Python, scikit-learn (SVC, RandomForestClassifier, cross_val_score), scikit-image (HOG, LBP), OpenCV, NumPy, Matplotlib, Seaborn

## How to Run
Open in Google Colab or run locally with Python 3.10+ and `pip install scikit-learn scikit-image opencv-python-headless matplotlib seaborn`. The dataset downloads automatically.

## Dataset
Olivetti faces (AT&T Laboratories Cambridge), loaded with `sklearn.datasets.fetch_olivetti_faces()`. Not stored in this repository.
