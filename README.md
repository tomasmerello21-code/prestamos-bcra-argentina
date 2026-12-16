**English** · [Español](README.es.md)

# Personal loans in Argentina: cost and requirements by lender and client type

*Exploratory data analysis of personal-loan offers published by Argentina's Central Bank (BCRA).*
*Proyecto final de Introducción a la Ciencia de Datos (Universidad del Gran Rosario, 2026), aprobado.*

## Question

How do the cost (TEA and CFT) and the requirements of personal loans change depending on the lender and the type of client?

This is a **descriptive** question: the goal is to show how the offers differ, not to prove causes.

## Data

- **Source:** BCRA, personal-loan offers dataset (`prestamos_crudo.csv`, 2,351 rows).
- **Key columns:**
  - **TEA:** annual effective interest rate.
  - **CFT:** total financial cost, which is interest plus fees and taxes.
  - **Beneficiario:** the client type.
  - **Conditions:** maximum term, maximum amount, minimum income and maximum age.

## Data cleaning (2,351 → 1,881 rows)

| Step | Rows removed |
|---|---|
| Duplicates | 98 |
| Not in Argentine pesos | 20 |
| Not from 2026 | 309 |
| Missing key fields | 2 |
| TEA or CFT equal to 0 | 17 |
| CFT lower than TEA (inconsistent) | 24 |

- Dropped the column "Más información", which was mostly empty.
- Added the column `TEA_extrema`, which flags outliers using the IQR rule (limit Q3 + 1.5·IQR = 785%). It flags 181 offers. They were kept and marked, not deleted.

Result: `prestamos_limpio.csv`.

## Main findings

- **Rates are high and skewed.** The median TEA is 183.9% and the median CFT is 227.6%. A few lenders reach extreme values, with a maximum of 7,761%. Because of this skew, the **median** is used instead of the mean.
- **The client type matters.** The median TEA for each client type:

  | Client type | Median TEA |
  |---|---|
  | Clients paid their salary through the bank | 106.5% |
  | Clients who already have an account | 125.2% |
  | Monotributistas (self-employed) | 151.8% |
  | Private-sector employees | 221.7% |
  | Offers open to everyone | 307.8% |

- **Longer terms and larger amounts come with lower rates.** The Spearman correlation with TEA is −0.52 for both term and amount.
- **TEA and CFT move together.** Their Spearman correlation is 0.97.

Charts (histogram, boxplot by client type, bars by term) are in the notebook and in `diapositivas.pdf`.

## Interactive tool

`comparador.html` is a loan comparator built with the cleaned data. **[Try it online](https://tomasmerello21-code.github.io/prestamos-bcra-argentina/comparador.html).** You enter the amount, term, age and job type, and it shows the cheapest offer per lender, the monthly payment (French amortization system) and where that offer sits in the market.

## Limitations

- The data shows **maximum** rates published by each lender, not what a specific person would actually get.
- Some offers (mutuals, cooperatives) probably require membership, which the dataset does not specify.
- 13 offers have a TEA below 15%, which likely means a monthly rate loaded by mistake. The comparator excludes them.

## Tools

Python (pandas, matplotlib, seaborn) in Google Colab, plus HTML and JavaScript for the comparator.

## Files

| File | What it is |
|---|---|
| `analisis.ipynb` | Full notebook: cleaning, EDA and charts |
| `prestamos_crudo.csv` | Raw dataset |
| `prestamos_limpio.csv` | Cleaned dataset |
| `comparador.html` | Interactive loan comparator |
| `diapositivas.pdf` | Presentation slides (in Spanish) |

---
Author: Tomás Merello · Data Science student, UGR
