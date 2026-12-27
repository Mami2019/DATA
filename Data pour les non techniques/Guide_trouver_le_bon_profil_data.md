> SENSITIVITY : INTERNAL

# Trouver le bon profil data pour une offre

**Public :** commerciaux et ingénieurs d'affaires, sans connaissances techniques.

**Objectif :** lire une offre data, identifier le métier recherché, évaluer un CV et mener un premier échange avec un candidat.

Pour les notions de base (pipeline, Data Warehouse, BI, Big Data) et le glossaire, voir [Data pour les non techniques](Data_pour_les_non_techniques.md).

## Sommaire

1. [La méthode en 5 étapes](#1-la-méthode-en-5-étapes)
2. [Décoder une offre](#2-décoder-une-offre)
3. [Les fiches profils](#3-les-fiches-profils)
4. [Les compétences proches](#4-les-compétences-proches)
5. [Évaluer le niveau d'expérience](#5-évaluer-le-niveau-dexpérience)
6. [Lire un CV data](#6-lire-un-cv-data)
7. [Mener le premier échange](#7-mener-le-premier-échange)
8. [La grille de comparaison](#8-la-grille-de-comparaison)
9. [Trois offres analysées](#9-trois-offres-analysées)
10. [Présenter le profil au client](#10-présenter-le-profil-au-client)
11. [Répondre aux objections du client](#11-répondre-aux-objections-du-client)
12. [La check-list avant envoi](#12-la-check-list-avant-envoi)

## 1. La méthode en 5 étapes

1. **Lire les missions** avant le titre et la liste d'outils. Ce sont elles qui révèlent le vrai métier.
2. **Identifier le métier** avec le tableau de la section 2.
3. **Trier les compétences** : 3 à 5 obligatoires au maximum, le reste en « souhaité ». Faire valider ce tri par le client.
4. **Comparer les CV** avec la grille de la section 8.
5. **Échanger avec le candidat** avec la trame de la section 7 et les questions des fiches profils, puis le présenter au client.

## 2. Décoder une offre

### Les verbes révèlent le métier

| L'offre dit surtout... | Métier probable |
|---|---|
| Construire, alimenter, automatiser, industrialiser des flux | Data Engineer |
| Développer des rapports, modéliser le décisionnel, alimenter un Data Warehouse | Développeur BI |
| Analyser, suivre des indicateurs, faire des recommandations | Data Analyst |
| Prédire, entraîner des modèles, segmenter, détecter | Data Scientist |
| Préparer et documenter des données pour l'analyse, avec SQL et dbt | Analytics Engineer |
| Déployer des modèles, les surveiller, automatiser leur mise à jour | Machine Learning Engineer |
| Contrôler la qualité, documenter, faire appliquer les règles de gouvernance | Data Steward |
| Concevoir, définir la cible, choisir les technologies, établir des normes | Data Architect |
| Cadrer, prioriser, animer, recueillir les besoins | Chef de projet data ou Product Owner |

### Les outils donnent un indice

| Outils cités ensemble | Métier probable |
|---|---|
| Python, Spark, Airflow, cloud | Data Engineer |
| Talend ou Informatica, SQL, Data Warehouse | Data Engineer ou développeur BI (ETL) |
| SSIS, SSAS, SSRS, Power BI | Développeur BI, environnement Microsoft |
| SQL, Excel, Power BI ou Tableau | Data Analyst |
| SQL, dbt, Snowflake ou BigQuery | Analytics Engineer |
| Python, Docker, Kubernetes, MLflow | Machine Learning Engineer |
| Collibra, Informatica, catalogue de données | Data Steward |
| Python, scikit-learn, TensorFlow ou PyTorch, statistiques | Data Scientist |

> **Attention :** SQL et Python apparaissent dans presque toutes les offres data. À eux seuls, ils ne permettent pas d'identifier un métier.

### Quand l'offre mélange plusieurs métiers

Posez cette question au client : **« Si la personne ne pouvait réussir qu'une seule mission dans les trois premiers mois, laquelle serait-ce ? »** La réponse indique le métier principal.

## 3. Les fiches profils

Pour chaque question, vous n'avez pas à juger la technique. Vérifiez que la réponse est **concrète, claire et liée à un projet réel**. En cas de doute, demandez l'avis d'un consultant technique.

### Data Engineer

- **En une phrase :** rend les données disponibles, fiables et à l'heure.
- **À chercher sur le CV :** SQL, Python ou Scala, Spark ou un outil ETL, ordonnancement, cloud
- **Question 1 :** « Décrivez un pipeline que vous avez construit, de la source à l'arrivée. »
  - *Bon signe :* cite les sources, les outils, le volume, la fréquence et son propre rôle
- **Question 2 :** « Que se passe-t-il quand un traitement échoue la nuit ? »
  - *Bon signe :* parle d'alertes, de relance, de journaux (logs) et de contrôles de qualité
- **À vérifier :** a-t-il créé les jobs lui-même ou seulement surveillé leur exécution ?

### Développeur BI

- **En une phrase :** construit le système décisionnel et les rapports utilisés par les métiers.
- **À chercher sur le CV :** SQL, un outil ETL, modélisation (schéma en étoile), Power BI ou Qlik
- **Question 1 :** « Quel rapport avez-vous créé, pour qui, et à quoi servait-il ? »
  - *Bon signe :* connaît les utilisateurs et les décisions prises grâce au rapport
- **Question 2 :** « Que faites-vous si un rapport est trop lent ? »
  - *Bon signe :* parle du modèle de données, des requêtes ou de la réduction du volume chargé
- **À vérifier :** est-il à l'aise sur l'alimentation des données, sur les rapports, ou sur les deux ?

### Data Analyst

- **En une phrase :** fait parler les données pour répondre à une question métier.
- **À chercher sur le CV :** SQL, Excel, outil de visualisation, connaissance d'un secteur
- **Question 1 :** « Racontez une analyse qui a changé une décision. »
  - *Bon signe :* décrit la question de départ, le résultat et l'action qui a suivi
- **Question 2 :** « Comment vérifiez-vous qu'un chiffre est juste ? »
  - *Bon signe :* compare plusieurs sources et échange avec les équipes métiers
- **À vérifier :** sait-il expliquer simplement ? S'il est clair avec vous, il le sera avec les métiers.

### Data Scientist

- **En une phrase :** crée des modèles pour prédire, classer ou détecter.
- **À chercher sur le CV :** Python ou R, statistiques, Machine Learning, projets menés jusqu'au bout
- **Question 1 :** « Quel problème votre modèle devait-il résoudre, et comment avez-vous mesuré son efficacité ? »
  - *Bon signe :* donne une mesure et la compare à la situation de départ
- **Question 2 :** « Le modèle a-t-il été utilisé en conditions réelles ? »
  - *Bon signe :* distingue clairement un test, un prototype et une mise en production
- **À vérifier :** a-t-il une expérience en entreprise, ou seulement des projets de formation ?

### Data Architect

- **En une phrase :** dessine le plan d'ensemble de la plateforme de données.
- **À chercher sur le CV :** expérience confirmée, modélisation, cloud, sécurité, gouvernance
- **Question 1 :** « Quelle architecture avez-vous conçue, et pourquoi ces choix ? »
  - *Bon signe :* explique les options écartées, les coûts et les contraintes
- **Question 2 :** « Comment faites-vous accepter vos choix aux équipes ? »
  - *Bon signe :* parle de documentation, d'ateliers et d'accompagnement
- **À vérifier :** a-t-il pris les décisions ou seulement appliqué une architecture existante ?

### Chef de projet data ou Product Owner

- **En une phrase :** fait le lien entre les métiers et l'équipe technique.
- **À chercher sur le CV :** projets data menés, recueil du besoin, agilité, budget et planning
- **Question 1 :** « Comment avez-vous choisi les priorités quand tout était urgent ? »
  - *Bon signe :* parle de valeur pour le métier et d'arbitrage avec les responsables
- **Question 2 :** « Racontez un projet qui a pris du retard. »
  - *Bon signe :* explique la cause, l'alerte donnée et les mesures prises
- **À vérifier :** le client attend-il un chef de projet (planning, budget) ou un Product Owner (besoins, priorités du produit) ?

### Analytics Engineer

- **En une phrase :** transforme les données du Data Warehouse en tables claires, prêtes pour l'analyse.
- **À chercher sur le CV :** SQL avancé, dbt, modélisation, un Data Warehouse cloud
- **Question 1 :** « À qui servaient les données que vous prépariez ? »
  - *Bon signe :* cite des utilisateurs, leurs besoins et des définitions communes d'indicateurs
- **Question 2 :** « Comment évitez-vous qu'une modification casse un rapport ? »
  - *Bon signe :* parle de tests, de documentation et de gestion des versions (Git)
- **À vérifier :** le client attend-il aussi la collecte des données ? Si oui, c'est plutôt un Data Engineer.

### Machine Learning Engineer

- **En une phrase :** fait fonctionner les modèles au quotidien, de façon fiable.
- **À chercher sur le CV :** Python, Docker, cloud, déploiement de modèles (MLOps)
- **Question 1 :** « Comment avez-vous mis un modèle en production ? »
  - *Bon signe :* décrit les étapes, les tests et les utilisateurs du modèle
- **Question 2 :** « Comment savez-vous qu'un modèle fonctionne moins bien qu'avant ? »
  - *Bon signe :* parle de surveillance, d'alertes et de réentraînement
- **À vérifier :** a-t-il déployé des modèles, ou seulement créé des prototypes ?

### Data Steward

- **En une phrase :** veille à ce que les données d'un domaine soient fiables, définies et documentées.
- **À chercher sur le CV :** qualité des données, gouvernance, catalogue de données, connaissance métier
- **Question 1 :** « Quel problème de qualité avez-vous résolu ? »
  - *Bon signe :* explique la cause, la correction et la façon d'éviter que le problème revienne
- **Question 2 :** « Comment faites-vous quand deux services ne définissent pas un indicateur de la même façon ? »
  - *Bon signe :* parle de concertation, d'une définition validée et partagée
- **À vérifier :** est-il à l'aise pour convaincre des équipes sur lesquelles il n'a pas d'autorité ?

## 4. Les compétences proches

Quand l'outil exact manque sur un CV, un outil proche peut convenir **si le client l'accepte**.

| L'offre demande | Compétence proche | Ce qui change |
|---|---|---|
| Power BI | Tableau, Qlik Sense | L'interface et le langage de calcul |
| Talend | Informatica, DataStage, SSIS | L'interface ; la logique ETL reste la même |
| Snowflake | BigQuery, Redshift | L'administration et certaines fonctions ; le SQL reste proche |
| Azure | AWS, Google Cloud | Le nom des services et leur configuration |
| Oracle | SQL Server, PostgreSQL | Les variantes du langage SQL |
| Airflow | Control-M | La façon de créer les enchaînements : code ou interface |

### Les fausses équivalences

- **Java** n'est pas **JavaScript**.
- **SQL** est un langage, **SQL Server** est un produit de Microsoft.
- **Excel avancé** ne remplace pas une expérience de **Power BI**.
- **Utiliser** des tableaux de bord n'est pas les **développer**.
- **Une certification** prouve des connaissances, pas une expérience de projet.

## 5. Évaluer le niveau d'expérience

Les années sont un repère, pas une règle. L'**autonomie** compte davantage.

| Niveau | Repère courant | Ce que la personne sait faire |
|---|---|---|
| Junior | 0 à 2 ans | Réalise des tâches définies, avec un accompagnement |
| Confirmé | 3 à 5 ans | Mène ses sujets seul et propose des solutions |
| Senior | Plus de 5 ans | Traite les sujets complexes, conseille le client et guide les autres |

**La question utile au client :** « Y aura-t-il quelqu'un dans l'équipe pour accompagner cette personne ? » Si la réponse est non, évitez de proposer un junior.

## 6. Lire un CV data

### Les bons signes

- Chaque mission précise le contexte, le rôle, les outils et le résultat
- Les compétences clés de l'offre apparaissent **dans les missions**, pas seulement dans une liste
- Les compétences demandées ont été utilisées récemment
- Des éléments mesurables sont cités : volume de données, nombre d'utilisateurs, temps gagné

### Les points à éclaircir

| Ce que vous voyez | Question à poser |
|---|---|
| Une très longue liste d'outils | « Lesquels utilisez-vous au quotidien ? » |
| « Participation à... », « Nous avons... » | « Quelle était votre part personnelle ? » |
| Un outil clé absent des missions | « Dans quel projet l'avez-vous utilisé, et quand ? » |
| Un titre qui ne correspond pas aux missions | « Comment décririez-vous votre métier principal ? » |

Ces points ne sont pas des motifs de refus : ils demandent simplement une explication. Évaluez uniquement les compétences et l'expérience utiles au poste.

## 7. Mener le premier échange

Un appel de 20 à 30 minutes suffit pour décider de poursuivre ou non.

| Étape | Durée | Contenu |
|---|---|---|
| **Présenter** | 3 min | Le contexte, la mission et le déroulement de l'échange |
| **Écouter** | 5 min | « Quelle mission récente ressemble le plus à ce besoin ? » |
| **Approfondir** | 10 min | Les deux questions de la fiche profil, puis les points à éclaircir du CV |
| **Vérifier** | 5 min | Disponibilité, lieu, télétravail, rémunération ou tarif |
| **Conclure** | 2 min | Les prochaines étapes et la date de votre retour |

### Quand vous ne comprenez pas une réponse

Dites-le simplement. Ces relances fonctionnent pour tous les métiers :

- « Comment l'expliqueriez-vous à un client qui ne connaît pas la technique ? »
- « Qu'est-ce que cela a changé pour les utilisateurs ? »
- « Qu'avez-vous fait vous-même, et qu'ont fait les autres ? »

Un candidat peut être discret ou stressé et très compétent. Laissez-lui le temps de répondre et demandez un exemple avant de conclure.

### Juste après l'appel

Notez les faits, pas les impressions : « a construit seul un pipeline de 20 sources » plutôt que « semble bon ». Écrivez uniquement des informations utiles au poste : le candidat peut demander à consulter les données qui le concernent.

## 8. La grille de comparaison

Notez chaque critère de 0 à 3 : **0** = absent, **1** = notions, **2** = pratiqué en projet, **3** = maîtrisé. Multipliez ensuite la note par le poids.

| Critère | Poids | Note (0 à 3) | Total |
|---|---|---|---|
| Missions similaires à celles de l'offre | 3 | | |
| Compétences obligatoires | 3 | | |
| Niveau d'autonomie attendu | 2 | | |
| Communication | 2 | | |
| Connaissance du secteur | 1 | | |
| Compétences souhaitées | 1 | | |
| **Total sur 36** | | | |

**Repères indicatifs, à ajuster selon vos résultats :**

- **27 et plus :** profil à présenter
- **18 à 26 :** profil à approfondir
- **Moins de 18 :** profil à orienter vers une autre offre

Une compétence obligatoire notée 0 bloque l'envoi, quel que soit le total, sauf accord du client. La disponibilité, le lieu et le budget se vérifient à part.

## 9. Trois offres analysées

### Offre 1 : le titre est trompeur

> **Data Scientist.** Vous développerez des flux d'alimentation en Python et Spark, automatiserez les traitements avec Airflow et garantirez la qualité des données dans notre Data Lake sur AWS.

- **Métier réel :** Data Engineer. L'offre parle de flux et d'automatisation, jamais de modèles ni de prédiction.
- **Compétences clés :** Python, Spark, Airflow, AWS
- **À faire :** confirmer avec le client et lui proposer de changer le titre, pour attirer les bons candidats.

### Offre 2 : le mouton à cinq pattes

> **Expert data.** Vous construirez les pipelines, créerez les tableaux de bord Power BI, développerez des modèles de Machine Learning et piloterez le projet. 3 ans d'expérience.

- **Métiers mélangés :** Data Engineer, développeur BI, Data Scientist et chef de projet
- **Problème :** peu de personnes couvrent tout cela, encore moins avec 3 ans d'expérience.
- **À faire :** demander la mission prioritaire. Proposer un premier profil, puis d'autres selon l'avancement. Souvent, on commence par le Data Engineer, car les autres ont besoin de ses données.

### Offre 3 : l'outil exact manque

> **Développeur BI confirmé.** Vous créerez des rapports Power BI pour la direction financière à partir d'un Data Warehouse SQL Server. Bonne communication exigée.

**Candidat A :** 4 ans en BI, Tableau et SQL Server, projets en finance, très clair à l'oral.
**Candidat B :** 1 an d'expérience, certifié Power BI, aucun projet en entreprise avec cet outil.

- **Analyse :** le candidat A a l'autonomie, le SQL Server et le secteur. Il lui manque Power BI, proche de Tableau. Le candidat B connaît l'outil, mais n'a pas le niveau « confirmé ».
- **À faire :** demander au client si une montée en compétence sur Power BI est acceptable. Si oui, présenter le candidat A en signalant clairement cet écart. Si Power BI est obligatoire dès le premier jour, poursuivre la recherche.

## 10. Présenter le profil au client

Restez court, reliez le profil au besoin et soyez transparent sur les écarts.

> Bonjour [Nom],
>
> Pour votre besoin de **[métier]** sur **[projet]**, je vous propose le profil de **[prénom ou initiales]**, **[nombre]** ans d'expérience.
>
> - **Expérience similaire :** [mission comparable et résultat]
> - **Compétences clés :** [les 3 à 5 compétences obligatoires]
> - **Point d'attention :** [écart éventuel et solution proposée]
> - **Disponibilité :** [date]
>
> Quand seriez-vous disponible pour un échange de 30 minutes ?

N'embellissez jamais un niveau ou une expérience : l'écart apparaîtra à l'entretien technique et fragilisera la confiance du client.

## 11. Répondre aux objections du client

| Le client dit | Ce que vous pouvez répondre |
|---|---|
| « Il ne connaît pas notre outil » | « Il maîtrise un outil proche. Quel délai de prise en main serait acceptable pour vous ? » |
| « Il est trop cher » | « Quelle partie de la mission demande vraiment ce niveau ? Nous pouvons revoir le périmètre ou le niveau d'expérience. » |
| « Il manque d'expérience » | « Sur quelle tâche précise avez-vous un doute ? Je peux organiser un échange technique ciblé. » |
| « Je veux voir d'autres profils » | « Bien sûr. Que manque-t-il à celui-ci, pour que je cible mieux les suivants ? » |
| « Nous voulons quelqu'un qui sache tout faire » | « Quelle est la première livraison attendue ? Commençons par le profil qui la rend possible. » |

### Après un refus

Demandez toujours la raison précise, puis :

1. mettez à jour les critères de l'offre si le besoin a changé
2. informez le candidat rapidement, avec un retour utile et respectueux
3. gardez son profil pour une autre offre, s'il est d'accord

Si plusieurs profils sont refusés pour des raisons différentes, le besoin n'est probablement pas clair. Refaites un point de cadrage avec le client avant d'envoyer d'autres CV.

## 12. La check-list avant envoi

- [ ] Le métier réel est identifié à partir des missions
- [ ] Le client a validé les compétences obligatoires
- [ ] Les compétences clés apparaissent dans des missions du CV
- [ ] Le rôle personnel du candidat est clair
- [ ] Le niveau d'autonomie correspond au besoin
- [ ] Les écarts sont connus et seront signalés au client
- [ ] La disponibilité, le lieu, le télétravail et le budget sont vérifiés
- [ ] Le candidat a donné son accord pour l'envoi de son CV à ce client
