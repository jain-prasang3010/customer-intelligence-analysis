# 🎯 Customer Intelligence & Retention System

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Scikit-Learn](https://img.shields.io/badge/Model-Random%20Forest-orange.svg)](https://scikit-learn.org/)
[![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-yellow.svg)](https://powerbi.microsoft.com/)

## 📌 1. Overview & Business Objective
This project implements a robust **Customer Intelligence & Retention System** designed to identify high-value customer segments and predict churn risk. By combining **RFM (Recency, Frequency, Monetary) Analysis** with **Machine Learning (K-Means & Random Forest)**, we provide actionable insights to maximize customer lifetime value.

> [!IMPORTANT]
> **Goal**: Achieve a data-driven understanding of customer behavior to reduce the current **46.40% Churn Rate** through targeted retention strategies.

---

## 📊 2. Strategic Dashboard (Power BI)
Our executive dashboard provides a real-time pulse of the business, translating complex ML outputs into strategic KPIs.

![Customer Intelligence Dashboard](images/dashboard.png)

### 🗝️ Key Performance Indicators (KPIs)
- **Churn Rate (46.40%)**: A critical metric signaling the need for immediate re-engagement campaigns.
- **Total Revenue (₹ 737.33K)**: Aggregated across 1,000 unique customers.
- **Avg Revenue per Customer (737.33)**: Benchmarking the baseline value of our user base.

### 📈 Visual Insights
- **Revenue Contribution**: Identifies which segments are the primary "Top Line" drivers.
- **Customer behavior (Recency vs Monetary)**: A quadrant-style view showing how 'At Risk' customers differ from 'Champions' in their spending patterns.
- **Churn Distribution**: Highlights that the 'Lost' segment contains 100% of churned users, while 'Champions' maintain the highest retention.

---

## 🛠️ 3. Technical Blueprint & ML Pipeline
### 🔄 RFM Analytical Engine
We process raw transaction data into three core dimensions:
1. **Recency**: Days since last purchase.
2. **Frequency**: Number of transactions.
3. **Monetary**: Total spend per customer.

### 🤖 Clustering & Prediction
- **K-Means Clustering**: segmenting customers into 4 distinct groups (Champions, At Risk, Regular, Lost).
- **Elbow Method**: Used to determine the optimal 'k' for cluster stability.
![Elbow Method](images/elbow_method.png)

- **Random Forest Classifier**: Predicting future churn with high accuracy.
- **Feature Importance**: Analyzes which behavior (e.g., Recency) most strongly indicates a customer might leave.
![Feature Importance](images/feature_importance.png)

---

## 📊 4. Results & Segment Breakdown
| Segment | Profile | Strategy |
| :--- | :--- | :--- |
| **Champions** | High Spend, High Frequency, Recent | Reward & Upsell |
| **At Risk** | Valuable but haven't purchased recently | Immediate Retention Offers |
| **Regular** | Moderate activity and spend | Nurture & Migration |
| **Lost** | Long-term inactive | Low-cost Win-back or Sunset |

![Customer Segments](images/customer_segments.png)

---

## 🏗️ 5. Tech Stack
| Component | Technology |
| :--- | :--- |
| **Data Orchestration** | Python (Pandas, NumPy) |
| **Machine Learning** | Scikit-learn |
| **Visualization (Dev)** | Matplotlib, Seaborn |
| **Business BI** | Microsoft Power BI |

---

## 📁 6. Project Structure
- `notebook/customer_intelligence_analysis.ipynb`: The core data science pipeline.
- `images/`: High-resolution assets for documentation.
- `online_retail_data.csv`: Source dataset.
- `customer_intelligence.csv`: Exported RFM metrics and segment labels.
- `Power BI Dashboard.pbix`: Interactive executive reporting.
- `extract_plots.py`: Automated visual update script.
- `requirements.txt`: Package dependency list.
- `.gitignore`: Repository optimization.

---

## 👤 7. Contact
**Prasang Jain**  
📧 [mejainprasang43@gmail.com](mailto:mejainprasang43@gmail.com)

---
*Developed as part of the Customer Intelligence & Retention Professional Portfolio.*
