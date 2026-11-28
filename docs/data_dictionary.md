# Dictionnaire des données

Fichier source : `data/raw/diabetes.csv` — 768 lignes, 9 colonnes, aucune valeur `NaN` déclarée.

| Colonne | Description | Unité | Zéros invalides ? |
|---|---|---|---|
| `Pregnancies` | Nombre de grossesses | nombre | Non (0 = aucune grossesse) |
| `Glucose` | Glycémie (test de tolérance au glucose) | mg/dL | Oui (5 zéros) |
| `BloodPressure` | Pression artérielle diastolique | mm Hg | Oui (35 zéros) |
| `SkinThickness` | Épaisseur du pli cutané du triceps | mm | Oui (227 zéros) |
| `Insulin` | Insulinémie à 2 h | mu U/ml | Oui (374 zéros) |
| `BMI` | Indice de masse corporelle | kg/m² | Oui (11 zéros) |
| `DiabetesPedigreeFunction` | Score d'hérédité (antécédents familiaux de diabète) | score | Non |
| `Age` | Âge | années | Non |
| `Outcome` | Diagnostic : 1 = diabétique, 0 = non diabétique | binaire | Non |

## Fichier nettoyé

`data/processed/diabetes_nettoye.csv` contient les mêmes 9 colonnes, où les zéros invalides ont été remplacés par la médiane globale de chaque colonne (voir [methodology.md](methodology.md)). Il ne contient plus aucune valeur manquante.

## Variables dérivées (dans le notebook uniquement)

| Variable | Définition |
|---|---|
| `TrancheAge` | 21-30, 31-40, 41-50, 51-60, 60+ |
| `ClasseGlucose` | < 100, 100-125, 126-150, > 150 |
| `ClasseIMC` | < 25 (normal), 25-30 (surpoids), ≥ 30 (obésité) |
