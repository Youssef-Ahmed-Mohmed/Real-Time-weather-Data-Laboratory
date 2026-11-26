# 🌦️ Real-Time Weather Data Laboratory

Reconstructing missing weather readings with **numerical methods** (interpolation & least-squares curve fitting), tested on two years of hourly weather data for Alexandria, Egypt.
---

## 📌 Overview

Sensors fail and data goes missing. This project simulates that problem: it hides known readings, estimates them with different numerical methods, and measures how close each estimate is to the real value. The result is a per-variable choice of the best method and a reusable reconstruction pipeline.

## 📊 Dataset

| Item | Value |
|---|---|
| Source | [Open-Meteo Historical Weather API](https://open-meteo.com/) (ERA5) |
| Location | Alexandria, Egypt (31.2001°N, 29.9187°E) |
| Period | 2024-01-01 → 2025-12-31 |
| Frequency | Hourly |
| Records | 17,544 rows × 8 columns |
| Missing values | 0 (clean ground truth for testing) |

**Variables:** temperature, relative humidity, dew point, precipitation, wind speed, sea-level pressure, cloud cover.

The data is fetched live from the API inside the notebook, so no manual download is needed.

## 🧮 Methods Implemented

| Method | Idea |
|---|---|
| **Linear** | Straight line between the nearest known points |
| **Lagrange** (barycentric) | One polynomial through several known neighbours |
| **Cubic Spline** | Smooth piecewise cubics (natural boundary conditions) |
| **Least Squares** | Quadratic fit `ŷ = ax² + bx + c` minimizing squared error |

Results are clipped to physical limits (humidity and cloud cover in 0–100, precipitation and wind speed ≥ 0).

## 🧪 Evaluation Approach

1. Hide **150 random gaps** of **1, 3, 6 and 12 hours** for every variable.
2. Run every method on the **same** hidden points (fixed seeds → reproducible).
3. Compare estimates with the true values using **MAE** and **RMSE**.
4. Sanity-test all methods on functions with known answers (linear, quadratic, cubic).
5. Pick the best method per variable by lowest average RMSE.

## 🔍 Key Findings (Temperature)

- Error grows with gap length for all methods: roughly **0.41–0.54 °C** at 1 h up to **2.05–2.79 °C** at 12 h.
- **1-hour gaps:** Least Squares is best (0.414 °C), with Linear close behind.
- **3–12 hour gaps:** Lagrange is most accurate (RMSE 0.631 / 1.085 / 2.047 °C for 3 / 6 / 12 h); Linear is weakest.
- For non-smooth variables (cloud cover, precipitation, pressure, dew point), Linear often wins because high-degree polynomials oscillate (**Runge's phenomenon**, demonstrated in the notebook).
- **No single method wins everywhere**, so the pipeline chooses a method per variable.
- Demo: after hiding 5% of temperature readings (891 values), the pipeline restored all of them with **RMSE ≈ 0.537 °C**.

## 🗂️ Notebook Structure

1. **Data Collection & Preprocessing:** API fetch, datetime conversion, duplicate/interval/range validation
2. **Interpolation Methods:** `fill_gaps()`, `make_gaps()`, RMSE/MAE experiments, Runge's phenomenon demo
3. **Least Squares Curve Fitting:** quadratic model added and compared against the other methods
4. **Testing & Evaluation:** error metrics, sanity tests, comparison tables, figures
5. **Interactive Dashboard:** pick a variable and method, then compare reconstruction accuracy (`ipywidgets`)

## ⚙️ Getting Started

**Requirements:** Python 3.9+

```bash
pip install pandas numpy scipy matplotlib requests ipywidgets jupyter
```

**Run:**

```bash
jupyter notebook Real_Time_Weather_Data_Laboratory.ipynb
```

Run all cells **top to bottom** (the dashboard at the end depends on earlier cells). An internet connection is required for the first data fetch. You can also open it directly in Google Colab.

## 📁 Generated Files

| File | Content |
|---|---|
| `original_weather_data.csv` | Cleaned original dataset |
| `interpolation_results.csv` | RMSE/MAE per variable, gap length and method |
| `evaluation_results.csv` | Summary metrics (MAE, RMSE, max error) |
| `evaluation_details.csv` | Every hidden reading: true vs estimated |
| `*.png` | RMSE vs gap length, gap reconstruction, Runge effect, MAE bars, true-vs-estimated |

## 🛠️ Tech Stack

Python · pandas · NumPy · SciPy · Matplotlib · ipywidgets · Open-Meteo API

## 📝 Notes & Limitations

- Evaluation uses artificial gaps on ERA5 reanalysis data; real sensor gaps may behave differently.
- Results are for a single location and a two-year window.
- Gaps at the very start or end of the data fall back to the nearest known value.

## 📄 License

Add your preferred license here (e.g., MIT).
