Market Capitalization Prediction Using Machine Learning
This project investigates how financial fundamentals relate to the market capitalization of U.S. companies. Using financial data from 3,740 matched company records, it explores the relationship between corporate earnings, revenue, and market value, and compares two regression models for estimating market capitalization.

The motivation behind this project is to understand how well a company's financial performance explains its market valuation and whether a more complex machine learning model necessarily provides better predictions than a traditional statistical model.
Project Objectives
- Examine the relationship between financial fundamentals and market capitalization.
- Identify financial variables that are most strongly associated with company valuation.
- Build a multiple linear regression model and a random forest regression model.
- Compare their predictive performance on a held-out test set using root mean squared error (RMSE).
Dataset
The original data consist of five CSV files containing financial information on companies from different countries. Each dataset was filtered to retain U.S. companies, and the relevant columns were combined using inner joins on company name.

The resulting dataset contains 3,740 records with no missing values in the merged columns.
Variable	Description	Role
Name	Company name	Identifier
marketcap	Market capitalization	Target
earnings_ttm	Earnings over the trailing twelve months	Model feature
revenue_ttm	Revenue over the trailing twelve months	Model feature
pe_ratio_ttm	Trailing twelve-month price-to-earnings ratio	Exploratory analysis
dividend_yield_ttm	Trailing twelve-month dividend yield	Exploratory analysis


The notebook does not document the original data provider, collection date, or the units of every financial variable. Financial values and error metrics are therefore reported in the original dataset units.
Methodology
Data preparation
The five financial datasets were loaded using pandas, filtered by country, and merged into a single DataFrame. Descriptive statistics and missing-value checks were used to examine the resulting dataset.
Exploratory data analysis
The analysis included a correlation heatmap, an earnings-versus-market-capitalization scatter plot, distribution histograms, and visual comparisons of the ten leading companies by earnings, dividend yield, and market capitalization.

The following Pearson correlation coefficients were observed:
Financial variable	Correlation with market capitalization
Earnings (TTM)	0.8881
Revenue (TTM)	0.5987
P/E ratio (TTM)	0.0016
Dividend yield (TTM)	-0.0034


Earnings showed the strongest positive linear relationship with market capitalization, followed by revenue. These two variables were selected as the predictors for both models. The near-zero correlations for P/E ratio and dividend yield describe their observed linear associations, not their overall usefulness in financial valuation.
Model development
- Features: earnings and revenue.
- Target: market capitalization.
- Train-test split: 80% training (2,992 records) and 20% testing (748 records), with random_state=42.
- Feature scaling: StandardScaler was fitted on the training features and applied to the test features to avoid leakage from the scaling step.
- Models: multiple linear regression as a baseline and random forest regression as a nonlinear alternative, both using the default estimator settings.
- Evaluation: mean squared error (MSE) and root mean squared error (RMSE) on the held-out test set.
Model Performance
Model	Test RMSE	RMSE (billions of original units)
Linear Regression	35,217,328,218.14	35.22
Random Forest Regressor	49,406,869,203.43	49.41


Lower RMSE indicates better predictive performance. These results are from the saved notebook outputs.

Linear regression achieved an RMSE approximately 28.7% lower than random forest on the selected test split. This suggests that a simpler model captured the relationship between the selected financial fundamentals and market capitalization more effectively in this experiment.

This result does not establish that linear regression will always outperform random forest. The models were evaluated on one random split without hyperparameter tuning or cross-validation, and the random forest was trained without a fixed estimator seed.
Key Findings
- Earnings were more strongly correlated with market capitalization than any other financial variable examined.
- Revenue also exhibited a meaningful positive relationship with company valuation.
- Market capitalization was highly right-skewed, with a small number of very large companies.
- Multiple linear regression outperformed the untuned random forest model in the recorded experiment.
- Financial fundamentals provide useful information about market value, but they do not capture all the factors that influence company valuation.
Limitations and Future Work
The project estimates market capitalization using financial variables from the available company-level data. It is not a time-series forecast of future market capitalization or stock prices.

Potential improvements include:
- Investigating extreme P/E ratios and dividend yields, validating financial units, and checking for duplicate or unmatched company records.
- Applying logarithmic or other suitable transformations to address the skewness of market capitalization.
- Adding financial indicators such as assets, debt, cash flow, profitability margins, and industry classifications.
- Comparing models using cross-validation, hyperparameter tuning, MAE, and R², in addition to RMSE.
- Evaluating performance separately for small-, mid-, and large-cap companies.
- Incorporating dated historical financial data and a chronological train-test split for future valuation forecasting.
Tools and Technologies
Tool	Purpose
Python	Programming and analysis
pandas, NumPy	Data processing and numerical calculations
Matplotlib, Seaborn	Exploratory analysis and visualization
scikit-learn	Preprocessing, model training, and evaluation
SciPy	Additional statistical utilities imported by the notebook
Google Colab / Jupyter Notebook	Interactive development environment


Getting Started
Install dependencies
pip install numpy pandas matplotlib seaborn scipy scikit-learn notebook
Prepare the data
The notebook expects these five CSV files:
Dividend.csv
Revenue.csv
Earnings.csv
P_E_ratio.csv
Market_Cap.csv
The raw CSV files are required to rerun the analysis; they are not embedded in the notebook. Its original data-loading cells reference the Google Drive folder /content/drive/My Drive/Learning/.
Run the notebook
1. Open [Market_Cap_Prediction_Project.ipynb](Market_Cap_Prediction_Project.ipynb) in Google Colab or Jupyter Notebook.
2. In Colab, mount Google Drive and place the CSV files in the referenced folder, or update the file paths to match their location.
3. For a local Jupyter environment, skip the Google Drive mounting cell and replace the CSV paths with local paths.
4. Run the notebook cells in order to reproduce the exploratory analysis, train the models, and evaluate their performance.
The notebook includes the saved outputs and visualizations from the original analysis. Exact random forest results may vary between runs because its random seed was not fixed.
Conclusion
This project demonstrates how financial data can be combined with statistical analysis and machine learning to study corporate valuation. The results highlight the importance of earnings and revenue as indicators of market capitalization and illustrate why model complexity alone does not guarantee better predictive performance.
Author
Hope Suka

Economics and Data Science | Financial Analytics | Applied Machine Learning
