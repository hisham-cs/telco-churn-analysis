<div align="center">

# 📉 Telco Customer Churn Analysis

**Which customers are about to churn, and why?**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

7,043 customers, a three-page Power BI dashboard, and a logistic regression model at 0.849 AUC.

[Findings](#findings) · [Dashboard](#dashboard) · [Model](#model) · [Data](#data) · [Setup](#setup)

---

</div>

End-to-end churn analysis on IBM's Telco Customer Churn dataset (7,043 customers, one row per customer, a point-in-time snapshot with no time dimension). Data was merged and cleaned in Excel and Power Query, explored in a three-page Power BI dashboard, and modeled in Python with a logistic regression classifier. The dashboard traces the 26.5% churn rate to contract type, fiber internet, electronic check payment, low tenure, and missing tech support, and shows where the resulting lost value concentrates and which segments to act on first. The model (0.849 AUC-ROC, 78% recall on churners) confirms those same drivers from the coefficients alone and surfaces one the manual analysis missed: customers with dependents churn at less than a fifth the rate of those without. Leakage was tested rather than assumed — CLTV was trained with and without and dropped on the evidence, not a guess — and the dashboard and the model arrived at the same drivers by independent routes.

<a id="findings"></a>

## 📊 Key findings

| Finding | Number |
|---|---|
| Scale of the problem | 26.5% churn — 1,869 customers, $139K monthly revenue lost, $7.8M lifetime value lost |
| Contract term is the strongest lever | 42.7% month-to-month vs 11.3% one-year vs 2.8% two-year |
| Fiber and electronic check are real effects | Fiber 41.9%; electronic check 53.7% within month-to-month vs 31–34% for other methods |
| Risk is front-loaded | 47.4% in months 0–12, falling to 6.6% at 60+ months |
| Tech support is the widest single gap measured | 41.6% without vs 15.2% with |
| Services help, but not in a straight line | 7.0% at seven services vs 20.9% at one; rises to 33.8% at three before falling |
| Most of the addressable loss sits in two segments | Month-to-month fiber ($4.73M) and electronic check payers ($4.42M) carry the most lost value; 88.9% of lost value is addressable |

Fiber and electronic check hold up inside every contract tier, so neither effect is just a side effect of contract mix. And services only pay off at the high end of the range — churn rising to 33.8% at three services before falling back means "add more services" isn't a simple, on-its-own retention lever.

<a id="dashboard"></a>

## 📈 Dashboard

Three-page Power BI dashboard built on the cleaned dataset, with cross-filtering by contract, internet service, and tenure bucket.

| Page | Question it answers | Key result |
|---|---|---|
| 1 — Overview | How big is the problem, and where does it concentrate? | 26.5% churn, concentrated in month-to-month, fiber, and early tenure |
| 2 — What drives churn | Which of these drivers hold up once you control for the others? | Fiber and electronic check are real effects, not confounds |
| 3 — Where to act first | Which segments carry the most addressable loss? | Month-to-month fiber and electronic check payers carry the most; 88.9% of lost value is addressable |

### Page 1 — Overview

![Customer churn overview](images/page1_overview.png)

Headline numbers and the first cut of drivers: churn rate, customers and value lost, and churn broken out by contract, internet service, and tenure. This page answers "how big is the problem and where does it concentrate" before any deeper slicing.

### Page 2 — What drives churn

![What drives churn](images/page2_drivers.png)

Cross-tabs contract against internet service and against payment method to check whether the page-1 effects are real or just confounded with each other, plus a look at whether bundling services or having tech support changes the picture. It answers "which of these drivers hold up once you control for the others" — fiber and electronic check both hold up, tech support has the widest single gap on the page, and the services-bundling relationship turns out to be non-linear — churn rises to 33.8% at three services before falling to 7.0% at seven, so services help at the top end but "add more services" isn't a straight-line lever.

### Page 3 — Where to act first

![Where to act first](images/page3_reasons.png)

Breaks the lost value down by contract term and internet service, by payment method, and checks whether the churn score actually separates churners from non-churners across risk buckets. It answers "which segments carry the most addressable loss," and points to month-to-month fiber customers and electronic check payers as the two biggest blocks — of which 88.9% is classified as addressable. The page closes with three concrete actions: move month-to-month fiber customers onto term contracts, bundle tech support into fiber plans, and target electronic check users first.

<a id="model"></a>

## 🤖 Machine learning

A logistic regression pipeline (`ColumnTransformer` with standard scaling on numeric features and one-hot encoding on categoricals, feeding a `LogisticRegression` with `class_weight='balanced'`) trained on an 80/20 stratified split. Logistic regression was chosen over tree-based models because the dataset is small (7,043 rows) and the relationships are mostly linear — a simpler model generalizes better at this size, and its coefficients can be read directly as drivers without needing a separate interpretability layer like SHAP. `class_weight='balanced'` was set to counter the 73.5/26.5 class imbalance; this trades some raw accuracy for recall on churners, which is the outcome that matters for a retention use case. Accuracy itself isn't the headline metric for the same reason — predicting "no churn" for every customer would already score 73.5%.

| Metric | Value |
|---|---|
| AUC-ROC | 0.849 |
| AUC-PR | 0.646 |
| Recall (churners) | 78% (291 of 374 caught) |
| Precision (churners) | 51% |

![ROC curve](images/roc_curve.png)

![Confusion matrix](images/confusion_matrix.png)

The model catches 291 of the 374 churners in the test set, at the cost of 277 false alarms and 83 missed churners. At an average lifetime value of $4,200, those 83 misses represent roughly $349K in unflagged risk, against roughly $55K spent on the 277 false alarms at $200 per retention offer. That asymmetry — missed churners costing about six times more than false alarms — is the argument for tuning the decision threshold below the default 0.5 rather than accepting it as given.

The coefficients agree with the dashboard on every major driver — contract length, fiber internet, electronic check, and tenure all come out among the strongest terms. They also surface one factor the manual dashboard analysis missed entirely: Dependents is the single strongest protective factor in the model, with dependents present cutting churn to 6.5% against 32.6% for customers without.

![Top coefficients](images/coefficients.png)

<a id="data"></a>

## 🧹 Data preparation

The customer, service, and status data were merged in Power Query into a single table keyed on CustomerID, which also handled cleaning up inconsistent Payment Method values. The dashboard reads that merged table directly; the CSV used for the model (`telco.csv`) was exported separately from Excel rather than from Power Query. Three columns were removed as target leakage:

| Column | Why it was dropped |
|---|---|
| Churn Score | Computed after the outcome was already known — no churner scored below 60 and no retained customer scored above 80 — so keeping it would hand the model the answer rather than let it find one |
| Churn Reason | Only populated for customers who already churned |
| Churn Label | A duplicate of the numeric target (Churn Value) |

Geographic columns (Country, State, City, Zip, Latitude, Longitude) were dropped as well — every customer in the dataset is in California, and a bubble map of the churned customers showed no spatial pattern worth keeping. CLTV was tested both in and out of the model; the AUC difference was 0.0001, so it was dropped as it added complexity without adding signal.

Calculated columns were built with DAX inside the Power BI model rather than in Power Query: a **tenure bucket** (0–12, 13–24, 25–36, 37–48, 49–60, 60+ months) used across all three pages, a **services count** per customer used to test the bundling effect on page 2, an **addressable / not addressable** flag on churn reason plus a lost-value rollup used on page 3, and **Reason Short** — a `SWITCH` that maps the twenty raw churn reason strings down to short labels (`"Competitor offered higher download speeds"` becomes `"Download speeds"`), used to keep churn-reason labels readable in the dashboard.

## 📁 Repository structure

```
.
├── churn_model.ipynb      # data cleaning, preprocessing, model training, and evaluation
├── Churn BI.pbix          # Power BI dashboard, three pages
├── telco.csv              # raw IBM Telco Customer Churn dataset (7,043 rows, 31 columns)
├── churn_model.pkl        # fitted pipeline, saved with joblib for reuse without retraining
├── requirements.txt       # Python dependencies
└── images/
    ├── page1_overview.png     # dashboard page 1 screenshot
    ├── page2_drivers.png      # dashboard page 2 screenshot
    ├── page3_reasons.png      # dashboard page 3 screenshot
    ├── coefficients.png       # model coefficient plot
    ├── confusion_matrix.png   # model confusion matrix
    └── roc_curve.png          # model ROC curve
```

<a id="setup"></a>

## ⚙️ How to run

```
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

pip install -r requirements.txt

jupyter notebook churn_model.ipynb
```

The dashboard opens in Power BI Desktop — `Churn BI.pbix` is included in this repository.

## ⚠️ Limitations

The dataset is a single point-in-time snapshot with no time dimension, so the model can say whether a customer is at risk but not when they're likely to leave. Total Charges and Tenure Months are correlated at 0.83, which means their individual coefficients in the model shouldn't be read in isolation — it's the pair, not either one alone, that's meaningful. The model was trained and validated on one cohort only; it should be checked against a later cohort before being trusted for ongoing scoring, since pricing and customer behavior both drift over time. At 51% precision, roughly half of the customers the model flags as at-risk will not actually churn, which is an acceptable tradeoff for a retention-outreach use case but not for anything where false positives are costly. And the churn reason field itself, tested directly on page 3, turned out to be an unreliable signal — self-reported reasons don't separate customers on value or tenure, so any downstream use of that field should treat it as customer sentiment, not diagnosis.

## 🛠️ Tech stack

Python (pandas, numpy, scikit-learn, matplotlib, seaborn, joblib), Jupyter, Power BI, Excel / Power Query.
