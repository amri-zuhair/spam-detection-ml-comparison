# Spam Email Detection — 2018 FIFA World Cup Phishing Context

> Comparing five classical ML classifiers for spam detection using the UCI SMS Spam Collection dataset, framed around real-world phishing campaigns identified during the 2018 FIFA World Cup.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange.svg)](https://scikit-learn.org/)
[![NLTK](https://img.shields.io/badge/NLTK-3.x-green.svg)](https://www.nltk.org/)

---

## Overview

This project implements and compares five machine learning methods for spam/ham email classification. The motivating context is the wave of FIFA World Cup 2018 phishing campaigns flagged by the US Federal Trade Commission — lottery ticket scams and fake Moscow apartment listings — which used urgent language, high-value bait, and requests for personal/financial information.

Each group member independently implemented a different classifier on the same dataset, then results were combined into a unified five-method comparison.

This was completed as **Assignment 1** for **Data Analytics in Cybersecurity (41180)** at the University of Technology Sydney.

---

## Methods

| Method | Author | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|---|
| **SVM** (linear kernel, TF-IDF + bigrams) | Senesh Chetan | 0.9794 | 0.9830 | **0.9012** | **0.9404** | 0.9952 |
| **MLP** (256→128, ReLU, Adam) | [Amri Zuhair](https://www.linkedin.com/in/amri-zuhair-227071334/) | 0.9761 | 0.9706 | 0.8874 | 0.9271 | 0.9940 |
| **Multinomial Naive Bayes** | Mandiv Ekanayake | 0.9680 | **1.0000** | 0.7422 | 0.8520 | — |
| **Logistic Regression** | Mandiv Ekanayake | 0.9612 | 0.9889 | 0.6953 | 0.8165 | — |
| **KNN** (k=5, cosine distance) | Senesh Chetan | 0.9283 | 0.8500 | 0.7349 | 0.7884 | 0.9201 |

> **Priority metric: Recall.** A missed phishing email can lead to credential theft, financial loss, or malware infection. False alarms are annoying but recoverable.

**SVM** achieved the best Recall (0.9012) and F1 (0.9404). **MLP** placed second on both (0.8874, 0.9271) with a near-identical ROC-AUC (0.9940 vs 0.9952). Only SVM and MLP are considered production-viable for phishing detection under the recall-first threat model.

---

## Dataset

**UCI SMS Spam Collection** — 5,572 labelled SMS messages (4,825 ham, 747 spam). After deduplication (414 exact duplicates removed), the working set is 5,158 messages.

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
- Class balance: ~87.5% ham / 12.5% spam

---

## Repository Structure

```
spam-detection-world-cup/
│
├── senesh_svm_knn.ipynb          # SVM + KNN (Senesh Chetan)
├── mandiv_logreg_nb.ipynb        # Logistic Regression + Naive Bayes (Mandiv Ekanayake)
├── amri_mlp.ipynb                # MLP Neural Network (Amri Zuhair)
│
└── data/
    └── SMSSpamCollection          # UCI SMS Spam Collection (tab-separated)
```

---

## Method Highlights

### MLP Neural Network — Amri Zuhair

Architecture: `Input(5000) → Dense(256, ReLU) → Dense(128, ReLU) → Output(1, Sigmoid)`

- **NLTK preprocessing** applied before TF-IDF: punctuation removal and English stopword filtering
- **Early stopping** enabled — converged at ~47 epochs, preventing overfitting
- **L2 regularisation** (`alpha=1e-4`) to prevent weight explosion
- **70/30 train-test split** for a more conservative real-world estimate
- Ablation study across 5 architectures showed (256, 128) as optimal — larger architectures (512, 256) did not improve generalisation on TF-IDF features

| Architecture | Accuracy | F1-Score | Recall |
|---|---|---|---|
| (64,) | 0.9611 | 0.8892 | 0.8259 |
| (128,) | 0.9683 | 0.9051 | 0.8527 |
| (256,) | 0.9725 | 0.9163 | 0.8795 |
| **(256, 128)** | **0.9761** | **0.9271** | **0.8874** |
| (512, 256) | 0.9749 | 0.9213 | 0.8750 |

### SVM — Senesh Chetan
Linear kernel (`C=1.0`) with TF-IDF + bigrams (`ngram_range=(1,2)`). Highest recall (0.9012) and F1 (0.9404) across all methods. All five World Cup phishing test emails correctly classified.

### Logistic Regression — Mandiv Ekanayake
Interpretable coefficient weights revealed the top spam indicators: `txt`, `mobile`, `claim`, `free`, `prize`, `urgent` — matching the exact vocabulary of 2018 World Cup phishing campaigns. Duplicate removal (414 records) was a key preprocessing step.

### KNN — Senesh Chetan
Cosine distance metric. Recall (0.7349) was held back by the curse of dimensionality — in a 5,000-dimensional TF-IDF space, the concept of "nearest neighbours" loses discriminative power.

---

## Setup & Installation

```bash
git clone <repo-url>
cd spam-detection-world-cup
pip install pandas numpy scikit-learn nltk matplotlib seaborn

# Download NLTK stopwords (required for MLP notebook)
python -c "import nltk; nltk.download('stopwords')"
```

Then open the relevant notebook in Jupyter or Google Colab.

---

## Key Takeaways

- **Metric choice is a security decision.** Accuracy alone was misleading — a classifier predicting everything as ham would still be 86.6% accurate. Recall exposed the real performance differences.
- **Curse of dimensionality was visible in results.** KNN's recall dropped sharply compared to global methods (SVM, LR) in 5,000-dimensional TF-IDF space.
- **Interpretability has operational value.** LR's coefficient weights directly mapped to known World Cup phishing vocabulary, giving a security analyst something auditable.
- **More complex ≠ better.** The MLP ablation showed that going beyond (256, 128) provided no recall gain and risked overfitting without early stopping.
- **Spam campaigns are event-driven.** The World Cup scams used novel vocabulary that existing filters hadn't seen. Models need regular retraining, or context-aware architectures (e.g. BERT), to keep up.

---

## References

- Almeida, T.A. et al. (2011). Contributions to the Study of SMS Spam Filtering. ACM DocEng. https://doi.org/10.1145/2034691.2034742
- Cortes, C. & Vapnik, V. (1995). Support-Vector Networks. Machine Learning, 20(3), 273–297.
- US Federal Trade Commission (2018). Beware of World Cup Scams. https://consumer.ftc.gov/consumer-alerts/2018/06/world-cup-scams-are-afoot
- Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. JMLR, 12, 2825–2830.
- Rumelhart, D.E. et al. (1986). Learning representations by back-propagating errors. Nature, 323, 533–536.
