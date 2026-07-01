# 🏥 Hospital Data Analysis Project

## 📌 Project Overview

This project explores a healthcare dataset containing over **55,000 patient records** to identify trends in patient admissions, demographics, medical conditions, hospital billing, and insurance coverage.

The objective of the analysis was to apply data analytics techniques to transform raw healthcare data into meaningful insights that could support hospital administrators and healthcare stakeholders in making data-driven decisions.

---

## 🎯 Objectives

The project aims to:

- Analyze patient admission trends over time.
- Understand patient demographics.
- Identify the most common medical conditions.
- Compare billing amounts across different admission types and hospitals.
- Explore insurance provider distribution.
- Practice data cleaning, exploratory data analysis (EDA), and data visualization using Python.

---

## 📂 Dataset

The dataset contains **55,500 hospital patient records** with information such as:

- Patient ID
- Age
- Gender
- Blood Type
- Medical Condition
- Date of Admission
- Hospital
- Doctor
- Insurance Provider
- Billing Amount
- Admission Type
- Medication
- Test Results
- Hospital Location

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🔍 Project Workflow

### 1. Data Loading

- Imported required Python libraries.
- Loaded the healthcare dataset into Pandas.

### 2. Data Inspection

Performed:

- Dataset preview
- Data type inspection
- Statistical summary
- Missing value analysis

### 3. Data Preparation

Prepared the dataset by:

- Converting admission dates into datetime format.
- Extracting:
  - Year of Admission
  - Month of Admission
  - Month-Year of Admission

These new features made time-series analysis possible.

### 4. Exploratory Data Analysis (EDA)

The following analyses were conducted:

- Monthly patient admission trends
- Patient age distribution
- Gender distribution
- Top medical conditions
- Billing amount by admission type
- Insurance provider distribution
- Billing amount by hospital

---

## 📈 Key Insights

### Patient Admissions

- Monthly admissions generally ranged between **850 and 1,020 patients**.
- Admissions peaked during mid-2019 and mid-2020.
- A few months experienced noticeable declines, particularly in early 2021 and early 2022.

---

### Age Distribution

- Elderly patients (66+) represented the largest patient group.
- Young patients (0–17 years) represented the smallest proportion of admissions.

---

### Gender

- Female patients accounted for slightly more admissions than male patients.

---

### Medical Conditions

The most common medical conditions were:

- Hypertension
- Diabetes
- Obesity

Asthma had the lowest number of cases among the top conditions analyzed.

---

### Billing Analysis

- Billing amounts were relatively consistent across Emergency, Elective, and Urgent admissions.
- Median billing was approximately **25,000**.
- Some significant billing outliers were identified.

---

### Insurance Providers

The largest insurance providers by patient count were:

1. Medicare
2. UnitedHealthcare
3. Aetna
4. Cigna

---

### Hospital Comparison

Billing distributions across hospitals were generally similar, although some hospitals exhibited greater variability and more billing outliers.

---

## 📊 Visualizations

The project includes several visualizations, including:

- Line chart of monthly admissions
- Age group distribution
- Gender distribution
- Top medical conditions
- Billing amount boxplots
- Insurance provider comparison
- Hospital billing comparison

---

## 📁 Repository Structure

```
HospitalDataAnalysis/
│
├── Hospital Data Analysis Project.ipynb
├── Healthcare_Analysis_Dataset.xlsx
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🚀 Skills Demonstrated

This project demonstrates practical skills in:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Summaries
- Feature Engineering
- Python Programming
- Healthcare Data Analysis
- Storytelling with Data

---
