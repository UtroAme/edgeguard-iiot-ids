# Detecting Attack Types in IoT/IIoT Network Traffic: A Multiclass Intrusion Detection Study on Edge-IIoTset

**Team: EdgeGuard** | Data Mining Final Project 

## Team

| Member | Role |
|---|---|
| Zhazykbayeva Tomiris | Problem definition, modeling and evaluation, results, README, final report |
| Sapuanov Asset | Dataset description, data preprocessing |
| Sainov Shadiyar | Exploratory data analysis, feature engineering, presentation |

## Course Project Objective

The goal of the assignment is to apply the full data mining workflow to a real-world dataset with at least 40,000 records and 15 features: data understanding, preprocessing, exploratory analysis, feature engineering, model building and comparison (including a baseline and class-imbalance handling), evaluation without data leakage, and interpretation of results. The project is delivered as a reproducible Jupyter notebook, a report, and a presentation.

## Problem Definition

**Problem.** A security analyst in a security operations center (SOC) has to defend networks that include IoT and industrial IoT (IIoT) devices: sensors, actuators, MQTT brokers and industrial gateways. These networks produce a very large volume of traffic, and monitoring tools raise far more alerts than a human can review. These devices are also hard to secure: they have limited resources, speak many different protocols, and are often exposed to the network.

Knowing that "something is wrong" is not enough, because each kind of attack needs a different response:

- **DDoS floods** (UDP, ICMP, TCP SYN, HTTP): filter or rate-limit traffic.
- **Password attacks:** lock or reset accounts and review authentication logs.
- **SQL injection, XSS, file uploading:** patch the web application, tighten input validation.
- **Port scanning, vulnerability scanning, fingerprinting:** early warning of reconnaissance before a real attack.
- **Backdoor, ransomware, man-in-the-middle:** isolate the affected host and start incident response.

An analyst therefore needs to know not only whether a packet is malicious, but **which type of attack it belongs to**, so alerts can be triaged and routed to the right response automatically. Rare but dangerous attacks (for example man-in-the-middle) must not be lost among the frequent ones.

**Objective.** Build and compare supervised machine learning classifiers that assign each network packet to one of 15 classes (normal traffic and 14 attack types), using features extracted from the packet headers and protocol fields. Pay special attention to rare attack classes and to model behavior under class imbalance.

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
| Official page (IEEE DataPort) | https://ieee-dataport.org/documents/edge-iiotset-new-comprehensive-realistic-cyber-security-dataset-iot-and-iiot-applications (DOI 10.21227/mbc1-1h68; may require a subscription, use the Kaggle copy) |
| File used | `Edge-IIoTset dataset/Selected dataset for ML and DL/ML-EdgeIIoT-dataset.csv` |
| Size | 157,800 records, 63 columns (61 features + 2 labels), about 80 MB |
| Target | `Attack_type` (15 classes). `Attack_label` (0/1) is not used as a feature because it reveals the answer. |

**Citation (required by the dataset authors for academic use):** M. A. Ferrag, O. Friha, D. Hamouda, L. Maglaras and H. Janicke, "Edge-IIoTset: A New Comprehensive Realistic Cyber Security Dataset of IoT and IIoT Applications for Centralized and Federated Learning," *IEEE Access*, vol. 10, pp. 40281-40306, 2022.
Paper: https://ieeexplore.ieee.org/document/9751703 | DOI: https://doi.org/10.1109/ACCESS.2022.3165809

## How to Get the Data

The dataset is **not stored in this repository**. The full Kaggle dataset is about 2 GB and contains many files we do not use. **Download only one file: `ML-EdgeIIoT-dataset.csv` (about 80 MB).** Do not download the full archive or `DNN-EdgeIIoT-dataset.csv`.

**Option 1: local file**
1. Log in to Kaggle (a free account is enough): https://www.kaggle.com/datasets/mohamedamineferrag/edgeiiotset-cyber-security-dataset-of-iot-iiot
2. Open the **Data** tab, go to `Edge-IIoTset dataset` / `Selected dataset for ML and DL`.
3. Click the download icon next to `ML-EdgeIIoT-dataset.csv`.
4. Save it as `data/raw/ML-EdgeIIoT-dataset.csv`.

**Option 2: download by link from the notebook**
1. Install the Kaggle client: `pip install kagglehub` (https://pypi.org/project/kagglehub/).
2. In section 0 of the notebook set `DATA_SOURCE = "kaggle"` (or keep `"auto"`: it downloads only if no local file is found).
3. The notebook downloads only the ML file and caches it in `data/raw/`. If Kaggle asks for credentials, run `kagglehub.login()` or set the environment variables `KAGGLE_USERNAME` and `KAGGLE_KEY`.

When the notebook runs on Kaggle itself, the file is already mounted and is found automatically. More details: [data/README.md](data/README.md).

## Setup

Python 3.10 or newer.

```bash
git clone <repository-url>
cd edge-iiotset-ids
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## Run Order

1. Get the data (see "How to Get the Data").
2. Run `notebooks/data_mining_project.ipynb` from top to bottom.

All random operations use `random_state=42`, so results are reproducible.

## Repository Structure

```
edge-iiotset-ids/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                      # put ML-EdgeIIoT-dataset.csv here (not tracked by git)
│   └── processed/                # optional intermediate files (not tracked by git)
├── notebooks/
│   ├── data_mining_project.ipynb # single notebook: Part 1 (analysis) and Part 2 (modeling)
│   └── drafts/                   # personal working copies
├── reports/                      # project report (5-8 pages)
└── presentation/                 # slides (10-15 slides)
```

## Results

TODO: fill in after modeling: final model, main metrics (macro-F1, recall on rare classes), key findings.

## Limitations and Future Work

TODO: limitations and at least three ideas for future improvement.
