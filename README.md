<p align="center">
  <img src="assets/banner.png" alt="Zomato Restaurant Data Analysis - Ajim Mujawar" width="100%">
</p>

<h1 align="center">🍽️ Zomato Restaurant Data Analysis</h1>

<p align="center">
  <b>Data Science Internship Project — Cognifyz Technologies</b><br>
  Exploratory Data Analysis • Feature Engineering • Predictive Modeling
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
</p>

---

## 👤 Author

**Ajim Mujawar**
Data Science Intern — Cognifyz Technologies

## 📌 Project Overview

This repository contains my completed internship tasks (**Level 1, Level 2 and Level 3**) on the **Zomato Bangalore Restaurants** dataset. The project walks through the full data-science workflow: cleaning the raw data, exploring it statistically and visually, engineering new features, and building machine-learning models to predict restaurant ratings.

## 📊 Dataset

| Property | Details |
|---|---|
| **Name** | Zomato Bangalore Restaurants |
| **Source** | [Kaggle — himanshupoddar/zomato-bangalore-restaurants](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) |
| **File** | `zomato.csv` |
| **Size** | 51,717 rows × 17 columns |

**Columns:** `url`, `address`, `name`, `online_order`, `book_table`, `rate`, `votes`, `phone`, `location`, `rest_type`, `dish_liked`, `cuisines`, `approx_cost(for two people)`, `reviews_list`, `menu_item`, `listed_in(type)`, `listed_in(city)`

> ⚠️ The dataset is not included in this repo because of its size. Download `zomato.csv` from the Kaggle link above and place it in a `data/` folder (or update the path in the notebooks).

## 🧭 Tasks Completed

### 🟢 Level 1
| Task | Description |
|---|---|
| **Task 1 — Data Exploration & Preprocessing** | Dataset shape and info, missing-value check and heatmap, dropping nulls and duplicates, inspecting categorical columns |
| **Task 2 — Descriptive Analysis** | Mean, median and standard deviation of numeric columns, distribution of cuisines and restaurant types, top-10 cuisines chart |
| **Task 3 — Geospatial Analysis** | Top locations and cities by restaurant count, votes vs. ratings correlation and scatter plot, restaurant-type distribution. *(Latitude/longitude are not in the dataset, so location-based analysis was used instead.)* |

### 🟡 Level 2
| Task | Description |
|---|---|
| **Task 1 — Table Booking & Online Delivery** | Percentage of restaurants offering table booking and online ordering, average rating with vs. without table booking, online-delivery availability by price range |
| **Task 2 — Price Range Analysis** | Cost binned into Low / Medium / High / Very High / Luxury, most common price range, average rating per price range and per restaurant category |
| **Task 3 — Feature Engineering** | New features: name length, address length, number of cuisines, name word count, has-table-booking, has-online-delivery, cost-based and high-rated flags |

### 🔴 Level 3
| Task | Description |
|---|---|
| **Task 1 — Predictive Modeling** | Predicting restaurant rating from votes, cost, online order and table booking using Linear Regression, Decision Tree and Random Forest |
| **Task 2 — Customer Preference Analysis** | Cuisine vs. rating relationship, most popular cuisines by votes, cuisines rated 4.0 and above |
| **Task 3 — Data Visualization** | Rating histogram, count plot and box plot, top cuisines and cities by rating, cost vs. rating and votes vs. rating scatter plots, correlation heatmap |

## 🔍 Key Findings

- **Table booking is rare:** about **12.5%** of restaurants offer it, while about **58.9%** offer online ordering.
- **Table booking goes with higher ratings:** average rating of **4.14** with booking vs. **3.62** without.
- **Online ordering drops at the top end:** it is available at roughly 65–67% of Medium/High-priced restaurants, but only about **8.7%** of Luxury ones.
- **Most common price range:** Medium (19,205 restaurants), closely followed by Low (18,554).
- **Highest-rated category:** *Pubs and bars* (about 4.02 average rating).
- **Most popular cuisines by votes:** North Indian, Continental and Chinese.
- **Highest-rated cuisines:** Cantonese, African and Singaporean (small sample sizes).
- **Busiest areas:** BTM, HSR and Koramangala 5th Block have the most restaurants.
- **Votes vs. rating:** moderate positive correlation (**0.43**).

## 🤖 Model Results (Level 3 — Rating Prediction)

Features: `votes`, `approx_cost(for two people)`, `online_order`, `book_table` — 80/20 train-test split, `random_state=42`.

| Model | MAE ↓ | MSE ↓ | R² ↑ |
|---|---|---|---|
| Linear Regression | 0.2906 | 0.1429 | 0.2801 |
| Decision Tree | 0.1406 | 0.0657 | 0.6689 |
| **Random Forest** ✅ | 0.1488 | **0.0620** | **0.6877** |

**Random Forest performed best** on R² and MSE. The Decision Tree had a slightly lower MAE.

## 🛠️ Tech Stack

- **Language:** Python
- **Data handling:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** scikit-learn
- **Environment:** Jupyter Notebook

## 📁 Repository Structure

```
zomato-restaurant-analysis/
├── assets/
│   └── banner.png
├── data/
│   └── zomato.csv              # download from Kaggle (not included)
├── notebooks/
│   ├── Internship_Task_Level_1.ipynb
│   ├── Internship_Task_Level_2.ipynb
│   └── Internship_Task_Level_3.ipynb
├── reports/
│   ├── Internship Task Level 1.pdf
│   ├── Internship Task Level 2.pdf
│   └── Internship Task Level 3.pdf
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/zomato-restaurant-analysis.git
cd zomato-restaurant-analysis

# 2. (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Download zomato.csv from Kaggle and place it in data/

# 5. Launch Jupyter and open the notebooks
jupyter notebook
```

> The notebooks load the CSV from a local path. Change the `pd.read_csv(...)` line to `data/zomato.csv` before running.

## 📬 Connect With Me

**Ajim Mujawar**
- 💼 LinkedIn: _add your LinkedIn link_
- 🐙 GitHub: _add your GitHub link_

---

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
