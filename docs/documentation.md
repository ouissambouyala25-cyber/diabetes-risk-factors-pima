# Documentation technique

## 1. Présentation

Ce projet analyse la Pima Indians Diabetes Database pour identifier les facteurs de risque du diabète chez les femmes et recommander une stratégie de prévention. Il a été réalisé dans le cadre du mini-projet du Groupe 7 (Santé publique), filière Informatique Décisionnelle et IA, EST Oujda, 2026/2027.

## 2. Objectifs

1. Explorer la population et la qualité des données.
2. Identifier les variables qui distinguent le mieux diabétiques et non-diabétiques.
3. Mesurer le lien entre l'âge et le risque.
4. Traiter les valeurs manquantes ou suspectes.
5. En déduire des recommandations pour une campagne de prévention.

## 3. Technologies

| Outil | Usage |
|---|---|
| Python 3.10+ | langage |
| pandas, numpy | manipulation des données |
| matplotlib, seaborn | visualisations |
| scipy | tests statistiques (Mann-Whitney, khi-deux, point-bisérial) |
| Jupyter | notebook interactif |

## 4. Organisation du dépôt

| Dossier / fichier | Rôle |
|---|---|
| `data/raw/` | données brutes, jamais modifiées |
| `data/processed/` | données nettoyées (généré par le notebook) |
| `notebooks/` | analyse complète |
| `figures/` | graphiques exportés en PNG (200 dpi) |
| `reports/` | rapport PDF final |
| `docs/` | documentation |

## 5. Structure du notebook

| Partie | Contenu |
|---|---|
| 0 | Imports et réglages (palette, dossier `figures/`) |
| 1 | Chargement des données |
| 2 | Répartition diabétiques / non diabétiques |
| 3 | Détection des zéros impossibles |
| 4 | Nettoyage : zéros → NaN → médiane globale |
| 5 | Comparaison des groupes (moyennes, boxplots) |
| 6 | Tests de Mann-Whitney |
| 7 | Corrélations (barres + matrice) |
| 8 | Âge : tranches, corrélation, khi-deux |
| 9 | Cumul glucose × IMC |
| 10 | Profils à cibler |
| 11 | Sauvegarde du fichier nettoyé |

## 6. Figures produites

| Fichier | Contenu |
|---|---|
| `01_repartition.png` | répartition du diagnostic |
| `02_zeros.png` | part de zéros par variable |
| `03_comparaison.png` | boxplots des 8 variables |
| `04_correlations.png` | corrélation avec le diagnostic |
| `04b_matrice_correlation.png` | matrice de corrélation |
| `05_age.png` | taux de diabète par tranche d'âge |
| `06_profils.png` | taux selon glucose et IMC |
| `07_profils_cibles.png` | taux selon les critères cumulés |

## 7. Installation et exécution

Voir le [README](../README.md#installation-et-exécution). Les chemins du notebook sont relatifs au dossier `notebooks/` : le lancer depuis ce dossier.

## 8. Résultats principaux

Voir le [README](../README.md#résultats-clés) et le [rapport PDF](../reports/Compte_rendu_Pima_Diabete.pdf).

## 9. Limites

- Population spécifique (femmes Pima, ≥ 21 ans).
- Insuline et pli cutané majoritairement imputés.
- Corrélation ≠ causalité.
- Échantillon de 768 patientes, seulement 27 de plus de 60 ans.

## 10. Pistes d'amélioration

- Imputation plus fine (KNN, imputation multiple) avec comparaison des résultats.
- Modèle prédictif (régression logistique, arbre de décision) avec validation croisée.
- Intervalles de confiance sur les taux par profil.
- Validation sur un autre jeu de données.

## 11. Équipe

Bouyala Ouissam, Benchinech Safae — encadrées par Pr. Taha-Amine Miri.
