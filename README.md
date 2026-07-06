# 🚗 Employee Retention Analysis at Salifort Motors

## 📌 Project Overview

Employee attrition is a critical challenge that affects organizational productivity, recruitment costs, and employee morale. This project analyzes employee data from **Salifort Motors** to identify the factors contributing to employee turnover and build machine learning models capable of predicting whether an employee is likely to leave the company.

The project follows a complete data analytics workflow, including data cleaning, exploratory data analysis (EDA), feature engineering, predictive modeling, and business recommendations.

---

## 🎯 Business Problem

Salifort Motors is experiencing increased employee turnover and seeks to understand the underlying causes of attrition. The objective is to:

- Identify the key factors influencing employee turnover.
- Develop predictive models to classify employees who are likely to leave.
- Provide data-driven recommendations to improve employee retention.

---

## 📊 Dataset

The dataset contains information about **14,999 employees** and includes the following features:

| Feature | Description |
|---------|-------------|
| satisfaction_level | Employee satisfaction score |
| last_evaluation | Last performance evaluation score |
| number_project | Number of projects assigned |
| average_monthly_hours | Average monthly working hours |
| time_spend_company | Years spent at the company |
| Work_accident | Whether the employee had a work accident |
| left | Target variable indicating employee attrition |
| promotion_last_5years | Promotion status |
| Department | Employee department |
| salary | Salary category |

**Target Variable**

- **0** → Employee Stayed
- **1** → Employee Left

---

# 🛠️ Project Workflow

## 1. Data Cleaning

- Checked for missing values
- Removed duplicate records
- Validated data types
- Investigated potential outliers

---

## 2. Exploratory Data Analysis (EDA)

Performed extensive exploratory analysis to understand employee behavior and attrition patterns.

The analysis included:

- Employee satisfaction distribution
- Attrition rate
- Salary distribution
- Department-wise employee count
- Working hours analysis
- Project count analysis
- Years at company
- Correlation analysis
- Box plots and histograms

---

## 3. Feature Engineering

Prepared the dataset for machine learning by:

- Encoding categorical variables
- Creating training and testing datasets
- Scaling numerical features where appropriate

---

## 4. Machine Learning Models

Three classification models were developed and evaluated.

### Logistic Regression

Used as the baseline model.

### Decision Tree Classifier

Captured non-linear relationships and improved prediction performance.

### Random Forest Classifier

Built an ensemble of decision trees to improve robustness and predictive accuracy.

---

# 📈 Model Performance

| Model | Purpose |
|-------|---------|
| Logistic Regression | Baseline linear classifier |
| Decision Tree | Non-linear classification |
| Random Forest | Ensemble learning approach |

Among the evaluated models, **Random Forest achieved the best overall performance**, demonstrating superior predictive capability for employee attrition.

---

# 🔍 Key Insights

The analysis revealed several important factors associated with employee attrition:

- Employees with **low satisfaction levels** are significantly more likely to leave.
- Employees working **excessive monthly hours** exhibit higher attrition rates.
- Employees assigned **too many projects** show increased likelihood of leaving.
- Employees with approximately **four years of tenure** tend to leave more frequently.
- Salary level has a noticeable influence on employee retention.
- Departments exhibit varying levels of employee turnover.

---

# 💼 Business Recommendations

Based on the analysis, the following recommendations are proposed:

### Improve Work-Life Balance

Monitor employee workload and reduce excessive monthly working hours.

### Optimize Project Allocation

Distribute projects more evenly to avoid employee burnout.

### Enhance Career Growth

Provide promotion opportunities and clear career progression for experienced employees.

### Increase Employee Satisfaction

Conduct regular employee feedback surveys and address workplace concerns proactively.

### Strengthen Retention Programs

Develop targeted retention strategies for high-risk employees identified by predictive models.

---

# 🧰 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 📁 Repository Structure

```
salifort-motors-employee-retention-analysis/
│
├── data/
│   └── HR_capstone_dataset.csv
│
├── notebooks/
│   └── employee_retention_analysis.ipynb
│
├── images/
│   └── (visualizations)
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/salifort-motors-employee-retention-analysis.git
```

2. Navigate to the project directory

```bash
cd salifort-motors-employee-retention-analysis
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook

```bash
jupyter notebook
```

5. Open the notebook and run all cells.

---

# 📌 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Engineering
- Classification Modeling
- Model Evaluation
- Business Insights
- HR Analytics
- Machine Learning with Scikit-learn

---

# 📷 Sample Visualizations

The notebook includes visualizations such as:

- Employee Attrition Distribution
- Satisfaction Level Analysis
- Monthly Working Hours Distribution
- Project Count Analysis
- Department-wise Attrition
- Correlation Heatmap
- Feature Importance

---

# 📚 Course Information

This project was completed as part of the **Google Advanced Data Analytics Professional Certificate Capstone**.



## ⭐ If you found this project useful, consider giving it a star!