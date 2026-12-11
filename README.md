# Trustworthy Radiology Report Generation (MIDL 2027)

This repository contains the official implementation for our MIDL 2027 submission: "Trustworthy Radiology Report Generation via Residual Null-Gated Retrieval, k3-Regularized Reinforcement Learning, and Conformal Risk Control".

## Overview
Our framework includes three main parts:
1. C1 (Residual Null-Gated Retrieval): A learnable null gate to suppress noisy retrieved reports.
2. C4 (KL-Regularized Clinical SCST): Reinforcement learning with a non-negative k3 divergence anchor.
3. C5 (Conformal Risk Control): Two-tier clinical triage with distribution-free false-negative guarantees.

## Code Structure
We have provided a single, self-contained notebook. To make it easy to follow, the code is divided into 10 sequential steps:
- Step 1: Utilities, Checkpoint Management and Backup System
- Step 2: Configuration, Environment Setup and Baseline Training
- Step 3: Model Architectures and Training Functions (C1 & C4)
- Step 4: Clinical Metrics and Evaluation Functions
- Step 5: Statistical Analysis, Figure Generation and Final Export
- Step 6: Main Execution Pipeline, Smoke Tests and SCST Training Loop
- Step 7: Monte-Carlo Dropout (C3), Conformal Triage (C5) and Math Proofs (T1-T5)
- Step 8: C2 Ablation Training (BiomedCLIP + Dynamic Gate) and 4-System Eval
- Step 9: Final Figure Generation (Clinical Efficacy and CRC Curves)
- Step 10: VAL to TEST Conformal Protocol, m0 Diagnostic and Bootstrap Analysis

To reproduce the results, simply run the cells sequentially. Make sure the IU X-Ray dataset is attached to your Kaggle environment.

## Pre-trained Weights
If you want to skip the training phase and directly evaluate the models, you can download our pre-trained checkpoints from Google Drive:
Link: https://drive.google.com/drive/folders/1keKcg7XBDuaophZ6ar-QwEXgpPDKcbMd?usp=sharing

Note: After downloading, place the checkpoint files in the `/kaggle/working/runs/` directory (or update the path variables in the code) so the evaluation scripts can find them.

## Dataset
We use the public Indiana University Chest X-Ray (IU X-Ray) dataset. 
- Train / Val / Test Split: 2,069 / 296 / 590 studies.
- Labels: 14 CheXbert pathology categories.
- Urgent Set: Pneumothorax, Edema, Consolidation, Pneumonia, Pleural Effusion, Enlarged Cardiomediastinum.

## Citation
If you use this code, please cite our paper:

@inproceedings{rifat2027trustworthy,
  title={Trustworthy Radiology Report Generation via Residual Null-Gated Retrieval, k3-Regularized Reinforcement Learning, and Conformal Risk Control},
  author={Rifat, Khan Md Sadbin and Bulbul, Md. Aminul Kader and Ahmed, Chowdhury Farhan and Leung, Carson K.},
  booktitle={Medical Imaging with Deep Learning (MIDL)},
  year={2027}
}
