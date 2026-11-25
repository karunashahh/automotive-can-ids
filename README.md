# Lightweight Machine Learning-Based Intrusion Detection System for Automotive CAN Bus Networks


## Overview

This project develops a lightweight Machine Learning-based Intrusion Detection System (IDS) to detect and classify cyberattacks in Controller Area Network (CAN) bus communication.

The system classifies CAN traffic into three categories:

- Normal Traffic
- Replay Attack
- Masquerade Attack

The project uses synthetic CAN traffic to simulate normal communication and attack scenarios, followed by feature extraction and supervised machine learning classification.

## Objectives

- Generate synthetic CAN bus traffic.
- Simulate replay and masquerade attacks.
- Extract relevant payload and timing features.
- Train and compare multiple machine learning models.
- Evaluate intrusion detection performance.

## System Architecture

1. CAN Traffic Generation
2. Replay and Masquerade Attack Injection
3. Feature Engineering
4. Data Preprocessing
5. Machine Learning Classification
6. Three-Class Prediction
7. Performance Evaluation

## Features Used

The system uses 11 features:

| Feature | Description |
|---|---|
| b0–b7 | Eight CAN payload bytes |
| id | CAN identifier |
| time_diff | Inter-arrival time |
| payload_change | Average absolute payload change |

## Machine Learning Algorithms

- Decision Tree
- Random Forest
- Logistic Regression


## Dataset

The dataset used in this project consists of synthetically generated CAN bus traffic representing three classes: normal, replay, and masquerade.

### Dataset Generation and Split

The dataset was generated using 10 scenarios with different random seeds:

- **7 scenarios** for training
- **1 scenario** for validation
- **2 scenarios** for testing

The held-out test dataset contains **109,800 records**.

### Class Labels

| Label | Class |
|---|---|
| `0` | Normal |
| `1` | Replay |
| `2` | Masquerade |

### Dataset Download

[Download CAN IDS Dataset – Dropbox](https://www.dropbox.com/scl/fo/8kll7yvbgogkp0vahowvm/ADhDIC8LRFL8wHUexib3C3w?rlkey=8cp7scxgw25yt4wp8v2c2v8mp&st=rplc74rm&e=2&dl=0)

The dataset is provided for research and experimental purposes.
## Experimental Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Decision Tree | 91.26% | 0.7386 |
| Random Forest | 91.01% | 0.7372 |
| Logistic Regression | 84.62% | 0.6898 |

**Note:** Replay detection has relatively low precision, indicating a substantial false-positive problem. The results are based on synthetic traffic and should not be interpreted as real-vehicle validation.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/karunashahh/automotive-can-ids.git
cd automotive-can-ids
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## Limitations

- Uses synthetically generated CAN traffic.
- Does not use real vehicle CAN datasets.
- Does not include live CAN bus monitoring.
- Does not include embedded hardware deployment.
- The scenarios share the same underlying CAN layout.

## Future Work

- Evaluate on publicly available real-world CAN datasets.
- Improve replay attack detection precision.
- Investigate temporal sequence-based detection.
- Test generalisation across different CAN layouts.
- Evaluate deployment on embedded hardware.

## Author

**Karuna Shah**  
Computer Science and Engineering  
Thapar Institute of Engineering and Technology
