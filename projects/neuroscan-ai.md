# NeuroScan AI — Intracranial Hemorrhage Detection

**Academic team project | Python · PyTorch · Torchvision · ResNet18 · Streamlit · OpenCV · PyDICOM**

## Problem
Explore multi-label classification of brain CT images using the RSNA Intracranial Hemorrhage Detection dataset. The output contains probabilities for five hemorrhage subtypes and overall hemorrhage.

## Approach
- CT image preprocessing and multi-label inference.
- Baseline CNN compared with a ResNet18-based model.
- Streamlit web interface for uploading a CT image and viewing class-level scores.

## Reported validation results

| Metric | Baseline CNN | ResNet18 |
| --- | ---: | ---: |
| Mean ROC-AUC | 0.831 | 0.897 |
| Micro-F1 | 0.096 | 0.474 |

These are team-reported validation results, not an independently reproduced test or clinical performance claim.

## My contribution
Worked on the upload and prediction web interface and parts of the backend as part of the team.

## Availability and limitations
This is a portfolio case study. The original code, dataset and trained weights are not included here. The presentation demo is illustrative, not clinical validation. The system is not a medical device and must not be used for health decisions.

[Return to portfolio](../README.md)
