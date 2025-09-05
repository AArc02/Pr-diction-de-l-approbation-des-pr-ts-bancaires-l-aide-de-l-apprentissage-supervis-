Prédiction d’approbation de prêts bancaires
objectif

Ce projet vise à développer un modèle de machine learning supervisé capable de prédire si une demande de prêt bancaire sera approuvée ou rejetée, à partir des données financières et personnelles des demandeurs.

Données

Le jeu de données utilisé contient :

Score de crédit

Revenu mensuel

Durée du prêt

Montant du prêt

Informations personnelles (emploi, statut familial, etc.)

Statut du prêt (Approved / Rejected)

Source : Kaggle – Loan Approval Prediction Dataset

⚙Méthodologie

Exploration des données (EDA)

Analyse des distributions et corrélations.

Gestion des valeurs manquantes.

Prétraitement

Encodage des variables catégorielles.

Normalisation des variables numériques.

Imputation des données manquantes.

Modélisation

Régression Logistique comme modèle de référence.

Random Forest comme modèle principal.

Évaluation

Métriques utilisées : Accuracy, F1-score, AUC-ROC.

Visualisation : matrice de confusion, courbe ROC.

Analyse des variables

Importance des caractéristiques clés influençant la décision.

Résultats

Régression Logistique :

Accuracy = 0.89

F1-score (prêts approuvés) = 0.75

AUC-ROC = 0.95

Random Forest :

Accuracy = 0.93

F1-score (prêts approuvés) = 0.83

AUC-ROC = 0.97

Le Random Forest est le modèle le plus performant.

Perspectives

Optimiser davantage le Random Forest (GridSearchCV / RandomizedSearchCV).

Tester des algorithmes plus avancés comme XGBoost ou LightGBM.
