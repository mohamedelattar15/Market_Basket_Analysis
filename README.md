# 🛒 Market Basket Analysis — Analyse du Panier d'Achat

Analyse des associations de produits par **Market Basket Analysis** (analyse du panier) avec calcul des métriques **Support**, **Confidence** et **Lift**.

---

## 📂 Structure du projet

| Fichier | Description |
|---------|-------------|
| `groceries_long.csv` | Données source : 34 459 lignes, 7 835 transactions, 169 produits uniques |
| `Basket_analysis_mining.md` | Documentation DAX d'origine avec les formules et métriques |
| `Basket_Analysis.ipynb` | Notebook Jupyter reproduisant le code DAX en Python (9 cellules) |
| `basket_analysis_results.csv` | Résultat exporté : 9 126 paires de produits avec leurs métriques |
| `README.md` | Ce fichier |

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
pip install pandas numpy
```

### 2. Exécution du notebook

Lancer le notebook `Basket_Analysis.ipynb` dans VS Code ou Jupyter.

### 3. Résultat

Le fichier `basket_analysis_results.csv` est généré automatiquement avec les colonnes :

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

## 📈 Top associations (Support ≥ 0.3%, Lift ≥ 1.5)

| Produit 1 | Produit 2 | Support | Confidence | Lift |
|-----------|-----------|:-------:|:----------:|:----:|
| ham | processed cheese | 0.34% | 13.50% | **8.46** |
| flour | sugar | 0.50% | 28.26% | **8.45** |
| processed cheese | white bread | 0.49% | 30.40% | **7.11** |
| baking powder | sugar | 0.36% | 19.86% | **5.94** |
| bottled beer | liquor | 0.46% | 5.64% | **5.08** |

---

## 🐛 Correction appliquée

Problème : certains noms de produits contenaient les caractères `#` et `` ` ``, ce qui provoquait des erreurs dans les f-strings Python.

**Solution :** Nettoyage automatique des caractères problématiques avec conservation des caractères valides (`/`, `-`, etc.).

---

## 📝 Notes

- Les valeurs de **Support** et **Confidence** sont stockées en décimal (0–1) pour les calculs et affichées en pourcentage (0–100)
- Le **Lift** est stocké et affiché en valeur décimale
- L'encodage du CSV est UTF-8 avec BOM pour une compatibilité Excel
