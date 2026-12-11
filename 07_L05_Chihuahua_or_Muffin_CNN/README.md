# L05 · Chihuahua or Muffin with a Convolutional Neural Network

**Notebook:** [`L05_Jiri_Musil_ITAI_1378.ipynb`](L05_Jiri_Musil_ITAI_1378.ipynb) · **Lab journal:** [`L05_Jiri_Musil_ITAI_1378.docx`](L05_Jiri_Musil_ITAI_1378.docx)

## Problem Statement
Replace the fully connected network from L04 with a CNN, and measure, one change at a time, which settings actually matter: epochs, learning rate, depth, and luck (random seed).

## Approach
- CNN: 3 × (Conv 3×3 → ReLU → MaxPool) with 32 / 64 / 128 filters, then FC 512 → dropout 0.5 → 2 (51,475,010 parameters). Adam lr 0.001, batch 32, random flip + rotation.
- Controlled experiments, seed 42, `num_workers=0` so timings compare: epochs 5/10/20, learning rate 0.01/0.0001, 2 vs 4 conv layers, the L04 network under both its own and the CNN's setup.
- 5 seeds for the CNN and for `MySkynet`, because one run of a small model can be unlucky.

## Results (validation set, 30 images; each image = 3.3 points)
| Experiment | Parameters | Final val acc | Best val acc | Time / epoch |
|---|---|---|---|---|
| CNN, notebook setup | 51,475,010 | 76.7% | 93.3% | 0.77 s |
| 5 epochs | 51,475,010 | 86.7% | 86.7% | 0.76 s |
| 20 epochs | 51,475,010 | 96.7% | 96.7% | 0.76 s |
| Learning rate 0.01 | 51,475,010 | 56.7% | 56.7% | 0.84 s |
| Learning rate 0.0001 | 51,475,010 | 96.7% | 96.7% | 0.73 s |
| 2 conv layers | 102,781,378 | 93.3% | 96.7% | 0.81 s |
| **4 conv layers** | **26,080,066** | **100%** | **100%** | 0.77 s |
| `MySkynet` (L04 setup) | 19,278,114 | 56.7% | 56.7% | 0.42 s |

**5 seeds:** CNN mean **96.0%** (90.0–100%); `MySkynet` mean 74.7% (56.7–86.7%).

## Key Findings
- The last epoch is not always the best: the 10-epoch run peaked at 93.3% and ended at 76.7%.
- Learning rate 0.01 was too high: 56.7% is exactly "always chihuahua".
- Removing a conv layer *doubled* the parameters (less pooling leaves a bigger feature map for the FC layer); adding one cut them to 26.1 M and reached 100%.
- The CNN is more accurate and far more consistent across seeds; on a T4 GPU it was only about 2× slower per epoch than the fully connected network (about 9× on my laptop CPU).
- Same seed, different curves: GPU arithmetic is not perfectly reproducible.

## Technologies Used
Python, PyTorch, torchvision, torchsummary, NumPy, Matplotlib, Google Colab (T4 GPU)

## How to Run
Open in Google Colab with a GPU runtime and run all cells (the first cell clones the image repository).

## Dataset
Same 120 / 30 chihuahua-vs-muffin images as L04 (`patitimoner/workshop-chihuahua-vs-muffin`), not stored here.
