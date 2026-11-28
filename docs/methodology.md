# Méthodologie

Le notebook suit onze parties, regroupées ici en cinq étapes.

## 1. Exploration

Répartition du diagnostic : 500 non diabétiques (65,1 %) et 268 diabétiques (34,9 %). Les deux groupes sont assez équilibrés pour être comparés directement.

## 2. Nettoyage des données

**Problème** : aucune valeur `NaN`, mais de nombreux 0 biologiquement impossibles pour `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin` et `BMI`. Ce sont des valeurs manquantes déguisées.

| Variable | Zéros | Part |
|---|---|---|
| Insulin | 374 | 48,7 % |
| SkinThickness | 227 | 29,6 % |
| BloodPressure | 35 | 4,6 % |
| BMI | 11 | 1,4 % |
| Glucose | 5 | 0,7 % |

**Traitement** : 0 → `NaN` → médiane globale de la colonne.

**Choix important** : l'imputation n'utilise *pas* le diagnostic (pas de médiane par groupe). Sinon on injecterait la réponse dans les données et on gonflerait artificiellement l'écart entre diabétiques et non-diabétiques. `Pregnancies` n'est pas modifiée (0 est valide).

## 3. Comparaison des groupes

- Moyennes par groupe et écart relatif (%)
- Boxplots des 8 variables
- **Test de Mann-Whitney** (bilatéral) : adapté aux variables non normales. Toutes les variables sont significativement différentes (p < 0,05).
- Corrélation de chaque variable avec `Outcome` ; matrice de corrélation complète

## 4. Étude de l'âge

- Taux de diabète par tranche d'âge
- Corrélation point-bisériale âge / diagnostic : r = 0,24
- Test du khi-deux âge × diagnostic : χ² = 81,7 ; ddl = 4 ; p ≈ 7,7·10⁻¹⁷

Les 60+ ne comptent que 27 patientes : le taux de 25,9 % n'est pas interprétable.

## 5. Profils à cibler

Pour chaque critère simple, on mesure :
- l'**effectif** concerné,
- le **taux de diabète** dans ce profil (précision),
- la part des diabétiques **repérées** (couverture).

| Profil | Effectif | Taux de diabète | Diabétiques repérées |
|---|---|---|---|
| Ensemble | 768 | 34,9 % | 100 % |
| Glucose ≥ 126 | 297 | 59,3 % | 65,7 % |
| IMC ≥ 30 | 483 | 45,8 % | 82,5 % |
| Âge ≥ 30 | 372 | 49,5 % | 68,7 % |
| Glucose ≥ 126 et IMC ≥ 30 | 217 | 70,0 % | 56,7 % |
| Glucose ≥ 126, IMC ≥ 30, âge ≥ 30 | 134 | 76,1 % | 38,1 % |

Compromis couverture / précision → recommandation en deux temps (prévention large, puis dépistage ciblé).

## Reproductibilité

Tous les résultats sont déterministes (aucun tirage aléatoire). Les bibliothèques utilisées sont listées dans `requirements.txt`.
