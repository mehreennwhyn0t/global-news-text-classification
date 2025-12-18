# Global News Text Classification using Hybrid NLP Models

## Project Overview
This project investigates automated topic classification of global news articles using classical and hybrid Natural Language Processing (NLP) techniques. The dataset consists of real-world news headlines and descriptions, requiring extensive preprocessing, label generation, and feature engineering.

The work implements and evaluates a baseline text classification pipeline inspired by K. Meena et al., followed by multiple controlled experimental modifications to assess their impact on performance.

---

## Dataset
**Global News Dataset**

- Total articles: ~51,000
- Fields used: headline, description, categories
- Labels generated using keyword-based semantic rules

Data preprocessing and labeling were fully automated to ensure consistency.

---

## Project Structure

---

## Methodology
1. Exploratory Data Analysis (EDA)
2. Rule-based label generation
3. Text preprocessing (tokenization, lemmatization)
4. Feature extraction (TF-IDF, Word2Vec)
5. Dimensionality reduction (LSA)
6. Classification using Linear SVM
7. Experimental evaluation (E0–E5)

---

## Reproducibility
All experiments are fully reproducible. The complete preprocessing, modeling, and evaluation pipeline is implemented in the provided Jupyter Notebook.

To reproduce:
1. Clone the repository
2. Install dependencies
3. Run `DM_Project_Final.ipynb` 

---

## Results
Multiple experimental configurations were evaluated against the baseline model. Performance was assessed using accuracy, classification reports, and confusion matrices.


---

## Author
Mehreen Raheel - mraheel.bsds23seecs@seecs.edu.pk
Nameer Ahmed - nahmed.bsds23seecs@seecs.edu.pk
Course: Data Mining  
Year: 2025

