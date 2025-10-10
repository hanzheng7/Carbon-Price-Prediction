# Carbon Price Forecasting using Transformer and ARIMA

## Goal

The goal of this project is to build a **Transformer-based deep learning model** to predict carbon prices in the Chongqing Carbon Trading Market, and to evaluate its performance relative to the **traditional ARIMA model**.  

Through this comparison, the project aims to:
- Demonstrate the advantages of attention-based architectures in modeling **nonlinear and long-term dependencies**;
- Provide insights that could support **carbon market analysis** and **environmental policy decision-making**.

---

## Table of Contents
- [1. Project Overview](#1-project-overview)
- [2. Methods](#2-methods)
  - [2.1 Dataset](#21-dataset)
  - [2.2 Preprocessing](#22-preprocessing)
  - [2.3 Models](#23-models)
- [3. Results](#3-results)
- [4. Insights](#4-insights)
- [5. Environment & Dependencies](#5-environment--dependencies)
- [6. Project Structure](#6-project-structure)
- [7. Future Work](#7-future-work)
- [8. Author](#8-author)

---

## 1. Project Overview

Accurate carbon price forecasting is essential for risk management, policy design, and sustainable market development.  
While classical statistical models such as ARIMA have been widely used, they struggle to capture the **nonlinear** and **long-term dependencies** inherent in financial and environmental data.  

This project applies a **Transformer model** to capture complex temporal dynamics in carbon price movements and compares its performance with the traditional ARIMA model. By contrasting deep learning and statistical time-series approaches, the study illustrates how modern architectures can enhance predictive accuracy and provide new insights for carbon market analysis.


---

## 2. Methods

### 2.1 Dataset
- Historical carbon trading data from multiple Chinese regional markets.  
- The focus is on **Chongqing** (`MARKET_NAME == 500000`), where `500000` represents the **administrative city code** for Chongqing Municipality.  
- Key variable: `CLOSE_PRICE` (closing carbon price).  

### 2.2 Preprocessing
- Converted trading dates to `datetime` format and sorted chronologically.  
- Normalized prices using `MinMaxScaler` (range 0–1).  
- Created supervised learning sequences where each input uses the **past 10 trading days** (`SEQ_LENGTH = 10`) to predict the next day's price.  
  - The window size (10) was selected **empirically** after testing multiple sequence lengths: shorter windows missed dependencies, while longer ones caused slower convergence without improvement.

### 2.3 Models

#### Transformer
- Architecture: 3 Encoder layers, 4 attention heads, feed-forward dimension = 256
- Sequence length: 10  
- Optimizer: Adam (`lr = 0.0001`), Loss: MSE  
- Epochs: 100  

The Transformer architecture, originally developed for NLP, is adapted here for time-series forecasting.  
It leverages self-attention mechanisms to capture long-range temporal dependencies more effectively than RNN-based methods like LSTM.

#### ARIMA (Baseline)
- Model: ARIMA(5,1,0)  
- Rationale: ARIMA is one of the **earliest and most mature** time-series forecasting methods.  
  It is widely known, robustly implemented in both R and Python, and serves as a **reliable baseline**.  
- Comparing with ARIMA illustrates the **relative improvement** of the Transformer over traditional statistical models.

---

## 3. Results

| Model | MSE | RMSE | R² | MAE |
|--------|------|------|------|------|
| ARIMA | 89.16 | 9.44 | -0.45 | 7.97 |
| Transformer | 9.23 | 3.04 | 0.85 | 2.21 |

-  **Transformer reduced RMSE by ~68% and MAE by ~72% compared to ARIMA.**  
- It shows that Transformer captures both short-term fluctuations and long-term trends more effectively.  
- ARIMA struggles with nonlinear volatility, while Transformer’s attention mechanism adapts to dynamic temporal dependencies.

---

## 4. Insights

- **Absolute performance:** Comparing Transformer predictions with actual carbon prices shows strong alignment.  
- **Relative performance:** Comparing Transformer with ARIMA highlights its clear improvement over a well-established baseline.  
- Attention-based models can thus serve as **decision-support tools** for policymakers and carbon market participants.

---

## 5. Environment & Dependencies

**Python Version:** 3.12  

**Required Libraries:** torch
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
openpyxl

---

## 6. Project Structure
```text
carbon-price-transformer/
│
├── carbonTrade_1.ipynb        # Main Jupyter Notebook (Transformer + ARIMA)
├── carbonTrade.xlsx           # Dataset (not included in repo for licensing)
├── requirements.txt           # Dependency list
└── README.md                  # Project documentation
```
---

## 7. Future Work

- Explore hybrid models, such as combining LSTM and Transformer architectures.

- Extend forecasting to multiple carbon markets for cross-regional comparison.

- Add explainability tools (e.g., attention weight visualization) to interpret model behavior.

- Implement automated hyperparameter tuning for better performance and generalization.

## 8. Author

**Han Zheng**  
Master of Information, Human-Centered Data Science  
University of Toronto  
Bachelor of Science in Statistics, The Ohio State University 

📫 [LinkedIn](https://www.linkedin.com/in/hanzheng6277/) | [GitHub](https://github.com/hanzheng7)
