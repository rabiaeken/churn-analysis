# Customer Churn Prediction & Customer Segmentation

This project explores customer behavior using the **IBM Telco Customer Churn** dataset.

The goal is not only to predict which customers are more likely to churn, but also to understand the patterns behind customer loss and identify meaningful customer segments.

The project combines **Exploratory Data Analysis (EDA)**, **Logistic Regression**, and **K-Means Clustering**.

---

## Project Objectives

The analysis focuses on three main questions:

- Which customer characteristics are associated with higher churn?
- Can customer churn be predicted using machine learning?
- Can customers be grouped into meaningful behavioral segments?

---

## Dataset

The project uses the **IBM Telco Customer Churn** dataset available on Kaggle.

The dataset includes information about:

- Customer demographics
- Subscription duration
- Contract type
- Internet and additional services
- Payment methods
- Monthly charges
- Total charges
- Customer churn status

**Dataset:**  
[IBM Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

After data cleaning, the analysis was conducted on **7,032 customers**.

---

## Data Preprocessing

Before modeling, several preprocessing steps were applied:

- Converted `TotalCharges` to numeric format
- Removed 11 records with missing `TotalCharges`
- Removed `customerID` from the model features
- Converted the target variable `Churn` into binary format:
  - `No = 0`
  - `Yes = 1`
- Applied **One-Hot Encoding** to categorical variables
- Split the data into **80% training and 20% test sets**
- Used stratification to preserve the churn distribution
- Standardized numerical variables using **StandardScaler**

---

## Exploratory Data Analysis

The exploratory analysis revealed several patterns associated with customer churn:

- Customers with shorter tenure showed higher churn.
- Month-to-month contracts had substantially higher churn rates than longer contracts.
- Fiber optic customers showed higher churn compared with other internet service groups.
- Customers using electronic check had higher churn rates than customers using other payment methods.
- Customers who churned generally had higher monthly charges.

These observations provided an initial understanding of customer behavior before moving to predictive modeling.

---

## Churn Prediction with Logistic Regression

A **Logistic Regression** model was trained to predict whether a customer would churn.

### Model Performance

| Metric | Result |
|---|---:|
| Accuracy | ~80% |
| ROC-AUC | ~0.84 |
| Churn Recall | 57% |
| Churn Precision | 65% |
| Churn F1-Score | 0.61 |

Although the model achieved approximately **80% accuracy**, accuracy alone was not sufficient because the target classes were imbalanced.

The model correctly identified a large portion of customers who stayed, but its recall for customers who actually churned was lower. For this reason, the decision threshold was also examined.

---

## Decision Threshold Analysis

The default classification threshold was **0.50**.

To identify a larger proportion of customers at risk of churn, the threshold was reduced to **0.40**.

After changing the threshold:

| Metric | Default Threshold | Threshold = 0.40 |
|---|---:|---:|
| Churn Recall | 57% | 68% |
| Churn Precision | 65% | 58% |
| Accuracy | ~80% | ~78% |

Lowering the threshold increased churn recall from **57% to 68%**, meaning that more customers who actually churned were successfully identified.

However, this also increased false positives and slightly reduced overall accuracy.

This illustrates an important business trade-off: when missing a customer who is likely to leave is more costly than incorrectly flagging a customer as high-risk, increasing recall may be more valuable than maximizing accuracy.

---

## Feature Relationships

Logistic Regression coefficients were examined to better understand the relationships learned by the model.

Some of the features that stood out included:

- `tenure`
- `Contract_Two year`
- `InternetService_Fiber optic`
- `Contract_One year`
- `TotalCharges`
- `PhoneService_Yes`
- `MonthlyCharges`
- `PaymentMethod_Electronic check`
- `StreamingTV_Yes`
- `OnlineSecurity_Yes`

Longer tenure and long-term contracts showed negative relationships with churn predictions, while fiber optic internet service showed a strong positive relationship in the fitted model.

> These coefficients represent relationships learned by the model and should not be interpreted as proof of causality.

---

## Customer Segmentation with K-Means

In addition to predicting churn, **K-Means Clustering** was used to explore different customer profiles.

The clustering analysis was based on:

- `tenure`
- `MonthlyCharges`
- `TotalCharges`

The variables were standardized before clustering, and the **Elbow Method** was used to examine an appropriate number of clusters.

The customers were divided into **4 segments**.

### Customer Segments

| Segment | Customer Profile |
|---|---|
| Cluster 0 | New customers with low spending |
| Cluster 1 | Long-term customers with high spending |
| Cluster 2 | Long-term customers with low spending |
| Cluster 3 | New customers with high spending |

---

## Churn by Customer Segment

After creating the customer segments, churn rates were compared across clusters.

| Customer Segment | Approx. Churn Rate |
|---|---:|
| New – High Spending | ~48% |
| New – Low Spending | ~25% |
| Long-Term – High Spending | ~15% |
| Long-Term – Low Spending | ~5% |

The **new and high-spending customer segment** had the highest churn rate at approximately **48%**.

In contrast, long-term customers with lower spending showed the lowest churn rate at approximately **5%**.

These results suggest that combining customer tenure and spending behavior can provide an additional perspective for identifying customer groups that may require greater attention.

---

## Key Findings

The analysis highlighted several important patterns:

- Customer churn was substantially higher among newer customers.
- Month-to-month contracts were associated with higher churn.
- Fiber optic customers showed a noticeably higher churn rate.
- Electronic check users showed higher churn compared with other payment methods.
- Adjusting the Logistic Regression decision threshold increased churn recall from **57% to 68%**.
- K-Means segmentation identified a **new and high-spending customer group with approximately 48% churn**.

Overall, churn prediction and customer segmentation provided two complementary perspectives: the prediction model estimated individual churn risk, while clustering helped reveal broader customer profiles.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Logistic Regression
- K-Means Clustering

---

## Medium Article

A detailed walkthrough of the data analysis, visualizations, modeling process, and customer segmentation is available in my Medium article:

**[Veriden Müşteri Davranışına: Churn Tahmini ve Müşteri Segmentasyonu](https://medium.com/@rabiaeken987/veriden-m%C3%BC%C5%9Fteri-davran%C4%B1%C5%9F%C4%B1na-churn-tahmini-ve-m%C3%BC%C5%9Fteri-segmentasyonu-690e24994066)**

---

## Conclusion

This project demonstrates an end-to-end customer analytics workflow:

**Data Cleaning → EDA → Feature Preparation → Churn Prediction → Model Evaluation → Customer Segmentation**

The results show that customer churn cannot be explained by a single variable. Customer tenure, contract type, service choices, payment methods, and spending behavior all provide useful information when analyzing customer loss.

Logistic Regression provided an interpretable baseline for predicting churn, while K-Means added a different perspective by revealing customer groups with distinct behavioral patterns.

Together, these approaches can support more targeted customer retention strategies and provide a foundation for further model development.
