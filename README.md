# Project Survey : Prédiction du prix de la RAM

Projet réalisé dans le cadre du cours **Analyse et Algèbre Linéaire avec NumPy I** (2025/2026) à l'**Université Rose Dieng** (France - Sénégal), par **Ahmadoul Khadim Gueye**.

L'objectif est de savoir si l'on peut prédire le prix d'une barrette de RAM à partir de quelques caractéristiques techniques, en utilisant une **régression linéaire multiple** implémentée à la main avec NumPy (sans scikit-learn), via l'**Équation Normale**.

![Poster du projet](docs/poster.png)

## Motivation

Le prix de la RAM a fortement augmenté ces derniers temps, notamment à cause de l'IA. Ce projet étudie quelles caractéristiques influencent le plus le prix des barrettes.

## Question de recherche

> Peut-on prédire le prix d'une barrette de RAM ($) à partir de sa rapidité, de sa latence premier mot (ns) et de sa latence CAS (CL) ?

## Données

- **Fichier** : [`data/RamData.csv`](data/RamData.csv) (source : Kaggle / Google Dataset)
- **13 912 entrées brutes**, dont **1 885 observations exploitables** (prix renseigné et strictement positif, sans valeur manquante sur les variables du modèle)
- **Colonnes utilisées** :

| Variable      | Colonne d'origine                      | Rôle                |
| ------------- | -------------------------------------- | -------------------- |
| `Price`     | `Price` (ex. `$273.99`)            | Variable cible `y` |
| `Speed_MHz` | `Speed` (ex. `DDR5-6000`)          | `x₁`              |
| `FWL`       | `First Word Latency` (ex. `12 ns`) | `x₂`              |
| `CAS`       | `CAS Latency`                        | `x₃`              |

Les colonnes texte (`Price`, `Speed`, `First Word Latency`) sont nettoyées et converties en valeurs numériques dans le notebook.

### Exploration

![Prix en fonction des variables explicatives](scatter_exploratoire.png)

## Méthode

Le modèle s'écrit sous forme matricielle :

```
ŷ = Xb · θ
```

où `Xb` est la matrice des observations avec une colonne de biais (colonne de 1) et `θ` le vecteur des paramètres. Les paramètres optimaux sont obtenus directement grâce à l'**Équation Normale** :

```
θ* = (XbᵀXb)⁻¹ Xbᵀ y
```

- `y` : prix de la barrette ($)
- `x₁` : rapidité
- `x₂` : First Word Latency (ns)
- `x₃` : CAS Latency (CL)

Les données sont séparées en **80 % d'entraînement / 20 % de test** (`np.random.seed(42)`), et le modèle est évalué avec la **RMSE** et le coefficient de détermination **R²**, tous deux codés à la main.

## Résultats

### Coefficients estimés θ*

| Paramètre | Valeur       | Interprétation                                               |
| ---------- | ------------ | ------------------------------------------------------------- |
| θ₀       | +196.53 $    | Prix de base prédit lorsque toutes les variables sont nulles |
| θ₁       | +65.46       | Plus la RAM est rapide, plus le prix augmente                 |
| θ₂       | −43.11 $/ns | Une latence premier mot plus élevée fait baisser le prix    |
| θ₃       | +19.03 $/CL  | Une CAS latency plus élevée augmente légèrement le prix   |

### Qualité du modèle

| Métrique | Entraînement | Test     |
| --------- | ------------- | -------- |
| RMSE      | 460.62 $      | 375.01 $ |
| R²       | 0.2883        | 0.3219   |

En moyenne, le modèle se trompe d'environ **375 $** sur ses prédictions et explique environ **32 %** de la variance du prix sur l'ensemble de test.

![Valeurs réelles vs valeurs prédites](docs/resultats_regression.png)

## Limites et perspectives

- **Variables manquantes importantes** : la capacité totale (GB), le type de RAM (DDR4 / DDR5) et la marque influencent fortement le prix.
- **Faible pouvoir explicatif** : le R² montre que le modèle linéaire n'explique qu'environ 30 % de la variance, ce qui suggère une relation non linéaire.
- **Forte dispersion des prix** (de ~6 $ à plus de 10 000 $) : un modèle **log-linéaire** (prédire `log(prix)`) serait plus adapté.
- **Valeurs extrêmes** : quelques kits serveur à prix très élevé perturbent le modèle.
- **Extraction de la variable `Speed`** : l'expression régulière actuelle (`(\d+)`) récupère le premier nombre de la chaîne, soit le chiffre de la génération DDR (par exemple `5` pour `DDR5-6000`) et non la fréquence en MHz. Corriger l'extraction (par exemple avec `-(\d+)`) est une amélioration prioritaire.

**Pistes d'amélioration** : ajouter la capacité (GB) et le type DDR comme variables supplémentaires, tester une régression polynomiale ou log-linéaire, et filtrer les valeurs extrêmes.

## Structure du dépôt

```
Project_survey/
├── data/
│   └── RamData.csv              # Jeu de données
├── docs/           # Poster de présentation
│   ├── poster.png
│   └── resultats_regression.png
├── project_survey.ipynb         # Notebook : nettoyage, modèle, évaluation
├── scatter_exploratoire.png
└── README.md
```

## Exécution

1. Cloner le dépôt :

   ```bash
    cd Project_survey
   git clone https://github.com/khadimshiny2-beep/Project_survey.git
   ```
2. Installer les dépendances :

   ```bash
   pip install numpy pandas matplotlib jupyter
   ```
3. Ouvrir le notebook :

   ```bash
   jupyter notebook project_survey.ipynb
   ```

Le notebook charge le CSV depuis GitHub ; pour l'utiliser hors ligne, remplacer l'URL par le chemin local `data/RamData.csv`.

Vous pouvez aussi avoir une meilleure idee du projet en checkant le fichier. pptx dans le projet

## Technologies

Python · NumPy · pandas · Matplotlib

## Auteur

**Ahmadoul Khadim Gueye**, Université Rose Dieng (France - Sénégal)
