<div align="center">

# 🔍 EDA & Apache Beam Pipelines

**Exploratory data analysis by hand and automated, plus data-processing pipelines with Apache Beam**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Apache Beam](https://img.shields.io/badge/Apache_Beam-F26B21?style=flat-square&logo=apache&logoColor=white)
![ydata-profiling](https://img.shields.io/badge/ydata--profiling-2B3990?style=flat-square)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

</div>

---

## 📊 At a glance

| | Part | Dataset | What it shows | Links |
|:-:|---|---|---|---|
| 📈 | [**Manual EDA**](manual-eda) | Amazon Sales | Hand-built exploratory analysis with 10 charts | [Colab](https://colab.research.google.com/drive/1cmbt4FW07RjbAh4to3blZMLGspXB2YBh?usp=sharing) · [🎥 Video](https://youtu.be/XvtW7Znyjbk) |
| ⚡ | [**Automated EDA**](auto-eda) | Heart Disease (UCI) | A full profiling report generated with ydata-profiling | [Colab](https://colab.research.google.com/drive/1Ffe_I11aerH5tviP8YRc0ZNP9TcRYUW8?usp=sharing) · [🎥 Video](https://www.youtube.com/watch?v=9p9gF4WhILI) |
| 🏠 | [**Airbnb EDA**](airbnb-eda) | NYC Airbnb 2019 | Data cleaning, 14 charts including a listings map, clustering, price models | [Colab](https://colab.research.google.com/drive/1RUEmoX0WGDE4PBveGOI2zy_bNtlCNIBM?usp=sharing) |
| 🌫️ | [**Air quality time series**](air-quality-timeseries) | UCI Air Quality | Trends, seasonal decomposition, anomalies, clustering of time periods (23 charts) | [Colab](https://colab.research.google.com/drive/1fSg6YMMNBTwQhpr-Z12V2zOAo1NBQcEQ?usp=sharing) |
| 🌊 | [**Apache Beam**](apache-beam) | Google Analytics Customer Revenue (Kaggle) | Batch and streaming-style pipeline concepts | [Colab](https://colab.research.google.com/drive/1oWPabnU8K1mi5Gi4A-0NW9PHgpRKDZab?usp=sharing) · [🎥 Video](https://youtu.be/M32pEOB0YfE) |

---

## 📈 Manual EDA: Amazon sales

Folder: [`manual-eda`](manual-eda)

A step-by-step exploration of Amazon product listings with pandas, Matplotlib and Seaborn:

- **Prices & discounts:** distributions of actual prices, discounted prices and discount percentages
- **Relationships:** rating vs. discounted price, discount percentage vs. actual price, and a correlation matrix
- **Ratings:** the distribution of product ratings
- **Categories:** the top 10 product categories by count, and their average ratings

## ⚡ Automated EDA: heart disease

Folder: [`auto-eda`](auto-eda)

Generates a complete exploratory report in a few lines with **ydata-profiling**: variable summaries, missing values, distributions, correlations and interactions.

📄 The generated report is saved as [`heart_disease_uci_report.html`](auto-eda/heart_disease_uci_report.html) (about 5 MB). Download it and open it in a browser to explore it.

## 🏠 Airbnb EDA: New York listings

Folder: [`airbnb-eda`](airbnb-eda) · [Open in Colab](https://colab.research.google.com/drive/1RUEmoX0WGDE4PBveGOI2zy_bNtlCNIBM?usp=sharing)

Cleans and explores the 2019 New York City Airbnb listings dataset:

- **Data preparation:** missing values, outlier detection and feature preparation
- **Visual exploration:** price distribution, price vs. reviews per month, listings per neighbourhood group, room-type popularity, a correlation matrix, and a **map of listings by location**
- **Segmentation:** K-Means clustering of listings, with the elbow method to choose the number of clusters
- **Price prediction:** linear regression, random forest and gradient boosting

| Metric (price prediction) | Result |
|---|---|
| MAE | $52.80 |
| RMSE | $63.16 |
| RMSE as % of price standard deviation | 81% |

> **Takeaway:** the price models only modestly beat predicting the average price. Listing price depends on factors not in this dataset (photos, amenities, exact location quality), so the EDA is the main value of this notebook.

## 🌫️ Air quality time series

Folder: [`air-quality-timeseries`](air-quality-timeseries) · [Open in Colab](https://colab.research.google.com/drive/1fSg6YMMNBTwQhpr-Z12V2zOAo1NBQcEQ?usp=sharing)

Explores hourly air-pollution sensor readings from an Italian city (UCI Air Quality dataset):

- **Time-series analysis:** trends of key pollutants and **seasonal decomposition** into trend, seasonality and residual
- **Anomaly detection:** unusual readings highlighted on the time series
- **Clustering:** K-Means groups time periods by pollution profile (visualized with PCA), with breakdowns by hour of day, day of week and environmental factors
- **Classification:** AutoViML trained to predict each period's cluster

| Classification result | Value |
|---|---|
| Accuracy during AutoViML training | 88.1% |
| Accuracy on the held-out test set | 43% |

> **Takeaway:** the gap between 88% and 43%, and the fact that one cluster is never predicted on the test set, point to a mismatch between how the training and test data were prepared. The cluster labels also come from the same features the classifier uses, so this step mainly checks how separable the clusters are; the clustering and time-series analysis are the main results.

## 🌊 Apache Beam pipelines

Folder: [`apache-beam`](apache-beam)

Builds data-processing pipelines with **Apache Beam**, the programming model behind Google Cloud Dataflow:

| Concept | What the notebook does |
|---|---|
| Reading & parsing | `ReadFromText` on the Kaggle CSV, with a custom `DoFn` that parses each line |
| Custom transforms | A reusable `PTransform` that filters records and aggregates values per key with `CombinePerKey` |
| Element-wise processing | `ParDo` and `Map` to extract key/value pairs |
| Windowing | Fixed time windows over timestamped events |
| Triggers | A windowed pipeline with custom trigger options |
| Streaming-style input | A generator that emits timestamped events over time |

The windowing, trigger and streaming examples use small sample events created in the notebook.

> **Known issue:** the first pipeline reads the CSV's first column as the key and its last column as the value. In the Google Analytics `train.csv`, those columns are the traffic channel and the visit start time, so that pipeline's output is a total per **channel** of visit timestamps, not customer revenue. The pipeline structure is correct; the column positions need to be updated (revenue sits inside the `totals` JSON column) to compute real revenue.

---

## ▶️ Running the notebooks

Open a notebook in Google Colab and run all cells. The Apache Beam notebook downloads the Kaggle dataset, which requires your own Kaggle API token (`kaggle.json`). Don't print the token in notebook output.

