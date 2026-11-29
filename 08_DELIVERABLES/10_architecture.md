# 10. Architecture finale

## 10.1 Objectif

Cette section assemble les briques du projet en un schéma, de la source à la décision HSE. *Source : sujet, étape 8.*

## 10.2 Ce que nous avons fait

La figure 8, sur la page suivante, se lit de gauche à droite : les sources traversent les quatre couches du Data Warehouse, les tables MART alimentent l'analyse Python et le dashboard, qui servent les décisions du service HSE. L'archive HDFS, le suivi de la qualité et la gouvernance complètent la chaîne. *Source : `06_GOVERNANCE/lineage.csv` (36 liens) ; `11_ARCHITECTURE/faire_schemas.py`.*

**Tableau 21. Les composants de l'architecture**

| Composant | Outil | Rôle | Mise à jour |
|---|---|---|---|
| Base source | SQLite, SQL | Vérifier les sources, premiers KPI | À la demande |
| Data Warehouse | SQLite, Python (pandas) | Contrôler, modéliser, agréger | Un run complet à chaque livraison de sources |
| Archive | HDFS (Hadoop 3.3.6, Docker) | Conserver l'historique brut et les MART | Après chaque run |
| Analyse | Notebook Python (pandas, matplotlib) | Graphiques et interprétation | À la demande |
| Dashboard | Streamlit, une page | Afficher 3 KPI et 6 graphiques et la qualité des données | Lit la base à chaque ouverture |
| Suivi | Tables `dq_results`, `etl_run_log` | Tracer les contrôles et les runs | À chaque run |

Le tableau 21 montre des outils simples : SQLite suffit pour 5 315 lignes. *Source : `requirements.txt`. La mise à jour de l'archive est une proposition du groupe.*

![Architecture finale](../11_ARCHITECTURE/architecture_finale.png)

**Figure 8. Architecture finale du projet**

**Le dashboard.** Le dashboard est une application Streamlit, en une seule page, qui se lit de haut en bas. L'en-tête porte le titre, le groupe 8 et la période des données ; dessous, trois filtres : période, types de zone, équipes. Viennent ensuite les 3 KPI issus de la partie SQL : incidents par mois (Q05 bis), part d'incidents graves (Q06) et near-miss (Q07). Les six graphiques sont ceux de l'analyse exploratoire (section 8) : incidents par mois, répartition par gravité, top 10 des zones à risque, incidents par travailleur par rôle et par équipe, near-miss et incidents graves, observations UNSAFE et incidents graves par zone. Sous chaque titre, une mention indique le filtre qui agit : la période sur les incidents par mois et les near-miss, les types de zone sur le top 10 et sur les observations UNSAFE, les équipes sur la carte de chaleur ; les KPI et la répartition par gravité portent sur toute la période. Trois boutons exportent en CSV les données filtrées. La section « Qualité des données » termine la page : 10 règles sur 12 OK, 0 rejet, 2 alertes (DQ10 et DQ11) au jour de la soutenance, tableau des 12 règles, dernier run de l'ETL et explication des deux alertes. Le dashboard lit les tables MART et les tables de suivi ; il est en ligne à l'adresse https://port-safety.streamlit.app/ et, si la base n'existe pas au démarrage, il lance le pipeline pour la construire. Les figures 9 et 10 montrent le haut de la page et la section « Qualité des données ». *Source : `12_DASHBOARD/app.py`.*

![Dashboard, haut de la page](images/dashboard_haut.png)

**Figure 9. Le dashboard : en-tête, filtres, 3 KPI et premiers graphiques**

La figure 9 montre ce que le service HSE voit en ouvrant la page. Les trois filtres sont juste sous l'en-tête. Les trois cartes donnent 144,0 incidents par mois complet, 22,3 % d'incidents graves et 759 near-miss : ce sont les KPI 1, 2 et 4 de la section 9. La carte des incidents graves, en rose pâle, est celle qui doit attirer l'œil. Sous les cartes, le graphique « Incidents par mois » montre la moyenne de 144 en pointillé et octobre en gris, parce qu'il est incomplet. *Source : capture du dashboard ; `12_DASHBOARD/app.py`.*

![Dashboard, section Qualité des données](images/dashboard_qualite_cartes_tableau.png)

**Figure 10. La section « Qualité des données » : trois cartes et tableau des 12 règles**

La figure 10 montre l'état de la qualité des données au dernier run. Les trois cartes donnent : 10 règles sur 12 OK, 0 rejet et 2 alertes. Le texte sous la carte « Rejets » rappelle que les données officielles sont propres et que les contrôles sont prouvés par le script de test, qui injecte 11 anomalies et obtient 11 rejets tracés (section 5). Le tableau montre les 12 règles DQ01 à DQ12, ce que chacune contrôle et son statut en couleur : vert pour OK, orange pour une alerte. Deux règles sont en alerte : DQ10 (1 échec : la hausse de mai, +29,5 % par rapport à avril, au-dessus du seuil de 25 %) et DQ11 (40 échecs : les 40 engins ont un `home_area` qui ne correspond à aucune zone). La première est un signal à analyser, la seconde une limite des données (section 7). Depuis le 29 novembre 2026, DQ09 (fraîcheur) passe aussi en alerte, comme prévu en section 7.5 : les données s'arrêtent au 28 octobre. Le dashboard affiche alors 9 règles sur 12 OK et 3 alertes, et explique DQ09. *Source : capture du dashboard ; `12_DASHBOARD/app.py` ; `06_GOVERNANCE/data_quality_rules.csv` ; table `dq_results`.*

## 10.3 Pourquoi ces choix

Chaque brique répond à un besoin du service HSE. Le Data Warehouse donne des chiffres contrôlés. Les tables MART donnent des réponses directes aux quatre questions. Le dashboard les rend lisibles sans écrire de code. L'archive HDFS garde l'historique. Le suivi permet de savoir si l'on peut se fier aux chiffres du jour.

L'ordre des couches a aussi une raison de sécurité : plus on va vers la droite du schéma, moins les données sont sensibles. Les utilisateurs ne lisent que la dernière couche, qui ne contient que des agrégats (section 7).

## 10.4 Résultat

La chaîne complète se reconstruit en cinq commandes, listées en annexe B : construction de la base source, exécution du pipeline, tests, préparation de l'archive, lancement du dashboard. Le pipeline s'exécute en moins de 2 secondes. *Source : en-tête de chaque script ; table `etl_run_log`.*

## 10.5 Limites et hypothèses

- **Pas d'ordonnancement.** Le pipeline est lancé à la main. Aucun outil ne le déclenche automatiquement à l'arrivée de nouveaux fichiers. *Source : `README.md`, « Lancer le Data Warehouse ».*
- **Base du dashboard en ligne.** En ligne, la base est reconstruite au démarrage de l'application : le journal des runs ne contient alors que ce dernier run. *Source : `12_DASHBOARD/app.py`.*
- **Sécurité.** Les droits d'accès sont une politique écrite, non appliquée par SQLite ni par le cluster HDFS de démonstration (sections 6 et 7).
