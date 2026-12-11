# L04 · Chihuahua or Muffin? A First Neural Network, Debugged

**Notebook:** [`L04_Musil_Jiri_ITAI1378.ipynb`](L04_Musil_Jiri_ITAI1378.ipynb) · **Lab journal:** [`L04_Jiri_Musil_ITAI_1378.docx`](L04_Jiri_Musil_ITAI_1378.docx)

## Problem Statement
Build a neural network that tells a chihuahua from a blueberry muffin, a famously confusing pair, from only 120 training images, and find out why the workshop's baseline network did not learn.

## Approach
- Baseline: `MySkynet`, a fully connected network (150,528 → 128 → 64 → 32 → 2), SGD lr 0.1, 3 epochs.
- Diagnosis of the frozen baseline (loss stuck at exactly 0.6931).
- Challenge: transfer learning with **ResNet-18** pretrained on ImageNet, all layers frozen, only a new 2-class head trained; data augmentation (random crop, flip, small colour changes), Adam lr 0.001, 5 epochs, fixed seed 42.

## Results (validation set, 30 images: 17 chihuahuas, 13 muffins)
| | Baseline `MySkynet` | ResNet-18 transfer learning |
|---|---|---|
| Validation accuracy | 56.7% (17/30) | **100% (30/30)** |
| Validation loss (last epoch) | 0.6931 | 0.0562 |
| Trainable parameters | 19,278,114 | 1,026 (of 11,177,538) |

## Key Findings
- The baseline learned nothing: the ReLU on the output layer gave 0 for both classes, softmax turned that into a 50/50 tie, and with zero output there is no gradient. 56.7% is only the share of chihuahuas, because ties default to class 0.
- The same baseline reached 80–90% on my laptop in earlier runs, so its result depends on the random starting weights.
- Transfer learning reached 100% from epoch 2 while training only 1,026 weights. Training accuracy (95%) was *lower* than validation, because the training images are augmented and harder.
- 30 validation images is small and I used them to watch training, so I do not call the model perfect; a separate test set would be needed.

## Technologies Used
Python, PyTorch, torchvision (ImageFolder, transforms, ResNet-18), Matplotlib, Google Colab (GPU)

## How to Run
Open in Google Colab and run all cells. The first cell clones the workshop repository with the images (`patitimoner/workshop-chihuahua-vs-muffin`).

## Dataset
120 training + 30 validation images from the workshop repository (cloned by the notebook, not stored here). Original idea and code credit: deepsense.ai.
