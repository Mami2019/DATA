> SENSITIVITY : INTERNAL

# Architecture data : réponses aux exercices et QCM

Les énoncés se trouvent dans [02_Exercices_et_QCM.md](02_Exercices_et_QCM.md).

## Séance 1 : Introduction à l'architecture data

### Exercices

#### Exercice 1

- Source : capteurs de santé, formulaires utilisateurs
- Pipeline : ETL avec Airflow
- Stockage : Data Warehouse (BigQuery)
- Analyse : dashboard pour médecins

### QCM 1 : l'architecture data

#### 1. Quelle est la principale fonction d'une architecture data ?

**Réponse correcte :** B. Organiser, traiter et analyser les données

#### 2. Quel est l'avantage principal d'un Data Lake ?

**Réponse correcte :** B. Stockage de données non structurées à grande échelle

#### 3. Quel outil est typiquement utilisé pour les processus ETL ?

**Réponse correcte :** B. Apache Airflow

#### 4. Quel langage est utilisé pour interroger une base de données relationnelle ?

**Réponse correcte :** C. SQL

#### 5. Dans l'exemple professionnel, quel secteur a été utilisé pour illustrer l'architecture data ?

**Réponse correcte :** B. E-commerce

## Séance 2 : Sources de données et pipelines ETL/ELT

### Exercices

#### Exercice 1 : batch ou streaming ?

1. Streaming : la fraude doit être détectée avant la validation du paiement
2. Batch : un traitement par mois suffit
3. Streaming : l'alerte doit être immédiate
4. Batch : la mise à jour est planifiée une fois par jour

#### Exercice 2 : concevoir un pipeline

- Extract : lire les fichiers CSV déposés chaque soir par les magasins
- Transform : supprimer les doublons, convertir les dates dans un format unique, associer chaque magasin à sa région, puis calculer les ventes par région
- Load : charger le résultat dans le Data Warehouse
- Orchestration : un DAG Airflow lancé chaque nuit, avec une alerte si le fichier d'un magasin est absent
- Analyse : un tableau de bord Power BI actualisé avant l'arrivée des équipes

### QCM 2 : sources de données et pipelines

#### 1. Que signifie le sigle ETL ?

**Réponse correcte :** C. Extract, Transform, Load

#### 2. Quelle est la principale différence entre ETL et ELT ?

**Réponse correcte :** A. Le moment et le lieu de la transformation des données

#### 3. Un fichier JSON contient des données de quel type ?

**Réponse correcte :** D. Semi-structurées

#### 4. Quel mode d'ingestion convient à la détection de fraude en temps réel ?

**Réponse correcte :** B. Streaming

#### 5. Quel est le rôle d'Apache Airflow dans un pipeline ?

**Réponse correcte :** C. Planifier et surveiller l'exécution des tâches

#### 6. Qu'est-ce qu'un pipeline idempotent ?

**Réponse correcte :** A. Un pipeline qui peut être relancé sans créer de doublons ni changer le résultat

## Séance 3 : Le stockage des données (Data Warehouse, Data Lake, Lakehouse)

### Exercices

#### Exercice 1 : choisir le bon stockage

1. Data Warehouse : données structurées, besoin de fiabilité et de requêtes SQL
2. Data Lake : gros volume de données non structurées, à faible coût
3. Lakehouse : une seule plateforme pour les deux usages

#### Exercice 2 : Bronze, Silver ou Gold ?

1. Bronze
2. Gold
3. Silver

#### Exercice 3 : construire un schéma en étoile

- Table de faits : `fait_consultations` (date_id, medecin_id, service_id, duree_minutes), avec une ligne par consultation
- Dimensions :
  - `dim_date` (date_id, jour, mois, annee)
  - `dim_medecin` (medecin_id, nom, specialite)
  - `dim_service` (service_id, nom_service, batiment)

### QCM 3 : le stockage des données

#### 1. Quel système est conçu pour l'analyse de gros volumes de données historiques ?

**Réponse correcte :** D. OLAP

#### 2. Que signifie « schema-on-read » ?

**Réponse correcte :** B. Le schéma est appliqué au moment de la lecture

#### 3. Qu'est-ce qu'un Data Swamp ?

**Réponse correcte :** A. Un Data Lake mal géré, dont le contenu est difficile à exploiter

#### 4. Quel est l'intérêt principal d'un Lakehouse ?

**Réponse correcte :** C. Combiner le faible coût du Data Lake et la fiabilité du Data Warehouse

#### 5. Dans l'architecture en médaillon, quelle couche alimente les tableaux de bord ?

**Réponse correcte :** B. Gold

#### 6. Dans un schéma en étoile, que contient la table de faits ?

**Réponse correcte :** D. Les mesures à analyser, comme les quantités et les montants
