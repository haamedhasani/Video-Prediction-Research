# Video Prediction Research

## Overview

This repository contains the research notebook for a video prediction project based on VideoGPT and VQ-VAE architectures.

The notebook documents experiments comparing standard VQ-VAE with a Depthwise-Separable (DWS) VQ-VAE architecture, together with different prior model configurations.

## Research Experiments

The notebook includes:

- Comparison of Standard and Depthwise-Separable VQ-VAE architectures.
- Experiments using three random seeds (0, 1, and 2).
- Evaluation of small and large prior configurations.
- Video reconstruction and generation analysis.
- Statistical evaluation using MSE, PSNR, and SSIM.
- Computational efficiency and model complexity benchmarks.
- Statistical analysis and research-oriented figure generation.

## Dataset

The experiments use the Moving MNIST video dataset.

The notebook references the dataset file:

`mnist_test_seq.npy`

The dataset and the external project source files are not included in this repository.

## Repository Contents

- `hh220.ipynb` — Main research notebook containing the experimental workflow, evaluation procedures, statistical analyses, and benchmark code.

## Requirements

The notebook uses Python and research libraries including:

- PyTorch
- NumPy
- Pandas
- Matplotlib
- SciPy
- scikit-image
- tqdm

The original project source files and dataset must be available separately to execute the complete workflow.

## Execution Environment

The notebook contains paths and commands configured for a Kaggle environment. Additional setup and dependency configuration may be required to run it in another environment.

## Reproducibility

This repository currently provides the research notebook only. The complete source package, dataset, and model checkpoints are not included.

## Disclaimer

This repository is intended for research documentation and reproducibility. Please refer to the original project materials and applicable permissions before reusing or redistributing the code.
