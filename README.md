# Prédiction du Prix des Maisons — Ames Housing  
_Modélisation Machine Learning pour la prédiction des prix immobiliers_

---

## Description du projet

Ce projet vise à prédire les prix de vente des maisons du dataset **Ames Housing** (Kaggle) en utilisant plusieurs modèles de régression.  
Il suit un pipeline complet :

**EDA → Prétraitement → Feature Engineering → Modélisation → Évaluation → Soumission Kaggle**

Le dataset est chargé depuis :

- `data/train.csv`  
- `data/test.csv`  

> “Données d'entraînement : train.csv — Données de test : test.csv”

---

## Pipeline du projet

### **1. Analyse exploratoire des données (EDA)**

- Inspection des types, statistiques, valeurs manquantes  
- Analyse de la distribution de `SalePrice`  
- Corrélations et visualisations clés  
- Scatter plots des features importantes  

> “Distribution de SalePrice… Top 15 des caractéristiques corrélées…”

---

### **2. Prétraitement & Feature Engineering**

- Gestion avancée des valeurs manquantes  
- Encodage `LabelEncoder`  
- Création de nouvelles features :  
  - `TotalSF`  
  - `TotalBath`  
  - `TotalPorchSF`  
  - `HouseAge`  
  - `IsRemodeled`  
  - etc.

> “Nouvelles caractéristiques créées : TotalSF, TotalBath…”

---

### **3. Suppression des outliers**

- Exclusion des maisons avec `GrLivArea > 4000` et prix anormalement bas  

> “On retire les maisons avec une très grande surface mais un prix anormalement bas”

---

### **4. Modélisation**

Modèles testés :

- Régression Linéaire  
- Ridge  
- Arbre de Décision  
- Random Forest  
- Gradient Boosting  

> “Modèle : Régression Linéaire… Random Forest… Gradient Boosting”

---

### **5. Évaluation**

Métriques utilisées :

- RMSE (train, validation, cross-validation)  
- MAE  
- R²  
- Comparaison des modèles  

> “Comparaison des modèles… Meilleur modèle : …”

---

### **6. Soumission Kaggle**

- Entraînement final sur toutes les données  
- Export du fichier `submission.csv`  

> “Fichier submission.csv sauvegardé avec succès !”

---

## Structure du projet

```bash
├── data/
│   ├── train.csv
│   ├── test.csv
│
├── images/
│   ├── target_distribution.png
│   ├── feature_correlations.png
│   ├── feature_scatter.png
│   ├── missing_values.png
│   ├── model_comparison.png
│   ├── feature_importance.png
│   ├── predicted_vs_actual.png
│
├── resultats/
│   ├── submission.csv
│
├── house_price_prediction.ipynb
├── README.md

```

---

## Installation & Exécution

### **1. Cloner le projet**
```bash
git clone https://github.com/Tapiemene/house-price-prediction.git
cd house-price-prediction
```

### **2. Installer les dépendances**
```bash
pip install -r requirements.txt
```

### **3. Lancer le notebook**
```bash
jupyter notebook
```

## Modèles testés
```bash
| Modèle | Description |
| --- | --- |
| Régression Linéaire | Baseline |
| Ridge | Régularisation L2 |
| Arbre de Décision | max_depth=8 |
| Random Forest | n_estimators=200 |
| Gradient Boosting | n_estimators=300 |

```
## Meilleur modèle

Le meilleur modèle est automatiquement sélectionné selon la plus faible **RMSE de validation**.

> “Meilleur Modèle : … Meilleure RMSE : … Amélioration : …%”

### Visualisations incluses :

- Comparaison RMSE & R²  
- Importance des features (Random Forest)  
- Courbe Prédit vs Réel  

---

## Feature Engineering utilisé

Les nouvelles features incluent :

- `TotalSF`
- `TotalBath`
- `TotalPorchSF`
- `HouseAge`
- `RemodAge`
- `IsRemodeled`
- `HasPool`
- `HasGarage`
- `HasBasement`
- `HasFireplace`

> “Nouvelles caractéristiques créées : TotalSF, TotalBath…”

---

## Soumission

Le fichier final est généré via :

```python
submission.to_csv('resultats/submission.csv', index=False)
````
## Licence

Projet personel — libre d’utilisation pour l’apprentissage.

---

## Auteur

**Tapiemene**  

