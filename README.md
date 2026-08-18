# Customer Segmentation Analysis

**Python | Exploratory Data Analysis | RFM Analysis | K-Means Clustering**

---

## Project Overview

This project analyzes the **Online Retail** dataset to understand customer purchasing behaviour and identify meaningful customer segments using data analysis and unsupervised machine learning.

Customer purchasing behaviour was analyzed using three key RFM-style metrics:

- **Recency** – how recently a customer made a purchase
- **Frequency** – how often a customer made purchases
- **Monetary Value** – how much a customer spent

These metrics were used to group customers into distinct segments that can support targeted marketing, customer engagement, and sales strategies.

---

## Objective

The main objective of this project is to use data analysis and machine learning to identify customer groups based on purchasing behaviour.

The analysis includes:

- Data cleaning and quality assessment
- Exploratory data analysis
- Customer-level aggregation
- RFM feature creation
- Feature scaling
- K-Means clustering
- Customer segment interpretation
- Visualization and business insights

---

## Dataset

The project uses the **Online Retail** dataset.

The dataset contains retail transaction information including:

- Invoice number
- Stock code
- Product description
- Quantity
- Invoice date
- Unit price
- Customer ID
- Country

The original dataset contains transaction-level records, which were transformed into customer-level data for segmentation.

---

## Data Cleaning

Several data-quality checks and cleaning steps were performed before customer segmentation.

The analysis checked for:

- Missing values
- Duplicate transactions
- Cancelled transactions
- Negative quantities
- Zero or negative prices

Cancelled transactions and invalid transaction records were removed where appropriate.

After cleaning, the dataset contained:

**392,692 transaction records.**

---

## Customer-Level Analysis

Customer purchasing behaviour was summarized using RFM-style measures.

### Recency

Measures how recently each customer made a purchase.

### Frequency

Measures the number of purchases made by each customer.

### Monetary Value

Measures the total amount spent by each customer.

Total spending was calculated using:

```text
Quantity × UnitPrice
```

The resulting customer-level data was standardized using `StandardScaler` before applying K-Means clustering.

---

## Clustering Method

The project uses **K-Means clustering** to group customers according to similarities in their purchasing behaviour.

The **Elbow Method** was used to evaluate different numbers of clusters.

Four customer clusters were identified and interpreted based on their Recency, Frequency, and Monetary values.

---

## Customer Segments

The clusters were assigned business-oriented labels:

| Cluster | Customer Segment |
|--------:|------------------|
| 2 | VIP Customers |
| 3 | Loyal High-Value Customers |
| 0 | Regular Customers |
| 1 | At-Risk Customers |

### VIP Customers

Customers with exceptionally high purchasing activity and monetary value.

### Loyal High-Value Customers

Customers who purchase frequently and generate relatively high spending.

### Regular Customers

Customers representing the largest general customer group with moderate purchasing behaviour.

### At-Risk Customers

Customers who have not purchased recently and show lower purchasing frequency and monetary value.

---

## Results

The final segmentation produced four customer groups:

- **Regular Customers:** 3,054
- **At-Risk Customers:** 1,067
- **Loyal High-Value Customers:** 204
- **VIP Customers:** 13

The customer segment distribution shows that **Regular Customers** represent the largest group, while **VIP Customers** represent a very small but highly valuable customer group.

---

## Visualizations

### Elbow Method

The Elbow Method was used to evaluate the appropriate number of customer clusters.

![Elbow Method](Images/elbow_method.png)

### Customer Segments

The customer segmentation results show the four identified customer groups.

![Customer Segments](Images/customer_segments.png)

### Customer Segment Distribution

The distribution of customers across the four segments is shown below.

![Customer Segment Distribution](Images/customer_segment_distribution.png)

### Average Spending by Cluster

This visualization compares average customer spending across the identified clusters.

![Average Spending by Cluster](Images/average_spending_by_cluster.png)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- K-Means Clustering
- Git
- GitHub

---

## Project Structure

```text
Customer-Segmentation-Analysis/
│
├── Data/
│   └── Online Retail.xlsx
│
├── Images/
│   ├── average_spending_by_cluster.png
│   ├── customer_segment_distribution.png
│   ├── customer_segments.png
│   └── elbow_method.png
│
├── notebooks/
│   ├── Outputs/
│   │   └── customer_segments.csv
│   │
│   └── customer_segmentation.ipynb
│
└── README.md
```

---

## Conclusion

This project demonstrates how customer transaction data can be transformed into meaningful customer segments using RFM-style analysis and K-Means clustering.

The resulting segments provide a practical way to understand differences in customer purchasing behaviour and support data-driven marketing and customer relationship strategies.
