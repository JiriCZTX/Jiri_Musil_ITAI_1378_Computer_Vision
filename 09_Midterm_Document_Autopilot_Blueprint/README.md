# Midterm · Document Autopilot: The Blueprint

**Slides:** [`MD_Musil_Jiri_ITAI1378.pdf`](MD_Musil_Jiri_ITAI1378.pdf) · **Project repository:** [JiriCZTX/ITAI-1378-Computer-Vision-Final-Project](https://github.com/JiriCZTX/ITAI-1378-Computer-Vision-Final-Project)

## Problem Statement
Recruitment agencies that place workers in jobs abroad receive phone photos of passports and ID cards, and their visa officers retype every name, number and date by hand. Nothing checks that typing, and plain OCR is not the answer: on the public MIDV-2020 benchmark, Tesseract 4 read only 10.5% of passport code lines (MRZ) fully right.

## The Plan (Tier 3)
A phone photo goes through 9 steps: photo check → find and flatten the page (4 corners) → identify the document type → read the MRZ with its check digits → read the printed fields → double-check every value with a second engine and date rules → review screen with each value beside its crop → a confirmed record saying who confirmed it. Nothing is saved as true until a person clicks Confirm.

| Step | Technique | Model (open source) | Use |
|---|---|---|---|
| Find the page | Detection, 4 keypoints | YOLO11n-pose | Transfer learning |
| Name the document | Classification | EfficientNet-B0 | Transfer learning |
| Read the text | OCR | PP-OCRv5 | Pretrained |
| Fill the gaps | VLM | PaddleOCR-VL 0.9B | Pretrained |
| Double-check | OCR re-read | docTR (PARSeq) | Pretrained |

**Data:** MIDV-2020, 1,000 mock identity documents of 10 types (no real people), split by document 700 / 150 / 150.
**Promise:** ≥ 95% of the 5 critical fields read exactly right on the 150 unseen test documents; ≤ 5 s per document; check digits always judged right; no value offered for one-click confirm without proof; unknown types flagged.

## Early Result
In the exploration notebook (`notebooks/00_mrz_check_digits.ipynb`), ICAO check digits caught 100% of wrong digits but only 91.9% of wrong letters in 10,000 simulated one-character misreads: a passing check digit proves consistency, not correctness. That is why the design re-reads every value with a second engine.

## Instructor Feedback I Acted On (96/100)
1. Test the 17 GB MIDV-2020 download early and keep MIDV-500 as a fallback.
2. The scope is large for one term: mark what is essential and what is a stretch goal.
3. Slides were text-heavy: one main idea per slide.

How these were handled is in the [Final Build](../11_Final_Document_Autopilot_Build/).
