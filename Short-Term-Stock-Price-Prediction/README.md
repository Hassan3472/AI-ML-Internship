# Short-Term Stock Price Prediction

## Task Objective
The primary objective of this task is to predict the next day's closing stock price using historical market data. The goal is to develop a robust model capable of making accurate short-term price predictions.

## Dataset Used
Historical stock data for **Apple Inc. (AAPL)** was used for this prediction task. The data was retrieved using the `yfinance` library, covering the period from **2020-01-01 to 2023-12-31**. The dataset includes daily `Open`, `High`, `Low`, `Close`, and `Volume` information.

### Feature Engineering
A key step involved creating a target variable, `next_day_close`, by shifting the `Close` price of the current day to represent the closing price of the subsequent day. The features used for prediction were `Open`, `High`, `Low`, and `Volume`.

## Models Applied
Two different regression models were applied and compared for their predictive performance:

1.  **Linear Regression**
2.  **Random Forest Regressor**

The dataset was split into an 80% training set and a 20% testing set for model development and evaluation.

## Key Results and Findings
Both models demonstrated strong performance in predicting the next day's closing stock prices for AAPL.

-   **Linear Regression**:
    -   Mean Squared Error (MSE): **7.21**
    -   R-squared (R2) Score: **0.99**

-   **Random Forest Regressor**:
    -   Mean Squared Error (MSE): **8.42**
    -   R-squared (R2) Score: **0.99**

### Conclusion
Both Linear Regression and Random Forest Regressor models were highly effective for short-term stock price prediction in this context, achieving an impressive R-squared score of 0.99. This indicates that a very high proportion of the variance in the next day's closing price can be explained by the selected historical features.

The **Linear Regression model exhibited a slightly lower Mean Squared Error (7.21)** compared to the Random Forest Regressor (8.42), suggesting it had marginally better accuracy with a smaller average squared difference between actual and predicted values for this specific dataset and feature set.

The visualizations of actual versus predicted closing prices confirmed the models' ability to closely track the stock price movements.

This analysis provides a solid foundation for understanding and predicting short-term stock market trends.
