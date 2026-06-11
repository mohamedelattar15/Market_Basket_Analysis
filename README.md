# 🛒 Market Basket Analysis

Analysis of product associations using **Market Basket Analysis** with **4 different methods**.

---

## 📂 Project Structure

```
📦 Market-Basket-Analysis
├── 📁 00_Manual_DAX/               # Manual DAX replication in Python
│   ├── Basket_Analysis.ipynb
│   └── Basket_analysis_mining.md
├── 📁 01_Apriori/                  # Apriori algorithm (mlxtend)
│   ├── Basket_Analysis_Apriori_mlxtend.ipynb
│   └── basket_analysis_apriori_mlxtend.csv
├── 📁 02_FPGrowth/                 # FP-Growth algorithm (mlxtend)
│   ├── Basket_Analysis_FPGrowth_mlxtend.ipynb
│   └── basket_analysis_fpgrowth.csv
├── 📁 03_Cosine_Similarity/        # Cosine Similarity (scikit-learn)
│   ├── Basket_Analysis_Cosine_Similarity.ipynb
│   └── basket_analysis_cosine.csv
├── 📁 data/                        # Source data
│   └── groceries_long.csv
├── README.md
├── requirements.txt
└── .gitignore
```

| Method | Description |
|--------|-------------|
| **00_Manual_DAX** | Replicates DAX calculations (Support, Confidence, Lift) in pure Python |
| **01_Apriori** | Apriori algorithm via `mlxtend.frequent_patterns` |
| **02_FPGrowth** | FP-Growth algorithm via `mlxtend.frequent_patterns` |
| **03_Cosine_Similarity** | Cosine similarity via `scikit-learn` |

---

## 📊 Metrics

| Metric | Formula | Meaning |
|--------|---------|---------|
| **Support** | Count(X∩Y) / TotalTrans | Frequency of the pair in transactions |
| **Confidence** | Count(X∩Y) / Count(X) | Probability of buying Y given X |
| **Lift** | Support(X,Y) / (Support(X) × Support(Y)) | Strength of the association |

### Lift Interpretation

| Lift | Meaning | Action |
|------|---------|--------|
| < 1 | Negative correlation | Do not recommend together |
| = 1 | Independent | Random |
| 1 – 1.5 | Weak | Monitor |
| 1.5 – 2 | Good | Cross-recommendation |
| 2 – 5 | Strong | Bundle offer |
| > 5 | Very strong | Special promotion |

---

## 🚀 Usage

### 1. Prerequisites

```bash
pip install -r requirements.txt
```

### 2. Running the notebooks

Open the desired notebook in VS Code or Jupyter:

```bash
# Manual method
jupyter notebook "00_Manual_DAX/Basket_Analysis.ipynb"

# Apriori
jupyter notebook "01_Apriori/Basket_Analysis_Apriori_mlxtend.ipynb"

# FP-Growth
jupyter notebook "02_FPGrowth/Basket_Analysis_FPGrowth_mlxtend.ipynb"

# Cosine Similarity
jupyter notebook "03_Cosine_Similarity/Basket_Analysis_Cosine_Similarity.ipynb"
```

### 3. Results

Each notebook generates its own CSV result file in its folder:

| Column | Description |
|--------|-------------|
| `Product1` | First product (alphabetical order) |
| `Product2` | Second product |
| `Basket` | Formatted pair: `product1 → product2` |
| `Support %` | Frequency of the pair (percentage) |
| `Confidence P1 %` | Probability P1 → P2 (percentage) |
| `Confidence P2 %` | Probability P2 → P1 (percentage) |
| `Lift` | Strength of association |

---

## 🔬 Validation

The notebook includes a **cross-validation** cell that checks:

- ✅ Accuracy of Support, Confidence, and Lift
- ✅ Consistency: Support × TotalTrans = TransactionCount
- ✅ Alphabetical order Product1 < Product2
- ✅ No duplicates or inverse pairs (A→B / B→A)
- ✅ Rounding integrity (no premature rounding in calculations)

---

## 📈 Example results (Cosine Similarity)

| Product | Recommendation | Score |
|---------|---------------|:-----:|
| whole milk | yogurt | 0.0895 |
| whole milk | coffee | 0.0632 |
| whole milk | bread | 0.0621 |
| yogurt | whole milk | 0.0895 |
| yogurt | coffee | 0.0891 |
| yogurt | curd | 0.0843 |

---

## 📝 Notes

- **Support** and **Confidence** are stored as decimals (0–1) for calculations and displayed as percentages (0–100)
- **Lift** is stored and displayed as a decimal value
- CSV encoding is UTF-8 with BOM for Excel compatibility
