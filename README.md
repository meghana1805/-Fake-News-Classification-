# Advanced Deep Learning for Binary Fake News Classification

## Overview

This repository contains the implementation of our research on **Binary Fake News Classification** using Machine Learning and Deep Learning techniques. The project focuses on identifying fake and genuine news articles through data preprocessing, feature engineering, model training, and comprehensive performance evaluation.

The implementation includes data cleaning, TF-IDF feature extraction, XGBoost, and TabNet models to compare classification performance on fake news datasets.

---

## Repository Structure

```
.
├── clean_train.csv
├── clean_test.csv
├── clean_evaluation.csv
├── evaluation.csv
├── evaluation_cleaned.csv
├── test.csv
├── main.ipynb
└── README.md
```

---

---
## Dataset

- **train.xlsx** – [Download](https://drive.google.com/file/d/1xVnHCG0rlxe7cBQ7B36SKdjzBxnU60_W/view?usp=drive_link)
- **train_cleaned.xlsx** – [Download](https://drive.google.com/file/d/1re_Y5EoUVY_moFuimMQMY9AJwsVJfy24/view?usp=drive_link)

> **Note:** Download both files and place them in the project directory before running `main.ipynb`.

---

## Methodology

### Data Preprocessing
- Data cleaning and preprocessing
- Missing value handling
- Text normalization
- Dataset preparation

### Feature Engineering
- TF-IDF Vectorization
- Text feature extraction

### Machine Learning Models
- XGBoost Classifier
- TabNet Classifier

### Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Model Comparison

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- PyTorch TabNet
- Matplotlib
- Seaborn

---

## Project Workflow

1. Load Dataset
2. Clean and Preprocess Data
3. Extract Features using TF-IDF
4. Train XGBoost Model
5. Train TabNet Model
6. Evaluate Model Performance
7. Compare Results

---

## Results

The project evaluates the effectiveness of XGBoost and TabNet for binary fake news classification using TF-IDF-based text representations. Performance is measured using standard classification metrics to compare the strengths of both approaches.

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/meghana1805/Fake-News-Classification-.git
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Download the following files from the Google Drive links provided above:
- `train.xlsx`
- `train_cleaned.xlsx`

4. Place the downloaded files in the project directory.

5. Open `main.ipynb` and run all cells.

---

## Authors

- Meghana N
- Research Team

---

## License

This project is intended for academic and research purposes.
