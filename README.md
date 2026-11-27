[README_FogHiCA.md](https://github.com/user-attachments/files/35510194/README_FogHiCA.md)
# FogHiCA-Fed

**Scalable, Privacy-Preserving Intrusion Detection for the Internet of Things through Fog-Assisted Hierarchical Federated Learning with Prior-Calibrated Training**

Official code for the paper submitted to *PeerJ Computer Science*.

> Sheikh Abdul Wahab†, Ayesha Saadia\*, Noshina Tariq†, Muhammad Rizwan Rashid Rana†
> † Equal contribution · \* Corresponding author: ayeshasaadia23@gmail.com

---

## Overview

FogHiCA is a **fog-assisted hierarchical federated learning** framework for IoT intrusion detection:

- **IoT gateways (clients)** train a hybrid **CNN-BiLSTM-Attention** model with a dense skip branch and GroupNorm, which stays stable under non-IID averaging.
- **Fog nodes** aggregate their clients **every round**; the **cloud** aggregates the fog models **every second round**.

On top of hierarchical averaging, FogHiCA adds three components:

1. **Prior calibration (logit adjustment):** a local loss that corrects each client's logits for the gap between its own label distribution and a target prior.
2. **Fog-centred proximal term:** keeps client models close to their fog model.
3. **Class-aware aggregation:** each row of the output layer is averaged by how many examples of that class each participant has seen.

**FogHiCA-T** (tempered) moves the target prior towards uniform, which helps recover rare attack classes.

The paper also includes a **client-level differential privacy** study that compares noise added at the fog level with noise added at the cloud level.

## Key Results (5 seeds, Holm-corrected tests)

| Finding | Result |
|---|---|
| vs FedAvg & FedProx | Better accuracy and MCC at **every scale (20–400 clients)**, Holm p ≤ 0.022, all 5 seeds favour FogHiCA |
| Accuracy @ 400 clients (balanced test) | **81.63%** vs FedAvg 76.28% |
| Accuracy @ 400 clients (natural test) | **90.74%** vs FedAvg 82.15% |
| Cloud traffic per run @ 400 clients | **514 MB** vs 4,115 MB (8× less) |
| Ablation | Removing prior calibration costs **3.98 pts**; the fog tier costs only 0.25 pts but cuts cloud traffic 8× |
| Rare classes (FogHiCA-T @ 400 clients) | Web F1 **25.4%**, Brute Force F1 **19.9%**; macro-F1 **+9.4 to 9.7 pts** over FedAvg at 200–400 clients |
| Differential privacy (ε = 10.16) | Cloud-level noise **70.17%** vs fog-level noise 35.36% accuracy |

**Limitation:** rare attacks (Web, Brute Force) remain hard to detect in large federations and need explicit treatment.

## Dataset

**CICIoT2023**, complete: all **169 CSV files, 46,686,579 flows**, 105 real devices, 33 attacks.
Main task: **8 classes** (Benign, DDoS, DoS, Mirai, Recon, Spoofing, Web, Brute Force). The 2-class and 34-class tasks are also supported.

- Single-pass **bottom-k sampling** gives a uniform random sample over the full dataset; classes smaller than the cap are kept complete.
- Non-finite rows, label conflicts and exact duplicates are removed **before** the split, so no train/test leakage.
- Fixed stratified split (`DATA_SEED = 42`), with both a **balanced** and a **natural-distribution** test set.
- `QuantileTransformer` (1,000 quantiles → normal), fitted on training data only. Its federated version (merging per-client quantile sketches at the fogs) is checked against the centralized transform.

Source: [UNB CIC IoT Dataset 2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html). Cite Neto et al., *Sensors* 23(13):5941, 2023.

## Repository Structure

```
├── FogHiCA_Fed_CICIoT2023_v9.ipynb   # Full pipeline + PeerJ paper assets
├── paper/PeerJ_Manuscript.docx       # Manuscript
└── README.md
```

## Quick Start (Google Colab)

1. Open `FogHiCA_Fed_CICIoT2023_v9.ipynb` in Colab with a **T4 GPU**.
2. Edit **Step 2 (Configuration)**: set `PROFILE` and `TASK` (`"8class"`, `"2class"` or `"34class"`).
3. `Runtime → Run all`. If Colab asks for a restart after installing packages, restart and run all again.

| Profile | Data | Rounds | Seeds × clients | Approx. T4 time |
|---|---|---|---|---|
| `smoke` | 6 CSV files, 4k rows/class | 4 | 42 × {20, 50} | 10–20 min |
| `fast` | all 169 files, 40k rows/class | 20 | 42–46 × {20…400} | ~1.5–2.5 h |
| `full` | all 169 files, 200k rows/class | 40 | 42–46 × {20…400} | ~6–9 h (resumable) |

**Data:** CSVs are read from `MyDrive/FogHiCA_IDS/data/CICIoT2023_raw/` if present. Missing files are downloaded automatically (≈13 GB) to local Colab disk from a public GitHub mirror, with Kaggle as a fallback.
**Resume:** with `USE_DRIVE = True` and `RESUME = True`, every run is saved to Drive, so an interrupted session continues where it stopped.

## Pipeline

| Step | Content |
|---|---|
| 1–3 | Environment (Flower, XGBoost, Opacus), configuration, utilities |
| 4–5 | Download all 169 CSVs, streamed class-capped sampling |
| 6–7 | Cleaning, de-duplication, fixed split, quantile transform |
| 8–9 | Hybrid CNN-BiLSTM-Attention model, training helpers |
| 10 | Centralized baselines: Random Forest, XGBoost, centralized Hybrid |
| 11–12 | Federated components (Dirichlet α = 0.5, fog topology `max(4, n/20)`, Flower client), sanity checks |
| 13b | Hyper-parameter selection (τ, μ, K) on the **validation set only** |
| 14 | Main experiments: {FedAvg, FedProx, FogHiCA} × {20, 50, 100, 200, 400} clients × seeds 42–46 |
| 15 | Ablation: `-flat`, `-noProx`, `-noLA`, `-noCA`, `HierFedAvg` |
| 15b | Client-level differential privacy (DP-FedAvg, RDP accountant), fog-level vs cloud-level noise |
| 16 | Optional multi-process Flower (Ray) simulation demo |
| 17–20 | Results tables (mean ± std, 95% CI), paired t-test / Wilcoxon + Holm, figures, LaTeX export |
| Q1–Q10 | **PeerJ paper assets:** all tables, figures and methodology diagrams rebuilt from saved results (runs on CPU in ~3–5 min) |

## Outputs

Saved to Google Drive: run JSON files, tables (CSV / LaTeX / Excel), figures (PNG + PDF, 300 dpi), methodology diagrams, captions, a combined PDF and a zip archive.

## Requirements

Python 3.10+, PyTorch, Flower (`flwr>=1.8`), XGBoost (`>=2.0`), scikit-learn, Opacus, PyArrow, pandas, numpy, scipy, matplotlib, kagglehub. Missing packages are installed automatically in Step 1.

## Citation

```bibtex
@article{wahab2026foghica,
  title   = {Scalable, privacy-preserving intrusion detection for the Internet of Things through
             fog-assisted hierarchical federated learning with prior-calibrated training},
  author  = {Wahab, Sheikh Abdul and Saadia, Ayesha and Tariq, Noshina and Rana, Muhammad Rizwan Rashid},
  year    = {2026}
}
```
