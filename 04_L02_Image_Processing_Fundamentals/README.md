# L02 · Image Processing Fundamentals: From Pixels to Perception

**Notebook:** [`L02_Musil_Jiri_ITAI_1378.ipynb`](L02_Musil_Jiri_ITAI_1378.ipynb) · **Lab journal:** [`J02_Musil_Jiri_ITAI_1378.pdf`](J02_Musil_Jiri_ITAI_1378.pdf)

## Problem Statement
Before any AI model can "see", an image is just a grid of numbers. This lab builds that foundation: how images are stored as matrices, and how classic operations (point, neighborhood, global and geometric) change those numbers. I added three experiments of my own to answer real questions with numbers, and a custom filter connected to my HR work in the energy industry.

## Approach
- Lab sections: images as matrices, RGB channels, grayscale methods, brightness and contrast, convolution kernels (blur, Sobel, sharpen), histogram equalization and CLAHE, geometric transforms, combined effects.
- **Personal Experiment 1:** JPEG quality vs file size vs PSNR on a real photo (scikit-image astronaut photo).
- **Personal Experiment 2:** "dust" noise (3% black + 3% white dots): Gaussian blur vs median blur.
- **Personal Experiment 3:** a photo darkened to 15% of the light, fixed three ways.
- **Safety Spotlight filter:** keeps orange (safety vest colour) and turns everything else grey (HSV mask + median blur).

## Results
| Experiment | Result |
|---|---|
| JPEG quality 95 / 50 / 10 | 97 KB / 27 KB / 11 KB · PSNR 38.3 / 32.1 / 26.8 dB |
| Dust noise: noisy / Gaussian / median | PSNR 16.9 / 25.1 / **27.9 dB** (median wins) |
| Dark photo: brightness +100 | PSNR 12.0 dB, std unchanged at 11.2 (flat grey) |
| Dark photo: histogram equalization | **PSNR 24.7 dB**, std 82.9 (detail comes back) |
| Dark photo: CLAHE (clip 2.0) | PSNR 8.7 dB, std 24.0 |
| Grayscale of the test image | 120,000 → 40,000 bytes (one third) |

## Key Findings
- Saving as JPEG changed pixels that were set to exactly 100 into 94 or 101: compression changes the data, not only the file size.
- A median filter removes salt-and-pepper "dust" far better than a Gaussian blur, because extreme values are never the middle value.
- Adding brightness cannot restore detail; equalization can, because it stretches the differences between pixels.
- My Safety Spotlight needed the hue range narrowed from 3–25 to 3–15 to stop picking up hair highlights, and it still cannot tell a vest from any other orange object: a clear limit of colour-only rules.

## Technologies Used
Python, NumPy, OpenCV, Pillow, scikit-image, Matplotlib, Google Colab

## How to Run
Open the notebook in Google Colab (free tier) and run all cells. It installs `opencv-python-headless pillow matplotlib numpy` in the first cell; scikit-image is preinstalled on Colab.

## Dataset
No download needed: a generated test image (coloured squares) and the public `skimage.data.astronaut()` sample photo (NASA).

## Results folder
`results/` holds the figures saved from the notebook outputs.
