# ML Anomaly Detection in Cloud Network Traffic
## Comparative Evaluation with Bayesian Optimization, Statistical Validation and Robustness Analysis

**Authors:** María Gavino · Jefferson Rau  
**Institution:** Universidad Nacional de Ingeniería (UNI), Lima, Perú  
**Supervisor:** Dr. Yury Oscar Tello Canchapoma  
**Journal:** ADCAIJ — Advances in Distributed Computing and Artificial Intelligence Journal (2026)

---

## Overview

This repository contains the complete experimental pipeline for a comparative study of four unsupervised machine learning models for anomaly detection in cloud network traffic using the **CSE-CIC-IDS2018** dataset (generated on real AWS infrastructure).

**Models evaluated:**
- Isolation Forest (IF)
- Autoencoder (AE)  
- One-Class SVM (OC-SVM)
- LSTM Autoencoder (LSTM-AE, analyzed as independent case study)

**Key design decisions:**
- Stratified 70/15/15 partition with mathematical no-leakage verification (`isdisjoint()`)
- Architecture-specific feature selection for each model
- Uniform Bayesian optimization with Optuna (n=50 trials per model), including τ as hyperparameter
- Dynamic statistical power analysis → n=20 repetitions, reported as Median ± IQR
- Robustness Experiment A: training contamination at 0%, 1%, 2%, 5% (320 total runs)

---

## Main Results

| Model | F1-Score (Median ± IQR) | AUC-ROC | Train Time |
|---|---|---|---|
| **Autoencoder** | **0.9034 ± 0.0642** | **0.9782 ± 0.0111** | 2330.92 s |
| Isolation Forest | 0.8087 ± 0.0051 | 0.8428 ± 0.0148 | 18.89 s |
| LSTM Autoencoder* | 0.8022 ± 0.0373 | 0.8528 ± 0.0204 | 645.75 s (GPU) |
| One-Class SVM | 0.3156 ± 0.0032 | 0.7420 ± 0.0000 | 9.45 s |

*LSTM-AE analyzed as independent case study due to structural dataset limitation (no session IPs → mixed temporal windows).

**Friedman test (3 comparable models):** χ²=54.24, p=9.97×10⁻¹²  
**Wilcoxon + Holm-Bonferroni:** all 3 pairs significant (p_holm=0.000011)

---

## Notebook Structure

```
notebooks/
│
│  ── PHASE 1: DATA PARTITION
├── CUADERNO_02_v2.ipynb                  # Stratified 70/15/15 partition + isdisjoint() verification
│
│  ── PHASE 2: FEATURE ENGINEERING (per architecture)
├── CUADERNO_03A_IF.ipynb                 # IF: internal importance + PCA-13
├── CUADERNO_03B_OCSVM.ipynb              # OC-SVM: Nystroem kernel approximation (n=300)
├── CUADERNO_03C_AE.ipynb                 # AE: One-Hot(Protocol) + Frequency Enc(Dst Port)
├── CUADERNO_03D_LSTM_AE.ipynb            # LSTM-AE: temporal windows (timestep=10, lag-1)
│
│  ── PHASE 3: BAYESIAN OPTIMIZATION (Optuna, n=50 trials each)
├── CUADERNO_04A_OPTUNA_IF.ipynb          # IF: contamination, n_estimators, max_samples
├── CUADERNO_04B_OPTUNA_OCSVM.ipynb       # OC-SVM: nu, gamma
├── CUADERNO_04C_OPTUNA_AE.ipynb          # AE: bottleneck, dropout, lr, τ
├── CUADERNO_04D_OPTUNA_LSTM_AE.ipynb     # LSTM-AE: hidden, dropout, lr, τ
│
│  ── PHASE 4: RESOURCE INSTRUMENTATION
├── CUADERNO_05_RECURSOS.ipynb            # CPU (tracemalloc) + GPU (TF native) utilities
│
│  ── PHASE 5: MAIN EXPERIMENT (n=20 repetitions per model)
├── CUADERNO_06A_IF.ipynb                 # Isolation Forest — 20 seeds
├── CUADERNO_06B_OCSVM.ipynb              # One-Class SVM — 20 seeds
├── CUADERNO_06C_AE.ipynb                 # Autoencoder — 20 seeds (CPU)
├── CUADERNO_06D_LSTM.ipynb               # LSTM Autoencoder — 20 seeds (GPU A100)
├── CUADERNO_06E_POTENCIA.ipynb           # Dynamic power analysis (Cohen's d → n_final)
├── CUADERNO_06F_TABLAS_FINALES.ipynb     # Final tables + Friedman + Wilcoxon-Holm
│
│  ── PHASE 6: ROBUSTNESS EXPERIMENT A (320 training runs)
├── CUADERNO_07_IF.ipynb                  # Robustness A — Isolation Forest
├── CUADERNO_07_AE.ipynb                  # Robustness A — Autoencoder
├── CUADERNO_07_OCSVM.ipynb              # Robustness A — One-Class SVM
├── CUADERNO_07_LSTM.ipynb               # Robustness A — LSTM Autoencoder
│
│  ── PHASE 7: CONVERGENCE FIGURES
├── CUADERNO_FIGURA8_AE_CPU.ipynb         # Figure 8 — AE convergence curves (CPU)
├── CUADERNO_FIGURA9_LSTM_GPU.ipynb       # Figure 9 — LSTM-AE convergence curves (GPU)
│
│  ── SUPPLEMENTARY: PRODUCTION VALIDATION
└── CUADERNO_IF_ENSEMBLE_PRODUCCION.ipynb # IF 5-instance ensemble empirical benchmark
```

---

## Dataset

CSE-CIC-IDS2018 is publicly available via AWS:
```bash
aws s3 ls --no-sign-request s3://cse-cic-ids2018/
```
- 5 files selected, 8,772,811 records, 80 features (CICFlowMeter-V3)
- Generated on real AWS infrastructure
- **Note:** Dataset does not contain source/destination IPs (anonymized for privacy)

---

## Environment

| Component | Version |
|---|---|
| Python | 3.12 |
| scikit-learn | 1.4 |
| TensorFlow/Keras | 2.20 |
| Optuna | 3.6 |
| Platform | Google Colab Pro |
| GPU (LSTM-AE) | NVIDIA A100 |

All notebooks read data from Google Drive via a `MANIFEST.json` file with 31+ traceable entries ensuring full reproducibility.

---

## Citation

If you use this code or data, please cite:

```
Gavino, M., & Rau, J. (2026). Modelos de Machine Learning para la Detección de 
Anomalías en el Tráfico de Red de Entornos Cloud: Un Estudio Comparativo con 
Optimización Bayesiana, Validación Estadística y Análisis de Robustez. 
ADCAIJ: Advances in Distributed Computing and Artificial Intelligence Journal, 15, e32785.
```

---

## License

MIT License — see [LICENSE](LICENSE)
