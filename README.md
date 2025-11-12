# Student Performance Predictor (Kaggle Dataset)

## Project Overview
This project predicts **student math scores** using **Linear Regression** based on the Kaggle dataset *Students Performance in Exams*.  
The model uses numeric features (`reading score`, `writing score`) and encoded categorical features (`gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`) to predict math scores.  

Additionally, the project provides a **3D visualization** of the relationship between **reading score**, **writing score**, and **math score**.

---

## Dataset
- **File:** `StudentsPerformance.csv`  
- **Columns:**
  - `gender`
  - `race/ethnicity`
  - `parental level of education`
  - `lunch`
  - `test preparation course`
  - `math score`
  - `reading score`
  - `writing score`  

**Source:** [Kaggle: Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

> Place the CSV file in the same folder as the Python script.

---

## Requirements
Install Python libraries:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
