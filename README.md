# Customer Segmentation Analysis

A customer segmentation project using Python, exploratory data analysis (EDA), and K-Means clustering to identify meaningful customer groups based on purchasing behaviour.

## Project Overview

This project analyzes the Online Retail dataset to understand customer purchasing behaviour and divide customers into distinct segments.

The analysis focuses on three key customer metrics:

- **Recency** – how recently a customer made a purchase
- **Frequency** – how often a customer made purchases
- **Monetary Value** – how much a customer spent

These metrics are used to create customer segments that can support targeted marketing and customer relationship strategies.

## Objective

The main objective of this project is to use data analysis and machine learning to identify different customer groups based on their purchasing behaviour.

The analysis includes:

- Data cleaning
- Data quality assessment
- Exploratory data analysis
- Customer-level aggregation
- RFM feature creation
- Feature scaling
- K-Means clustering
- Customer segment interpretation
- Visualization of customer segments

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

## Data Cleaning

Several data-quality checks and cleaning steps were performed before segmentation.

The analysis checked for:

- Missing values
- Duplicate transactions
- Cancelled transactions
- Negative quantities
- Zero or negative prices

Cancelled transactions and invalid transaction records were removed where appropriate.

After cleaning, the dataset contained:

**392,692 transaction records.**

## Customer Segmentation

Customer-level purchasing behaviour was calculated using RFM-style measures:

### Recency

Measures how recently each customer made a purchase.

### Frequency

Measures the number of purchases made by each customer.

### Monetary Value

Measures the total amount spent by each customer.

Total spending was calculated using:

`Quantity × UnitPrice`

The resulting customer-level data was standardized using `StandardScaler` before applying K-Means clustering.

## Clustering Method

The project uses **K-Means clustering** to group customers according to similarities in their purchasing behaviour.

Four customer clusters were identified and interpreted based on their Recency, Frequency, and Monetary values.

## Customer Segments

The clusters were assigned business-oriented labels:

| Cluster | Customer Segment |
|---|---|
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

## Results

The final segmentation produced four customer groups:

- **Regular Customers:** 3,054
- **At-Risk Customers:** 1,067
- **Loyal High-Value Customers:** 204
- **VIP Customers:** 13

The customer segment distribution shows that Regular Customers represent the largest group, while VIP Customers represent a very small but highly valuable customer group.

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

## Project Structure

```text
Customer-Segmentation-Analysis/
│
├── Data/
│   └── Online Retail.xlsx
│
├── notebooks/
│   ├── customer_segmentation.ipynb
│   │
│   └── Outputs/
│       └── customer_segments.csv
│
└── README.md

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

Customer-Segmentation-Analysis
├── Data
├── Images
│   ├── average_spending_by_cluster.png
│   ├── customer_segment_distribution.png
│   ├── customer_segments.png
│   └── elbow_method.png
├── notebooks
│   ├── Outputs
│   │   └── customer_segments.csv
│   └── customer_segmentation.ipynb
└── README.md