# L06 · Object Detection and Segmentation: YOLO11, YOLO11-seg and SAM 2

**Notebook:** [`L06_Jiri_Musil_ITAI_1378.ipynb`](L06_Jiri_Musil_ITAI_1378.ipynb)

## Problem Statement
Compare the three core computer vision tasks (classification, detection, segmentation), run a specialist detector and segmenter, combine them with a foundation model, and learn to read the trade-offs (confidence threshold, IoU, precision vs recall).

## Approach
- **YOLO11n** (pretrained on COCO, 80 classes) on the Ultralytics bus image and on the Zidane image.
- Confidence threshold experiment at 0.10 / 0.25 / 0.70.
- **YOLO11n-seg** instance masks, side by side with boxes.
- **SAM 2.1 (small)** prompted with YOLO's boxes: the "detect, then segment with a foundation model" pattern.
- IoU: I computed the three example overlaps myself instead of trusting their labels.

## Results
| Test | Result |
|---|---|
| Bus image, YOLO11n | bus 94%, 4 persons (89%, 88%, 86%, 62%) |
| Zidane image, YOLO11n | 2 persons (84%, 78%), 1 tie (45%); missed the second, partly hidden tie |
| Threshold 0.10 / 0.25 / 0.70 | 6 / 5 / 4 detections: 0.10 added a false "skateboard" (12%), 0.70 dropped a real person at the image edge (62%) |
| YOLO11n-seg on Zidane | 3 masks (persons 91%, 83%, tie 34%) |
| IoU of the "near 0.5" example | actually **≈ 0.29** (the others ≈ 0.90 and 0.03) |

## Key Findings
- There is no single best threshold: low thresholds add false alarms, high thresholds drop real objects. A safety alert wants recall, a photo tagger wants precision.
- IoU drops faster than it looks by eye: a box that "looks about half right" scored 0.29.
- SAM 2 returns shapes without names; YOLO returns names with rough shapes. Together they give labelled, precise masks.
- This lab is where my capstone started: I pitched **Document Autopilot** here (YOLO to find the 4 passport corners, flatten, OCR, check digits, one-click confirm), built in the [Final Project](../11_Final_Document_Autopilot_Build/).

## Technologies Used
Python, Ultralytics (YOLO11n, YOLO11n-seg, SAM 2.1-s), PyTorch, Matplotlib, Pillow, Google Colab

## How to Run
Open in Google Colab and run all cells; the first cell installs `ultralytics` and the weights download automatically.

## Dataset
Ultralytics sample images (`bus.jpg`, `zidane.jpg`), downloaded by the notebook.
