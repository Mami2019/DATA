> SENSITIVITY : INTERNAL

# Architecture data : exercices et QCM

Les réponses se trouvent dans [03_Reponses.md](03_Reponses.md).

## Séance 1 : Introduction à l'architecture data

### Exercices

#### Exercice 1

Identifier les composants d'une architecture data pour une application mobile de santé.

### QCM 1 : l'architecture data

#### 1. Quelle est la principale fonction d'une architecture data ?

- A. Stocker des images
- B. Organiser, traiter et analyser les données
- C. Créer des sites web
- D. Gérer les emails

#### 2. Quel est l'avantage principal d'un Data Lake ?

- A. Stockage structuré uniquement
- B. Stockage de données non structurées à grande échelle
- C. Exécution de requêtes SQL uniquement
- D. Création de rapports financiers

#### 3. Quel outil est typiquement utilisé pour les processus ETL ?

- A. Photoshop
- B. Apache Airflow
- C. Excel
- D. PowerPoint

#### 4. Quel langage est utilisé pour interroger une base de données relationnelle ?

- A. Python
- B. HTML
- C. SQL
- D. JavaScript

#### 5. Dans l'exemple professionnel, quel secteur a été utilisé pour illustrer l'architecture data ?

- A. Santé
- B. E-commerce
- C. Éducation
- D. Transport

## Séance 2 : Sources de données et pipelines ETL/ELT

### Exercices

#### Exercice 1 : batch ou streaming ?

Choisir le mode d'ingestion adapté à chaque situation :

1. Détecter une fraude pendant un paiement par carte bancaire
2. Produire le rapport mensuel des ventes
3. Alerter un médecin si le rythme cardiaque d'un patient devient anormal
4. Mettre à jour chaque nuit le catalogue de produits

#### Exercice 2 : concevoir un pipeline

Une chaîne de magasins reçoit chaque soir un fichier CSV de ventes par magasin. Les fichiers contiennent des doublons et des dates dans des formats différents. La direction veut un tableau de bord des ventes par région chaque matin. Proposer un pipeline ETL.

### QCM 2 : sources de données et pipelines

#### 1. Que signifie le sigle ETL ?

- A. Export, Transfer, Link
- B. Evaluate, Test, Launch
- C. Extract, Transform, Load
- D. Encode, Transmit, Log

#### 2. Quelle est la principale différence entre ETL et ELT ?

- A. Le moment et le lieu de la transformation des données
- B. L'ELT ne transforme jamais les données
- C. L'ETL fonctionne uniquement avec des fichiers CSV
- D. L'ELT ne nécessite pas de stockage

#### 3. Un fichier JSON contient des données de quel type ?

- A. Structurées
- B. Non structurées
- C. Chiffrées
- D. Semi-structurées

#### 4. Quel mode d'ingestion convient à la détection de fraude en temps réel ?

- A. Batch mensuel
- B. Streaming
- C. Chargement complet chaque nuit
- D. Import manuel

#### 5. Quel est le rôle d'Apache Airflow dans un pipeline ?

- A. Stocker les données brutes
- B. Créer des tableaux de bord
- C. Planifier et surveiller l'exécution des tâches
- D. Remplacer la base de données source

#### 6. Qu'est-ce qu'un pipeline idempotent ?

- A. Un pipeline qui peut être relancé sans créer de doublons ni changer le résultat
- B. Un pipeline qui ne s'exécute qu'une seule fois
- C. Un pipeline sans étape de transformation
- D. Un pipeline qui fonctionne uniquement en streaming

## Séance 3 : Le stockage des données (Data Warehouse, Data Lake, Lakehouse)

### Exercices

#### Exercice 1 : choisir le bon stockage

Choisir entre Data Warehouse, Data Lake et Lakehouse :

1. Une banque produit des rapports réglementaires à partir de données structurées
2. Un laboratoire conserve des millions d'images médicales pour entraîner des modèles
3. Une entreprise veut faire de la BI et du Machine Learning sur les mêmes données, sans les dupliquer

#### Exercice 2 : Bronze, Silver ou Gold ?

Associer chaque jeu de données à sa couche :

1. Le fichier CSV reçu d'un magasin, sans modification
2. Le nombre de ventes par région et par mois
3. La liste des clients sans doublons, avec des numéros de téléphone au même format

#### Exercice 3 : construire un schéma en étoile

Un hôpital veut analyser le nombre et la durée de ses consultations par médecin, par service et par mois. Proposer un schéma en étoile.

### QCM 3 : le stockage des données

#### 1. Quel système est conçu pour l'analyse de gros volumes de données historiques ?

- A. OLTP
- B. HTML
- C. FTP
- D. OLAP

#### 2. Que signifie « schema-on-read » ?

- A. Le schéma est défini avant l'écriture des données
- B. Le schéma est appliqué au moment de la lecture
- C. Les données sont en lecture seule
- D. Les données n'ont jamais de schéma

#### 3. Qu'est-ce qu'un Data Swamp ?

- A. Un Data Lake mal géré, dont le contenu est difficile à exploiter
- B. Une sauvegarde du Data Warehouse
- C. Un outil de visualisation
- D. Un Data Lake réservé au Machine Learning

#### 4. Quel est l'intérêt principal d'un Lakehouse ?

- A. Supprimer le besoin de transformer les données
- B. Remplacer les applications métiers
- C. Combiner le faible coût du Data Lake et la fiabilité du Data Warehouse
- D. Stocker uniquement des données structurées

#### 5. Dans l'architecture en médaillon, quelle couche alimente les tableaux de bord ?

- A. Bronze
- B. Gold
- C. Silver
- D. Aucune

#### 6. Dans un schéma en étoile, que contient la table de faits ?

- A. La description des clients
- B. Les mots de passe des utilisateurs
- C. Les images des produits
- D. Les mesures à analyser, comme les quantités et les montants
