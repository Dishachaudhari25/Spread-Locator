# Spread Locator: A Statistical Distribution Analysis Model

## Project Overview

Spread Locator is a statistical distribution analysis project based on an e-commerce transaction dataset. The main objective of this project is to analyze transaction patterns using different probability distributions and statistical techniques.

This project helps understand transaction amounts, daily transaction counts, success and failure rates, and unusual transaction values.

## Objectives

- To understand different statistical distributions.
- To analyze transaction success and failure using Bernoulli distribution.
- To study weekly transaction counts using Binomial distribution.
- To analyze daily transactions using Poisson distribution.
- To model transaction amounts using Log-Normal and Power Law distributions.
- To check normality using a Q-Q plot.
- To apply Box-Cox transformation.
- To calculate Z-scores and estimate the probability of transactions above ₹5,000.
- To visualize Probability Density Function (PDF) and Cumulative Distribution Function (CDF).

## Dataset Description

The project uses an e-commerce transaction dataset containing the following columns:

| Column Name | Description |
|---|---|
| transaction_id | Unique transaction ID |
| customer_id | Unique customer ID |
| transaction_amount | Transaction amount in rupees |
| transaction_date | Date of transaction |
| transaction_count | Weekly transaction count |
| region | Customer region |
| transaction_status | Success or Failure status |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

## Project Tasks

1. **Bernoulli and Binomial Distribution:** Analyze transaction success/failure and weekly transaction counts.
2. **Poisson Distribution:** Analyze the number of transactions per day.
3. **Log-Normal and Power Law Distribution:** Model transaction amounts.
4. **Q-Q Plot:** Check whether transaction amounts follow a normal distribution.
5. **Box-Cox Transformation:** Reduce skewness in transaction amount data.
6. **Z-Score Analysis:** Calculate the Z-score and probability for transactions above ₹5,000.
7. **PDF and CDF:** Visualize and interpret transaction amount distributions.
8. **Conclusion:** Compare fitted distributions and identify the better fit among the tested models.

## How to Run the Project

1. Download or clone this GitHub repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open the project notebook.
5. Keep the Excel dataset in the same folder as the notebook.
6. Run all cells in order to generate the analysis and charts.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels openpyxl
```

## Results and Visualizations

The project includes the following visualizations:

- Bernoulli Distribution Chart
- Binomial Distribution Chart
- Poisson Distribution Chart
- Log-Normal Distribution Chart
- Power Law Distribution Chart
- Q-Q Plot
- Box-Cox Transformation Chart
- Z-Score Analysis
- PDF and CDF Plot

## Conclusion

Different statistical distributions were applied to understand e-commerce transaction patterns. The analysis helps identify transaction behavior, understand the distribution of transaction amounts, and examine unusual transaction values.

Log-Normal and Power Law models were compared using AIC values to identify the better fit among the tested models. Overall, this project demonstrates how statistical analysis and visualization can support better understanding and data-driven decision-making in e-commerce.

## Author

**Project Name:** Spread Locator: A Statistical Distribution Analysis Model

**Tools:** Python, Jupyter Notebook, Statistical Analysis and Data Visualization
