# 👥 Task 3: Customer Segmentation using RFM Analysis

This project was completed during my internship at **Elevvo Pathways**. It focuses on segmenting customers based on their purchasing behavior using the **RFM (Recency, Frequency, Monetary)** framework applied to the UCI Machine Learning Repository's Online Retail dataset.

---

## 🎯 Project Objective
The goal was to categorize customers into distinct groups to help businesses identify their most loyal customers, big spenders, and those at risk of churning. This allows for data-driven, targeted marketing strategies.

## 🛠️ The Tech Stack
* **Language:** Python
* **Libraries:** * `Pandas`: For data cleaning and calculating RFM metrics.
    * `Matplotlib` & `Seaborn`: For visualizing segment distributions and heatmaps.
    * `Datetime`: For handling time-series transactional data.

---

## 🔍 The RFM Framework
I calculated three key metrics for every customer:
1. **Recency ($R$):** Days since the last purchase (Lower is better).
2. **Frequency ($F$):** Total number of purchases (Higher is better).
3. **Monetary ($M$):** Total money spent (Higher is better).

### Key Insights & Segmentation
Based on the scores, I segmented the database into groups such as:
* **Champions:** Recent, frequent, and high-spending customers.
* **Loyal Customers:** Buy regularly and respond well to promotions.
* **At-Risk:** Haven't purchased in a long time; need re-engagement.
* **New Customers:** High recency but low frequency.

---

## 📈 Key Visualizations
* **RFM Distributions:** Histograms showing the spread of Recency, Frequency, and Monetary values.
* **Segment Bar Charts:** Comparing the size of different customer segments.
* **Treemaps/Heatmaps:** Visualizing the relationship between RFM scores to identify high-value clusters.

---

## 🚀 How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn
