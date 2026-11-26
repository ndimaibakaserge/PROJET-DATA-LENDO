# Projet RH Analytics — DataLendo

Analyse SQL des effectifs, de la performance et du turnover pour le service RH de DataLendo.

## Structure du projet

```
RH DATA LENDO/
├── data/                       # CSV sources (telecharges depuis les liens Google Drive fournis)
│   ├── employes.csv
│   ├── departements.csv
│   ├── performances.csv
│   └── turnover.csv
├── scripts/
│   ├── load_db.py              # cree rh_data.db (SQLite) et charge les 4 CSV
│   └── run_all.py              # execute tous les scripts du dossier sql/ et exporte les resultats
├── sql/                        # une requete par question business (00 = enrichissement, 01-15 = questions)
├── output/                     # resultats de chaque requete (CSV) + dataset enrichi
├── rh_data.db                  # base SQLite generee (schema + donnees)
├── INSIGHTS.md                 # synthese des resultats et recommandations RH
└── README.md                   # ce fichier
```

## Tables sources

| Table | Colonnes | Description |
|---|---|---|
| `employes` | id_employe, nom, prenom, poste, departement_id, date_embauche, date_depart, salaire | 1 500 employés. `date_depart` NULL = employé actif. |
| `departements` | id_departement, nom_departement, manager, budget | 10 départements. |
| `performances` | id_performance, id_employe, date_evaluation, score, objectifs_atteints | 18 000 évaluations trimestrielles (12 par employé, de 2022-01-01 à 2024-10-01). |
| `turnover` | id_depart, id_employe, date_depart, type_depart, anciennete | 200 départs (= nombre d'employés avec `date_depart` renseignée dans `employes`), avec motif (volontaire/involontaire) et ancienneté au départ. |

## Comment reproduire l'analyse

```powershell
python scripts\load_db.py   # (re)cree rh_data.db a partir des CSV du dossier data/
python scripts\run_all.py   # execute les 16 scripts SQL et regenere le dossier output/
```

Prérequis : Python 3 (module `sqlite3` standard, aucune dépendance externe).

## Méthodologie et hypothèses

- **Moteur SQL** : SQLite (requêtes écrites en SQL standard, compatibles avec adaptation mineure vers PostgreSQL/MySQL — fonctions date `julianday`/`strftime` à remplacer par leurs équivalents si portage).
- **Date de référence pour l'ancienneté des employés actifs** : `2029-02-27`, soit la date de départ la plus récente observée dans les données (`turnover`/`employes`). Ce choix garantit qu'aucun événement enregistré ne se situe "dans le futur" par rapport à la date de référence. **Limite connue** : les dates d'embauche s'étalent sur 2019-2023 alors que les dates de départ vont jusqu'en 2029, un écart qui semble être un artefact du jeu de données synthétique plutôt qu'un horizon métier réel — voir la remarque dans `INSIGHTS.md` (question 5). Cette hypothèse est à valider avec le service RH avant toute utilisation opérationnelle.
- **"Cette année" (question 13, feedback)** : interprété comme **2024**, dernière année couverte par la table `performances` (2022-01-01 → 2024-10-01), indépendamment de la date de référence ci-dessus.
- **Segmentation de performance (question 14)** : seuils définis par **terciles du score moyen par employé** observés dans les données : Faible < 66, Moyen [66-82), Élevé ≥ 82. Voir la remarque méthodologique dans `INSIGHTS.md` sur l'effet de lissage dû à la moyenne sur 12 évaluations.
- **Turnover par département (question 3)** : calculé comme `nombre de départs / effectif historique total du département` (tous les employés ayant un jour appartenu au département, actifs + partis), et non sur l'effectif actif seul, afin de refléter un taux cumulatif comparable entre départements.
- **Salaire moyen par département (question 4)** : calculé sur les **employés actifs uniquement**, pour refléter la masse salariale courante plutôt qu'un historique incluant des salaires d'employés partis.
- **Cohorte d'embauche** : année de `date_embauche` (`strftime('%Y', date_embauche)`).

## Transformations (dataset enrichi)

Le script `sql/00_enrichissement.sql` crée la table `employes_enrichi` (exportée dans `output/employes_enrichi.csv`), qui ajoute aux données brutes :

| Colonne ajoutée | Calcul |
|---|---|
| `statut` | `Actif` si `date_depart` est NULL, sinon `Inactif` |
| `cohorte_embauche` | Année de `date_embauche` |
| `anciennete_annees` | `(date_depart ou date de référence − date_embauche) / 365.25` |
| `score_moyen` | Moyenne des scores de performance de l'employé (toutes évaluations) |
| `nb_evaluations` | Nombre d'évaluations reçues |
| `taux_objectifs_atteints_pct` | % d'évaluations où `objectifs_atteints = True` |
| `derniere_evaluation` | Date de la dernière évaluation reçue |
| `categorie_performance` | `Faible` / `Moyen` / `Eleve` / `Non evalue` (voir seuils ci-dessus) |
| `sans_feedback_cette_annee` | 1 si aucune évaluation en 2024, sinon 0 |

## Questions business → scripts SQL

| # | Question | Script | Résultat |
|---|---|---|---|
| 1 | Employés actifs actuellement | `sql/01_employes_actifs.sql` | `output/01_employes_actifs.csv` |
| 2 | Départs sur les 12 derniers mois | `sql/02_departs_12_derniers_mois.sql` | `output/02_departs_12_derniers_mois.csv` |
| 3 | Turnover le plus élevé par département | `sql/03_turnover_par_departement.sql` | `output/03_turnover_par_departement.csv` |
| 4 | Salaire moyen par département | `sql/04_salaire_moyen_departement.sql` | `output/04_salaire_moyen_departement.csv` |
| 5 | Employés avec +5 ans d'ancienneté | `sql/05_anciennete_plus_5_ans.sql` | `output/05_anciennete_plus_5_ans.csv` |
| 6 | Classement départements par performance trimestrielle | `sql/06_performance_moyenne_departement.sql` (+ détail `06b_...`) | `output/06_*.csv` |
| 7 | Top 10 employés sur 3 derniers trimestres | `sql/07_top10_employes_3_trimestres.sql` | `output/07_top10_employes_3_trimestres.csv` |
| 8 | Employés les moins performants et leur département | `sql/08_employes_moins_performants.sql` | `output/08_employes_moins_performants.csv` |
| 9 | Rétention moyenne par cohorte d'embauche | `sql/09_retention_par_cohorte.sql` | `output/09_retention_par_cohorte.csv` |
| 10 | Départements qui recrutent le plus | `sql/10_recrutement_par_departement.sql` | `output/10_recrutement_par_departement.csv` |
| 11 | Proportion départs volontaires vs involontaires | `sql/11_proportion_depart_volontaire_involontaire.sql` | `output/11_proportion_depart_volontaire_involontaire.csv` |
| 12 | Distribution des postes par ancienneté | `sql/12_distribution_postes_anciennete.sql` | `output/12_distribution_postes_anciennete.csv` |
| 13 | Employés sans feedback cette année | `sql/13_sans_feedback_cette_annee.sql` | `output/13_sans_feedback_cette_annee.csv` |
| 14 | Segmentation par niveau de performance | `sql/14_segmentation_performance.sql` | `output/14_segmentation_performance.csv` |
| 15 | Tableau résumé des KPIs par département et cohorte | `sql/15_kpis_departement_cohorte.sql` | `output/15_kpis_departement_cohorte.csv` |

## Livrables

- ✅ **Scripts SQL complets** : dossier `sql/` (16 fichiers : enrichissement + 15 questions, question 6 avec un détail supplémentaire).
- ✅ **Dataset enrichi** : `output/employes_enrichi.csv` (colonnes dérivées : ancienneté, score moyen, catégorie de performance, cohorte d'embauche).
- ✅ **Document Insights** : `INSIGHTS.md` (synthèse des résultats et recommandations RH).
- ✅ **README** : ce fichier (tables, transformations, hypothèses, méthodologie).
