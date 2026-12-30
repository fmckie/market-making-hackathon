# Market making hackathon

<img src="assets/quotes.svg" width="100%" alt="A trading screen for our team, The Travelling Salesmen. We finished 5th, turning £100,000 of competition money into £261,246, a return of 161.2%. Below is a board of nine quotes, each with a buy price, a sell price and the gap between them. The smallest gap is £9.72 on stock 1, and the largest is £109.42 on stock 6.">

<sub>The quotes on the board are from Finn's notebooks.</sub>

**Our team of four came 5th in Queen Mary Machine Learning Society's market making hackathon, turning £100,000 of competition money into £261,246.**

A market maker offers to buy at one price and sell at a slightly higher one. There were nine rounds, each with a different dataset and one hidden price to predict. The team with the smallest gap between its two prices became the market maker, and every other team had to trade with it. Too wide a gap and you lose the role. Too narrow, and a wrong prediction can cost you a lot of money.

## Who did what

| Team member | Work | Where to look |
| :-- | :-- | :-- |
| [David](https://github.com/djshaf) | Built an automated search with Optuna that tested new features, models and settings across all nine stocks, and a script to turn the results into quotes | [Search and final script](davids%20stocks/final%20optuna%20iteration.ipynb) |
| [Eric](https://github.com/ericlakshman28) | Studied stocks 5 and 6 in depth, creating new features, comparing linear models with XGBoost and setting a quote for each | [Stocks 5 and 6](Erics%20Stocks/Stock%205%266%20Analysis%20%28cleaned%20up%20version.ipynb) |
| [Finn](https://github.com/fmckie) | Compared up to 29 models on each of the nine stocks, and used conformal prediction to turn past errors into a buy and sell price | [Nine notebooks](finn's-stocks) |
| [Kayleb](https://github.com/KP-365) | Took stock 7 further, testing thousands of feature combinations to find a signal in very noisy data | [Stock 7](Kaylebs-stocks/stock_7_analysis_kayleb.ipynb) |

## What we found

**With little data, simple models held up better.** On stock 6, which had 119 rows, Eric's linear regression had a typical error of £70.76, against £96.48 for XGBoost.

**With more data, it depended on the approach.** Everyone who worked on stocks 4 and 7 chose XGBoost. On stocks 1, 2, 5 and 8, Finn's comparison favoured simple linear models, while David's search favoured boosted trees.

This is the model each of us found worked best:

| Stock | Rows | David | Eric | Finn | Kayleb |
| :-- | --: | :-- | :-- | :-- | :-- |
| 1 | 19,999 | XGBoost | | Ridge | |
| 2 | 1,499 | XGBoost | | Lasso | |
| 3 | 29 | Lasso | | Ridge | |
| 4 | 9,999 | XGBoost | | XGBoost | |
| 5 | 799 | LightGBM | Ridge | Ridge | |
| 6 | 119 | Lasso | Linear regression | Lasso | |
| 7 | 19,999 | XGBoost | | XGBoost | XGBoost |
| 8 | 1,999 | XGBoost | | Lasso | |
| 9 | 59 | Lasso | | Lasso | |

<sub>Python, scikit-learn, XGBoost, LightGBM, Optuna. March to April 2026. The full rules are in [Instructions.pdf](Instructions.pdf).</sub>
