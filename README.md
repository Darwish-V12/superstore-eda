<p align="center">
  <img src="banner.png" alt="Superstore EDA" width="100%">
</p>

<h1 align="center">Superstore EDA</h1>

<p align="center">
  <a href="#-the-business-questions"><img alt="7 business questions" src="https://img.shields.io/badge/business_questions-7-blue"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-models-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="matplotlib" src="https://img.shields.io/badge/matplotlib-charts-11557c?logo=plotly&logoColor=white">
  <img alt="seaborn" src="https://img.shields.io/badge/seaborn-visuals-4C72B0">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-green"></a>
</p>

<p align="center">
  A question-driven exploratory analysis of a US retail store (2014–2017): which products, categories and regions make money, which ones lose money, and what discounts are really doing to profit — finished with two small scikit-learn models that put the findings to the test.
</p>

---

## 📌 Overview

The Superstore dataset records every product line of a US retail store between **2014 and 2017** — 9,994 orders across 21 columns, with **zero missing values and zero duplicated rows**. The analysis is organized around **seven business questions** a store manager would actually ask, each answered with a chart, a number, and a plain-English insight. It then goes one step further: instead of stopping at "discounts hurt profit", the notebooks train two simple models that learn the same pattern from the data and can flag loss-making orders **before** they happen.

**What you'll find inside:**

- 📊 **7 answered business questions** — top products, sales trends, category/region performance, discount impact, margins, and demand.
- 🔍 **A bonus deep-dive** — sub-category profitability, correlation structure, segments and shipping modes.
- 🤖 **Two bonus models** — a decision tree that predicts loss-making orders (~95% accuracy) and a linear regression that quantifies the break-even discount.

## 🗂 The two notebooks

| Notebook | What it covers |
|---|---|
| **`superstore_eda_with_model.ipynb`** | The complete analysis: data understanding → cleaning & feature engineering → Q1–Q7 → deep-dive bonus → **decision tree classifier** that flags loss-making order lines (~95% test accuracy). |
| **`EDA_Darwish.ipynb`** | The same question-driven EDA with a **linear regression bonus**: profit margin vs. discount, R² = 0.749, and a measurable break-even point at ~22% discount. |

## 📀 Dataset

| | |
|---|---|
| **Source** | `Sample - Superstore.csv` (included in this repo) |
| **Rows × Columns** | 9,994 × 21 |
| **Period** | Orders from 2014 to 2017 |
| **One row is** | one product line inside one order |
| **Missing / duplicates** | 0 / 0 — the data is clean, nothing needed to be removed or filled |

## ❓ The business questions

| # | Question | Headline answer |
|---|---|---|
| Q1 | What are the top selling products? | The **Canon imageCLASS 2200 Copier** leads sales (~\$61.6K), more than double the runner-up |
| Q2 | What is the sales trend over time? | Sales grow every year since 2015 (+29% in 2016, +20% in 2017) and peak in **November & December** |
| Q3 | Which category earns the most? | **Technology**: ~\$836K sales, ~\$145K profit — while Furniture sells ~\$742K but earns only ~\$18K |
| Q4 | Which region sells the most? | **West** (~\$725K sales, ~\$108K profit); California and New York are the top states |
| Q5 | Do discounts increase sales? | **No** — every discount level above 20% *loses money* and doesn't lift sales |
| Q6 | Which category has the best margin? | Technology **17.4%** and Office Supplies **17.0%**, vs. Furniture only **2.5%** |
| Q7 | Which sub-category has the highest demand? | **Binders** (5,974 units) and **Paper** (5,178 units) — cheap items move units, expensive items make profit |

## 🔑 Key findings

### 1. Sales grow every year — and the year ends with a bang 📈

Sales dipped slightly in 2015 (−3%), then jumped +29% in 2016 and +20% in 2017, reaching ~\$733K. The best single month in the whole dataset is **November 2017 (~\$118K)**. September, November and December are consistently the strongest months; January and February the weakest.

<p align="center">
  <img src="images/sales_trend_yearly.png" width="430" alt="Yearly sales">
  &nbsp;
  <img src="images/monthly_sales.png" width="430" alt="Monthly sales">
</p>
<p align="center">
  <img src="images/seasonality.png" width="430" alt="Seasonality">
</p>

### 2. High sales ≠ high profit 💸

Technology is the clear winner (~\$145K profit on ~\$836K sales). **Furniture is the trap**: second in sales (~\$742K) but only ~\$18K in profit. The margin view makes it obvious — Furniture keeps just **2.5 cents per dollar of sales**, versus ~17 cents for the other two categories.

<p align="center">
  <img src="images/category_sales_profit.png" width="430" alt="Category sales vs profit">
  &nbsp;
  <img src="images/margin_by_category.png" width="430" alt="Margin by category">
</p>

### 3. Discounts above 20% destroy profit — and don't buy sales 🏷️

Orders with no discount or up to 20% are still profitable. **Every discount tier above 20% loses money on average** — together those rows lost ~\$135K, and 97% of them are losses. The correlation between discount and sales is essentially zero, while discount vs. profit is **−0.22**: high discounts hurt profit without helping sales.

<p align="center">
  <img src="images/discount_impact.png" width="600" alt="Impact of discount level">
</p>
<p align="center">
  <img src="images/correlation.png" width="430" alt="Correlation matrix: discount vs profit">
</p>

### 4. Only three sub-categories lose money — and Tables is the biggest problem 🪑

**Tables (~−\$17.7K), Bookcases (~−\$3.5K) and Supplies (~−\$1.2K)** are the money losers; Tables carries an average discount of ~26%, which explains a lot. On the other side, **Copiers make ~\$55.6K profit from only 234 units** — the store's quiet champion.

<p align="center">
  <img src="images/profit_subcategory.png" width="600" alt="Profit by sub-category">
</p>

### 5. Demand and profit come from opposite ends of the catalog 📦

Binders and Paper dominate unit demand (5,974 and 5,178 units), while Copiers and Machines sell the fewest units. Cheap items move volume; expensive items (Copiers, Phones) bring the profit. Looking at the very top of the catalog, the best seller is the **Canon imageCLASS 2200 Copier (~\$61.6K)** — more than double the runner-up.

<p align="center">
  <img src="images/top_products.png" width="620" alt="Top products by sales value and by units sold">
</p>
<p align="center">
  <img src="images/demand_subcategory.png" width="600" alt="Demand by sub-category">
</p>

### 6. The West leads, and California + New York carry the map 🗺️

The West region has the highest sales (~\$725K) and profit (~\$108K). Central outsells South but earns *less* profit (~\$40K vs ~\$47K) — a discounting problem hiding in plain sight.

<p align="center">
  <img src="images/region_sales_profit.png" width="430" alt="Region sales vs profit">
  &nbsp;
  <img src="images/top_states.png" width="430" alt="Top states">
</p>

## 🤖 Bonus models: putting the findings to the test

### A. Can a model flag loss-making orders in advance?

A shallow **DecisionTreeClassifier** (depth 4) trained on pre-sale information (`Sales`, `Quantity`, `Discount`, `Category`, `Sub-Category`) predicts whether an order line will lose money:

| Metric | Value |
|---|---|
| Baseline to beat ("always no loss") | 81.3% |
| **Test accuracy** | **~95%** |
| Recall — losses caught | ~79% |
| Precision — when it cries "loss" | ~93% |

<p align="center">
  <img src="images/confusion_matrix.png" width="380" alt="Confusion matrix">
  &nbsp;
  <img src="images/feature_importance.png" width="420" alt="Feature importance">
</p>

**Discount is ~93% of the model's importance** and the very first split happens at discount ≈ 0.25 — the model independently rediscovered the EDA conclusion. A tree using *only* Discount still reaches ~94%, and the learned rules are readable directly from the tree:

<p align="center">
  <img src="images/decision_tree.png" width="650" alt="Decision tree rules">
</p>

### B. How exactly does discount eat the margin?

A one-feature **Linear Regression** (from `EDA_Darwish.ipynb`) quantifies it: `Margin ≈ 0.425 − 1.944 × Discount`, with **R² = 0.749** — discount alone explains ~75% of margin variation. Every extra 10 points of discount costs ~19 points of margin, and **margin hits zero at ~22% discount** — matching the EDA perfectly.

<p align="center">
  <img src="images/regression_fit.png" width="520" alt="Discount vs profit margin regression">
</p>

## 💡 Recommendations

1. **Cap discounts at 20%** — everything beyond it is a guaranteed money-loser on average.
2. **Review Tables pricing and discounting** — it's the single biggest loss-maker and drags the whole Furniture category down.
3. **Stock up for September–December** — especially November, the strongest month two years running.

## 🚀 Getting started

```bash
git clone https://github.com/<your-username>/superstore-eda.git
cd superstore-eda
pip install -r requirements.txt
jupyter notebook superstore_eda_with_model.ipynb
```

Both notebooks read `Sample - Superstore.csv` from the repo root, so they run out of the box — no path edits needed.

## 🧰 Tech stack

`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn` · `Jupyter`

## ✍️ Author

**Mustafa Darwish** — data analysis & modeling.

## 📄 License

Released under the [MIT License](LICENSE).
