# CardioRisk GLM

Ce projet porte sur la modélisation statistique du risque cardio-vasculaire à partir de données médicales mauritaniennes, en utilisant la régression logistique et les modèles linéaires généralisés.

## Objectif du projet

L’objectif est d’analyser des données médicales collectées dans un contexte mauritanien afin de modéliser la probabilité de présence d’une maladie cardio-vasculaire chez un individu.

Le projet cherche à identifier les facteurs associés au risque cardio-vasculaire, notamment l’âge, l’indice de masse corporelle, le tabac, la pression artérielle, le LDL, l’adiposité et les antécédents familiaux.

## Méthodologie

Le travail suit une démarche statistique complète :

- Analyse descriptive des données
- Étude de la variable cible `CV`
- Ajustement d’un modèle de régression logistique
- Sélection du modèle avec AIC, BIC et déviance
- Interprétation des coefficients par les odds ratios
- Analyse des résidus
- Validation prédictive avec matrice de confusion, courbe ROC et AUC
- Choix d’un seuil optimal de classification

## Fichiers du projet

- `GLM.Rmd` : fichier R Markdown contenant le code et l’analyse statistique
- `CNC_Cardio_Vasc_Data.csv` : base de données médicale utilisée
- `Rapport.pdf` : rapport final du projet

## Outils utilisés

- R
- R Markdown
- Régression logistique
- Modèles linéaires généralisés
- Analyse ROC / AUC

## Sujet

Modélisation du risque cardio-vasculaire à partir de données médicales mauritaniennes par régression logistique.
