# Midnight Cart | Order cancellations and coupon profitability

**Second place · DSAI Challenge · IIT Roorkee campus immersion · October 2026**

Our team analyzed **2,700 orders** from one campus store to answer two questions. When should the store shift riders to prevent cancellations? Which discounts leave too little margin to cover delivery?

We recommended testing extra coverage on exam nights and revising two coupon rules. Late-night cancellations rose from **23.19% in normal weeks to 58.33% in exam weeks**. Applying the proposed coupon rules to past purchases would have increased estimated basket margin by **₹12,283.68 (15.7%)** if customers had bought the same items in the same quantities.

## Where orders fell through

| Metric | Normal weeks | Exam weeks |
|---|---:|---:|
| Orders per observed late night | 3.51 | 8.57 |
| Late-night cancellation rate | 23.19% | 58.33% |

Late night covers 11 PM through 12:59 AM. We grouped orders after midnight with the preceding evening. Demand more than doubled while reported rider availability stayed near four. The cancellation rate increased by **35.14 percentage points**.

Orders with estimated delivery times above 20 minutes had a **63.25% cancellation rate**. About 94% of those orders occurred late at night. The two groups overlap, so we counted the potential benefit of faster service only once.

**Proposed pilot — shift existing riders to exam nights.** The 70 cancelled orders across 14 exam nights represented ₹3,192.05 in potential basket margin. Recovering 30% would mean 21 additional deliveries and about ₹958 in margin before extra costs. That leaves roughly **₹68 per night** to cover additional costs. Track cancellations, delivery times and any decline in service during the hours riders leave.

## What discounts cost

We estimated basket margin before delivery and operating costs, assuming the store funded each discount.

```text
Margin after discount = basket value × (gross margin percentage / 100) − discount
```

For example, a ₹200 basket at a 15% gross margin earns ₹30 before discounts. A ₹50 coupon leaves **−₹20** before delivery costs. In the data, FIRST50 baskets averaged **−₹18.95** after discounts.

| Proposed coupon pilot | Evidence | Affected orders | Estimated margin gain |
|---|---|---:|---:|
| Remove coupons on snacks and instant food | These categories accounted for 51.5% of sales at roughly 10–12% gross margins. | 160 | ₹7,576.00 |
| Cap discounts on drinks, electronics, health and stationery at half the basket’s gross margin | The cap would reduce discounts from ₹7,919.00 to ₹3,211.32. | 148 | ₹4,707.68 |
| **Combined** | **The two policies cover separate categories.** | **308** | **₹12,283.68** |

Under this scenario, total basket margin rises from **₹78,182.60 to ₹90,466.28**. Customers could order less often or change their baskets if offers shrink. Test each policy against existing offers and compare total margin, order volume and repeat purchases before expanding it. The rider pilot is excluded from the 15.7% estimate.

## Predicting cancellations

We used information available at checkout to flag orders for staff review. We excluded ratings and refunds because they become available after the order outcome.

Using 2,160 training orders and five-fold cross-validation, logistic regression achieved a mean F1 of **0.409**, just ahead of random forest (0.404) and XGBoost (0.288). We selected a score threshold of **0.75** using training-fold F0.5, which gives precision more weight than recall to limit false alarms.

| Held-out test set · 540 orders | Result |
|---|---:|
| Orders flagged for review | 59 |
| Actual cancellations among flagged orders | 29 |
| False alarms | 30 |
| Cancellations missed | 50 |

The model flagged about **11% of orders** and caught just over a third of cancellations. Predicting delivery for every order would score 85.4% accuracy, slightly above the model’s 85.2%, while missing every cancellation. The practical question is whether staff can help enough flagged customers to justify the review time.

### Model Performance

Logistic Regression was selected after comparing three models using stratified 5-fold cross-validation.

| Metric | Result |
|---|---:|
| ROC-AUC | 0.7376 |
| Mean CV F1-score | 0.409 |
| Classification threshold | 0.75 |
| Precision | 49.2% |
| Recall | 36.7% |
| F1-score | 0.420 |
| F0.5-score | 0.460 |
| False positive reduction | 77.3% |

Threshold optimization prioritized precision to reduce unnecessary operational alerts, at the expense of recall.

Earlier test-set inspection limits evaluation independence. Further validation on fresh data is required before operational deployment.
## Data and methods

- **Scope** — One store, 1 July–29 September 2026. Each row represents one order.
- **Cleaning** — Removed 84 exact duplicates from 2,784 rows, parsed two date formats and standardized 25 location spellings into six zones.
- **Cancellation analysis** — Retained all 2,700 unique orders, including 394 cancellations (14.59%) and 2,306 deliveries.
- **Margin analysis** — Used 2,291 delivered orders with positive basket values. Flagged 15 zero-value baskets and 16 zero-rider records without inventing replacements.
- **Tools** — Python, Pandas, SQL, Google Colab and PowerPoint.

The results describe one store over three months. The data cannot establish whether staffing caused the exam-week increase. All proposed gains are scenario estimates pending a live pilot.

## Run the analysis

1. Open [Midnight_cart_solution.ipynb](Midnight_cart_solution.ipynb) in Google Colab and upload [midnight_cart_orders.csv](midnight_cart_orders.csv) to the runtime working directory.
2. Upload [requirements.txt](requirements.txt) to the same directory and run `%pip install -r requirements.txt` in a new first cell. Colab supplies the download helper. Python includes SQLite.
3. Run the notebook from top to bottom. It writes [midnight_orders_cleaned.csv](midnight_orders_cleaned.csv), triggers a browser download and runs SQL comparisons and model evaluation. Allow the download if prompted.
4. Check for 2,700 unique orders and 59 review flags at the selected threshold. See the [team presentation](Midnight_Cart_Final_Presentation.pptx) for the business recommendations.

---

**Team project** · [Sarthak Gupta](https://github.com/sarthakgupta1903-ux) · [LinkedIn](https://www.linkedin.com/in/sarthakgupta2003)

