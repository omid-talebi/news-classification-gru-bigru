# News Classification using GRU & Bidirectional GRU

A Deep Learning project for multi-class news classification using **GRU** and **Bidirectional GRU (BiGRU)** neural networks.

The project covers the complete NLP pipeline including text preprocessing, vocabulary construction, sequence encoding, hyperparameter tuning, model evaluation, and comparison between unidirectional and bidirectional recurrent networks.

---

# Project Overview

This project implements an end-to-end Natural Language Processing (NLP) workflow for classifying news articles into four categories.

Main stages include:

- Text preprocessing
- Vocabulary construction
- Tokenization
- Sequence Padding
- GRU model
- Bidirectional GRU model
- Hyperparameter tuning
- Error analysis
- Confusion Matrix analysis

---

# Dataset

The dataset is located inside the **data/** directory.

```
data/
├── train.csv
└── test.csv
```

Each sample contains:

- News Title
- News Description
- Class Label

Target classes:

- World
- Sports
- Business
- Sci / Tech

Dataset statistics:

| Split | Samples |
|--------|---------:|
| Train | 30,000 |
| Test | 2,000 |

The dataset is balanced across all four classes. :contentReference[oaicite:2]{index=2}

---

# Data Preprocessing

The preprocessing pipeline includes:

- Lowercase conversion
- Removing punctuation and special characters
- Tokenization
- Combining title and description
- Vocabulary construction (Top 10,000 words)
- Unknown token handling (<UNK>)
- Padding & Truncation

Vocabulary was built **only on the training set** to prevent data leakage. :contentReference[oaicite:3]{index=3}

---

# Model Architecture

The baseline model consists of:

- Embedding Layer
- SpatialDropout1D
- GRU Layer
- Fully Connected Layer
- Softmax Output

Configuration:

| Parameter | Value |
|-----------|-------:|
| Vocabulary Size | 10,000 |
| Embedding Dimension | 128 |
| Hidden Units | 64 |
| Dropout | 0.3 |
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |

Total trainable parameters:

**1,317,508** :contentReference[oaicite:4]{index=4}

---

# Hyperparameter Tuning

The following hyperparameters were evaluated:

- Hidden Size
- Embedding Dimension
- Maximum Sequence Length
- Batch Size
- Dropout Rate

### Best Configuration

| Hyperparameter | Value |
|---------------|------:|
| Hidden Size | 64 |
| Embedding Dimension | 128 |
| Batch Size | 64 |
| Max Sequence Length | 58 |
| Dropout | 0.5 |

This configuration achieved the best trade-off between accuracy, training time, and generalization. :contentReference[oaicite:5]{index=5}

---

# Model Performance

## Final GRU Results

| Metric | Score |
|--------|------:|
| Test Accuracy | **89.90%** |
| Test Loss | **0.3114** |

Per-class evaluation:

| Class | Precision | Recall | F1-score |
|--------|----------:|-------:|---------:|
| World | 0.92 | 0.89 | 0.90 |
| Sports | 0.95 | 0.97 | 0.96 |
| Business | 0.89 | 0.84 | 0.86 |
| Sci / Tech | 0.84 | 0.89 | 0.87 | :contentReference[oaicite:6]{index=6}

---

# GRU vs Bidirectional GRU

| Model | Accuracy | Precision | Recall | F1 |
|--------|----------:|----------:|--------:|----:|
| GRU | 89.9% | 0.90 | 0.90 | 0.90 |
| **BiGRU** | **91.2%** | **0.91** | **0.91** | **0.91** |

BiGRU consistently outperformed the standard GRU by leveraging contextual information from both forward and backward directions. :contentReference[oaicite:7]{index=7}

---

# Error Analysis

The confusion matrix shows that:

- Sports articles achieved the highest classification accuracy.
- Most errors occurred between **Business** and **Sci/Tech**, where vocabulary overlaps significantly.
- BiGRU reduced these ambiguities by utilizing bidirectional context. :contentReference[oaicite:8]{index=8}

---

# Libraries

- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- NLTK

---

# Project Structure

```
News-Classification/
│
├── data/
│   ├── train.csv
│   └── test.csv
├── reports/
│ └── report.pdf
├── main.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Features

- Text preprocessing pipeline
- Vocabulary construction
- Sequence encoding
- Padding & Truncation
- GRU implementation
- Bidirectional GRU implementation
- Hyperparameter tuning
- Early stopping
- Confusion matrix analysis
- Prediction error analysis

---

# Results

- The GRU model achieved **89.9%** test accuracy.
- BiGRU improved overall accuracy to **91.2%**.
- Dropout = **0.5** produced the best generalization performance.
- A sequence length of **58** covered most training samples while keeping computation efficient.
- Bidirectional context significantly improved classification accuracy for ambiguous news articles.

---

#  Full Report
The complete project report (in Persian) is available in:  
[**reports/report.pdf**](reports/report.pdf)

#  License
MIT License — see the [LICENSE](LICENSE) file for details.
