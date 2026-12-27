> SENSITIVITY : INTERNAL

# Data pour les non techniques

**Public :** commerciaux et ingénieurs d'affaires.

**Objectif :** comprendre un projet data, reconnaître les métiers et les outils, et poser les bonnes questions à un client.

## Sommaire

1. [À quoi sert la data ?](#1-à-quoi-sert-la-data-)
2. [La Business Intelligence (BI)](#2-la-business-intelligence-bi)
3. [Les jobs et le pipeline de données](#3-les-jobs-et-le-pipeline-de-données)
4. [Le Big Data](#4-le-big-data)
5. [L'intelligence artificielle](#5-lintelligence-artificielle)
6. [Qualité, sécurité et RGPD](#6-qualité-sécurité-et-rgpd)
7. [Les métiers de la data](#7-les-métiers-de-la-data)
8. [Se repérer dans les outils](#8-se-repérer-dans-les-outils)
9. [Le déroulement d'un projet data](#9-le-déroulement-dun-projet-data)
10. [Qualifier un besoin client](#10-qualifier-un-besoin-client)
11. [Cas pratiques : du besoin au profil](#11-cas-pratiques--du-besoin-au-profil)
12. [Glossaire](#12-glossaire)

## 1. À quoi sert la data ?

En Business Intelligence comme en Big Data, l'objectif final est le même : **aider à la décision**. Cette aide peut être :

| Type d'aide | But | Exemple |
|---|---|---|
| Curative | Comprendre et corriger un problème | Pourquoi les ventes ont-elles baissé en mars ? |
| Améliorative | Optimiser ce qui fonctionne déjà | Quels produits mettre en avant dans chaque magasin ? |
| Prédictive | Anticiper | Combien de commandes aurons-nous le mois prochain ? |

## 2. La Business Intelligence (BI)

La BI, ou informatique décisionnelle, transforme les données de l'entreprise en indicateurs et en tableaux de bord. En général, elle exploite des données produites par l'activité de l'entreprise elle-même : ventes, clients, stocks, finances, etc.

### Le parcours des données

```mermaid
flowchart LR
    S["Sources<br/>CSV, SAP, bases,<br/>logiciels métiers, sites web"] -->|Partie 1| O[("ODS")]
    O -->|Partie 2| D[("Data Warehouse")]
    D -->|Partie 3| M[("Datamarts")]
    M -->|Partie 4| V["Data visualisation<br/>tableaux de bord"]
```

**Une image pour retenir :** pensez à un supermarché. Les fournisseurs (sources) livrent au quai de réception (ODS). La marchandise est contrôlée et rangée dans l'entrepôt (Data Warehouse), puis répartie par rayon (Datamarts). Elle est enfin présentée aux clients en vitrine (data visualisation).

### Les étapes en détail

| Étape | Rôle |
|---|---|
| **Sources** | Là où naissent les données : fichiers CSV et TXT, SAP, bases relationnelles (Oracle, SQL Server), logiciels métiers, sites web |
| **ODS** (Operational Data Store) | Centralise dans une seule base les données structurées venues des sources, encore brutes ou peu transformées |
| **Data Warehouse** (DWH, entrepôt de données) | Conserve les données nettoyées, harmonisées et historisées de toute l'entreprise |
| **Datamart** | Partie du Data Warehouse dédiée à un domaine métier : finance, marketing, etc. |
| **Data visualisation** | Présente les données sous forme de courbes, de graphiques et d'indicateurs (KPI) |

> Toutes les entreprises n'ont pas toutes ces étapes. Certaines n'ont pas d'ODS, d'autres branchent leurs tableaux de bord directement sur le Data Warehouse.

## 3. Les jobs et le pipeline de données

### Un job, c'est quoi ?

Un **job** est un programme qui effectue une tâche précise. Avant la restitution, les jobs servent à faire circuler et à transformer les données. Par exemple : « copier chaque nuit les commandes du site web dans l'ODS ».

Il existe deux façons de créer des jobs :

- **Avec un outil dédié, dit ETL** (Extract, Transform, Load) : Talend, DataStage, Informatica, SSIS, Stambia (devenu Semarchy xDI)
- **Avec du code** : Python, Java, Scala ou R, parfois avec un moteur de calcul comme Spark

> **ETL ou ELT ?** Avec l'ETL, les données sont transformées **avant** d'être chargées dans le Data Warehouse. Avec l'ELT, elles sont chargées d'abord, puis transformées **sur place**. L'ELT est courant dans le cloud, souvent avec l'outil **dbt**.

### Le pipeline de données

Le **pipeline de données** est l'ensemble des jobs qui amènent les données des sources jusqu'au Data Warehouse ou aux Datamarts, soit les parties 1, 2 et 3 du schéma.

### L'ordonnancement

Les jobs doivent s'exécuter dans le bon ordre : impossible de calculer les ventes du jour si elles n'ont pas encore été copiées. C'est le rôle de l'**ordonnanceur** (ou orchestrateur), qui :

- lance les jobs dans l'ordre et à l'heure prévue
- relance ceux qui échouent
- alerte l'équipe en cas de problème

Le choix dépend des technologies du projet : ordonnanceur intégré à l'outil ETL, outil spécialisé (Control-M, Apache Airflow) ou scripts Shell ou Python.

## 4. Le Big Data

On parle de Big Data quand les données deviennent trop volumineuses, trop rapides ou trop variées pour les outils classiques. On résume cela par les **3 V** :

- **Volume** : de très grandes quantités de données
- **Vitesse** : des données produites en continu, à traiter parfois en temps réel
- **Variété** : des tableaux, mais aussi des textes, des images, des vidéos ou des mesures de capteurs

| Critère | Business Intelligence | Big Data |
|---|---|---|
| Origine des données | Surtout interne | Interne et externe (réseaux sociaux, capteurs, open data) |
| Type de données | Surtout structurées (tableaux) | Tous types |
| Stockage typique | Data Warehouse | Data Lake ou Lakehouse |
| Question typique | Que s'est-il passé et pourquoi ? | Que va-t-il se passer ? Que peut-on détecter ? |
| Exemple | Suivi du chiffre d'affaires par région | Détection de fraude en temps réel |

Un **Data Lake** (lac de données) stocke tous les types de données dans leur format d'origine. Un **Lakehouse** combine la souplesse du Data Lake et la fiabilité du Data Warehouse.

> Les deux approches se complètent : beaucoup d'entreprises ont à la fois de la BI et du Big Data. La frontière s'estompe avec les plateformes cloud, qui couvrent souvent les deux usages.

## 5. L'intelligence artificielle

L'intelligence artificielle (IA) regroupe les techniques qui permettent à un programme de réaliser des tâches associées à l'intelligence humaine : reconnaître une image, comprendre un texte, prévoir une tendance.

| Terme | Explication simple | Exemple |
|---|---|---|
| **Machine Learning** | Le programme apprend à partir d'exemples passés | Prévoir quels clients risquent de partir |
| **Deep Learning** | Forme de Machine Learning adaptée aux données complexes, comme les images et le son | Repérer un défaut sur une photo de pièce |
| **IA générative** | Produit du texte, des images ou du code à partir d'une demande | Résumer des contrats |
| **LLM** (grand modèle de langage) | Modèle d'IA générative spécialisé dans le texte | Le moteur d'un assistant conversationnel |
| **RAG** | Fait répondre un LLM à partir des documents de l'entreprise | Un assistant qui cite les procédures internes |

### Ce qu'il faut savoir face à un client

- **L'IA peut se tromper.** Une IA générative peut donner une réponse fausse avec assurance. Un contrôle humain reste nécessaire pour les sujets importants.
- **L'IA dépend des données.** Des données fausses ou incomplètes donnent de mauvais résultats.
- **Un prototype n'est pas un produit.** Une démonstration convaincante demande encore du travail avant d'être fiable, sécurisée et utilisée au quotidien.
- **Tout problème ne demande pas de l'IA.** Un bon tableau de bord répond souvent au besoin, plus vite et à moindre coût.

## 6. Qualité, sécurité et RGPD

La **gouvernance des données** fixe les règles : qui est responsable de quelles données, qui peut les consulter et comment garantir leur qualité.

### La qualité des données

| Problème | Exemple | Conséquence |
|---|---|---|
| Doublons | Un client enregistré deux fois | Nombre de clients surévalué |
| Valeurs manquantes | Des commandes sans région | Ventes par région incomplètes |
| Formats différents | 03/04 lu comme le 3 avril ou le 4 mars | Erreurs dans les périodes |
| Définitions différentes | « Client actif » compris différemment par deux services | Deux rapports qui se contredisent |

### Les données personnelles

Une donnée personnelle se rapporte à une personne identifiée ou identifiable : nom, e-mail, numéro de client, etc. Dans l'Union européenne, le **RGPD** encadre leur utilisation. Ses grands principes :

- utiliser les données dans un but précis et légitime
- collecter uniquement les données nécessaires
- limiter leur durée de conservation
- les protéger
- informer les personnes et respecter leurs droits

Certaines données, comme les données de santé, sont particulièrement sensibles et demandent une protection renforcée.

> **Vous êtes aussi concernés :** un CV contient des données personnelles. En cas de doute sur sa conservation ou son partage, consultez votre délégué à la protection des données (DPO) ou votre service juridique.

## 7. Les métiers de la data

| Métier | Mission | Compétences à rechercher |
|---|---|---|
| **Data Engineer** | Construit et automatise les pipelines de données | SQL, Python, Java ou Scala, ETL, Spark, Airflow, cloud |
| **Développeur BI** | Alimente le décisionnel et crée les rapports | SQL, outil ETL, modélisation, Power BI ou Qlik |
| **Data Analyst** | Analyse les données et répond aux questions des métiers | SQL, Excel, Power BI ou Tableau, communication |
| **Data Scientist** | Crée des modèles pour prédire ou détecter | Python ou R, statistiques, Machine Learning |
| **Data Architect** | Conçoit l'organisation d'ensemble et choisit les technologies | Architecture, modélisation, cloud, sécurité |
| **Chef de projet data ou Product Owner** | Cadre le besoin et fixe les priorités | Gestion de projet, agilité, connaissance métier |

Trois autres métiers apparaissent de plus en plus dans les offres :

| Métier | Mission | À ne pas confondre avec |
|---|---|---|
| **Analytics Engineer** | Transforme les données du Data Warehouse pour les rendre faciles à analyser, souvent avec SQL et dbt | Le Data Engineer, qui gère aussi la collecte des données |
| **Machine Learning Engineer** | Met les modèles en production et surveille leur fonctionnement | Le Data Scientist, qui conçoit surtout les modèles |
| **Data Steward** | Veille à la qualité et à la documentation des données d'un domaine | Le Data Analyst, qui exploite ces données |

### Zoom sur le Data Engineer

Le Data Engineer met en place le pipeline, de l'acquisition des données jusqu'à leur arrivée dans le stockage décisionnel (Data Warehouse, Datamart ou Data Lake). Il crée les jobs, puis les ordonnance.

Ses compétences principales :

- **SQL** : indispensable dans presque tous les projets
- **Un langage de programmation** (Python, Java ou Scala) : surtout si le projet n'utilise pas d'outil ETL dédié
- **Un outil ETL** (Talend, DataStage, Informatica) : si le client en utilise un
- **L'ordonnancement** des jobs
- **Le cloud** (AWS, Azure ou Google Cloud) : selon l'environnement du client

### Les confusions fréquentes

- **Data Engineer et Data Scientist** : le premier rend les données disponibles et fiables, le second les utilise pour créer des modèles.
- **Data Analyst et Data Scientist** : le premier explique surtout ce qui s'est passé, le second cherche surtout à prédire.
- **Java et JavaScript** : ce sont deux langages différents, malgré leur nom.

> Les intitulés varient d'une entreprise à l'autre. Fiez-vous aux missions décrites plutôt qu'au titre du poste.

## 8. Se repérer dans les outils

| Besoin | Outils courants |
|---|---|
| Créer des jobs (ETL) | Talend, Informatica, DataStage, SSIS, Stambia |
| Transformer dans le Data Warehouse (ELT) | dbt |
| Traiter de gros volumes | Spark, Databricks |
| Ordonnancer | Control-M, Apache Airflow |
| Stocker pour l'analyse | Snowflake, BigQuery, Amazon Redshift, Teradata |
| Visualiser | Power BI, Qlik Sense, QlikView, Tableau |
| Héberger dans le cloud | AWS, Microsoft Azure, Google Cloud |

Les outils d'une même ligne répondent à un besoin proche. Une personne qui maîtrise l'un d'eux peut souvent en apprendre un autre de la même famille. Vérifiez toutefois avec le client si l'outil exact est **obligatoire** ou seulement **souhaité**.

## 9. Le déroulement d'un projet data

| Phase | Ce qui se passe | Métiers les plus sollicités |
|---|---|---|
| **1. Cadrage** | Définir le besoin, les indicateurs et le budget | Chef de projet ou Product Owner, Data Architect |
| **2. Étude des données** | Vérifier que les données existent, sont accessibles et fiables | Data Analyst, Data Engineer |
| **3. Conception** | Choisir l'architecture et organiser les données | Data Architect, Data Engineer |
| **4. Construction** | Créer les pipelines, puis les rapports ou les modèles | Data Engineer, développeur BI, Data Scientist |
| **5. Tests** | Contrôler les chiffres avec les utilisateurs | Développeur BI, Data Analyst, métiers |
| **6. Mise en production** | Rendre la solution disponible et former les utilisateurs | Data Engineer, chef de projet |
| **7. Suivi** | Corriger, surveiller et faire évoluer | Data Engineer, développeur BI |

Dans un projet **agile**, ces phases se répètent par cycles courts : on livre une première version simple, puis on l'améliore.

**Pourquoi c'est utile pour vous :** demandez au client à quelle phase il se trouve. Au cadrage, il a peu de chances d'avoir besoin de trois développeurs. En construction, il cherche des personnes rapidement opérationnelles. Une fois la solution livrée, pensez à parler du suivi.

## 10. Qualifier un besoin client

### Les questions à poser

**Le contexte**

- Quel problème voulez-vous résoudre, ou quelle décision voulez-vous améliorer ?
- S'agit-il d'un nouveau projet, d'une évolution, d'une migration ou de maintenance ?
- Qui utilisera le résultat ?

**Les données**

- D'où viennent les données et quel est leur volume approximatif ?
- Faut-il les actualiser chaque jour, chaque heure ou en temps réel ?
- Y a-t-il des données personnelles ou sensibles (RGPD) ?

**La technique**

- Quels outils sont déjà en place ?
- Les données sont-elles hébergées dans le cloud ou sur les serveurs de l'entreprise ?
- Quelles compétences sont obligatoires, et lesquelles sont un plus ?

**L'organisation**

- Comment l'équipe est-elle composée ?
- Quels sont le démarrage, la durée, le budget, le lieu et le rythme de télétravail ?

### Du besoin au profil

| Ce que dit le client | Profil à envisager |
|---|---|
| « Nos données sont éparpillées dans plusieurs logiciels » | Data Engineer |
| « Nos traitements de nuit échouent souvent » | Data Engineer |
| « Nous voulons suivre nos ventes dans Power BI » | Développeur BI ou Data Analyst |
| « Nous ne comprenons pas pourquoi nos clients partent » | Data Analyst |
| « Nous voulons prédire quels clients vont partir » | Data Scientist |
| « Nos équipes n'ont jamais les mêmes chiffres » | Data Analyst ou Data Steward, puis développeur BI |
| « Notre modèle fonctionne en test, mais n'est pas utilisé » | Machine Learning Engineer |
| « Nous voulons passer toute notre plateforme dans le cloud » | Data Architect, puis Data Engineers |

### Les points de vigilance

- **Un profil qui sait tout faire** : une annonce qui demande à la fois ingénierie, science des données et visualisation cache souvent plusieurs postes. Aidez le client à fixer ses priorités.
- **De l'IA sans données fiables** : un modèle prédictif demande des données accessibles et de qualité. Un travail de Data Engineer est souvent nécessaire avant.
- **Le temps réel demandé par défaut** : il est plus complexe et plus coûteux. Une mise à jour quotidienne suffit souvent.

## 11. Cas pratiques : du besoin au profil

### Cas n° 1 : un projet de BI

**Situation :** une chaîne de 50 magasins consolide ses ventes à la main dans Excel. Le rapport arrive avec une semaine de retard et contient des erreurs. La direction veut un tableau de bord fiable, mis à jour chaque matin. L'entreprise utilise SQL Server et Power BI.

**Analyse :**

- **Type de projet :** Business Intelligence, car les données sont internes et structurées
- **Fréquence :** une mise à jour par nuit suffit, le temps réel n'est pas nécessaire
- **Travail à réaliser :** des jobs pour collecter et nettoyer les ventes, un Data Warehouse, puis un tableau de bord
- **Profils à envisager :** un Data Engineer ou un développeur BI pour l'alimentation (SQL Server, SSIS), et un développeur BI ou un Data Analyst pour Power BI. Si le périmètre est réduit, un seul développeur BI peut couvrir l'ensemble.

**Questions à poser avant de proposer un profil :**

- Tous les magasins utilisent-ils le même logiciel de caisse ?
- Un Data Warehouse existe-t-il déjà ?
- Qui assurera la maintenance après le projet ?

### Cas n° 2 : un projet d'IA

**Situation :** une société d'assurance veut « de l'IA » pour réduire les départs de clients et demande un Data Scientist. Les données des clients se trouvent dans trois logiciels non reliés, et personne ne suit aujourd'hui le nombre de départs.

**Analyse :**

- **Besoin réel :** comprendre les départs, puis les anticiper
- **Obstacle :** les données ne sont ni réunies ni contrôlées. Un Data Scientist seul risque de passer l'essentiel de son temps à les préparer.
- **Démarche à proposer :**
  1. Un Data Engineer réunit et fiabilise les données
  2. Un Data Analyst mesure les départs et en cherche les causes
  3. Un Data Scientist crée un modèle qui repère les clients à risque
- **Vigilance :** les données sont personnelles, le RGPD s'applique.

**Questions à poser avant de proposer un profil :**

- Qu'est-ce qu'un « départ » pour vous : une résiliation, un non-renouvellement ?
- Combien d'années d'historique avez-vous ?
- Que ferez-vous concrètement quand un client à risque sera repéré ?

> **Pour aller plus loin :** [Trouver le bon profil data pour une offre](Guide_trouver_le_bon_profil_data.md) explique comment lire une offre, évaluer un CV et échanger avec un candidat.

## 12. Glossaire

| Terme | Définition simple |
|---|---|
| **Agile** | Façon de mener un projet par cycles courts, avec des livraisons régulières |
| **BI** | Ensemble des méthodes et outils qui transforment les données de l'entreprise en indicateurs pour décider |
| **Big Data** | Exploitation de données très volumineuses, rapides ou variées |
| **Cloud** | Serveurs et services informatiques loués à distance |
| **Data Lake** | Stockage de tous types de données dans leur format d'origine |
| **Data Warehouse** | Entrepôt de données nettoyées et historisées, prêtes pour l'analyse |
| **Datamart** | Partie du Data Warehouse dédiée à un métier |
| **dbt** | Outil de transformation des données dans le Data Warehouse, en SQL |
| **Donnée personnelle** | Information qui se rapporte à une personne identifiée ou identifiable |
| **ELT** | Variante de l'ETL : les données sont chargées, puis transformées sur place |
| **ETL** | Processus qui extrait, transforme puis charge les données |
| **Gouvernance** | Règles et responsabilités qui encadrent les données |
| **IA générative** | IA qui produit du texte, des images ou du code |
| **Job** | Programme qui effectue une tâche précise |
| **KPI** | Indicateur clé de performance, comme le chiffre d'affaires mensuel |
| **Lakehouse** | Stockage qui combine Data Lake et Data Warehouse |
| **LLM** | Grand modèle de langage, spécialisé dans le texte |
| **Machine Learning** | Méthodes qui permettent à un programme d'apprendre à partir de données |
| **ODS** | Base qui centralise les données des sources avant le Data Warehouse |
| **Ordonnanceur** | Outil qui lance les jobs dans le bon ordre et au bon moment |
| **Pipeline** | Enchaînement de jobs, des sources jusqu'au stockage décisionnel |
| **RAG** | Technique qui fait répondre un LLM à partir de documents choisis |
| **RGPD** | Règlement européen sur la protection des données personnelles |
| **SQL** | Langage pour interroger les bases de données relationnelles |
