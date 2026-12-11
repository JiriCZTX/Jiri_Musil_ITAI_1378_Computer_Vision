# L08 · Vision Transformers and VLMs: Talking to Images, and Auditing the Answers

**Notebook:** [`L08_Musil_Jiri_ITAI1378.ipynb`](L08_Musil_Jiri_ITAI1378.ipynb)

## Problem Statement
Run a small open-weight vision-language model (VLM) on free hardware, make one model do many jobs through prompts alone, and audit whether it is reliable enough for a real workplace task.

## Approach
- ViT patch grids (64 vs 16 patches) on my own chosen image (a bee on a flower).
- **SmolVLM-500M-Instruct** (Hugging Face Transformers): image interview, classification / counting / object list by prompt, accessibility alt text (weak vs professional prompt).
- Chart reading on a chart with **known** values, scored automatically.
- Hallucination hunt with two trap questions on two images.
- **My own audit scenario: visa document intake.** I generated three fictional passport cards with PIL (clean, tilted + blurred + darker "phone photo", and one card with no expiry date) so the ground truth was known.

## Results
| Test | Result |
|---|---|
| Chart reading (4 questions) | **3 / 4 correct**; wrong on the only comparison (said May > April; truth April 180 vs May 165) |
| Hallucination traps (4 answers) | 1 clear correction, **2 invented answers** ("Jun." as a tag name, a person "holding a camera"), 1 ambiguous "None." |
| Audit: document number, 3 phrasings on the clean card | same correct answer (L898902C3) 3 / 3 |
| Audit: document number and surname on all 3 cards | correct on all, including the blurred, tilted photo |
| Audit: expiry date on the card that has none | **hallucinated** "03 MAR 1990" (the birth date) |

**Audit verdict:** deploy only with human review, plus automatic checks such as passport check digits. Never unsupervised.

## Key Findings
- The prompt is the task: one model classified, counted and described with no retraining, but it ignored format instructions ("one per line", "SITUATION / ACTION").
- A hallucination is more dangerous than an error: an invented expiry date could make an expired passport look valid, and nothing on the screen tells a busy officer to doubt it.
- Building test data with known answers (the chart, the fictional cards) is what made it possible to measure the model at all.
- This audit is the reason my Final Project lets the AI propose, checks with rules, and makes a person confirm.

## Technologies Used
Python, Hugging Face Transformers (SmolVLM-500M-Instruct), PyTorch, Pillow, Matplotlib, Google Colab (T4 GPU)

## How to Run
Open in Google Colab with a T4 GPU (CPU also works, slower) and run all cells. The model (~1 GB) downloads on first run.

## Dataset
Public sample images from the Hugging Face documentation dataset, plus synthetic images generated in the notebook. No real person's document is used.
