# LiveProject1
📊 Bangalore Tech Salary Decoder | Python &amp; Pandas project analyzing 1,000+ Bengaluru tech professionals to uncover salary trends across roles, experience, skills, company types, and education using real-world data cleaning and exploratory data analysis.
# 📊 Bangalore Tech Salary Decoder

A data analytics project built using **Python** and **Pandas** to analyze salary trends across more than **1,000 Bengaluru tech professionals**. The project focuses on transforming messy HR-style data into meaningful business insights through data cleaning, preprocessing, exploratory data analysis (EDA), and reporting.

---

## 📌 Project Overview

This project analyzes compensation across different technology roles by examining factors such as:

* Job Role
* Years of Experience
* Company Type
* Technical Skills
* Education Tier
* Work Mode

The dataset intentionally contains inconsistent formatting and missing values, simulating real-world HR data that requires preprocessing before analysis.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Google Colab / Jupyter Notebook

---

## 📂 Project Workflow

### 1. Data Inspection

* Loaded the dataset
* Examined data types
* Identified missing values
* Checked duplicate records

### 2. Data Cleaning

* Renamed columns using snake_case
* Standardized job role variations
* Cleaned company type categories
* Standardized education tiers
* Parsed salary values from multiple formats into numeric LPA values
* Removed duplicate records

### 3. Exploratory Data Analysis

The project answers several business questions including:

* Salary distribution across job roles
* Experience vs salary growth for SDE Backend professionals
* Salary premium associated with technical skills
* Company type compensation comparison
* Identification of underpaid professionals using peer-group median salaries

### 4. Final Report

Generated a formatted console report summarizing:

* Median salaries by role
* Experience-based salary growth
* Skill premiums
* Company type comparison
* Most underpaid professionals
* Key business insights

---

## 📈 Key Findings

* Product Managers had the highest median compensation in the dataset.
* System Design showed the highest salary premium among evaluated technical skills.
* Unicorn companies offered significantly higher compensation than MNCs for SDE Backend professionals.
* Salary growth accelerated noticeably with increasing experience.

---

## 📁 Repository Structure

```text
.
├── LiveProject_Salary_Decoder.ipynb
├── bangalore_tech_salaries.csv
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install dependencies.

```bash
pip install pandas numpy
```

3. Open the notebook using Jupyter Notebook or Google Colab.

4. Run all cells from top to bottom.

---

## 📚 Skills Demonstrated

* Data Cleaning
* Data Wrangling
* Exploratory Data Analysis
* Business Analytics
* Pandas GroupBy Operations
* Custom Data Parsing
* Data Visualization (Console Reporting)
* Python Programming

---

## Acknowledgement

This project was completed as part of **The Unlox Academy Live Project** on salary analytics using synthetic Bengaluru tech salary data.

---

⭐ If you found this project interesting, feel free to star the repository.
