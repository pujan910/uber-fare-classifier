# Uber Fare Classifier

📅 **Spring 2026** (team class project) · tidied for GitHub in December 2026

Will a ride be cheap, medium or expensive? This project predicts the fare category from the distance, the hour and the number of passengers, and compares five models.

## Result

**Random forest won with 81.8% accuracy.** Always guessing the most common category gives 61.5%.

| Model, after tuning | Accuracy | F1 |
|---|---|---|
| **Random forest** | **81.8%** | **0.818** |
| Decision tree | 80.1% | 0.803 |
| K-nearest neighbors | 78.3% | 0.779 |
| Support vector machine | 59.8% | 0.596 |
| Logistic regression | 47.6% | 0.461 |
| Always guess "Low" | 61.5% | 0.468 |

Distance matters far more than anything else.

![Feature importance](images/feature_importance.png)

Most mistakes are between Low and Medium. Many of those rides are probably near the $10 cutoff, though we didn't measure that.

![Random forest confusion matrix](images/confusion_random_forest.png)

## How it works

1. Take a random sample of 10,000 rides and remove invalid ones. That leaves 9,968.
2. Group fares into Low (under $10), Medium ($10 to $25) and High ($25 and up).
3. Create the distance and hour features. The fare itself is left out, because the category comes from it.
4. Train on 80% of the rides and test on the other 20%.
5. Tune each model with a 5-fold grid search.

Logistic regression and the support vector machine scored below the simple guess. Part of the reason is that they were set to give rare High fares equal weight, which costs accuracy on common Low fares.

## Run it

Download the [Uber Fares Dataset](https://www.kaggle.com/datasets/yasserh/uber-fares-dataset) from Kaggle and save it as `uber.csv` next to the notebook.

```bash
pip install -r requirements.txt
jupyter notebook uber_fares.ipynb
```

## Limits

- Distance is a straight line in degrees, not miles driven.
- Traffic, weather and surge pricing aren't in the data.

*Team project (3 people) for a graduate machine learning course at the University of Illinois Chicago.*
