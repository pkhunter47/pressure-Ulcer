<div align="center">

# Pressure Ulcer Classification Research

### Duplicate-aware wound staging with global–local fusion

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Task](https://img.shields.io/badge/Task-7--class_wound_staging-7B2CBF)](https://github.com/pkhunter47)

</div>

## Overview

This repository contains experiments for seven-class pressure-ulcer image classification: Invalid, SDTI, Stage I, Stage II, Stage III, Stage IV, and Unstageable. The new pipeline audits exact and near duplicates, creates group-aware folds, establishes an EfficientNet-B3 baseline, and evaluates context-aware global–local refinement models.

## Proposed models

- **CAWS-ViT:** context-aware wound staging with global CNN features, local lesion views, transformer tokens, and a multi-task objective.
- **CAWS-RLFNet:** a frozen EfficientNet-B3 global anchor plus an EfficientNet-B0 local branch that learns a bounded residual correction.

## Repository contents

```text
pressure-Ulcer/
├── notebooks/caws_rlfnet_pressure_ulcer.ipynb
├── Pressure_Ulcer_SegFusion_COLAB_256_FULL_RESUME (1).ipynb
├── Pressure_Ulcer_SegFusion_COLAB_FULL_RESUME.ipynb
├── requirements.txt
└── README.md
```

The public copy of the new notebook has saved outputs and credentials removed. Dataset results must be regenerated before making performance claims.

## Responsible use

This is an experimental research pipeline, not a medical device. Predictions must not be used for clinical staging, diagnosis, or treatment decisions without appropriate prospective validation and clinical oversight.

## Contact

**Protik Biswas** · [GitHub](https://github.com/pkhunter47) · [LinkedIn](https://www.linkedin.com/in/protik-biswas-83001827b/)
