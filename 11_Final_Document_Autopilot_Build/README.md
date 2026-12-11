# Final · Document Autopilot: The Build

**Slides:** [`FP_Musil_Jiri_ITAI1378.pdf`](FP_Musil_Jiri_ITAI1378.pdf) · **Code, data plan, notebooks and all results:** [github.com/JiriCZTX/ITAI-1378-Computer-Vision-Final-Project](https://github.com/JiriCZTX/ITAI-1378-Computer-Vision-Final-Project)

![A test passport read end to end](results/sample_success.jpg)

## Problem Statement
Visa officers at recruitment agencies retype every passport and ID by hand, and nothing checks the typing; plain OCR (Tesseract 4) reads only 10.5% of passport code lines fully right on MIDV-2020.

## Approach (as built)
1. **Find the page:** YOLO11n-pose fine-tuned on MIDV-2020 corner labels (15 epochs), then classic edge snapping onto the real page edges
2. **Name the document type:** EfficientNet-B0 fine-tuned (8 epochs, 100% on validation), "unknown" below a confidence threshold
3. **Read:** PP-OCRv6 (Latin, MRZ) and PP-OCRv5 (Cyrillic, Greek) on fixed field zones learned from the 700 training documents
4. **Prove:** ICAO check digits, number-format and date rules, docTR as a second engine, a third reader for names
5. **Review:** a Gradio screen with every value beside its crop; one-click confirm only when the readings agree; a JSON record saying who confirmed

## Results (150 unseen test documents, 300 images)
| Metric | Target | Achieved |
|---|---|---|
| Critical fields read exactly right | ≥ 95% | 75.6% (not met); 87.9% with perfect corners |
| Time per image | ≤ 5 s | 0.6 s median, laptop CPU (met) |
| One-click values that were right | – | 96.8% (25 wrong of the 53% offered) |
| Check-digit verdicts on 5,000 synthetic lines + ICAO specimen | 100% | 100% (met) |
| Unknown document types flagged | ≥ 90% | not measured |

![Review screen](results/review_screen.png)

## Key Findings
- Edge snapping was the biggest single improvement (validation: 54.4% → 76.0% of fields exact); the YOLO pose score (mAP50-95 0.999) had hidden a 2.7% corner error.
- Two OCR engines can share a blind spot: both drop diacritics (Ņ, Ə, Ī), so names now need three readers to agree.
- Check digits are not proof: one-character corruptions were caught 93.1% of the time.
- Scans (85.9%) are read far better than phone photos (65.3%); strong perspective and glare are the hardest conditions.

## Technologies Used
Python 3.11, PyTorch, Ultralytics YOLO11, timm, PaddleOCR 3.8, docTR, OpenCV, Gradio, Apple M3 (MPS)

## How to Run
See the project repository README (download the data, train, evaluate, `python -m docautopilot.app`).

## Dataset
MIDV-2020 (Bulatov et al., 2022), 1,000 mock identity documents, CC BY-SA 2.5. Downloaded from the authors' FTP server; not stored here.
