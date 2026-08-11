# 📩 Spam Classifier

A lightweight **NLP-based SMS spam classifier** built with Python and Scikit-learn. The project transforms raw messages into TF-IDF features and benchmarks multiple classical ML models for binary classification.

- Built as a practical NLP + Machine Learning project for SMS spam detection.

## ✨ Highlights

* 🧹 NLP text preprocessing with **NLTK**
* 🔤 Tokenization, stop-word removal & stemming
* 📊 **TF-IDF** feature extraction — 3,000 features
* 🤖 Multiple ML classifiers
* 📈 Accuracy & precision benchmarking
* 🔎 Confusion-matrix evaluation

## 🧠 Pipeline

```text
SMS
 ↓
Text Preprocessing
 ↓
TF-IDF
 ↓
Train / Test Split
 ↓
ML Classifier
 ↓
Spam / Ham
```

## 📊 Results

| Model         |   Accuracy | Precision |
| :------------ | ---------: | --------: |
| **SVC**       | **97.19%** |    94.07% |
| KNN           |     91.57% |  **100%** |
| Decision Tree |     93.80% |    87.10% |

The notebook also reports a **98.26% accuracy / 100% precision** result for a Naive Bayes experiment.

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `NLTK` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `Jupyter`

## 📁 Structure

```text
spam-classifier/
├── spam_classifier.ipynb
├── spam.csv
├── requirements.txt
└── README.md
```

## ⚡ Quick Start

```bash
git clone https://github.com/<username>/spam-classifier.git
cd spam-classifier

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `spam_classifier.ipynb` and run the cells sequentially.

## 🔮 Next Steps

* Hyperparameter tuning
* Cross-validation
* N-gram features
* Ensemble models
* Model serialization
* FastAPI inference API





---

<p align="center">
  <sub></sub>
</p>
