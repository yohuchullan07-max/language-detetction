# 🌍 Language Detection Using Multinomial Naive Bayes

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An end-to-end Natural Language Processing (NLP) pipeline designed to automatically detect and classify text snippets across **22 global languages** with **94.38% accuracy**.

---

## 📌 Project Overview

Language identification is a fundamental first step in multilingual NLP pipelines, content routing, search localization, and translation triage. This project demonstrates how text preprocessing via **Bag-of-Words (`CountVectorizer`)** combined with a probabilistic **Multinomial Naive Bayes (`MultinomialNB`)** model can achieve near-instantaneous, high-accuracy predictions across varied scripts, including Latin, Thai, Tamil, Arabic/Urdu, Cyrillic, Chinese, and Japanese.

---

## 📊 Dataset & Features

- **Total Dataset Size:** 22,000 text samples
- **Languages Covered (22 total):** English, Spanish, French, Swedish, Thai, Tamil, Urdu, Japanese, Dutch, Romanian, Estonian, Turkish, Latin, Chinese, Portuguese, Russian, and more.
- **Data Split:**
  - **Training Set (75%):** 16,500 samples
  - **Testing Set (25%):** 5,500 samples
- **Feature Space:** `226,982` unique word/token features extracted via tokenization.

---

## ⚙️ Architecture & Pipeline

The pipeline is built with scikit-learn's `Pipeline` API for streamlined deployment and inference:
