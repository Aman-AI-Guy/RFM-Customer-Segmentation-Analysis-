# RFM Customer Segmentation Analysis

This project applies **RFM (Recency, Frequency, Monetary)** analysis to the Online Retail II dataset to segment customers based on purchasing behavior. The goal is to identify high-value customers and provide actionable insights for targeted marketing, retention campaigns, and resource allocation.

## What Is RFM Analysis?

RFM is a customer segmentation technique that evaluates three key dimensions of purchasing behavior:

| Dimension | Meaning | Interpretation |
|-----------|---------|----------------|
| **Recency** | Days since the customer's last purchase | Lower values indicate more recent engagement |
| **Frequency** | Number of unique invoices (transactions) | Higher values indicate repeat purchasing |
| **Monetary** | Total spend across all transactions | Higher values indicate greater customer value |

Customers are scored on each dimension, the scores are combined into a weighted composite, and customers are assigned to one of four segments.

## Dataset

**Source**: [Online Retail II — UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/machine-learning-databases/00502/online_retail_II.xlsx)

The dataset contains ~525 000 transactions from a UK-based online retailer recorded between **1 Dec 2009** and **9 Dec 2010**.

| Column | Description |
|--------|-------------|
| `Invoice` | Invoice number (categorical) |
| `StockCode` | Product code |
| `Description` | Product name |
| `Quantity` | Units per line item |
| `InvoiceDate` | Timestamp of the transaction |
| `Price` | Unit price |
| `Customer ID` | Customer identifier (nullable) |
| `Country` | Country of residence |

The notebook downloads the file directly from the UCI URL, so no manual download is required.


## Notebook Workflow

1. **Data Loading** — reads the Excel file from the UCI URL.
2. **Exploratory Data Analysis** — inspects schema, missing values, summary statistics, date range, and unique countries; plots daily invoice counts over time.
3. **Data Cleaning** — retains only positive-amount transactions from United Kingdom customers with valid `CustomerID` within a 12-month window (2009-12-08 to 2010-12-08). Computes `Amount = Quantity * Price`.
4. **RFM Feature Engineering** — groups by `CustomerID` to compute Recency (days to reference date 2010-12-08), Frequency (unique invoices), and Monetary (total spend).
5. **Outlier Removal** — drops records above the 99th percentile on Monetary and Frequency.
6. **Correlation Analysis** — heatmap and line plots of Recency vs. Frequency and Frequency vs. Monetary.
7. **RFM Scoring** — ranks each metric, normalises to 0–100, and computes a weighted score:

   ```
   RFMScore = 0.5 * R_rank_norm + 0.25 * F_rank_norm + 0.25 * M_rank_norm
   ```

8. **Customer Segmentation** — maps the composite score to four segments:

   | Segment | Score Range |
   |---------|-------------|
   | 4. Elite Customer | > 85 |
   | 3. High value Customer | 70–85 |
   | 2. Medium value Customer | 30–70 |
   | 1. Low value Customer | ≤ 30 |

9. **Segment Profiling** — counts per segment, average Recency / Frequency / Monetary per segment, and top-10 products purchased by Elite customers.

## Outputs and Interpretation

### Plots

| Plot | Description |
|------|-------------|
| Daily Invoice Count (line) | Shows transaction volume trends and seasonality |
| Correlation Heatmap | Reveals relationships between R, F, M — Frequency and Monetary are positively correlated; Recency is negatively correlated with both |
| Frequency vs. Monetary (line) | Higher-frequency customers tend to spend more |
| Frequency vs. Recency (line) | Higher-frequency customers have lower recency (more recent purchases) |
| RFM Segment Histogram | Distribution of customers across the four segments |

### Key Metrics

Example segment profile (from the notebook run):

| Segment | Customers | Avg Recency | Avg Frequency | Avg Monetary |
|---------|-----------|-------------|---------------|--------------|
| 1. Low value | 933 | 213.8 | 1.2 | 265.47 |
| 2. Medium value | 1 973 | 65.5 | 2.8 | 973.58 |
| 3. High value | 595 | 18.8 | 6.2 | 2 248.07 |
| 4. Elite | 359 | 7.3 | 11.2 | 4 362.29 |

**Interpretation**: Elite customers purchase recently, frequently, and with high spend — they are prime targets for loyalty programmes. Low-value customers have not purchased recently, buy infrequently, and spend little — re-engagement campaigns may be warranted.

### Top Products by Elite Customers

The notebook also outputs the top-10 products by total quantity among Elite customers, useful for inventory and cross-sell strategies.

## Requirements


```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
scikit-learn>=1.2.0
jupyter>=1.0.0
ipykernel>=6.20.0
openpyxl>=3.0.0
```


## Limitations

- The analysis is restricted to **United Kingdom** customers only; international customers are excluded.
- Outlier removal uses a fixed 99th-percentile threshold on Monetary and Frequency; this may drop legitimate high-volume B2B customers.
- The RFM score uses fixed weights (0.5 / 0.25 / 0.25) and fixed segment boundaries; these are heuristic and may not be optimal for all business contexts.
- Segment labels are assigned post-hoc and do not result from an unsupervised clustering algorithm.
- The dataset covers only one year; longer windows may yield different RFM distributions.

## Future Work

- Apply **K-Means** or **Gaussian Mixture Models** on the normalised RFM features for data-driven segmentation.
- Use the **Elbow Method** or **Silhouette Score** to determine the optimal number of clusters.
- Incorporate additional features such as **average order value**, **product diversity**, or **return rate**.
- Build a **Customer Lifetime Value (CLTV)** model to project future revenue per segment.
- Develop an interactive dashboard (Streamlit / Dash) for stakeholder exploration.
- Automate the pipeline as a scheduled job for ongoing customer monitoring.


## References

- Chen, D., Sain, S., & Guo, K. (2012). *Online Retail II Data Set*. UCI Machine Learning Repository. https://archive.ics.uci.edu/ml/datasets/Online+Retail+II
- Berson, A., Smith, S., & Thearling, K. (1999). *Building Data Mining Applications for CRM*. McGraw-Hill.
- Khajvand, M., Zolfaghar, K., Ashoori, S., & Alizadeh, S. (2011). Estimating Customer Lifetime Value Based on RFM Analysis of Customer Purchase Behavior. *Procedia Computer Science*, 3, 57–63.
