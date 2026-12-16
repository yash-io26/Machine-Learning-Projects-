# Used Car Price Checker

This is my first regression project, built after learning Linear Regression. The model predicts the price of a used car, and then I compare it with the seller's asking price to see if the deal is fair or not.

## Dataset

I used the Car Details v4 dataset from Kaggle: https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho

I have not added the CSV in this repo, so please download it from the link and keep it in the same folder as the notebook.

## What I did

- Dropped columns I did not need (Make, Model, Location, Color, Owner, Seller Type)
- Max Power and Max Torque were stored as text like "108 bhp @ 6000 rpm", so I pulled the numbers out into separate columns
- Filled the missing values with mean/median and removed duplicate rows
- Made a new column `car_age` from the Year column
- Converted the text columns into numbers using `pd.get_dummies`
- Trained a Linear Regression model on the log of price

## Results

My first model had an R2 score of only **0.51**. Then I made two changes:

1. Added the car's age (`car_age`)
2. Trained on `log(Price)` instead of the normal price, because a few very expensive cars were messing up the model

After this, the R2 score went up to **0.80** (checked in rupees after converting back with `np.exp`). The MAE is around **4.4 lakh**.

## Verdict

I wrote a small function that compares the asking price with the predicted price:

- more than 15% above the prediction: Overpriced
- more than 15% below the prediction: Cheap but check the car
- anything in between: Fair deal

The 15% is just a number I picked to start with. Output for 3 cars is in the notebook.

## Problems I noticed

- The model is not good on very expensive cars. The RMSE (around 12.9 lakh) is much bigger than the MAE, so a few cars have very large errors.
- I did not use the Owner and Seller Type columns, which probably matter for used cars.
- I filled missing values using the whole dataset instead of only the training data, so there is a small data leakage. I will fix this in my next project.

## What I want to try next

- Add Owner and Seller Type back
- Try Random Forest and compare it with Linear Regression
- Make a simple Streamlit app for it

## Tools used

Python, pandas, numpy, scikit-learn, Jupyter Notebook

## About me

<YOUR NAME> | [GitHub](https://github.com/yash-io26)
