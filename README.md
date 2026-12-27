# ⚽ FIFA World Cup Data Analysis & Match Prediction

A Data Science project exploring and comparing FIFA Men's World Cup 2022 and 2026 data, with machine learning models for match outcome prediction and an interactive Streamlit dashboard.

This project was developed as part of my **Foundations of Data Science (FDS)** coursework.

## 📌 Project Overview

The project focuses on:

- Cleaning and preprocessing FIFA World Cup datasets
- Exploratory Data Analysis (EDA)
- Comparing team performance across the 2022 and 2026 tournaments
- Feature engineering for match prediction
- Training and comparing multiple Machine Learning models
- Evaluating model performance
- Building an interactive dashboard for exploring results and predictions

## 🤖 Machine Learning Models

Four classification models were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

The models predict one of three possible match outcomes:

**Team A Win | Draw | Team B Win**

Hyperparameter tuning was performed using **GridSearchCV**, with model performance evaluated using accuracy, precision, recall, macro F1-score and confusion matrices.

## 📊 Interactive Dashboard

An interactive dashboard was developed using **Streamlit**.

It includes:

- World Cup overview
- 2022 vs 2026 comparison
- Team analysis
- Returning-team comparison
- Match explorer
- Detailed 2022 statistics
- Match outcome predictor
- Machine Learning model performance

Users can filter the data by tournament year, team, stage, group and match.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Streamlit
- SciPy
- Joblib

## 📁 Project Structure

```text
FIFA_World_Cup_Project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── FIFA_World_Cup_Analysis.ipynb
│
├── models/
│   └── best_model.joblib
│
├── outputs/
│   ├── charts/
│   └── model_results.csv
│
├── app.py
├── FIFA_World_Cup_Analysis.py
├── requirements.txt
└── README.md
```

## ▶️ How to Run

### 1. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 2. Run the analysis

```bash
python FIFA_World_Cup_Analysis.py
```

### 3. Launch the Streamlit dashboard

```bash
python -m streamlit run app.py
```

The dashboard will then open in your browser.

## 📈 Dataset

The project uses FIFA Men's World Cup 2022 and 2026 datasets.

The 2022 dataset contains detailed match statistics such as possession, shots, passes and cards, while the available 2026 dataset primarily contains match results and team information.

Because the datasets contain different information, detailed statistics are analyzed separately rather than creating unavailable values.

## ⚠️ Limitations

World Cup match prediction is challenging because the available dataset is relatively small. The models are therefore intended as an exploration of machine learning techniques rather than a system for guaranteeing match results.

## 👩‍💻 Author

**Mehak Negi**  
B.Tech CSE (Data Science), UPES

[LinkedIn](https://www.linkedin.com/in/mehaknegi/) • [GitHub](https://github.com/mehak714-labie)
