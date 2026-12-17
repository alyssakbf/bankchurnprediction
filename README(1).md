# Bank Churn Prediction

A beginner project where I try to predict which bank customers will leave.

I used the Churn Modelling dataset from Kaggle (10,000 customers). About 20% of them left.

## What I noticed
- People who left were usually older
- Inactive members left more (26.9% vs 14.3%)
- Germany had the most churn (32.4%)
- People with 2 products rarely left, but most with 3 or 4 did (not many people in those groups though)

## Results
My first model was 81% accurate but only caught 19% of the people who left, so I tried other models. A random forest worked best:

- caught 70% of leavers
- 57% of its "will leave" predictions were right
- 83% accuracy
- 91 of the 100 highest-risk customers had actually left

Built with Python, pandas, scikit-learn and seaborn.

## Note
I compared the models on the same test data, so the results might be a bit optimistic. I also haven't checked if the model is fair across age, gender or country.
