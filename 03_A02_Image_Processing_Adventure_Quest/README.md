# A02 · Image Processing Adventure Quest: *Pixel Cartographers*

**Game book:** [`A02_Sole_Jiri_Musil_ITAI_1378.pdf`](A02_Sole_Jiri_Musil_ITAI_1378.pdf) · **Props & visual aids kit (54 cards, evidence board, player aid):** [`A02_Jiri_Musil_ITAI_1378_Props_and_Visual_Aids_Kit.pdf`](A02_Jiri_Musil_ITAI_1378_Props_and_Visual_Aids_Kit.pdf) · **Reflection:** [`A02_Jiri_Musil_ITAI_1378.pdf`](A02_Jiri_Musil_ITAI_1378.pdf)

## Problem Statement
Teach image segmentation (realm: *Empire of Image Segmentation*) so that the learner has to work around each technique's weaknesses instead of just reading about them.

## Approach
I built a card game. Players take a client's **Mission** (count the coins, map the retina's vessels, outline the Moon's craters...), then build a pipeline from **Tool** and **Technique** cards with a budget of 6 compute, and must survive **Code Review**: budget, goals, needs, and hazards. Every Technique card lists what it achieves and the hazards it breaks on (noise, uneven light, low contrast, weak edges, clutter); Tools cancel hazards, some with a side effect. 10 Missions, 36 Technique and Tool cards, 8 Event cards.

The results printed on the cards are **real runs on real images** (scikit-image 0.26.0, OpenCV 5.0.0); the two deep-learning missions are labelled as illustrations.

## Results (the evidence board)
| Mission | What happened |
|---|---|
| Faded Ledger (shadowed page) | Otsu (one cutoff) turned the shadow into a black blob; adaptive thresholding read through it |
| Lunar Survey (faint Moon) | Canny found 1,459 edge pixels; with CLAHE first, 8,302 (about 5.7×) |
| Coin Census | Canny edges + fill found 23 of 24 coins (one outline had a gap); watershed with markers found 24 of 24 |
| Pathology Count | touching nuclei: 165 blobs before watershed, 370 after (not checked against an expert count) |
| Doctor's Click (optic disc) | median filter first gave a clean border; Gaussian blur also worked here, even though my rules call it risky |
| Cafe Palette | k-means K = 2 merged cup and saucer; K = 4 separated cup, coffee, saucer and table |

## Key Findings
- Segmentation is a chain of choices, and each technique fails in its own way: the skill is spotting the hazard before picking the tool.
- Two correct pipelines can have very different costs (the Vessel Map: Top-Hat + CLAHE + Otsu at 4 compute vs adaptive threshold at 2).
- Keep the game honest: when a real result disagreed with a rule, the debrief says so. Next time I would test every legal pipeline on its real image before setting the card costs.
- HR parallel: one pay or performance cutoff across seven countries fails for the same reason one brightness cutoff fails on a shadowed page.

## Technologies Used
Python, OpenCV (Otsu, adaptive threshold, Canny, CLAHE, watershed, k-means), scikit-image, NumPy

## Files
The three PDFs submitted for the assignment. Sample images come from scikit-image's public data module (coins, Moon, cat, retina and others).
