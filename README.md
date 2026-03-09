# Statistical Modeling of NBA Game Outcomes: Predicting Spread, Total Points, and Offensive Rebounds

## Objective

The objective of this project was to develop predictive models for NBA game outcomes using statistical and machine learning techniques. Using NBA game data from the 2024–2025 regular season, we built models to predict three key outcomes: point spread, total points scored, and offensive rebounds.

The project focused on engineering performance metrics such as pace, offensive and defensive ratings, effective field goal percentage, and recent performance trends. Multiple modeling approaches, including stepwise regression, Random Forest, and XGBoost, were evaluated to determine which techniques produced the most accurate predictions. 

This project demonstrates how advanced sports analytics methods can be applied to real-world datasets to better understand team performance and predict game outcomes.


### Skills Learned
- Data cleaning and preprocessing using R
- Feature engineering using lagged performance metrics
- Statistical modeling using stepwise linear regression
- Machine learning model development with Random Forest and XGBoost
- Model validation using training, validation, and testing datasets
- Performance evaluation using Mean Absolute Error (MAE) and RMSE
- Sports analytics techniques for interpreting team performance metrics

### Tools Used
- R Programming Language
- nbastatR package for extracting NBA game data
- Random Forest for ensemble machine learning models
- XGBoost for gradient boosting models
- Stepwise regression for feature selection
- Data visualization tools for analyzing relationships between predictors and outcomes

## Steps

Step 1: Data Collection:
NBA game data from the 2024–2025 regular season was collected using the nbastatR package, which provides access to the NBA's public API. The dataset contained team statistics, game outcomes, and advanced performance metrics. Additional performance metrics were integrated from a pace dataset containing:
- Offensive Rating (ORtg)
- Defensive Rating (DRtg)
- Net Rating
- Turnover percentages
- Rebounding percentages
- Effective field goal percentage
- Pace (possessions per 48 minutes)

Step 2: Data Cleaning and Feature Engineering
Each NBA game appears twice in the dataset (once per team), so the data was merged into a single observation per game.
Several predictive features were engineered, including:
- Spread = Home Points − Away Points
- Total = Home Points + Away Points
- OREB = Total offensive rebounds in a game

Rolling averages from the previous 5 games were created to capture recent performance trends, such as:
- Lagged field goal percentage
- Lagged points scored
- Lagged rebounds
- Lagged turnovers
- Lagged steals and blocks
These lagged features helped incorporate recent team momentum into the prediction models.

Step 3: Dataset Splitting
To properly evaluate model performance, the dataset was split into:
- Training set: Games before February 15, 2025
- Validation set: February 15 – March 6, 2025
- Test set: March 7 – March 21, 2025
This allowed models to be trained on historical data and tested on future unseen games.

Step 4: Spread Prediction Models
Multiple models were developed to predict the game spread:
- Stepwise linear regression
- Random Forest
Important predictors included:
- Net Rating
- Turnover percentage
- Pace
- Back-to-back game scheduling
- Interaction effects between pace and offensive rating
The Random Forest model slightly outperformed linear regression, producing the lowest mean absolute error.

Step 5: Total Points Prediction
Models for predicting total points included:
- Stepwise regression
- Random Forest
- XGBoost
- Significant predictors included:
- Home team pace
- Net ratings
- Effective field goal percentage
- Turnover percentage
- Interactions between pace and offensive efficiency
The Random Forest model achieved the lowest MAE and RMSE, outperforming both stepwise regression and XGBoost.

Step 6: Offensive Rebound Prediction
For predicting offensive rebounds, stepwise regression models performed best.
Key predictors included:
- Pace
- Offensive rating
- Net rating
- Defensive rebounds
- Fouls committed
- Back-to-back game scheduling
More complex models like Random Forest and XGBoost performed worse due to overfitting and limited dataset size.

Results
Across the three prediction targets:
- Spread: Random Forest produced the best accuracy.
- Total Points: Random Forest also performed best.
- Offensive Rebounds: Stepwise regression produced the most reliable results.
These results suggest that while machine learning models can capture complex interactions in sports data, simpler statistical models can sometimes outperform more complex models when datasets are smaller or highly structured.

Conclusion
This project demonstrated how statistical modeling and machine learning can be used to analyze team performance and predict NBA game outcomes.
Key findings include:
- Pace and offensive efficiency are strong predictors of scoring outcomes.
- Recent team performance trends significantly improve prediction accuracy.
- Machine learning models like Random Forest are effective for predicting game outcomes with nonlinear relationships.
- Simpler models can outperform complex algorithms when the dataset size is limited.
Overall, this project highlights the value of data-driven sports analytics for understanding team dynamics and forecasting game performance.

## Presentation
[NBA Predictions Paper.pdf](https://github.com/user-attachments/files/25852027/NBA.Predictions.Paper.pdf)
