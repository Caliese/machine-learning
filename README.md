# PAD Classification Using CTA Images

A research project exploring deep learning for binary classification of peripheral arterial disease (PAD) using computed tomography angiography (CTA) images. The project uses a grayscale DenseNet-121 model implemented in PyTorch.

## Overview

The workflow loads labeled CTA images, converts them to single-channel tensors, resizes them to 256 × 256 pixels, and normalizes image values. A DenseNet-121 architecture is modified for one-channel input and a single binary-classification output. The model is trained from scratch using binary cross-entropy with logits and the Adam optimizer.

The original dataset began with fewer than 10 publicly sourced images. Image augmentation expanded this collection to approximately 300 images, which were then used with Stable Diffusion 3.5 to generate a dataset reported as 40,000 images. The thesis describes an 80:20 training/validation split.

## Reported performance

The supplied classification report records the following validation results:

| Metric | Value |
|---|---:|
| Accuracy | 0.7643 |
| Weighted precision | 0.7653 |
| Weighted recall | 0.7643 |
| Weighted F1-score | 0.7641 |

The thesis reports a ROC-AUC of **0.855**. These are results on a predominantly synthetic dataset and should not be interpreted as evidence of clinical performance or generalization to independent patient scans. See [`docs/research_notes.md`](docs/research_notes.md) for important dataset and reporting caveats.

## Repository contents

- `notebooks/` — original research notebook and a separate workflow template
- `src/` — location for reusable implementation code
- `data/` — data access and organization notes; image data are not included
- `results/` — evaluation report and thesis figures
- `docs/` — methodology, provenance, and limitations

## Reproducibility

The original notebook contains machine-specific file paths and expects a local image dataset and metadata CSV that are not included here. It is provided as a record of the research workflow, not as a turnkey, independently reproduced pipeline. Review the paths and dependencies before running it.

## Data and responsible use

No CTA images or patient-level data are distributed in this repository. The project is for research and educational purposes only; it is not a medical device and must not be used for diagnosis or clinical decision-making.

## Citation

Beckford, C. J. (2026). *Machine Learning for the Diagnosis of Peripheral Arterial Diseases (PAD) Using Computed Tomographic Angiography (CTA) Images*. Honors thesis, Claflin University.
