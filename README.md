# ✈️ Flights Dataset — Exploratory Data Analysis

## 📑 Table of Contents
- [🎯 Objective](#-objective)
- [📘 Project Description](#-project-description)
- [📊 Dashboard](#-dashboard)
- [💡 Observations and Key Insights](#-observations-and-key-insights)
  - [1. Air Traffic Trend Over Time](#1-air-traffic-trend-over-time)
  - [2. Seasonal Patterns in Air Travel](#2-seasonal-patterns-in-air-travel)
  - [3. Year with Highest Passenger Traffic](#3-year-with-highest-passenger-traffic)
  - [4. Monthly Passenger Behavior](#4-monthly-passenger-behavior)
  - [5. Yearly–Monthly Variations](#5-yearlymonthly-variations)
- [✅ Key Insights Summary](#-key-insights-summary)
- [🚀 How to Use](#-how-to-use)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 🎯 Objective
To analyze historical airline passenger data and understand **long-term trends**, **seasonal patterns**, and **monthly variations** in air traffic using visual exploration.

---

## 📘 Project Description
The **Flights dataset** records monthly totals of airline passengers (in thousands) from **1949 to 1960**.  
It is a classic time-series dataset widely used to demonstrate trend and seasonality analysis.

Each observation represents:
- A specific **year**
- A **month**
- The **number of airline passengers**

This project focuses on understanding how air travel evolved over time and identifying recurring seasonal behavior.

---

## 📊 Dashboard

| Plot | Description |
|------|--------------|
| ![flights_yearly_trend](images/flights_yearly_trend.png) | Year-wise total airline passengers |
| ![flights_monthly_trends](images/flights_monthly_trends.png) | Monthly passenger trends across years |
| ![flights_heatmap](images/flights_heatmap.png) | Heatmap of monthly and yearly passenger variations |

---

## 💡 Observations and Key Insights

### 1. Air Traffic Trend Over Time
- Airline passenger numbers show a **consistent upward trend** from 1949 to 1960.
- Growth accelerates noticeably in later years, indicating increasing adoption of air travel.

📊 **Insight:**  
Air travel demand increased steadily.

---

### 2. Seasonal Patterns in Air Travel
- Passenger counts peak during **mid-year months**, particularly **July and August**.
- The lowest passenger volumes occur in **January and February**.
- This seasonal pattern repeats consistently every year.

📊 **Insight:**  
Air travel exhibits strong **seasonality**, likely due to summer holidays and favorable weather.

---

### 3. Year with Highest Passenger Traffic
- **1960** recorded the **highest overall passenger volume**.
- Nearly every month in 1960 surpasses corresponding months in earlier years.

📊 **Insight:**  
Passenger growth is cumulative and peaks at the end of the observed time range.

---

### 4. Monthly Passenger Behavior
- **July and August** are consistently the busiest months.
- **Winter months** show reduced travel across all years.
- Seasonal peaks become more pronounced over time.

📊 **Insight:**  
Monthly patterns remain stable even as overall traffic grows.

---

### 5. Yearly–Monthly Variations
- The heatmap shows a clear gradient from lighter to darker shades over time.
- Seasonal peaks intensify in later years, suggesting **multiplicative seasonality**.
- Both trend and seasonality act together rather than independently.

📊 **Insight:**  
The dataset demonstrates a classic **trend + seasonality** time-series structure.

---

## ✅ Key Insights Summary

| Aspect | Insight |
|------|---------|
| **Long-term Trend** | Continuous growth in air travel |
| **Seasonality** | Strong summer peaks, winter lows |
| **Peak Year** | 1960 |
| **Busiest Months** | July and August |
| **Time-Series Pattern** | Trend + seasonality combined |

---
```
eda-flights-python/
├── README.md
├── notebooks/
│   └── EDA-Flights.ipynb
├── images/
│   ├── flights_yearly_trend.png
│   ├── flights_monthly_trends.png
│   └── flights_heatmap.png
└── requirements.txt
```
---

## 🚀 How to Use
1. Clone this repository.  
2. Navigate to the `notebook/` folder.  
3. Open the `.ipynb` files using **Jupyter Notebook**.  
4. Explore the jupyter file for deeper analysis.  

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)