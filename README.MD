# Intrusion Detection Using Agentic AI

## Overview
This project presents an **Agentic AI–based Intrusion Detection System (IDS)** designed to detect malicious network activities with near-perfect accuracy. The system leverages autonomous decision-making agents combined with deep learning models to achieve state-of-the-art performance on multiple benchmark cybersecurity datasets.

The proposed approach is evaluated on three widely used intrusion detection datasets and demonstrates **exceptionally high F1-scores**, outperforming existing methods.

---

## Datasets Used

The model is trained and evaluated on the following **official benchmark datasets**:

1. **CICIDS 2017 (Canadian Institute for Cybersecurity Intrusion Detection Dataset)**
2. **KDD Cup 1999 Dataset**
3. **UNSW-NB15 Dataset**

These datasets include diverse attack categories and realistic network traffic patterns, making them suitable for evaluating real-world intrusion detection systems.

---

## Methodology

- Designed an **Agentic AI-based model** that autonomously learns optimal detection strategies.
- Performed extensive **data preprocessing**, feature selection, and normalization.
- Evaluated model performance using standard classification metrics, with a focus on **F1-score**.
- Conducted cross-dataset validation to ensure robustness and generalization.

---

## Results

The proposed system achieved **state-of-the-art performance** across all datasets:

| Dataset        | F1-Score |
|----------------|----------|
| CICIDS 2017    | **1.0000** |
| UNSW-NB15      | **1.0000** |
| KDD Cup 1999  | **0.9985** |

> These results represent the **highest or near-highest reported F1-scores** on the respective datasets, demonstrating the effectiveness of the Agentic AI approach.

---

## Technologies Used

- **Programming Language:** Python  
- **Frameworks & Libraries:** PyTorch, NumPy, Pandas, scikit-learn  
- **Evaluation Metrics:** F1-score, Precision, Recall, Accuracy  


---

## Future Work

- Extend the framework to real-time network traffic analysis.
- Evaluate performance under adversarial attack scenarios.
- Deploy the model as a scalable IDS service for enterprise environments.


---