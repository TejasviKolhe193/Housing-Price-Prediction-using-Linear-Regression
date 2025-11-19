This project implements a Linear Regression model using Python's scikit-learn library to predict house prices based on features like area, number of bathrooms, and location details.

1. Data Preparation
The first step is to clean and format the raw data so the model can understannd it.
Load Data: It reads the 'Housing.csv' file into a data structure. 
Encode Text Features: It converts the text-based features, i.e., the 'yes'/'no' cpljmns into the numbers '1' and '0'. It also assigns an ordered numerical value (0, 1, or 2) to the furnishing status.

2. Splitting the Data
The full dataset is divided into two parts: a Training Set  and a testing Set. The training dataset is 70%, and used to teach the model, while the testing data set is 30%, used to check the model's accuracy.

3. Scaling Features
All numerical features are scaled (standardized) so they are on the same numerical range. This prevents features with large values, like 'area', from unfairly dominating the learning process.

4. Model Training and Evaluation
Once the data is ready, the model is trained and its performance is measured.
Training: A Linear Regression model is fitted using the scaled training data.
Prediction: The trained model then predicts prices for the test data it has never seen before.
Performance Check: The predictions are compared against the actual prices using standard metrics:

   i) R-squared: Measures how much of the price variation the model explains.
   
   ii) Root Mean Squared Error (RMSE): The average magnitude of the errors. 

6. Interpreting Results
7. The final step provides insights into which house features are most important.
Coefficient Analysis: We look at the model's coefficients, that is, the weights it assigned to each feature. The higher the coefficient, the greater its positive impact on the predicted price
The most important factors driving up the house price (per one standard deviation change in the feature) are:

    i)   Area: Coefficient: 550,273.56
   
    ii)  Bathrooms: Coefficient: 530,103.91
   
    iii) Stories: Coefficient: 358,305.89
   
Intercept (Base Price): The base estimated price when all features are set to their training mean is 4,762,406.27.
