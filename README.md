# Heart Failure Analysis

Projet programmation R(1) : Analyse des données sur les maladies cardiovasculaires (Heart Failure).

## Description

Ce projet vise à :

1. Explorer un dataset détaillant les caractéristiques des patients souffrant de maladies cardiovasculaires (MCV).
2. Identifier les facteurs de risque associés aux maladies cardiaques.
3. Réaliser une analyse exploratoire univariée, bivariée et multivariée.
4. Fournir des visualisations et statistiques pour mieux comprendre les tendances du dataset.

Le projet est développé avec **R et RStudio**.

---

## Contenu du projet

| Fichier | Description |
|---------|-------------|
| `HeartFailureAnalysis.Rmd` | Script R Markdown contenant l’importation des données, l’analyse exploratoire, la manipulation des données et la visualisation. |
| `heart.csv` | Dataset "Heart Failure Prediction Dataset" utilisé pour l’analyse. Disponible sur [Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction). |

---

## Workflow du projet

1. **Importation des données**  
   - Charger le fichier CSV dans R avec `read_csv()`.  
   - Renommer les colonnes pour plus de clarté.

2. **Analyse exploratoire**  
   - **Analyse univariée** : distribution des variables quantitatives (âge, MaxHR, etc.) et qualitatives (types de douleur thoracique).  
   - **Analyse bivariée** : relations entre deux variables quantitatives, ou entre variables qualitatives et quantitatives.  
   - **Analyse multivariée** : exploration simultanée de plusieurs variables avec visualisations adaptées (scatter plots, alpha pour dépression, etc.).

3. **Manipulation des données**  
   - Filtrage et comptage des occurrences selon certaines conditions.  
   - Calcul de ratios et regroupement par sexe ou autres critères.  
   - Sélection et affichage des valeurs extrêmes ou moyennes selon les besoins.

4. **Visualisation et rapport**  
   - Graphiques avec `ggplot2`.  
   - Tableaux avec `kable()`.  
   - Rapport final généré en HTML ou PDF via **Knit** dans RStudio.

---

## Installation et exécution

1. **Installer R et RStudio**  
   - Télécharger et installer [R](https://cran.r-project.org/).  
   - Télécharger et installer [RStudio](https://www.rstudio.com/products/rstudio/download/).

2. **Installer les packages nécessaires**  

Ouvrir RStudio et exécuter le code suivant :

```r
install.packages(c("tidyverse", "dplyr", "ggplot2", "readr", "knitr", "DT"))
