<p align="center">

  <img src="https://img.shields.io/badge/Python-3.8%2B-blue"/>
  <img src="https://img.shields.io/badge/NumPy-Used-lightblue"/>
  <img src="https://img.shields.io/badge/Pandas-Used-purple"/>
  <img src="https://img.shields.io/badge/scikit--learn-Used-orange"/>

  <br/>

  <img src="https://img.shields.io/badge/TensorFlow-Keras-orange"/>
  <img src="https://img.shields.io/badge/LSTM-Time%20Series-red"/>
  <img src="https://img.shields.io/badge/Deep%20Learning-Sequence%20Modeling-critical"/>

  <br/>

  <img src="https://img.shields.io/badge/Statsmodels-SARIMAX-green"/>
  <img src="https://img.shields.io/badge/Seasonality-Daily%20(24h)-brightgreen"/>
  <img src="https://img.shields.io/badge/Decomposition-Additive-yellow"/>

  <br/>

  <img src="https://img.shields.io/badge/Task-Time%20Series%20Anomaly%20Detection-purple"/>
  <img src="https://img.shields.io/badge/Approach-Forecast--Based-blueviolet"/>
  <img src="https://img.shields.io/badge/Data-Real--World%20Network%20Traffic-informational"/>

  <br/>

  <img src="https://img.shields.io/badge/Dataset-CESNET--TimeSeries24-black"/>
  <img src="https://img.shields.io/badge/Status-Academic%20Research-orange"/>

</p>

# TimeSeries Network Anomaly Detection (CESNET-TimeSeries24)

## Overview
This repository presents a time-series–driven anomaly detection workflow on **real-world network traffic** using the **CESNET-TimeSeries24** dataset. The pipeline starts with exploratory data analysis (EDA) to understand traffic dynamics and feature relationships, then builds toward statistical and deep-learning baselines for forecasting and anomaly detection.

**Primary target signal (univariate focus):**
- **`n_flows`** (number of flows per hour)

Although CESNET-TimeSeries24 provides multiple traffic-related metrics (e.g., bytes/packets and engineered ratios), the initial modeling is designed around a **single main series** (`n_flows`) for clarity, interpretability, and a clean baseline. Multivariate extensions can be added later.

---

## Dataset & Data Files Used
The notebook loads two CSV files and merges them via `id_time`:

- `times/times_1_hour.csv`  
  Contains timestamp mapping for `id_time` → `time` (hourly resolution).

- `ip_addresses_sample/agg_1_hour/11.csv`  
  Aggregated hourly network traffic metrics (sampled IP group).

**Merge logic (high level):**
- Read both CSVs
- Merge on `id_time`
- Parse `time` as datetime
- Sort by `time`

---

## Repository Usage
The main analysis is implemented in the notebook:

- `cesnet.ipynb` — end-to-end EDA → modeling → anomaly detection

### Environment
The notebook was written to run smoothly in Google Colab, but it can also run locally if paths are adapted.

Core libraries used:
- pandas, numpy
- plotly, matplotlib, seaborn
- statsmodels (ACF/PACF, decomposition, SARIMAX)
- scikit-learn (scalers, metrics)
- tensorflow / keras (LSTM)

---

# EDA (Exploratory Data Analysis)

## 1) Load & Merge
This step constructs the working dataframe by joining timestamp metadata with the hourly aggregated traffic metrics:

- Join key: `id_time`
- Output includes `time` plus traffic features (e.g., `n_flows`, `n_bytes`, `n_packets`, and derived ratios)

What to verify after loading:
- Total row count
- Time range coverage (start → end)
- Column names and presence of key metrics (`n_flows`)

---

## 2) Traffic Series Visualization (n_flows)
A first sanity check is a full-range line plot of the main signal:

- Confirms temporal continuity
- Reveals seasonality / daily patterns
- Highlights potential spikes or abrupt changes that may correspond to anomalies

![IP Traffic Over Time (n_flows)](grafikler/IP%20Traffic%20Over%20Time.png)

**Interpretation (what this plot typically tells you):**
- **Trend:** whether traffic is generally increasing/decreasing
- **Seasonality:** repeating daily cycles (common in network traffic)
- **Outliers / bursts:** sharp spikes that may indicate abnormal behavior (e.g., scans, attacks, misconfigurations, traffic surges)

The notebook also prints descriptive statistics for core metrics (e.g., `n_flows`, `n_bytes`, `n_packets`) to quantify scale, spread, and extreme values.

---

## 3) Feature Correlation Heatmap
Even when modeling is univariate (`n_flows`), it is important to understand how additional metrics relate to each other. The correlation heatmap is computed on a selected feature subset (if present), such as:

- `n_flows`, `n_bytes`, `n_packets`
- `sum_n_dest_ip`
- ratio features: `tcp_udp_ratio_packets`, `tcp_udp_ratio_bytes`
- `avg_duration`, `avg_ttl`

The dataframe is indexed by time and forward-filled (`ffill`) before correlation to avoid gaps affecting analysis.

![Feature Correlation Heatmap](grafikler/Feature%20Correlation%20Heatmap.png)

**How to read this heatmap:**
- Strong positive correlation (near +1): features move together (e.g., bytes may rise when flows rise)
- Strong negative correlation (near -1): one rises while the other falls (often seen in ratio features)
- Near zero: weak linear relationship (not necessarily “useless,” but less directly aligned)

**Why this matters for the rest of the project:**
- Supports whether multivariate modeling could help later
- Helps avoid redundant features
- Guides interpretation of anomalies (e.g., anomalies in `n_flows` that also shift `n_bytes` are more meaningful)

---

## 4) Autocorrelation Analysis (ACF & PACF)

To formally analyze temporal dependencies and justify seasonal assumptions, the notebook computes **ACF (Autocorrelation Function)** and **PACF (Partial Autocorrelation Function)** on the `n_flows` series.

![ACF and PACF](grafikler/acfpacf.png)

**Purpose of this step:**
- Identify short-term memory in the signal
- Detect periodic patterns (especially daily cycles)
- Support the choice of seasonal parameters for statistical models (e.g., SARIMAX)

**Interpretation:**
- Significant spikes at low lags indicate strong short-term dependence.
- Repeating spikes around lag 24 (hours) confirm **daily seasonality**, which is typical for network traffic.
- PACF decay behavior suggests how many autoregressive terms may be reasonable.

This analysis directly motivates:
- Daily seasonality (`seasonal_period = 24`)
- Use of seasonal decomposition and SARIMAX as a baseline model

---

## 5) Seasonal Decomposition

The time series is decomposed using an additive model into:
- **Trend**
- **Seasonal**
- **Residual**

![Seasonal Decomposition](grafikler/Decomposition.png)

**Why decomposition matters:**
- Separates long-term evolution from recurring daily behavior
- Isolates irregular components (residuals), which are strong candidates for anomalies

**Component-level insight:**
- **Trend:** captures gradual changes in baseline traffic volume
- **Seasonal:** stable daily usage patterns (business hours vs. night)
- **Residuals:** irregular spikes and drops not explained by trend or seasonality

Residuals are later reused explicitly for anomaly analysis.

---

## 6) Residual Analysis

After decomposition, residuals are plotted independently to emphasize irregular behavior.

![Residuals](grafikler/residuals.png)

**Key observations:**
- Residuals fluctuate around zero as expected
- Large positive or negative deviations may indicate abnormal events
- Residual-focused views reduce false alarms caused by normal daily cycles

This step strengthens the rationale for:
- Residual-based anomaly detection
- Forecast-error–based anomaly scoring

---

## 7) Traffic Distribution by Day of Week

To understand weekly behavior, traffic is grouped by **day of week** and summarized via boxplots.

![Traffic Distribution by Day of Week](grafikler/Traffic%20Distribution%20by%20Day%20of%20Week%20(n_flows).png)

**What this reveals:**
- Clear differences between weekdays and weekends
- Higher and more stable traffic during working days
- Lower median and higher variability during weekends

This confirms that:
- Weekly structure exists on top of daily seasonality
- Context-aware anomaly interpretation is important (e.g., a spike on Sunday may be more suspicious than on Monday)

---

## 8) Working vs Non-working Day Comparison

The notebook explicitly labels days as **working** or **non-working** and compares average traffic levels.

![Average Traffic by Day Type](grafikler/Average%20Traffic%20by%20Day%20Type%20(Working%20vs%20Non-working).png)

**Insights:**
- Working days exhibit consistently higher traffic
- Non-working days show reduced baseline activity
- This separation helps avoid misclassifying expected low-traffic periods as anomalies

This analysis supports the modeling choice to:
- Focus on deviations relative to learned temporal structure
- Avoid naive global thresholds

---

## 9) Train–Test Split (Time-Aware)

Before modeling, the series is split **chronologically** into training and testing segments.

![Train Test Split](grafikler/traintestsplit.png)

**Important design choice:**
- No random shuffling
- Preserves causality and temporal order

**Why this is critical:**
- Reflects real deployment scenarios
- Prevents information leakage
- Ensures anomaly detection is evaluated on truly unseen future data

---

## 10) Statistical Baseline: SARIMAX

A **SARIMAX** model is trained as a classical forecasting baseline using:
- Autoregressive and moving-average terms
- Explicit daily seasonality

Model diagnostics and summary statistics are printed in the notebook.

![SARIMAX Output](grafikler/sarimax.png)

**Role of SARIMAX in this project:**
- Provides an interpretable statistical reference
- Establishes expectations for normal traffic behavior
- Serves as a comparison point for deep-learning models

While SARIMAX captures trend and seasonality well, it can struggle with:
- Highly non-linear patterns
- Sudden regime shifts

This motivates the use of LSTM-based models in the next stage.

---

## 11) LSTM Forecasting Model

After establishing a statistical baseline, the notebook introduces a **Long Short-Term Memory (LSTM)** network to model non-linear temporal dynamics in the `n_flows` series.

### Model Motivation
LSTM networks are well-suited for network traffic because:
- They capture long- and short-term temporal dependencies
- They handle non-linear patterns better than classical models
- They adapt well to evolving traffic behavior

### High-level Pipeline
1. Normalize the `n_flows` series using a scaler
2. Construct sliding windows (look-back sequences)
3. Train the LSTM on the training portion only
4. Generate forecasts on the test segment
5. Invert scaling for interpretability

---

## 12) LSTM Forecast vs. Actual Traffic

The following plot compares **actual traffic** and **LSTM forecasts** on the test interval.

![LSTM Forecast](grafikler/lstm%20forecast.png)

**Interpretation:**
- The LSTM closely follows the overall trend and daily oscillations
- Forecast deviations increase during volatile periods
- Persistent forecast errors often align with unusual traffic behavior

This comparison visually demonstrates that:
- The model learns the dominant structure of normal traffic
- Deviations between prediction and reality are meaningful signals

These deviations are explicitly leveraged for anomaly detection.

---

## 13) LSTM-Based Anomaly Detection

Anomalies are identified using the **forecast error**:
- Error = |Actual − Predicted|
- Errors above a defined threshold are flagged as anomalies

![LSTM Anomaly Detection](grafikler/lstmanomaly.png)

**Key points:**
- Red-highlighted regions indicate detected anomalies
- Anomalies correspond to sudden spikes or drops not explained by learned patterns
- Daily seasonality alone does not trigger false positives

**Why this approach works well:**
- The model internalizes normal behavior
- Only unexpected deviations are emphasized
- Thresholding on error is simple, interpretable, and effective

This makes the method suitable for real-world monitoring scenarios.

---

## 14) Training Dynamics and Loss Curve

The training process is monitored using the loss curve below.

![LSTM Loss Curve](grafikler/lstmlosscurve.png)

**Observations:**
- Rapid initial loss reduction indicates effective learning
- Smooth convergence suggests stable optimization
- No strong divergence between epochs, reducing overfitting concerns

The loss behavior confirms that:
- The model capacity is appropriate
- Training duration is sufficient
- Learned representations generalize to unseen data

---

## Summary of the Pipeline

This project demonstrates a complete anomaly detection workflow:

1. **Exploratory Analysis**
   - Traffic visualization
   - Correlation analysis
   - Weekly and daily behavioral patterns

2. **Time-Series Characterization**
   - ACF/PACF
   - Seasonal decomposition
   - Residual inspection

3. **Modeling**
   - SARIMAX as a statistical baseline
   - LSTM for non-linear forecasting

4. **Anomaly Detection**
   - Residual-based insights
   - Forecast-error–based anomaly scoring

---

## Key Takeaways
- Real-world network traffic exhibits strong daily and weekly structure
- Removing seasonality is critical for reliable anomaly detection
- LSTM models outperform purely statistical baselines in capturing complex dynamics
- Forecast-based anomaly detection provides a robust and interpretable solution

---

## Future Work
Possible extensions include:
- Multivariate LSTM models using additional traffic features
- Adaptive or dynamic anomaly thresholds
- Online / streaming anomaly detection
- Integration with alerting or dashboard systems

---

## References
- CESNET-TimeSeries24 Dataset
- Hyndman & Athanasopoulos, *Forecasting: Principles and Practice*
- Hochreiter & Schmidhuber, *Long Short-Term Memory*

---

## License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this code for academic and research purposes, provided that proper credit is given to the original author.

See the `LICENSE` file in this repository for full license details.

