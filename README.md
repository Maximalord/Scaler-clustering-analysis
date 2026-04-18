# 🚀 Scaler Learner Clustering & Salary Segmentation

## 📌 Overview
Analyzed learner salary data to uncover compensation patterns and segment professionals based on experience, role, and salary using clustering techniques.

This project focuses on identifying salary disparities, benchmarking career growth, and providing actionable insights for learners and platforms.

---

## 🎯 Problem Statement
Learners often lack clarity on:
- Whether they are underpaid or fairly compensated
- How their salary compares to peers with similar experience
- Which roles and companies offer better growth

This project aims to solve these using data-driven segmentation.

---

## 🛠️ Approach

### 1. Exploratory Data Analysis (EDA)
- Identified skewed salary distribution and outliers
- Analyzed relationships between experience, role, and compensation
- Cleaned inconsistent job roles using regex

### 2. Data Preprocessing
- Handled missing values (mean/KNN imputation)
- Normalized job roles and company data
- Feature engineering:
  - `years_experience`
  - `log_ctc`
  - experience bands

### 3. Manual Clustering
- **Designation Flag** → salary vs role-experience peers  
- **Class Flag** → salary vs role within company  
- **Tier Flag** → salary vs company average  

### 4. Unsupervised Learning
- Checked clustering tendency using nearest neighbor distance
- Used **Elbow Method → Optimal K = 4**
- Applied **K-Means Clustering**
- Validated using **Hierarchical Clustering**

---

## 📊 Key Insights

### 🔹 Salary ≠ Experience
- Professionals with ~10 years experience show **2x salary variation**
- Indicates strong impact of role and company

### 🔹 Underpaid Segment Identified
- Large group (~48K users) with:
  - ~8–9 years experience
  - Very low salary (~4–5 LPA)
- Indicates stagnation or low-growth roles

### 🔹 High Performers Stand Out
- Same experience but significantly higher salaries (~45 LPA)
- Likely due to better roles, companies, or skills

### 🔹 Seniority Alone Isn’t Enough
- 20+ years experience group not the highest paid
- Career growth matters more than tenure

---

## 📈 Clustering Results

| Cluster | Profile |
|--------|--------|
| Cluster 0 | Mid-level professionals (balanced salary & experience) |
| Cluster 1 | Senior professionals (high experience) |
| Cluster 2 | High performers (high salary, same experience peers) |
| Cluster 3 | Underpaid segment |

---

## 💡 Business & Career Recommendations

- Focus on **role and company selection**, not just experience
- Upskilling can significantly increase salary potential
- Identify underpaid segments for targeted career transitions
- Use clustering for personalized career guidance

---

## 🧰 Tech Stack

- Python (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn)
- Machine Learning (Scikit-learn)
- Clustering (K-Means, Hierarchical)

---

## 📁 Project Files

- `notebook.ipynb` → Full analysis
- `notebook.html` → Clean report version

---

## 🚀 Impact

This project demonstrates:
- Strong EDA and data cleaning skills
- Real-world application of clustering techniques
- Ability to translate data into actionable insights

---

## 📬 Let's Connect
If you're interested in data analysis, machine learning, or similar work, feel free to connect!