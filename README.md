
# 🕒 Time Series and Anomaly Detection

This repository demonstrates practical applications of **time series forecasting** and **unsupervised anomaly detection** using Python.  
It features hands-on experiments in:

- **Stock price prediction (TSLA)** using time series modeling  
- **Healthcare anomaly detection** using state-of-the-art algorithms: **DBSCAN**, **Isolation Forest**, and **Local Outlier Factor (LOF)**

---

## 📁 Repository Structure

```

/Time-Series-and-Anomaly-Detection
│
├── README.md
│
└── /Time Series and anomaly detection
├── DBSCAN.ipynb              →  Anomaly detection using DBSCAN
├── isolation_Forest.ipynb    →  Anomaly detection on healthcare data using Isolation Forest
├── LocalOutlierFactor.ipynb  →  Anomaly detection using Local Outlier Factor
├── TimeSeries.ipynb          →  Time series analysis and stock price prediction (TSLA)
│
├── TSLA.csv                  →  Tesla stock price dataset
└── healthcare.csv            →  Healthcare dataset

````

---

## ⚙️ Project Overview

### 📈 Time Series Forecasting (TSLA)

* Focuses on **Tesla stock price prediction** through exploratory data analysis, trend and seasonality decomposition, and forecasting.  
* Highlights insights into temporal patterns and visualizes predicted stock movements over time.

### 🧬 Anomaly Detection (Healthcare)

* Detects abnormal patterns in healthcare data using **Isolation Forest**, **DBSCAN**, and **LOF**.  
* Each method leverages different criteria — statistical partitioning or density-based detection — to identify anomalies.  
* Visual results display the contrast between normal and anomalous data points.

---

## 🔍 Techniques Used

- **DBSCAN:** Identifies clusters and marks low-density points as anomalies.  
- **Isolation Forest:** Randomly partitions data to isolate outliers quickly.  
- **Local Outlier Factor (LOF):** Evaluates local density deviation to spot anomalies.  
- **Time Series Analysis:** Decomposes trends, seasonality, and residuals to model future values.

---

## 🧰 Technologies and Libraries

- Python 🐍  
- NumPy, Pandas  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/Time-Series-and-Anomaly-Detection.git
   ````

2. **Navigate to the project folder**

   ```bash
   cd "Time-Series-and-Anomaly-Detection/Time Series and anomaly detection"
   ```

3. **Launch Jupyter Notebook**

   ```bash
   jupyter notebook
   ```

4. **Run the notebooks:**

   * `TimeSeries.ipynb` → Stock price prediction
   * `isolation_Forest.ipynb`, `DBSCAN.ipynb`, `LocalOutlierFactor.ipynb` → Anomaly detection

---

## 📊 Results & Insights

* The **TSLA time series model** effectively captures long-term trends and periodic patterns in stock prices.
* **Isolation Forest** isolates anomalies efficiently, especially in multivariate healthcare data.
* **DBSCAN** and **LOF** offer complementary insights by revealing density-based irregularities.

Visual plots across notebooks help interpret anomalies and predictions at a glance.

---

## 🌱 Future Enhancements

* Integrate **LSTM** or **GRU** networks for deep learning–based forecasting.
* Develop an **interactive anomaly visualization dashboard** with **Streamlit** or **Plotly Dash**.
* Benchmark models using metrics like **RMSE**, **Precision**, and **Recall**.

---

## 👩‍💻 Author

**Disha Karmakar**




