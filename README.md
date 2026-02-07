# 🌍 Analyse des Énergies Renouvelables et Croissance Économique

Ce projet propose une étude économétrique complète visant à analyser l'impact de la consommation d'énergies renouvelables sur le Produit Intérieur Brut (PIB). Le script est développé en **R** et utilise des modèles de régression linéaire ainsi que des tests de diagnostic rigoureux.

## 📋 Sommaire
- [Objectifs](#-objectifs)
- [Variables du Modèle](#-variables-du-modèle)
- [Méthodologie](#-méthodologie)
- [Installation et Dépendances](#-installation-et-dépendances)
- [Tests Économétriques](#-tests-économétriques)

## 🎯 Objectifs
L'étude cherche à quantifier la relation entre le développement durable et la performance économique. 
* Analyse descriptive des indicateurs macroéconomiques.
* Évaluation de la corrélation entre les variables.
* Estimation d'un modèle **Log-Linear**.
* Correction des biais (Hétéroscédasticité et Autocorrélation).

## 📊 Variables du Modèle
Les données sont extraites du fichier `mydata.xlsx` :
* **RE** : Consommation d'énergies renouvelables (Variable d'intérêt).
* **GDP** (PIB) : Indicateur de croissance économique (Variable dépendante, utilisée en log).
* **CO2** : Émissions de dioxyde de carbone.
* **IM** : Volume des importations.
* **INF** : Taux d'inflation.
* **UP** : Classification du revenu du pays (Variable binaire).

## 🛠 Méthodologie
Le script suit le flux de travail suivant :
1.  **Nettoyage** : Sélection des colonnes pertinentes et gestion des valeurs manquantes.
2.  **Visualisation** : Création d'une matrice de corrélation (`corrplot`) et graphiques de régression (`ggplot2`).
3.  **Estimation** : Modèle OLS (MCO) avec transformation logarithmique.
4.  **Diagnostic** : Tests de validité des hypothèses classiques.
5.  **Inférence Robuste** : Utilisation des erreurs-types de **Newey-West** pour corriger les résidus.



## 💻 Installation et Dépendances
Pour exécuter ce projet, vous devez disposer de **R** et **RStudio**. 
Les packages suivants sont requis :
```r
install.packages(c("dplyr", "ggplot2", "stargazer", "corrplot", 
                   "readxl", "AER", "lmtest", "sandwich"))
```
Tests Économétriques
Le projet inclut les tests de diagnostic essentiels pour valider la régression :

VIF : Détection de la multicolinéarité.

Breusch-Pagan : Test d'homoscédasticité des résidus.

Durbin-Watson : Test d'autocorrélation d'ordre 1.




