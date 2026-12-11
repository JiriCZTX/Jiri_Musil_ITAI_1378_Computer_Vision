# Jiri Musil — ITAI 1378 Computer Vision and AI Portfolio

**Houston City College — Department of Science, Technology, Engineering & Math**
**ITAI 1378 Computer Vision and Artificial Intelligence — Fall 2026**
**Instructor:** Professor Patricia McManus

---

## About Me

I am Jiri Musil, a People Strategy Lead at ABB's Energy Industries division in Houston, completing the Applied AI and Robotics program at Houston City College. I work in HR across seven countries, so my computer vision work keeps coming back to one question: where would this help, or hurt, real people at work? This portfolio follows ITAI 1378 from pixels and kernels to a Tier 3 document-reading system for the recruitment industry, built on a public dataset of mock IDs and measured on documents it had never seen.

- **Email:** W216916125@student.hccs.edu
- **GitHub:** [github.com/JiriCZTX](https://github.com/JiriCZTX)
- **Course:** ITAI 1378 — Computer Vision and Artificial Intelligence
- **Institution:** Houston City College, AI & Robotics Program

---

## Portfolio Overview

Every project folder holds the work I actually submitted (Jupyter notebooks with their outputs, or the PDF / Word documents), a README with the problem, approach, results and what I learned, and the figures saved from the notebooks in `results/`. Every number in these READMEs comes from my own runs.

---

## Skills and Technologies

**Computer Vision**
- Image processing with OpenCV and NumPy: point, neighborhood, histogram and geometric operations; perspective warps
- Segmentation: Otsu, adaptive thresholding, Canny, watershed, k-means
- Classical ML for vision: HOG and LBP features with SVM and Random Forest (scikit-learn, scikit-image)
- Deep learning with PyTorch: MLP, CNN, transfer learning (ResNet-18, EfficientNet-B0 via timm)
- Detection, segmentation and keypoints with Ultralytics: YOLO11 detect / seg / pose, SAM 2
- OCR: PaddleOCR (PP-OCRv5, PP-OCRv6), docTR (PARSeq); ICAO Doc 9303 MRZ check digits
- Vision Transformers and VLMs: patch tokenization, SmolVLM-500M, prompt design, hallucination audits

**Engineering and Evaluation**
- Document-level train / validation / test splits, held-out test sets, oracle ablations
- Accuracy, precision / recall, IoU, mAP, calibration thresholds, failure-case analysis
- Gradio review apps, reproducible scripts, Git / GitHub, Google Colab, Apple Silicon (MPS)

---

## Projects

Organized in course order. Each folder has its own README.

### Assignments and Labs

| # | Project | Technique | Key Result |
|---|---------|-----------|------------|
| 01 | [Colab, Jupyter and GitHub Practice](01_A01_Colab_Jupyter_GitHub_Practice/) | Tools | Public repo [`jupyter-exploration`](https://github.com/JiriCZTX/jupyter-exploration) with a documented first notebook |
| 02 | [Real-World CV: PPE Compliance Monitoring](02_L01_Real_World_CV_PPE_Monitoring/) | Research paper | How YOLO-based PPE monitoring works, its limits (72.3% mAP in Nath et al., 2020) and the privacy rules I would set |
| 03 | [Image Processing Adventure Quest: *Pixel Cartographers*](03_A02_Image_Processing_Adventure_Quest/) | Segmentation card game | Rules built from real runs: watershed found 24 of 24 coins vs 23 for edges + fill |
| 04 | [Image Processing Fundamentals](04_L02_Image_Processing_Fundamentals/) | OpenCV, filters, histograms | Median filter 27.9 dB vs Gaussian 25.1 dB on dust noise; equalization restored a dark photo (std 11.2 → 82.9) |
| 05 | [Classical ML Face Recognition](05_L03_Classical_ML_Face_Recognition/) | HOG / LBP + SVM / RF | SVM + HOG 96.3% validation accuracy on 40 people; showed why 100% training accuracy proves nothing |
| 06 | [Chihuahua or Muffin: Neural Network](06_L04_Chihuahua_or_Muffin_Neural_Network/) | MLP, transfer learning | Diagnosed a dead baseline (loss stuck at 0.6931); ResNet-18 head: 100% (30/30) training 1,026 weights |
| 07 | [Chihuahua or Muffin: CNN](07_L05_Chihuahua_or_Muffin_CNN/) | CNN experiments | CNN averaged 96.0% over 5 seeds vs 74.7% for the MLP; 4 conv layers: 100% with half the parameters |
| 08 | [Object Detection and Segmentation](08_L06_Object_Detection_and_Segmentation/) | YOLO11, YOLO11-seg, SAM 2 | Threshold trade-off measured; found the "≈ 0.5" IoU example was really 0.29 |
| 10 | [Vision Transformers and VLMs](10_L08_Vision_Transformers_and_VLMs/) | ViT patches, SmolVLM | Audit of a VLM for visa intake: right on every document number, but invented an expiry date → human review only |

### Term Project

| # | Project | Scope | What It Demonstrates |
|---|---------|-------|----------------------|
| 09 | [Midterm — Document Autopilot: The Blueprint](09_Midterm_Document_Autopilot_Blueprint/) | Design (Tier 3) | Problem, 9-step workflow, 5-model plan, MIDV-2020 data plan, measurable promise (96/100) |
| 11 | [Final — Document Autopilot: The Build](11_Final_Document_Autopilot_Build/) | Working system | Phone photo → checked values: YOLO11n-pose + EfficientNet-B0 (fine-tuned), PaddleOCR + docTR, ICAO check digits, Gradio review screen. 75.6% of critical fields exact on 150 unseen documents (target 95%: not met), 96.8% of one-click values right, 0.6 s per image |

---

## Featured Project — Document Autopilot

Document Autopilot turns a phone photo of a passport or ID card into values a visa officer confirms in one click. A fine-tuned YOLO11n-pose finds the 4 page corners and an OpenCV edge snapper straightens the page; a fine-tuned EfficientNet-B0 names the document type; PaddleOCR reads every field from its known zone and the machine-readable zone with ICAO check digits; docTR and a third reader double-check; a Gradio review screen shows each value beside the crop it came from, and nothing is saved until a person confirms.

**Measured on 150 MIDV-2020 test documents the system had never seen (300 images):**
- 75.6% of the five critical fields read exactly right (Blueprint target 95%: not met); 87.9% with perfect corners
- 96.8% of the values offered for one-click confirm were right (100% of document numbers, 100% of birth dates); everything else went to a person
- median 0.6 s per image on a laptop CPU (target 5 s: met)
- four versions compared on the validation split; edge snapping alone lifted field accuracy from 54.4% to 76.0%

Code, data plan and results: **[github.com/JiriCZTX/ITAI-1378-Computer-Vision-Final-Project](https://github.com/JiriCZTX/ITAI-1378-Computer-Vision-Final-Project)**

---

## Repository Structure

```
Jiri_Musil_ITAI_1378_Computer_Vision/
├── README.md                                   # This file
├── 01_A01_Colab_Jupyter_GitHub_Practice/       # Tools practice run
├── 02_L01_Real_World_CV_PPE_Monitoring/        # Real-world application paper
├── 03_A02_Image_Processing_Adventure_Quest/    # Pixel Cartographers card game
├── 04_L02_Image_Processing_Fundamentals/       # Pixels, kernels, histograms
├── 05_L03_Classical_ML_Face_Recognition/       # HOG / LBP + SVM / Random Forest
├── 06_L04_Chihuahua_or_Muffin_Neural_Network/  # MLP debugging + ResNet-18
├── 07_L05_Chihuahua_or_Muffin_CNN/             # CNN experiments, 5 seeds
├── 08_L06_Object_Detection_and_Segmentation/   # YOLO11, YOLO11-seg, SAM 2
├── 09_Midterm_Document_Autopilot_Blueprint/    # Term project design
├── 10_L08_Vision_Transformers_and_VLMs/        # ViT patches, SmolVLM audit
├── 11_Final_Document_Autopilot_Build/          # Term project build and results
├── Presentation/                               # Portfolio slides (PDF)
└── requirements.txt
```

---

## Running the Notebooks

The lab notebooks were developed in Google Colab and run end to end on the free tier; each one installs what it needs in its first cells. To run locally:

```bash
git clone https://github.com/JiriCZTX/Jiri_Musil_ITAI_1378_Computer_Vision.git
cd Jiri_Musil_ITAI_1378_Computer_Vision
python -m venv .venv
source .venv/bin/activate     # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Public datasets are not stored here; each README says where its data comes from (scikit-learn, scikit-image, the workshop image repository, Ultralytics and Hugging Face samples, MIDV-2020).

---

## Course Reflection

ITAI 1378 took me from "an image is a grid of numbers" (L02, where saving a JPEG changed pixels I had set to exactly 100) to a system that reads passports it has never seen and tells me which of its own answers not to trust. The lessons that stuck were the uncomfortable ones: in L03 a model with 100% training accuracy proved nothing until it met held-out faces; in L04 a baseline that "scored" 56.7% had learned nothing at all; in L08 a VLM invented an expiry date; and in my final project a corner detector with a near-perfect pose score still cut every field crop until I measured its error in pixels.

The thread through all of it is the discipline I use in HR: decide on held-out data, show the failure cases next to the successes, and keep a person accountable for the final decision. The Blueprint promised 95%; the Build delivered 75.6%, and I can explain every missing point. That is the result I would defend in front of an auditor.

---

## License and Attribution

Lab templates were written by Professor Patricia McManus for ITAI 1378; the chihuahua-vs-muffin workshop credits deepsense.ai; datasets and libraries are credited in each project README. My own code and write-ups are shared for educational and portfolio purposes.
