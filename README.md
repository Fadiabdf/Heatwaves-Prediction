# Prédiction des Canicules à J+1 en Australie
Ce projet implémente un système d'alerte précoce basé sur le Machine Learning pour prédire l'occurrence d'une canicule le lendemain (**horizon J+1**) à partir de données météorologiques historiques australiennes (dataset *weatherAUS*).

### Caractéristiques Principales :
- **Définition de la variable cible** : Création d'une variable binaire `HeatwaveTomorrow` basée sur un seuil de température maximale de 35°C.
- **Feature Engineering** : Création de variables clés telles que le réchauffement diurne (`TempIncrease`), l'indice de chaleur apparente (`HeatIndex`), des indicateurs de sécheresse de l'air (`VeryDry`), et la détection de nuits tropicales (`HotNight`).
- **Modélisation et Optimisation** : Évaluation de plusieurs algorithmes (Régression Logistique, Random Forest, Gradient Boosting, AdaBoost, LightGBM, XGBoost) et sélection de la meilleure architecture via une recherche par grille (GridSearchCV) optimisant le F1-score.
- **Gestion du Déséquilibre des Classes** : Utilisation d'un seuil de décision personnalisé (0.4) sur le modèle **XGBoost optimisé** afin de maximiser le Rappel (**93% de détection**) pour limiter au maximum les canicules non détectées.
- **Interprétabilité** : Analyse de l'importance des variables à l'aide de l'outil de théorie des jeux **SHAP**.
