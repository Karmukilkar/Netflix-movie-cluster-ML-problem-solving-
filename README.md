<div align="center">

# 📺🎬 Netflix Movies & TV Shows — Clustering Pipeline
**End‑to‑end preprocessing + clustering in one notebook**  
`preprocessing_for_Selected features.ipynb`

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](#)
[![scikit‑learn](https://img.shields.io/badge/scikit--learn-ML-orange)](#)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-brightgreen)](#)
[![License](https://img.shields.io/badge/License-MIT-informational)](#)

</div>

> **What this repo is about**  
> We take raw Netflix metadata and walk it through a **clean, reproducible clustering pipeline**: cleaning 🧹 → feature engineering 🧪 → encoding 🔤 → scaling 📏 → modeling 🤖 (K‑Means, Hierarchical, DBSCAN) → evaluation ✅ → 2D visuals via PCA 🎨.

---

## 🔎 Quick Glance 
- **Dataset:** `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`
- **Notebook:** `preprocessing_for_Selected features.ipynb`
- **Goal:** Group similar titles to uncover content patterns for discovery/recs.
- **Best Model (this run):** **K‑Means (k=3)** with the best overall cohesion/separation.
- **Key Engineered Features:** `content_age`, `duration_int`, `genre_count`, plus encoded `type` & `rating`.

---

## 🗂️ Table of Contents
- [Data & Columns](#-data--columns)
- [Full Pipeline — Step by Step](#-full-pipeline--step-by-step)
- [Models & Visuals](#-models--visuals)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Reproducibility](#-reproducibility)
- [Contributing](#-contributing)
- [License](#-license)
- [GitHub Repo](#-github-repo)

---

Open the notebook:
```bash
jupyter notebook "preprocessing_for_Selected features.ipynb"
```

---

## 📦 Data & Columns
**Input file:** `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`  
Core columns used end‑to‑end include:
- `type`, `rating`, `release_year`, `duration`, `listed_in`, `country`, `cast`, `director`, `date_added`, `description`

**Engineered / derived:**
- `date_added` → `added_year`, `added_month`, `added_day`
- `content_age` = `2025 - release_year`
- `duration_int` parsed from `duration` (e.g., `"90 min"` → `90`, `"3 Seasons"` → `3`)
- `genre_count` = number of comma‑separated genres in `listed_in`
- Encoded: `type_encoded`, `rating_encoded`

> ℹ️ *A small country normalization step maps variants like “United States of America” → “USA”.*

---

## 🧰 Full Pipeline — Step by Step

### 1) Import, Load, Inspect
- Load CSV, preview `.head()`, schema via `.info()`, stats via `.describe()`
- Null & duplicate scan: `df.isnull().sum()`, `df.duplicated().sum()`

### 2) Handle Missing & Inconsistent Data
- Parse `date_added` to datetime, **drop** rows where `date_added` is missing (ensures temporal features are correct)
- Impute `rating` with its **mode**
- Normalize select `country` values (e.g., “United States” → “USA”)

### 3) Feature Engineering
- Calendar features: `added_year`, `added_month`, `added_day`
- Title **age**: `content_age = 2025 - release_year`
- **Duration** numeric: `duration_int` via a small parser
- **Genre richness**: `genre_count` from `listed_in`

### 4) Exploratory Data Analysis (EDA)
- Distribution of **Movies vs TV Shows**
- Top ratings, titles added by year, **Top 10 genres**
- Correlation heatmap for numeric signals (`duration_int`, `content_age`, `genre_count`)

### 5) Encoding & Scaling
- `LabelEncoder` on `type` → `type_encoded`, on `rating` → `rating_encoded`
- Final **feature matrix** used for modeling:
  ```text
  [type_encoded, rating_encoded, duration_int, content_age, genre_count]
  ```
- `StandardScaler` to standardize feature ranges

### 6) Modeling
- **K‑Means:** k ∈ [2..10] via Elbow (inertia) + Silhouette sweep; final **k = 3**
- **Hierarchical (Agglomerative):** `n_clusters=3`, metric=`euclidean`, linkage=`ward`; dendrogram (Ward linkage) for intuition
- **DBSCAN:** initial `eps=1.5`, `min_samples=5`; reports discovered clusters and **noise points (-1)**

### 7) 2D Visuals (PCA)
- PCA (2 components) → scatter plots colored by cluster for **K‑Means**, **Hierarchical**, **DBSCAN**
- Helps verify separation and cluster structure at a glance

### 8) Evaluation
- **Silhouette Score** (↑ better), **Davies–Bouldin Index** (↓ better); inertia for K‑Means

---

## 🖼️ Models & Visuals
The notebook renders the following plots:
- **Elbow curve** for K selection
- **Silhouette curve** across `k`
- **PCA cluster scatter** for all three algorithms
- **Dendrogram** for hierarchical clustering
- EDA charts: distributions, top ratings, genres, titles/year

> *All visuals are generated inline inside the notebook.*

---

## 📈 Results

**Final summary from this run:**

| Clustering Method | Silhouette Score | Davies–Bouldin Index | Inertia | Noise Points |
|---|---:|---:|---:|---:|
| **K‑Means (k=3)** | **0.4250** | 1.0737 | ✓ | 0 |
| **Hierarchical (Ward, 3 clusters)** | 0.4186 | 1.0871 | N/A | 0 |
| **DBSCAN** | 0.4193 | **0.7527** | N/A | 16 |

**Takeaways**
- **K‑Means** offers the best overall cluster cohesion/separation for this feature set.
- **DBSCAN** surfaced **outliers/noise** effectively (16 points) and a low DB index on the clustered subset.
- **Hierarchical (Ward)** mirrored K‑Means structure but with slightly weaker separation in this run.

> 🔁 You can change features, scale, or algorithm params (e.g., `eps`, `min_samples`, linkage) to explore alternative structures.

---

## 📁 Project Structure
```
.
├─ preprocessing_for_Selected features.ipynb   # End‑to‑end pipeline (this repo's star ✨)
├─ NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv  # Input dataset (place here or in /data)
├─ requirements.txt                            # (Optional) pinned dependencies
└─ README.md                                   # You are here
```

---

## 🔬 Reproducibility

Create a `requirements.txt` (example):
```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
jupyter
```

Re‑run the notebook top‑to‑bottom. Key code blocks include:
- **Feature engineering helpers** (duration parser, age calculation)
- **Encoders & scaler** (`LabelEncoder`, `StandardScaler`)
- **Model loops** for Elbow & Silhouette across `k`

> 💡 Tip: If you change the **current year** in `content_age`, adjust it wherever `2025 - release_year` appears.

---

## 🤝 Contributing
PRs welcome! Please open an issue for significant changes to discuss what you’d like to improve (new features, visual polish, more metrics, or different datasets).

---

## 📜 License
MIT — do whatever you want, just keep the copyright and license.

---

## 🔗 GitHub Repo
**Repository:** https://github.com/<your-username>/<your-repo>
## 🔗 Conduct
**Linkedin:** www.linkedin.com/in/karthik-murugan-b1a14724a
**

