# ⚡ DataCleanX Studio

<p align="center">
  <b>An Intelligent Platform for Data Cleaning, Analysis, and Interactive Visualization</b>
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-technical-architecture--technology-stack">Technology Stack</a> •
  <a href="#-key-features">Key Features</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-repository-structure">Repository Structure</a> •
  <a href="#-security--performance">Security & Performance</a> •
  <a href="#-license">License</a>
</p>

![Python Version](https://img.shields.io/badge/Python-3.12%2B-blue?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30%2B-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.18%2B-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?style=flat-square&logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Production--Ready-brightgreen?style=flat-square)

---

## 💡 About the Project

**DataCleanX Studio** is an open-source, high-performance workspace for data cleaning and analysis, designed for data analysts, engineers, researchers, and businesses.

It provides an integrated interactive web interface for working with multiple data formats, including Excel (`.xlsx`, `.xls`), CSV, JSON, and Parquet.

Users can perform common data preparation and analysis tasks through an intuitive interface, including:

- One-click missing-value imputation.
- Duplicate row detection and removal.
- Text normalization and standardization.
- Exploratory Data Analysis (EDA).
- Feature engineering.
- Interactive data visualization.
- Exporting professionally formatted reports and datasets.

---

## 🛠️ Technical Architecture & Technology Stack

The application is built using modern open-source technologies for data processing, statistical analysis, and interactive visualization.

| Category | Technology | Description |
|---|---|---|
| **Core Language** | Python | Main data-processing engine and algorithm implementation. |
| **Web Framework** | Streamlit | Interactive web application framework built with Python. |
| **Data Processing** | Pandas / NumPy | Efficient, vectorized data manipulation and numerical computation. |
| **Statistical Computing** | SciPy | Statistical operations, outlier detection, interpolation, and distributions. |
| **Data Visualization** | Plotly / Chart.js | Interactive 2D and 3D charts, including executive dashboards with a 2×2 layout. |
| **Excel & File Engines** | OpenPyXL / XlsxWriter / SheetJS | Excel file handling, formatting, multi-sheet support, and data processing. |
| **UI & Styling** | Vanilla CSS3 / Glassmorphism | Custom dark-themed interface with Google Fonts integration using Tajawal. |
| **Caching & Security** | Streamlit Cache / Regex Engine | In-memory caching through `@st.cache_data` and formula-injection mitigation. |

---

## ✨ Key Features

### 🧩 1. Data Cleaning & Missing-Value Imputation

- **One-Click Automatic Imputation:** Automatically fills missing numerical values using the median and categorical values using the mode.
- **Group-Based Imputation:** Fills missing values in a target column using group-level statistics derived from another categorical column.
- **Duplicate Removal:** Detects and removes duplicate rows across all columns or selected columns.
- **Text Normalization:** Removes extra whitespace, standardizes letter casing, removes special characters, and supports search-and-replace operations using regular expressions (`Regex`).
- **Outlier Handling:** Detects outliers using the `IQR` or `Z-score` methods, with options for clipping or removing detected values.

### 📊 2. Visual Impact & Before-and-After Comparison

- **Before-and-After Cleaning Charts:** Visually compares the number of missing cells before and after data cleaning.
- **Side-by-Side Data Preview:** Displays raw data alongside the cleaned output for convenient inspection and comparison.

### 📈 3. Interactive Charts & Dynamic Dashboards

- **Five Modern Color Themes:** Instantly switch between:
  - `Vivid Neon`
  - `Cyberpunk`
  - `Sunset`
  - `Emerald`
  - `Midnight Galaxy`
- **2×2 Executive Dashboard:** Displays four charts simultaneously:
  - Bar Chart
  - Histogram
  - Donut Chart
  - Box Plot
- **Multiple Visualization Types:** Supports a wide range of interactive charts, including:
  - Bar Charts
  - Line Charts
  - Area Charts
  - Scatter Plots
  - Pie and Donut Charts
  - Treemaps
  - Sunburst Charts
  - Histograms
  - Scatterplot Matrix (SPLOM)

### ⚙️ 4. Feature Engineering & Exploratory Data Analysis

- **Calculated Columns:** Creates new numerical features using arithmetic operations such as multiplication, division, addition, and subtraction.
- **Date & Time Feature Extraction:** Automatically extracts year, month, day, day of the week, and quarter from date columns.
- **Data Quality & Insights:** Provides automated data quality scores, missing-value matrices, correlation heatmaps, and descriptive statistics.

---

## 💻 Quick Start

Follow these steps to run **DataCleanX Studio** locally.

### 1. Clone the Repository

```bash
git clone https://github.com/engneeraziz997-hue/DataCleanX-Studio.git
```

### 2. Navigate to the Project Directory

```bash
cd DataCleanX-Studio
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application should open automatically in your browser at:

```text
http://localhost:8501
```

### Standalone Web Application

Alternatively, you can open [`index.html`](index.html) directly in any modern web browser without installing Python packages.

---

## 📁 Repository Structure

```text
DataCleanX-Studio/
├── app.py                      # Main Streamlit application
├── index.html                  # Standalone web application
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
├── sample_dataset.csv          # Sample CSV dataset
├── sample_dataset.json         # Sample JSON dataset
├── .streamlit/
│   └── config.toml             # Modern dark-theme configuration
└── modules/
    ├── __init__.py             # Python package initializer
    ├── sample_data.py          # Sample data generator
    ├── data_loader.py          # Multi-format data reader and security sanitization
    ├── cleaner.py              # Missing-value imputation and feature engineering
    ├── analyzer.py             # Exploratory analysis and statistical operations
    ├── visualizer.py           # Color themes and interactive visualizations
    └── exporter.py             # Security-sanitized data exporter
```

---

## 🔒 Security & Performance

DataCleanX Studio incorporates several measures intended to improve application stability and reduce common data-handling risks.

- **Memory DoS Protection:** Enforces a maximum file upload size of `50 MB` to help protect server memory and maintain stability.
- **Formula Injection Mitigation:** Removes potentially dangerous leading characters (`=`, `+`, `-`, `@`) during export to reduce spreadsheet formula-injection risks.
- **Performance Caching:** Uses Streamlit's `@st.cache_data` to cache statistical calculations and correlation matrices, reducing repeated computation.

---

## 📄 License

This project is distributed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for more information.
