# L01 · Exploring a Real-World Computer Vision Application: PPE Compliance Monitoring

**Paper:** [`L01_Jiri_Musil_ITAI_1378.docx`](L01_Jiri_Musil_ITAI_1378.docx)

## Problem Statement
Pick one real computer vision application and explain how it works, its benefits, its limits and its ethics. I chose **automated personal protective equipment (PPE) compliance monitoring** in industrial workplaces (manufacturing plants, project sites, energy facilities): fixed cameras check whether each visible person wears the PPE required in that zone (hard hat, high-visibility vest, safety glasses, gloves).

## Approach
- How it works: IP camera → frames → one-stage detector (YOLO) returns boxes for people and PPE → associate each item with the right worker → check the zone's PPE rule → track across frames to avoid one-frame alerts → only confirmed events leave the edge computer for supervisor review. No face identification.
- Evidence: Nath, Behzadan & Paal (2020) trained three YOLO-based models on about 1,500 images with about 4,700 worker instances; the best reached 72.3% mAP at 11 frames per second on a laptop: real-time, but far from perfect.

## Key Findings
- The genuinely hard part is not spotting a hard hat; it is knowing whose head it is on.
- Lighting, crowding, dirty lenses, reflective clothing and small objects create misses and false alarms; too many false alarms and people ignore the system.
- Ethics: cameras for safety can feel like surveillance. My recommendations: no facial recognition, keep only event evidence, limit access, publish a retention policy, involve workers before a pilot, test across the real workforce, and never use a detection as the sole basis for discipline (NIST AI RMF).

## Technologies Discussed
Object detection (YOLO, CNNs), tracking, edge computing, privacy-preserving deployment

## References
Nath, N. D., Behzadan, A. H., & Paal, S. G. (2020). Deep learning for site safety: Real-time detection of personal protective equipment. *Automation in Construction, 112*, 103085. · OSHA 29 CFR 1910.132 · NIOSH Science Bulletin (2020), computer vision for trunk angles · NIST AI Risk Management Framework
