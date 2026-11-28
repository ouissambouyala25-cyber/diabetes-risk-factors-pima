# Facteurs de risque du diabète chez les femmes

> Analyse de la **Pima Indians Diabetes Database** — Mini-projet, Groupe 7 « Santé publique »

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![License](https://img.shields.io/badge/License-MIT-green)

**Filière** : Informatique Décisionnelle et Intelligence Artificielle
**Établissement** : École Supérieure de Technologie, Université Mohammed Premier, Oujda
**Année universitaire** : 2026/2027

| | |
|---|---|
| **Réalisé par** | Bouyala Ouissam, Benchinech Safae |
| **Encadrant** | Pr. Taha-Amine Miri |

---

## Problématique

> Quels signaux simples permettent de repérer les femmes à risque de diabète, et à qui une campagne de prévention doit-elle s'adresser en priorité ?

Nous jouons le rôle de data analysts dans un centre de recherche en santé publique. Le jeu de données décrit 768 patientes de 21 ans et plus (8 mesures médicales + un diagnostic).

## Résultats clés

- **34,9 %** des patientes (268 sur 768) sont diabétiques.
- Des **zéros impossibles** (valeurs manquantes déguisées) touchent surtout l'insuline (374) et le pli cutané (227) ; ils sont remplacés par la médiane globale, sans utiliser le diagnostic.
- Le **glucose** est la variable la plus liée au diagnostic (corrélation 0,49), devant l'**IMC** (0,31) et l'**âge** (0,24).
- Le taux de diabète passe de **21,6 %** (21-30 ans) à **48,4 %** (31-40 ans).
- Les facteurs se cumulent : glucose ≥ 126 + IMC ≥ 30 + âge ≥ 30 → **76,1 %** de diabétiques.
- **Recommandation en deux temps** : prévention large (IMC ≥ 30 ou âge ≥ 30), puis dépistage prioritaire des profils cumulant les trois critères.

![Taux de diabète par tranche d'âge](figures/05_age.png)

## Structure du dépôt

```
diabetes-risk-factors-pima/
├── README.md                  ← vous êtes ici
├── LICENSE
├── requirements.txt           ← dépendances Python
├── .gitignore
├── data/
│   ├── raw/diabetes.csv                 ← données d'origine (non modifiées)
│   └── processed/diabetes_nettoye.csv   ← données après nettoyage
├── notebooks/
│   └── Notebook_Pima_Diabete.ipynb      ← analyse complète et reproductible
├── figures/                   ← graphiques générés par le notebook
├── reports/
│   └── Compte_rendu_Pima_Diabete.pdf    ← rapport final
└── docs/
    ├── documentation.md       ← documentation technique du projet
    ├── data_dictionary.md     ← dictionnaire des données
    └── methodology.md         ← méthodologie et choix statistiques
```

## Installation et exécution

```bash
# 1. Cloner le dépôt
git clone https://github.com/ouissambouyala25-cyber/diabetes-risk-factors-pima.git
cd diabetes-risk-factors-pima

# 2. (Recommandé) environnement virtuel
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Lancer le notebook
cd notebooks
jupyter notebook Notebook_Pima_Diabete.ipynb
```

Exécuter toutes les cellules régénère les graphiques dans `figures/` et le fichier `data/processed/diabetes_nettoye.csv`.

## Documentation

- [Documentation technique](docs/documentation.md)
- [Dictionnaire des données](docs/data_dictionary.md)
- [Méthodologie](docs/methodology.md)
- [Rapport complet (PDF)](reports/Compte_rendu_Pima_Diabete.pdf)

## Limites

- Population restreinte (femmes d'origine Pima, ≥ 21 ans) : résultats non généralisables.
- Insuline et pli cutané très incomplets, imputés par la médiane : à interpréter avec prudence.
- Les corrélations n'établissent pas de causalité.
- Échantillon modeste (768 patientes), peu de femmes de plus de 60 ans (n = 27).

## Source des données

Pima Indians Diabetes Database — National Institute of Diabetes and Digestive and Kidney Diseases (UCI / Kaggle).

## Licence

Code distribué sous licence [MIT](LICENSE).
