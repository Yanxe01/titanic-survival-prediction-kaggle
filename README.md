# Titanic Survival Prediction

A machine learning project to predict passenger survival on the Titanic using Random Forest Classifier.

## Results

**Survival Rate Analysis:**

- Women who survived: 0.7420382165605095
- Men who survived: 0.18890814558058924

## Dataset

Using the [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic) dataset containing passenger information including class, gender, age, and family details.

## Key Strategy

Focus on gender-based survival patterns and passenger class features to predict survival rates using Random Forest algorithm.

## Model & Features

**Algorithm:** Random Forest Classifier

- n_estimators: 100
- max_depth: 5
- random_state: 1

**Features Used:**

- Pclass - Passenger class (1st, 2nd, 3rd)
- Sex - Gender
- SibSp - Number of siblings/spouses aboard
- Parch - Number of parents/children aboard

## Setup

1. Create a virtual environment (optional but recommended):

```bash
python -m venv venv
source venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the Jupyter notebook:

```bash
jupyter notebook notebook/titanic.ipynb
```

## Tech Stack

Python, NumPy, Pandas, Scikit-learn

## Author

[Kaggle Profile](https://www.kaggle.com/yannxe)
