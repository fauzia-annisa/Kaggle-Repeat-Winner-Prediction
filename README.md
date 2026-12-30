# Kaggle Repeat Winner Prediction

Will a first-time Kaggle prize winner win again within two years?
Based on *Introduction to Machine Learning with Python* by Müller and Guido.

## Data
[Meta Kaggle Prize Money](https://www.kaggle.com/datasets/jpmiller/meta-kaggle-moneyboard)
by JohnM, license CC BY-NC-SA 4.0

## Method
Feature engineering, log transform, logistic regression, k-nearest neighbours
and random forest, with cross-validation and grid search.

## Results
- 1,103 first-time winners, 22.8% won again within two years
- Tuned random forest test AUC: 0.685 (modest)
- Found 62% of repeat winners, with 35% precision

## Limitations
Prize data before 2017 is incomplete, so some labels may be wrong.
The train/test split is random, not by time.

## How to run
Open the notebook in Google Colab, choose Runtime > Run all,
and upload the dataset zip if asked.
