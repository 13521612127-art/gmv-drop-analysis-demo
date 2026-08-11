# GMV Drop Analysis and Sales Forecasting Demo

## Project Overview

This project investigates why total GMV dropped in a synthetic e-commerce dataset and builds a simple sales forecasting workflow. It is designed as a public, reproducible portfolio project for data analysis, business analysis, and data science roles.

## 中文简介

本项目基于模拟电商交易数据，复现 GMV 下滑诊断与销售预测分析流程。由于原始业务数据涉及隐私与保密，公开版本使用与原始数据结构相似的 synthetic data 展示分析方法。项目包含 GMV 趋势分析、品类/国家拆解、订单量与客单价分解、客户维度分析，以及 SARIMA、ETS、Prophet optional 的销售预测模型对比。

该项目适合用于数据分析、商业分析、数据科学相关岗位的作品集展示。GitHub 版本不包含任何真实业务数据，重点展示分析思路、指标拆解能力、Python 数据处理能力和可复现的 notebook 工作流。

## Data Notice

The original dataset used for the private version of this project cannot be published for privacy and confidentiality reasons. This public repository uses **synthetic data with the same analytical schema** to demonstrate the analysis workflow. The data, charts, and findings in this repo are mock results and should not be interpreted as real business performance.

## Project Tasks

This demo combines two related business analytics tasks into one reproducible notebook:

- **Task 1: GMV Drop Analysis**: identify when GMV dropped, quantify the decline, and diagnose the drivers by category, country/region, customer activity, order volume, and average order value.
- **Task 2: Sales Forecasting**: aggregate transaction data to monthly GMV, compare ETS, SARIMA, and optional Prophet forecasting models on a holdout window, select the best available model by error metrics, and forecast future synthetic sales.

## Key Questions

1. Why did total GMV decrease?
2. Which categories or countries contributed most to the decline?
3. Was the drop caused by order volume, average order value, or both?
4. Can future sales be forecasted based on historical patterns?

## Methods

- Data cleaning
- GMV decomposition
- Monthly trend analysis
- Category-level analysis
- Country-level analysis
- Customer-level analysis
- Forecast model comparison
- Forecasting

## Tools

Python, pandas, numpy, matplotlib, scikit-learn, statsmodels, optional Prophet, Jupyter Notebook

## Project Structure

```text
gmv-drop-analysis-demo/
├── README.md
├── data/
│   └── synthetic_ecommerce_data.csv
├── notebooks/
│   └── gmv_analysis_demo.ipynb
├── figures/
│   ├── gmv_trend.png
│   ├── category_breakdown.png
│   ├── country_breakdown.png
│   └── forecast_result.png
├── reports/
│   └── project_summary.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Key Findings

- In the synthetic scenario, GMV decreased by **62.5%** from April 2025 ($245,931) to June 2025 ($92,244).
- The largest category driver was **Electronics**, contributing about **72.7%** of the total decline.
- The largest country driver was **United States**, while United States and Germany together contributed about **57.2%** of the decline.
- Order volume decreased by **50.8%** and AOV changed by **-23.7%**, indicating that both volume and basket value mattered in the designed drop.
- Among the available forecasting models, **SARIMA** achieved the lowest holdout RMSE in this synthetic run. Prophet support is included as an optional model if the package is installed.
- The selected forecasting model projects an average monthly GMV of roughly **$160,129** for the next six synthetic months. This is illustrative rather than production-grade forecasting, especially because one-off synthetic shocks may be carried into seasonal forecasts.

## How to Run

1. Create and activate a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install dependencies.

```bash
pip install -r requirements.txt
```

3. Optional: install Prophet if you want it included in the forecasting comparison.

```bash
pip install prophet
```

4. Start Jupyter and run the notebook from the project root.

```bash
jupyter notebook notebooks/gmv_analysis_demo.ipynb
```

5. Restart the kernel and run all cells. The notebook reads `data/synthetic_ecommerce_data.csv` and regenerates the charts in `figures/`.
