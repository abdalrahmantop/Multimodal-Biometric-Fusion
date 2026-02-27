# Multimodal Biometric System: Face & Voice Fusion

## Project Overview
This project implements a **Two-Factor Authentication (2FA)** system using **Feature-Level Fusion**. It combines facial features and voice recognition into a single hybrid signature to enhance security and reduce the **Equal Error Rate (EER)**.

## Technical Workflow
1. **Feature Extraction:** Extracting unique traits from face and voice.
2. **Mean Centering:** Normalizing data against database averages.
3. **PCA Implementation:** Using Principal Component Analysis to reduce dimensionality.
4. **Fusion:** Generating a 1D "Hybrid Signature" for robust identity verification.

## Results
- Reduced False Acceptance Rate (FAR).
- Enhanced noise-resilience via PCA-based filtering.
