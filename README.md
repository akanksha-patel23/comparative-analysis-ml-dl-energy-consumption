# TITLE: 
		"Lightweight Models for Per-PC Energy Consumption Forecasting: 
			Comparative Study with ML and DL Approaches"

=>Comparative Study with Machine Learning and Deep Learning Approaches

## Problem Statement:
Energy consumption in campus computer laboratories is often unmanaged at the individual PC level, leading to unnecessary power wastage.  
This project aims to 'forecast per-PC energy consumption' using lightweight machine learning models and compare them against heavier deep learning models, focusing on the trade-off between 'prediction accuracy and computational efficiency'.

---

## Dataset Source:
- Source: Primary data collected through an automated Python-based telemetry script  
- Environment: College laboratory PCs / student systems  
- Number of systems: ~30 PCs/Laptops  
- Duration: ~25 days  
- Logging frequency: Every 5 minutes  
- Total records: ~23,000–25,000 entries  

### Features Collected:
- CPU usage (%)
- RAM usage (%)
- CPU frequency (MHz)
- Active process count
- Disk usage (%)
- Estimated power consumption (W)
- PC ON/OFF status
- Active/Idle status
- User and day type
- Timestamp (Date & Time)

---

## Machine Learning Models Used:
- Linear Regression (LR)
- Decision Tree (DT)
- Random Forest (RF)
- Gradient Boosting (GB)
- Support Vector Regression (SVR – RBF Kernel)

---

## Deep Learning Models Used:
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)

*(Implemented using TensorFlow/Keras with time-series windowing)*

---

## Evaluation Metrics:
Models were evaluated using =>
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Training time
- Inference time
- Model size (disk footprint)

---

## Key Findings:
- Tree-based ensemble models (RF, GB) achieved the highest predictive accuracy.
- Linear Regression also performed strongly due to clear data patterns.
- 'SVR emerged as the best lightweight model', offering a balance between accuracy and low computational cost.
- Deep learning models (LSTM, GRU) required significantly more resources and did not consistently outperform SVR on this dataset.
- The results confirm that 'lightweight models are suitable for small-scale, per-PC energy forecasting in resource-constrained environments'.

---

## Conclusion:
This study demonstrates that lightweight machine learning models can effectively forecast per-PC energy consumption without relying on heavy deep learning architectures, making them suitable for real-time and on-device deployment in campus laboratories.

---

## Tools & Technologies:
- Python
- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib, Seaborn

---

## Note:
This repository is part of an academic research project focused on energy-efficient computing and predictive modeling.

