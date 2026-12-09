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

<div align="center">
<sub>Built as part of CMPE 255 (Data Mining) · MS Software Engineering · San José State University</sub>
</div>
