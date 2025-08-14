
<div align="center">

# 🎥 Netflix Movies & TV Shows Clustering
**An end-to-end pipeline for cleaning, feature engineering, and clustering Netflix content data.**  

</div>

## 📌 Overview
This repository contains a Jupyter Notebook — **`preprocessing_for_Selected features.ipynb`** — which walks through the **entire machine learning workflow** for clustering Netflix titles based on metadata.  
We cover **data preprocessing, feature extraction, model building, evaluation, and visualization**.

---

## 📂 Dataset
- **File:** `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`
- **Features:** type, rating, release_year, duration, listed_in, country, cast, director, date_added, description
- **Target:** No explicit labels — this is **unsupervised learning**.

---

## ⚙️ Steps Performed
1. **Data Loading & Inspection**  
   - Imported CSV into pandas DataFrame  
   - Checked null values & duplicates  

2. **Data Cleaning**  
   - Parsed dates (`date_added`)  
   - Imputed missing values (e.g., rating)  
   - Standardized country names  

3. **Feature Engineering**  
   - Extracted `added_year`, `added_month`, `added_day`  
   - Calculated `content_age = 2025 - release_year`  
   - Parsed numeric `duration_int`  
   - Counted number of genres (`genre_count`)  

4. **Encoding & Scaling**  
   - Applied Label Encoding for categorical features  
   - Standardized numerical features with StandardScaler  

5. **Clustering Models**  
   - **K-Means** — Tuned `k` using Elbow & Silhouette methods  
   - **Hierarchical Clustering** — Ward linkage, dendrogram visualization  
   - **DBSCAN** — Identified outliers/noise points  

6. **Dimensionality Reduction & Visualization**  
   - Applied PCA to reduce features to 2D  
   - Plotted clusters for all models  

7. **Evaluation Metrics**  
   - Silhouette Score  
   - Davies–Bouldin Index  
   - Inertia (for K-Means)

---

## 📊 Results Summary

| Model | Silhouette Score | DB Index | Noise Points |
|-------|----------------:|---------:|-------------:|
| **K-Means (k=3)** | **0.4250** | 1.0737 | 0 |
| Hierarchical | 0.4186 | 1.0871 | 0 |
| DBSCAN | 0.4193 | **0.7527** | 16 |

---

## 🚀 How to Run

```bash
# Clone repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook "preprocessing_for_Selected features.ipynb"
```

---

## 📁 Repository Structure

```
.
├── preprocessing_for_Selected features.ipynb   # Main notebook
├── NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv  # Dataset
├── requirements.txt                            # Dependencies
└── README.md                                   # Project documentation
```



## 📜 License
This project is licensed under the **MIT License**.

---

## 🔗 GitHub Repo
[Click here to view the repository](https://github.com/Karmukilkar/Netflix-movie-cluster-ML-problem-solving-)



