# Detecting Attack Types in IoT/IIoT Network Traffic: A Multiclass Intrusion Detection Study on Edge-IIoTset

**Team: EdgeGuard** | Data Mining Final Project 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UtroAme/edgeguard-iiot-ids/blob/main/notebooks/data_mining_project.ipynb)

## Team

| Member | Role |
|---|---|
| Zhazykbayeva Tomiris (team lead) | Problem definition, evaluation protocol, modeling and evaluation, results, README, final report |
| Sapuanov Asset | Dataset description, data preprocessing |
| Sainov Shadiyar | Exploratory data analysis, feature engineering, presentation |

## Problem Definition

**Problem.** A security analyst in a security operations center (SOC) defends networks that include IoT and industrial IoT (IIoT) devices: sensors, actuators, MQTT brokers and industrial gateways. These networks produce far more traffic and alerts than a human can review. The devices are also hard to secure: they have limited resources, speak many different protocols, and are often exposed to the network.

Knowing that "something is wrong" is not enough, because each kind of attack needs a different response:

- **DDoS floods** (UDP, ICMP, TCP SYN, HTTP): filter or rate-limit traffic.
- **Password attacks:** lock or reset accounts and review authentication logs.
- **SQL injection, XSS, file uploading:** patch the web application and tighten input validation.
- **Port scanning, vulnerability scanning, fingerprinting:** early warning of reconnaissance before a real attack.
- **Backdoor, ransomware, man-in-the-middle:** isolate the affected host and start incident response.

An analyst therefore needs to know not only whether a packet is malicious, but **which type of attack it belongs to**, so alerts can be triaged and routed to the right response automatically. Rare but dangerous attacks (for example man-in-the-middle) must not be lost among the frequent ones.

**Objective.** Build and compare supervised machine learning classifiers that assign each network packet to one of 15 classes (normal traffic and 14 attack types), using features extracted from packet headers and protocol fields. We pay special attention to rare attack classes and to how the models behave under class imbalance.

**Research questions.**
1. Which network features best separate attack traffic from normal traffic, and which separate the attack types from each other?
2. How well do the models detect rare attacks (MITM, OS fingerprinting) compared with frequent ones (DDoS)?
3. Does handling class imbalance improve recall on rare attack classes, and at what cost to the other classes?
4. Is model quality preserved after feature selection and PCA, i.e., can a smaller feature set be used with little loss?

**Why this dataset is suitable.**
- It was generated on a purpose-built IoT/IIoT testbed with more than 10 device types and covers 14 attacks grouped into 5 threat categories (DoS/DDoS, information gathering, man-in-the-middle, injection, malware).
- The file used here (`ML-EdgeIIoT-dataset.csv`) has 157,800 records and 61 features plus two label columns, well above the course minimum of 40,000 records and 15 features.
- It mixes numeric and categorical features, has many near-constant and highly correlated columns (a natural case for preprocessing and feature selection), and has strongly imbalanced rare classes.
- It is published and peer-reviewed, and free to use for academic purposes with citation.

**Scope and assumptions.** The data comes from a laboratory testbed, not from a production network, and each row is a single packet. Results show how well models separate these attack types under controlled conditions; deployment on real traffic would need additional validation.

## Dataset

| Item | Value |
|---|---|
| Name | Edge-IIoTset: Cyber Security Dataset of IoT and IIoT |
| Kaggle page | https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot |
| Official page (IEEE DataPort) | https://ieee-dataport.org/documents/edge-iiotset-new-comprehensive-realistic-cyber-security-dataset-iot-and-iiot-applications (DOI 10.21227/mbc1-1h68) |
| File used | `Edge-IIoTset dataset/Selected dataset for ML and DL/ML-EdgeIIoT-dataset.csv` |
| Size | 157,800 records, 63 columns (61 features + 2 labels), about 80 MB |
| Target | `Attack_type` (15 classes). `Attack_label` (0/1) is not used as a feature because it reveals the answer. |

**Citation (required by the dataset authors for academic use):** M. A. Ferrag, O. Friha, D. Hamouda, L. Maglaras and H. Janicke, "Edge-IIoTset: A New Comprehensive Realistic Cyber Security Dataset of IoT and IIoT Applications for Centralized and Federated Learning," *IEEE Access*, vol. 10, pp. 40281-40306, 2022.
Paper: https://ieeexplore.ieee.org/document/9751703 | DOI: https://doi.org/10.1109/ACCESS.2022.3165809

## How to Get the Data

A copy of the one file we use, `data/ML-EdgeIIoT-dataset.csv` (about 80 MB), **is stored in this repository**, so a plain `git clone` is enough. The full Kaggle dataset (about 2 GB) is not needed.

Section 0 of the notebook finds the data automatically (`DATA_SOURCE = "auto"`), trying these sources in order:

1. **Local file:** `data/ML-EdgeIIoT-dataset.csv` in the cloned repository (or the Kaggle input folder when the notebook runs on Kaggle).
2. **Kaggle download:** downloads only the ML file with `kagglehub`. If Kaggle asks for credentials, run `kagglehub.login()` or set `KAGGLE_USERNAME` and `KAGGLE_KEY`.
3. **GitHub copy:** downloads the CSV from this repository. This is the route used in Google Colab.

The file is checked against a SHA-256 hash after loading.

## Setup

Python 3.10 or newer.

```bash
git clone https://github.com/UtroAme/edgeguard-iiot-ids.git
cd edgeguard-iiot-ids
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Or open the notebook in Google Colab with the badge at the top; no setup is needed.

## Run Order

1. Clone the repository (the data is included).
2. Run `notebooks/data_mining_project.ipynb` from top to bottom (**Kernel → Restart & Run All**).

A full run takes about 12 minutes on a 2-core machine and 3 to 5 minutes on a modern laptop: model fits run in parallel on all CPU cores. All random operations use `random_state=42`, so results are reproducible.

## Repository Structure

```
edgeguard-iiot-ids/
├── README.md
├── requirements.txt
├── Data_Mining_Final_Project.docx   # assignment description
├── data/
│   └── ML-EdgeIIoT-dataset.csv      # the dataset file used (about 80 MB)
├── notebooks/
│   └── data_mining_project.ipynb    # single notebook: Part 1 (analysis) and Part 2 (modeling)
├── drafts/                          # team members' working copies of sections 2-5
├── reports/
│   └── EdgeGuard_Report.docx        # project report (7 pages)
└── presentation/                    # slides (10-15 slides)
```

## Notebook Overview

| Part | Section | Owner |
|---|---|---|
| Part 1 | 1. Problem definition | Tomiris |
| Part 1 | 2. Dataset description, 3. Preprocessing | Asset |
| Part 1 | 4. EDA (plots, correlations, ANOVA, Kruskal-Wallis), 5. Feature engineering (new features, selection, PCA) | Shadiyar |
| Part 2 | 6. Evaluation protocol and baseline, 7. Models and class imbalance, 8. Tuning and model selection, 9. Results and conclusions | Tomiris |

Section 6.2 contains the shared helper code for Part 2: the model definitions (`MODELS`), the fitting and scoring functions (`parallel_fit`, `score`) and the `table()` function that the short cells in Sections 7 and 8 call.

## Method in Brief

- **Preprocessing.** We removed identifiers and payload fields that reveal the capture session rather than the attack (timestamps, IP addresses, `tcp.srcport`, payloads, URIs), leaving 61 → 46 features. We normalised the class-dependent spelling of "no value" (`0` vs `0.0`), removed 5,555 exact duplicates (152,245 rows remain), applied one-hot encoding and standard scaling, and dropped constant columns. Every step that learns from data is fitted on the training part only.
- **Feature engineering.** Three new features (`protocol_signal_count`, `tcp_payload_length_log`, `tcp_control_flag_count`), ANOVA F-score selection, and PCA keeping 95% of the variance.
- **Two evaluation scenarios.** A *random* stratified 70/15/15 split, which is optimistic because neighbouring packets of one session are near-copies, and a *chronological* split, where each class is tested on its latest 15% of packets. The chronological split is the realistic estimate and is used for tuning and model selection. The test set is used once.
- **Models.** Majority-class dummy (baseline), logistic regression, decision tree, random forest, histogram gradient boosting. Class imbalance is handled with balanced sample weights, and the three non-linear models are tuned with small grids.

## Results

**Final model:** `HistGradientBoostingClassifier` (learning_rate 0.05, 200 iterations, 31 leaves, L2 = 1.0) with balanced class weights, selected by the highest macro-F1 on chronological validation.

| Model (tuned) | Random val. macro-F1 | Chronological val. macro-F1 | Train-val gap (chrono) |
|---|---|---|---|
| Majority class (dummy) | 0.018 | 0.018 | - |
| Logistic regression | 0.603 | 0.572 | 0.048 |
| Decision tree | 0.909 | 0.766 | 0.162 |
| Random forest | 0.923 | 0.796 | 0.140 |
| **Gradient boosting** | **0.938** | **0.895** | **0.062** |

**Test set (final model, used once):**

| Metric | Chronological test | Random test |
|---|---|---|
| Macro-F1 | **0.830** | 0.934 |
| Accuracy | 0.856 | 0.940 |
| Balanced accuracy | 0.853 | 0.934 |
| ROC-AUC (macro, one-vs-rest) | 0.984 | 0.998 |

**Key findings.**
- **Attack vs. normal is nearly solved:** 99.6% of attack packets are detected with 99.8% precision.
- **The random split overstates quality.** The same models lose 0.04 (boosting) to 0.14 (decision tree) macro-F1 on the chronological split. Gradient boosting is the most robust to this shift.
- **Rarity is not the main difficulty.** MITM (the rarest class) reaches F1 1.00 and the DDoS classes average 0.91. The weakest classes are SQL injection (0.53), XSS (0.53), Fingerprinting (0.58) and DDoS_HTTP (0.65).
- **61% of the errors are confusions among the five HTTP-based classes.** Without payloads their packets are plain TCP acknowledgements that look alike. Only 7% of errors involve normal traffic.
- **Most important features** (permutation importance): `tcp.dstport`, `tcp.ack`, `udp.stream`, `icmp.seq_le`, `tcp.seq`. The engineered `tcp_control_flag_count` ranks 8th.
- **Balanced weights** raise rare-class recall (+0.027 on average) at a small cost in their precision (−0.030). They help the tree and boosting and slightly hurt the forest and logistic regression.
- **Feature selection and PCA cost quality** for the final model: macro-F1 is 0.826 with the top 20 features and 0.754 with PCA, against 0.895 with all features.

## Limitations and Future Work

**Limitations.**
1. Laboratory testbed data with one row per packet. Real networks have other background traffic, and attacks span many packets.
2. Each class was captured in one session, so even the chronological test comes from the same session as training. 0.830 is an upper bound for a new network.
3. Payload and identifier fields were removed on purpose to avoid leakage. This keeps the scores honest but limits performance on web attacks. 404 rows have identical features but different labels.
4. Small tuning grids, a single random seed and no confidence intervals. Rare-class metrics rest on 54 to 128 test packets.

**Future improvements.**
1. **Flow-level features:** aggregate packets per source-destination pair or time window (counts, rates, inter-arrival times).
2. **Independent validation:** a second capture or another IoT dataset, and time-series cross-validation.
3. **Leakage-safe payload features:** hashed or length-based URI and query features to separate SQL injection, XSS and uploading.
4. **Two-stage detector:** normal vs. attack first, then the attack type, with cost-sensitive thresholds.
5. **Wider model search:** XGBoost or LightGBM, Bayesian tuning, calibration, and several seeds with confidence intervals.

## Deliverables

- Notebook: `notebooks/data_mining_project.ipynb`
- Report: `reports/EdgeGuard_Report.docx`
- Presentation: `presentation/`
- Dataset link: see [Dataset](#dataset)
