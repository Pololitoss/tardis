# Tardis

Prédire le retard des trains à partir des données SNCF : nettoyage, visualisation, modèles et tableau de bord Streamlit.

Projet d'école (Epitech, 1re année) réalisé en équipe.

**Ma part** : préparation des données pour l'entraînement, comparaison et évaluation des modèles.

## Résultats

| Modèle | RMSE (min) | MAE (min) | R² |
|---|---|---|---|
| Référence | 5,14 | 3,87 | -0,52 |
| Régression linéaire | 2,84 | 1,98 | 0,49 |
| Random Forest (peu de colonnes) | 3,38 | 2,42 | 0,28 |
| **Random Forest (toutes les colonnes)** | **1,95** | **1,20** | **0,76** |
| XGBoost | 1,98 | 1,20 | 0,75 |

Ce que veulent dire ces mesures : [`metriques.md`](metriques.md).

## Contenu

| Fichier | Rôle |
|---|---|
| `tardis_eda.ipynb` | nettoyage et visualisation |
| `tardis_model.ipynb` | entraînement et évaluation |
| `tardis_dashboard.py`, `graph.py` | tableau de bord Streamlit |

## Lancer le projet

Le jeu de données et les modèles entraînés ne sont pas dans le dépôt. Le fichier attendu, `project_dataset.csv`, reprend la régularité mensuelle des TGV par liaison, publiée en open data par la SNCF (séparateur `;`).

```bash
pip install -r requirements.txt
# exécuter tardis_eda.ipynb, puis tardis_model.ipynb
streamlit run tardis_dashboard.py
```
