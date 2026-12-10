Concrete Compressive Strength Predictor
=======================================

## Sample Application Outputs

The screenshots below show example predictions from the application.

![Application output example 1](1.png)

![Application output example 2](2.png)

Overview
--------

This project predicts the compressive strength of concrete from its mix
ingredients and curing age.  The predicted strength is displayed in MPa
(megapascals).



Inputs
------

Enter the following values:

- Cement
- Blast furnace slag
- Fly ash
- Water
- Superplasticizer
- Coarse aggregate
- Fine aggregate
- Concrete age (in days)

All inputs must be finite, non-negative numbers. Cement, water, both aggregate
amounts, and age must be greater than zero; age must be a whole number of days.
Slag, fly ash, and superplasticizer may be zero. The application calculates the
water-cement ratio (water divided by cement) automatically; users do not enter
it themselves. Ingredient quantities should be entered in kg/m^3.

Output
------

The output is the model's estimate of concrete compressive strength in MPa.
It is a prediction, not a laboratory measurement or a guarantee of actual
performance.

Technology
----------

- Model training and prediction code: Python.
- Machine-learning model: CatBoost `CatBoostRegressor`.
- Desktop user interface: Python with Tkinter.
- Data handling: pandas.





The following metrics were calculated using the saved baseline model and the
provided train/test split:



 RMSE | 4.0119 MPa |
 MAE | 2.6770 MPa |


RMSE and MAE express the
typical prediction error in the target's units (MPa), with RMSE penalizing
larger errors more strongly.




