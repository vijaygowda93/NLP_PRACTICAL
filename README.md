# 📊 Student Performance Analysis using Python

A complete **Exploratory Data Analysis (EDA)** project on student performance data using **Python, Pandas, Matplotlib, and Seaborn**.

This project analyzes student scores, identifies trends, visualizes relationships between subjects, and performs data cleaning including outlier removal.

---

# 🚀 Project Overview

This project includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Outlier Detection & Removal
- Statistical Analysis
- Data Visualization

The analysis is performed on a student performance dataset containing subject scores and demographic details.

---

# 📂 Dataset

Dataset Used: **StudentsPerformance.csv**

### Dataset Features

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch Type
- Test Preparation Course
- Math Score
- Reading Score
- Writing Score

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Development Environment |

---

# 📌 Features Implemented

## ✅ Data Preprocessing

- Checked missing values
- Removed duplicate records
- Cleaned inconsistent data
- Detected and removed outliers

---

## ✅ Exploratory Data Analysis

- Statistical summaries
- Correlation analysis
- Distribution analysis
- Relationship analysis between subjects

---

## ✅ Visualizations Included

- Scatter Plot
- Histogram
- Boxplot
- Heatmap
- Bar Chart
- Pie Chart
- Line Chart

---

# 📊 Sample Code

## Scatter Plot

```python
plt.figure(figsize=(12,7))

sns.scatterplot(
    x=df["math_score"],
    y=df["reading_score"],
    hue=df["grade"],
    palette="bright",
    s=120
)

plt.title("Math Score vs Reading Score", fontsize=20)
plt.xlabel("Math Score", fontsize=14)
plt.ylabel("Reading Score", fontsize=14)

plt.show()
