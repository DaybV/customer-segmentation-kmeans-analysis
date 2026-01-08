# Customer Segmentation Analysis using K-Means Clustering

This project applies unsupervised machine learning techniques to group retail customers into distinct segments based on their demographics and spending patterns. The goal is to provide actionable business insights for targeted marketing strategies.

## 📊 Business Overview
Using the "Mall Customer Segmentation Dataset", I developed a clustering model that identifies 6 specific customer personas. This allows for a move from "mass marketing" to "personalized engagement," optimizing the return on investment (ROI) for marketing campaigns.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib
* **Model:** K-Means Clustering with Elbow Method for optimal 'K' selection.
* **Deployment Ready:** Clean preprocessing pipelines using `ColumnTransformer` ,`StandardScaler` and `OrdinalScaler` .

## 📈 Key Insights & Strategic Recommendations

| Age Group | Dominant Gender | Cluster ID | Strategic Recommendation |
| :--- | :--- | :--- | :--- |
| **18-30 yrs** | Female (56.9%) | **4 & 5** | **High Spend Propensity**: Focus on trend-based social media marketing and "Buy Now, Pay Later" options. | 
| **31-45 yrs** | Female (61.1%) | **1** | **Premium Segment**: High income/High spend. Implement VIP loyalty programs and exclusive access. |
| **45-50 yrs** | Female (61.9%) | **2** | **Budget Conscious**: Low income/Low spend. Ideal for inventory clearance and deep discount promotions. |
| **46-60 yrs** | Female (57.1%) | **3** | **Market Opportunity**: High income males (58.8% of cluster) who spend little. Focus on quality-driven campaigns. |
| **60+ yrs** | Male (64.7%) | **0** | **Stable Seniors**: Moderate income/spend. Focus on personalized customer service and brand trust. |



## 📝 Conclusion
The model successfully identifies that income alone does not dictate spending habits. By leveraging the **K=6** clusters, a business can specifically target the "Opportunity" segment (high earners with low spending) or double down on the "Premium" segment to maximize Customer Lifetime Value (LTV).

## 👩‍💻 Author

**Dayana B.**  
Industrial Engineer specialized in Data Science & AI  
Visual Analytics | BI | Python | Machine Learning |
[LinkedIn](https://www.linkedin.com/in/dayanabedoyavalestt)

---
