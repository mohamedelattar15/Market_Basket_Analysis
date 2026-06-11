# 🛒 Market Basket Analysis — Analyse du Panier d'Achat

Analyse des associations de produits par **Market Basket Analysis** (analyse du panier) avec **4 méthodes** différentes.

---

## 📂 Structure du projet

```
📦 Market-Basket-Analysis
├── 📁 00_Manual_DAX/               # Méthode manuelle (réplication DAX)
│   ├── Basket_Analysis.ipynb
│   └── Basket_analysis_mining.md
├── 📁 01_Apriori/                  # Algorithme Apriori (mlxtend)
│   ├── Basket_Analysis_Apriori_mlxtend.ipynb
│   └── basket_analysis_apriori_mlxtend.csv
├── 📁 02_FPGrowth/                 # Algorithme FP-Growth (mlxtend)
│   ├── Basket_Analysis_FPGrowth_mlxtend.ipynb
│   └── basket_analysis_fpgrowth.csv
├── 📁 03_Cosine_Similarity/        # Similarité Cosinus (scikit-learn)
│   ├── Basket_Analysis_Cosine_Similarity.ipynb
│   └── basket_analysis_cosine.csv
├── 📁 data/                        # Données source
│   └── groceries_long.csv
├── README.md
├── requirements.txt
└── .gitignore
```

| Méthode | Description |
|---------|-------------|
| **00_Manual_DAX** | Réplication des calculs DAX (Support, Confidence, Lift) en Python pur |
| **01_Apriori** | Algorithme Apriori via `mlxtend.frequent_patterns` |
| **02_FPGrowth** | Algorithme FP-Growth via `mlxtend.frequent_patterns` |
| **03_Cosine_Similarity** | Similarité cosinus via `scikit-learn` |

---

## 📊 Métriques calculées

| Métrique | Formule | Signification |
|----------|---------|---------------|
| **Support** | Nb(X∩Y) / TotalTrans | Fréquence de la paire dans les transactions |
| **Confidence** | Nb(X∩Y) / Nb(X) | Probabilité d'acheter Y sachant X |
| **Lift** | Support(X,Y) / (Support(X) × Support(Y)) | Force de l'association |

### Interprétation du Lift

| Lift | Signification | Décision |
|------|---------------|----------|
| < 1 | Corrélation négative | Ne pas recommander |
| = 1 | Indépendant | Aléatoire |
| 1 – 1.5 | Faible | À surveiller |
| 1.5 – 2 | Bonne | Recommandation croisée |
| 2 – 5 | Forte | Offre packagée |
| > 5 | Très forte | Promotion spéciale |

---

## 🚀 Utilisation

### 1. Prérequis

```bash
pip install -r requirements.txt
```

### 2. Exécution des notebooks

Lancer le notebook souhaité dans VS Code ou Jupyter :

```bash
# Méthode manuelle
jupyter notebook "00_Manual_DAX/Basket_Analysis.ipynb"

# Apriori
jupyter notebook "01_Apriori/Basket_Analysis_Apriori_mlxtend.ipynb"

# FP-Growth
jupyter notebook "02_FPGrowth/Basket_Analysis_FPGrowth_mlxtend.ipynb"

# Cosine Similarity
jupyter notebook "03_Cosine_Similarity/Basket_Analysis_Cosine_Similarity.ipynb"
```

### 3. Résultats

Chaque notebook génère son propre fichier CSV de résultats dans son dossier :

| Colonne | Description |
|---------|-------------|
| `Product1` | Premier produit (ordre alphabétique) |
| `Product2` | Second produit |
| `Basket` | Paire formatée : `produit1 → produit2` |
| `Support %` | Fréquence de la paire (en pourcentage) |
| `Confidence P1 %` | Probabilité P1 → P2 (en pourcentage) |
| `Confidence P2 %` | Probabilité P2 → P1 (en pourcentage) |
| `Lift` | Force de l'association |

---

## 🔬 Validation

Le notebook contient une cellule de **validation croisée** qui vérifie :

- ✅ Exactitude du Support, Confidence et Lift
- ✅ Cohérence Support × TotalTrans = NbTransactions
- ✅ Ordre alphabétique Product1 < Product2
- ✅ Absence de doublons et de paires inverses (A→B / B→A)
- ✅ Intégrité des arrondis (pas d'arrondi prématuré dans les calculs)

---

## 📈 Exemple de résultats (Cosine Similarity)

| Produit | Recommandation | Score |
|---------|---------------|:-----:|
| whole milk | yogurt | 0.0895 |
| whole milk | coffee | 0.0632 |
| whole milk | bread | 0.0621 |
| yogurt | whole milk | 0.0895 |
| yogurt | coffee | 0.0891 |
| yogurt | curd | 0.0843 |

---

## 📝 Notes

- Les valeurs de **Support** et **Confidence** sont stockées en décimal (0–1) pour les calculs et affichées en pourcentage (0–100)
- Le **Lift** est stocké et affiché en valeur décimale
- L'encodage du CSV est UTF-8 avec BOM pour une compatibilité Excel
