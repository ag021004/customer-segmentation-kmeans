# Customer Segmentation using K-Means Clustering

A machine learning project that segments customers into distinct groups based on their purchasing behavior using the K-Means Clustering algorithm. The project helps businesses better understand customer patterns and create targeted marketing strategies.

---

## Project Overview

Customer segmentation is a crucial technique in marketing analytics that enables businesses to divide customers into groups with similar characteristics. In this project, K-Means Clustering is applied to identify meaningful customer segments based on annual income and spending score.

The resulting clusters can be used to improve customer retention, personalize marketing campaigns, and optimize business decisions.

---

## Features

* Data preprocessing and cleaning
* Exploratory Data Analysis (EDA)
* Feature scaling using StandardScaler
* Optimal cluster selection using the Elbow Method
* Customer segmentation using K-Means Clustering
* Data visualization and cluster analysis
* Business insights derived from customer groups

---

## Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

## Dataset

The project uses the Mall Customers Dataset containing customer demographic and spending information.

### Dataset Features

| Feature                | Description                                  |
| ---------------------- | -------------------------------------------- |
| CustomerID             | Unique customer identifier                   |
| Gender                 | Customer gender                              |
| Age                    | Customer age                                 |
| Annual Income (k$)     | Annual income in thousands of dollars        |
| Spending Score (1-100) | Spending behavior score assigned by the mall |

---

## Project Workflow

### 1. Data Preprocessing

* Loaded customer dataset
* Checked for missing values
* Selected relevant features
* Standardized numerical variables using StandardScaler

### 2. Exploratory Data Analysis

Performed data exploration to understand:

* Income distribution
* Spending behavior patterns
* Customer demographics
* Potential relationships between variables

### 3. Elbow Method

The Elbow Method was used to determine the optimal number of clusters by calculating the Within-Cluster Sum of Squares (WCSS) for different values of K.

This helps identify the point where adding more clusters provides diminishing returns.

### 4. K-Means Clustering

Applied K-Means Clustering to segment customers into distinct groups based on:

* Annual Income
* Spending Score

### 5. Visualization

Generated visualizations to analyze:

* Cluster separation
* Customer distribution
* Segment characteristics

---

## Results

The clustering model successfully identified customer groups such as:

### Cluster 1

High Income – High Spending Customers

* Premium customers
* Ideal targets for loyalty programs

### Cluster 2

High Income – Low Spending Customers

* Potential customers for targeted promotions
* Opportunity to increase engagement

### Cluster 3

Average Income – Average Spending Customers

* Stable customer segment
* Suitable for regular marketing campaigns

### Cluster 4

Low Income – High Spending Customers

* Highly engaged despite lower income
* Potential impulse buyers

### Cluster 5

Low Income – Low Spending Customers

* Budget-conscious customers
* Best suited for discount-based campaigns

---

## Sample Output

### Elbow Method

The elbow curve is used to determine the optimal number of customer clusters.

```python
for i in range(1, 11):
    kmeans = KMeans(
        n_clusters=i,
        init='k-means++',
        random_state=42,
        n_init=10
    )
```

### Cluster Visualization

```python
plt.scatter(
    df['Annual Income (k$)'],
    df['Spending Score (1-100)']
)
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/customer-segmentation-kmeans.git
```

Move into the project directory:

```bash
cd customer-segmentation-kmeans
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Execute:

```bash
python segmentation.py
```

The script will:

1. Load the dataset
2. Perform preprocessing
3. Determine optimal clusters
4. Generate customer segments
5. Display cluster visualizations

---

## Folder Structure

```text
Customer-Segmentation-KMeans/
│
├── data/
│   └── Mall_Customers.csv
│
├── images/
│   ├── elbow_method.png
│   └── clusters.png
│
├── segmentation.py
├── requirements.txt
└── README.md
```

---

## Business Applications

Customer segmentation can be applied to:

* Personalized marketing campaigns
* Customer retention strategies
* Product recommendations
* Revenue optimization
* Customer lifetime value analysis
* Targeted promotional offers

---

## Future Improvements

* Implement Hierarchical Clustering
* Compare multiple clustering algorithms
* Add Silhouette Score evaluation
* Deploy an interactive Streamlit dashboard
* Integrate larger real-world retail datasets
* Enable real-time customer segmentation

---

## Learning Outcomes

Through this project, the following concepts were applied:

* Unsupervised Machine Learning
* K-Means Clustering
* Feature Scaling
* Data Visualization
* Exploratory Data Analysis
* Business Analytics
* Customer Segmentation Techniques

---

## Author

**Abhinav Gupta**

Aspiring Data Analyst | Python Developer | Machine Learning Enthusiast

Feel free to connect and explore my other projects.
