# Document Insights — Analyse RH DataLendo

## Résumé exécutif

Sur un effectif total de **1 500 employés** (10 départements), **1 300 sont actuellement actifs** et **200 ont quitté l'entreprise**, soit un **taux de turnover global de 13,3 %**. La performance moyenne est stable autour de **74,5/100** sur l'ensemble des départements, avec un très faible écart entre eux (73,8 à 74,9). Les départs se répartissent presque à parts égales entre volontaires (49,5 %) et involontaires (50,5 %).

---

## 1. Effectifs actifs
**1 300 employés actifs** (86,7 % de l'effectif total) — `sql/01_employes_actifs.sql`

## 2. Départs sur les 12 derniers mois
**10 départs** sur la période de référence (voir hypothèse de date en section Méthodologie) — `sql/02_departs_12_derniers_mois.sql`

## 3. Turnover par département
| Département | Effectif historique | Départs | Taux de turnover |
|---|---|---|---|
| Direction Générale | 130 | 23 | **17,7 %** |
| Opérations | 150 | 23 | 15,3 % |
| Juridique | 161 | 24 | 14,9 % |
| Informatique | 159 | 23 | 14,5 % |
| Data & Analytics | 152 | 21 | 13,8 % |
| Marketing | 150 | 20 | 13,3 % |
| Service Client | 136 | 16 | 11,8 % |
| Finance | 139 | 16 | 11,5 % |
| Ressources Humaines | 164 | 18 | 11,0 % |
| Ventes | 159 | 16 | **10,1 %** |

➡️ **Direction Générale et Opérations** affichent le turnover le plus élevé ; **Ventes et RH** retiennent le mieux.

## 4. Salaire moyen par département (employés actifs)
| Département | Salaire moyen | Min | Max |
|---|---|---|---|
| Finance | 3 113 € | 915 | 4 935 |
| Direction Générale | 3 086 € | 811 | 4 980 |
| Service Client | 3 046 € | 955 | 4 938 |
| Juridique | 3 006 € | 875 | 4 988 |
| Informatique | 2 951 € | 802 | 4 999 |
| Ventes | 2 927 € | 818 | 4 980 |
| Ressources Humaines | 2 884 € | 926 | 4 982 |
| Data & Analytics | 2 753 € | 834 | 4 998 |
| Opérations | 2 711 € | 816 | 4 931 |
| Marketing | 2 691 € | 818 | 4 906 |

Salaire moyen global : **2 913 €**. Écart Finance/Marketing : ~422 €/mois.

## 5. Employés avec plus de 5 ans d'ancienneté
**1 314 employés sur 1 500** dépassent 5 ans d'ancienneté (détail : `output/05_anciennete_plus_5_ans.csv`).
⚠️ Ce chiffre très élevé découle directement de la date de référence utilisée (voir **Méthodologie — limite de la donnée**) : l'écart entre la fenêtre d'embauche (2019-2023) et la date de référence (2029) gonfle mécaniquement l'ancienneté calculée. À interpréter avec prudence tant que la date de référence réelle de l'entreprise n'est pas confirmée.

## 6. Performance moyenne trimestrielle par département
| Département | Score moyen |
|---|---|
| Opérations | 74,9 |
| Service Client | 74,7 |
| Data & Analytics | 74,7 |
| Finance | 74,6 |
| Ressources Humaines | 74,5 |
| Juridique | 74,5 |
| Ventes | 74,4 |
| Direction Générale | 74,4 |
| Informatique | 74,2 |
| Marketing | 73,8 |

Les écarts entre départements sont **très faibles (< 1,1 point)** : la performance est homogène dans l'organisation, aucun département ne se distingue significativement en bien ou en mal.

## 7. Top 10 employés — 3 derniers trimestres
| Employé | Département | Score moyen (3T) |
|---|---|---|
| Nom_493 | Direction Générale | 98,3 |
| Nom_1156 | Ressources Humaines | 97,3 |
| Nom_1009 | Data & Analytics | 96,0 |
| Nom_536 | Ventes | 95,0 |
| Nom_424 | Opérations | 95,0 |
| Nom_1366 | Opérations | 94,7 |
| Nom_852 | Marketing | 94,7 |
| Nom_549 | Ventes | 94,7 |
| Nom_1490 | Marketing | 94,3 |
| Nom_1466 | Direction Générale | 94,0 |

Liste complète : `output/07_top10_employes_3_trimestres.csv`

## 8. Employés les moins performants
Les 10 scores moyens les plus bas se situent entre **59,4 et 64,1**, répartis sur 6 départements différents (Informatique, Service Client, Ventes, Marketing, Opérations) — aucune concentration dans un seul département. Détail : `output/08_employes_moins_performants.csv`

## 9. Rétention moyenne par cohorte d'embauche
| Cohorte | Effectif | Encore actifs | Taux de rétention |
|---|---|---|---|
| 2019 | 280 | 245 | 87,5 % |
| 2020 | 288 | 246 | 85,4 % |
| 2021 | 331 | 293 | **88,5 %** |
| 2022 | 317 | 271 | 85,5 % |
| 2023 | 284 | 245 | 86,3 % |

Rétention stable autour de **86-88 %** quelle que soit la cohorte, sans tendance de dégradation dans le temps.

## 10. Recrutement par département
Ressources Humaines (164), Juridique (161), Ventes (159) et Informatique (159) ont recruté le plus sur la période ; Direction Générale (130) et Service Client (136) le moins.

## 11. Départs volontaires vs involontaires
- **Involontaire : 101 (50,5 %)**
- **Volontaire : 99 (49,5 %)**

Quasi-équilibre. Un taux de départs involontaires légèrement supérieur mérite un suivi (coût de remplacement, procédures RH).

## 12. Distribution des postes par ancienneté
| Poste | Effectif | Ancienneté moyenne | <2 ans | 2-5 ans | 5+ ans |
|---|---|---|---|---|---|
| Finance | 316 | 6,9 ans | 17 | 23 | 276 |
| Développeur | 314 | 7,0 ans | 15 | 19 | 280 |
| RH | 305 | 7,0 ans | 15 | 26 | 264 |
| Analyste | 290 | 7,2 ans | 8 | 20 | 262 |
| Manager | 275 | 6,9 ans | 11 | 31 | 233 |

Répartition homogène entre postes ; la majorité des effectifs (quel que soit le poste) a plus de 5 ans d'ancienneté (cf. remarque méthodologique du point 5).

## 13. Employés sans feedback cette année
**0 employé actif** n'a reçu de feedback en 2024 — couverture d'évaluation **à 100 %**. C'est un point positif : le processus trimestriel d'évaluation semble appliqué de façon systématique.

## 14. Segmentation par niveau de performance
| Catégorie | Effectif | % |
|---|---|---|
| Faible (<66) | 33 | 2,2 % |
| Moyen (66-82) | 1 409 | **93,9 %** |
| Élevé (≥82) | 58 | 3,9 % |

⚠️ Cette concentration à 93,9 % dans la catégorie "Moyen" est un effet statistique attendu : chaque score est une **moyenne de 12 évaluations trimestrielles**, ce qui lisse fortement la variabilité individuelle (effet de la loi des grands nombres). Seuls les employés avec un niveau de performance *soutenu* dans le temps (élevé ou faible sur la durée) sortent de la bande centrale. **Recommandation** : si l'objectif est d'identifier plus finement les hauts/bas potentiels, utiliser le score du dernier trimestre ou une segmentation par rang percentile plutôt que par seuils fixes.

## 15. Tableau résumé des KPIs par département et cohorte
Tableau complet (50 lignes : 10 départements × 5 cohortes) disponible dans `output/15_kpis_departement_cohorte.csv`, avec pour chaque croisement : effectif, actifs, salaire moyen, score moyen, ancienneté moyenne.

---

## Recommandations RH

1. **Cibler la rétention sur Direction Générale et Opérations** (turnover 17,7 % et 15,3 %), via des entretiens de départ structurés pour isoler les causes (managériales, salariales, charge de travail).
2. **Analyser l'écart salarial Finance/Juridique vs Marketing/Opérations** (jusqu'à ~420 €/mois) pour vérifier l'équité interne à poste équivalent.
3. **Revoir la grille de segmentation de performance** : le système actuel (seuils fixes sur score moyen) ne différencie que ~6 % des effectifs ; une approche par percentile ou sur le score du dernier trimestre identifierait mieux les talents à fort potentiel et les profils à accompagner.
4. **Investiguer le ratio quasi 50/50 départs volontaires/involontaires** : un taux de départs involontaires de 50,5 % est élevé et mérite un audit des causes (performance, fit, réorganisations) pour objectiver le coût de remplacement associé.
5. **Valider la cohérence calendaire des données** avant toute décision opérationnelle basée sur l'ancienneté (point 5) : faire confirmer par le service RH/IT la date de référence réelle, les dates de départ allant jusqu'en 2029 dans le jeu de données semblant être un artefact de génération plutôt qu'un horizon métier réel.
6. **Maintenir le processus d'évaluation trimestriel**, qui affiche une couverture de 100 % — bonne pratique à documenter et à pérenniser.

---

*Document généré à partir des scripts SQL du dossier `sql/` et du dataset enrichi `output/employes_enrichi.csv`. Voir `README.md` pour la méthodologie complète et les hypothèses retenues.*
