# 📊 Atelier Machine Learning - Régression

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Projet d'apprentissage automatique axé sur les techniques de régression linéaire et polynomiale. Ce dépôt contient quatre ateliers pratiques explorant différents aspects de la régression à travers des cas d'usage réels.

## 📋 Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Datasets](#datasets)
- [Structure du projet](#structure-du-projet)
- [Installation](#installation)
- [Ateliers](#ateliers)
- [Technologies utilisées](#technologies-utilisées)
- [Résultats](#résultats)
- [Contributeurs](#contributeurs)

## 🎯 Vue d'ensemble

Ce projet explore les techniques de régression supervisée à travers quatre parties progressives :

1. **Exploration de données** - Analyse exploratoire et visualisation
2. **Régression linéaire simple** - Prédiction des salaires
3. **Régression linéaire multiple** - Prédiction des coûts d'assurance médicale
4. **Régression polynomiale** - Prédiction du PIB chinois

Chaque notebook illustre les étapes complètes d'un projet de ML : exploration, prétraitement, modélisation, évaluation et visualisation.

## 📁 Datasets

### 1. Salary Data (`Salary_Data.csv`)
- **Description** : Relation entre années d'expérience et salaire
- **Taille** : 32 observations
- **Variables** :
  - `YearsExperience` : Années d'expérience professionnelle
  - `Salary` : Salaire annuel (en USD)

### 2. Insurance (`insurance.csv`)
- **Description** : Coûts médicaux individuels facturés par l'assurance santé
- **Taille** : 1,340 observations
- **Variables** :
  - `age` : Âge du bénéficiaire
  - `sex` : Genre (male/female)
  - `bmi` : Indice de masse corporelle
  - `children` : Nombre d'enfants à charge
  - `smoker` : Statut fumeur (yes/no)
  - `region` : Région de résidence (northeast, northwest, southeast, southwest)
  - `charges` : Coûts médicaux (variable cible)

### 3. China GDP (`china_gdp.csv`)
- **Description** : Évolution du PIB chinois de 1960 à 2016
- **Taille** : 57 observations
- **Variables** :
  - `Year` : Année
  - `Value` : PIB en dollars courants

## 🗂️ Structure du projet

```
atelier1_ML-Regression/
├── README.md
├── data/
│   ├── Salary_Data.csv
│   ├── insurance.csv
│   └── china_gdp.csv
└── notebooks/
    ├── partie1.ipynb    # Exploration de données
    ├── partie2.ipynb    # Régression linéaire simple
    ├── partie3.ipynb    # Régression linéaire multiple
    └── partie4.ipynb    # Régression polynomiale
```

## 🚀 Installation

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Installation des dépendances

```bash
# Cloner le repository
git clone https://github.com/votre-username/atelier1_ML-Regression.git
cd atelier1_ML-Regression

# Créer un environnement virtuel (recommandé)
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

# Installer les bibliothèques requises
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Lancement des notebooks

```bash
jupyter notebook
```

Puis ouvrez les notebooks dans le dossier `notebooks/`.

## 📚 Ateliers

### Partie 1 : Exploration de données 🔍

**Objectif** : Comprendre les données et identifier les relations entre variables

**Contenu** :
- Chargement et aperçu des datasets
- Statistiques descriptives
- Visualisations (scatter plots, scatter matrix)

**Notebook** : [`partie1.ipynb`](notebooks/partie1.ipynb)

---

### Partie 2 : Régression linéaire simple 📈

**Objectif** : Prédire les salaires en fonction des années d'expérience

**Techniques appliquées** :
- Séparation train/test (80/20)
- Entraînement d'un modèle de régression linéaire
- Visualisation de la droite de régression
- Évaluation avec MSE, RMSE et MAE

**Notebook** : [`partie2.ipynb`](notebooks/partie2.ipynb)

**Résultats** :
```
MSE  : [Votre résultat]
RMSE : [Votre résultat]
MAE  : [Votre résultat]
```

---

### Partie 3 : Régression linéaire multiple 🏥

**Objectif** : Prédire les coûts d'assurance médicale avec plusieurs variables

**Pipeline complet** :
1. **Analyse exploratoire**
   - Distribution des variables numériques (histogrammes + KDE)
   - Répartition des variables catégorielles
   
2. **Prétraitement**
   - One-Hot Encoding des variables catégorielles
   - Calcul de la matrice de corrélation (Pearson)
   - Sélection des 3 variables les plus corrélées avec `charges`
   
3. **Feature Engineering**
   - Standardisation des features (StandardScaler)
   
4. **Modélisation**
   - Régression linéaire multiple
   - Visualisation prédictions vs valeurs réelles
   - Évaluation (MSE, RMSE, MAE)

**Notebook** : [`partie3.ipynb`](notebooks/partie3.ipynb)

**Variables sélectionnées** :
- `smoker_yes` (encodée)
- `age`
- `bmi`

---

### Partie 4 : Régression polynomiale 🇨🇳

**Objectif** : Comparer régression linéaire vs polynomiale pour le PIB chinois

**Approche** :
- Régression linéaire simple
- Régression polynomiale de degré 2
- Comparaison visuelle et quantitative (MSE, RMSE, MAE)
- Analyse de la courbure des données

**Notebook** : [`partie4.ipynb`](notebooks/partie4.ipynb)

**Comparaison des modèles** :
| Modèle | MSE | RMSE | MAE |
|--------|-----|------|-----|
| Linéaire | [Résultat] | [Résultat] | [Résultat] |
| Polynomiale (deg=2) | [Résultat] | [Résultat] | [Résultat] |

## 🛠️ Technologies utilisées

- **Python 3.8+** - Langage de programmation
- **pandas** - Manipulation et analyse de données
- **NumPy** - Calculs numériques
- **Matplotlib** - Visualisation de données
- **Seaborn** - Visualisation statistique avancée
- **scikit-learn** - Bibliothèque de Machine Learning
  - `LinearRegression` - Régression linéaire
  - `PolynomialFeatures` - Transformation polynomiale
  - `StandardScaler` - Standardisation
  - `train_test_split` - Séparation des données
  - Métriques : `mean_squared_error`, `mean_absolute_error`

## 📊 Résultats

Ce projet démontre :

✅ La méthodologie complète d'un projet de régression  
✅ L'importance du prétraitement (encoding, standardisation)  
✅ La sélection de features basée sur la corrélation  
✅ La comparaison de modèles linéaires vs non-linéaires  
✅ L'évaluation rigoureuse avec plusieurs métriques  

## 👥 Contributeurs

- [Votre Nom](https://github.com/votre-username)

## 📝 License

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 🤝 Contributions

Les contributions sont les bienvenues ! N'hésitez pas à :
- 🐛 Signaler des bugs
- 💡 Proposer de nouvelles fonctionnalités
- 🔧 Soumettre des pull requests

---

⭐ **N'hésitez pas à mettre une étoile si ce projet vous a été utile !**
