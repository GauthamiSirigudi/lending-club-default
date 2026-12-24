# Predicting loan default with Lending Club data

A Python project that predicts which personal loans will default, using only information known when the loan was issued, and measures what those predictions are worth to a lender.

## Overview

I trained two models on loans from 2012-2013, chose a model and an approval cutoff on 2014 loans, and tested once on 283,026 loans from 2015.

- The best model, gradient boosting, reached a ROC AUC of 0.684 on the 2015 loans. Lending Club's own interest rate, used alone, reached 0.678.
- With the cutoff chosen on 2014 loans, the model approved 83.6% of 2015 loans. The default rate among approved loans was 12.1%, against 14.9% when every loan is approved.
- Approving the same number of loans by lowest interest rate earned $213.1M. The model's choices earned $221.1M.
- Approving every loan earned the most in total, $237.4M, but a lower return per dollar lent (6.55% against 7.14%).

## Data

The data is the [Lending Club accepted loans file](https://www.kaggle.com/datasets/wordsforthewise/lending-club) from Kaggle, covering 2007 to 2018. It is too large for this repository.

I kept 36-month loans issued from 2012 to 2015. All of them had reached the end of their term by the end of 2018, so almost every outcome is known. I dropped 147 loans that were still open or late, which left 589,488 loans with a 14.0% default rate. A loan counts as a default if it was charged off.

![Default rate by loan grade](figures/01_default_rate_by_grade.png)

## Avoiding data leakage

- The raw file has columns recorded after the loan was issued, such as total payments received. The models never see them. I use payments only to calculate profit.
- The split is by time, because a lender has to predict future loans from past ones.
- Missing values, scaling and category encoding are learned from the training loans only.
- I chose the model and the cutoff on 2014 loans. The 2015 loans were used once, at the end.

| Set | Issue year | Loans | Default rate |
|---|---|---|---|
| Training | 2012-2013 | 143892 | 12.7% |
| Validation | 2014 | 162570 | 13.7% |
| Test | 2015 | 283026 | 14.9% |

## Models

Both models use 21 features, including loan amount, interest rate, grade, income, debt-to-income ratio, FICO score and length of credit history. I compared them with a simple baseline: ranking loans by interest rate alone, since Lending Club already charges riskier borrowers more.

| Model | ROC AUC (2014) | PR AUC (2014) | ROC AUC (2015) | PR AUC (2015) |
|---|---|---|---|---|
| Interest rate only | 0.658 | 0.216 | 0.678 | 0.253 |
| Logistic regression | 0.673 | 0.234 | 0.682 | 0.260 |
| Gradient boosting | 0.676 | 0.238 | 0.684 | 0.262 |

Random guessing would give a ROC AUC of 0.5 and a PR AUC equal to the default rate (0.137 in 2014, 0.149 in 2015).

![ROC curves on 2014 loans](figures/02_roc_validation.png)

The gain over the interest rate is small. Most of what these features say about risk is already in Lending Club's pricing. Gradient boosting was also only slightly better than logistic regression.

## Choosing an approval cutoff

![Approval cutoffs on 2014 loans](figures/03_approval_cutoffs.png)

On 2014 loans, every cut in the approval rate lowered total profit, because even risky loans paid enough interest on average to cover their defaults. A lender with unlimited money should approve everyone.

I assumed a lender with limited money, who cares about the return on each dollar lent. I set the cutoff at the score that approved the safest 80% of 2014 loans. That raised the return from 9.00% to 9.34% and avoided 36.9% of defaults.

## Final results on 2015 loans

| Policy | Approved | Default rate | Defaults avoided | Good loans rejected | Profit | Return |
|---|---|---|---|---|---|---|
| Approve everyone | 100% | 14.89% | 0% | 0% | $237.43M | 6.55% |
| Lowest interest rates, same share | 83.63% | 12.35% | 30.63% | 13.88% | $213.05M | 6.98% |
| Gradient boosting cutoff | 83.63% | 12.12% | 31.89% | 13.66% | $221.06M | 7.14% |

Profit is total payments received minus the amount lent. Return is profit divided by the amount lent, over the whole life of the loan, not per year.

The cutoff was a fixed score from 2014, so it approved 83.6% of 2015 loans, not exactly 80%.

## Key takeaways

- A baseline matters. An AUC of 0.684 means little until it is compared with the 0.678 that the interest rate gives for free.
- A small gain in AUC can still be worth money. At the same approval share, the model's picks earned about $8.0M more than the interest rate's picks.
- The best cutoff depends on the lender's goal. Total profit and return per dollar pointed to different answers.

## Limitations

- The data covers only loans that Lending Club approved, so the results may not hold for applicants it rejected.
- The interest rate and grade come from Lending Club's own risk model. A lender without that information would get weaker results.
- Profit ignores servicing and collection fees, the timing of payments, and what the lender would do with money it did not lend.
- I did not tune the models beyond their initial settings.
- I did not check whether the model treats groups of borrowers fairly. A real lender would have to do that before using it.

## How to run

1. Clone this repository and open the folder in VS Code.
2. Install the packages: `pip install -r requirements.txt`
3. Download `accepted_2007_to_2018Q4.csv.gz` from the Kaggle page above and put it in a folder named `data`.
4. Open `loan_default.ipynb` and click Run All.

I used Python 3.13.9.

## Repository contents

```
loan_default.ipynb          full analysis
figures/                    charts saved by the notebook
requirements.txt            Python packages
.gitignore                  files Git should not track
```