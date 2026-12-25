> SENSITIVITY : INTERNAL

# Architecture data : cours

## Séance 1 : Introduction à l'architecture data

### 1. Théorie

L'architecture data désigne l'ensemble des composants, technologies et processus permettant de collecter, stocker, transformer et exploiter les données dans une organisation. Elle est essentielle pour garantir la qualité, la sécurité et la disponibilité des données.

Les principaux éléments d'une architecture data :

- Sources de données (bases de données, fichiers, API)
- Pipeline de traitement (ETL/ELT)
- Stockage (Data Lake, Data Warehouse)
- Outils d'analyse (BI, Machine Learning)
- Gouvernance et sécurité

### 2. Exemple professionnel

Une entreprise e-commerce utilise une architecture pour :

- Collecter les données de navigation et d'achat des clients
- Les stocker dans un data lake
- Les transformer via des scripts Python et SQL
- Les analyser avec Power BI pour optimiser les campagnes marketing

## Séance 2 : Sources de données et pipelines ETL/ELT

### 1. Théorie

#### 1.1 Les sources de données

Une source de données est un système qui produit ou contient les données à exploiter. On distingue trois types de données :

| Type | Description | Exemples |
|---|---|---|
| Structurées | Organisées en lignes et colonnes, avec un schéma fixe | Tables SQL, fichiers CSV |
| Semi-structurées | Organisées par des balises ou des clés, avec un schéma souple | JSON, XML, logs applicatifs |
| Non structurées | Sans schéma prédéfini | Images, vidéos, textes libres |

#### 1.2 Les modes d'ingestion

L'ingestion consiste à collecter les données depuis les sources pour les amener vers la zone de stockage.

- **Batch (par lots)** : les données sont collectées à intervalles réguliers, par exemple chaque nuit. C'est simple et économique, mais les données ne sont pas immédiatement à jour.
- **Streaming (en continu)** : les données sont traitées au fil de l'eau, dès leur production. C'est adapté au temps réel, mais plus complexe à mettre en place.

On distingue aussi deux façons de charger les données :

- **Chargement complet** : toutes les données sont rechargées à chaque exécution.
- **Chargement incrémental** : seules les données nouvelles ou modifiées sont chargées.

#### 1.3 Le pipeline de données

Un pipeline de données est une suite d'étapes automatisées qui amène les données de la source jusqu'à leur utilisation. Il comporte trois opérations :

- **Extract (extraire)** : récupérer les données depuis les sources
- **Transform (transformer)** : nettoyer, dédoublonner, convertir les formats, croiser et agréger les données
- **Load (charger)** : écrire les données dans le système cible

#### 1.4 ETL ou ELT ?

La différence tient à l'ordre des opérations :

- **ETL** : Sources → Extraction → **Transformation** → Chargement → Data Warehouse
- **ELT** : Sources → Extraction → Chargement → **Transformation** dans le système cible

| Critère | ETL | ELT |
|---|---|---|
| Lieu de la transformation | Moteur de traitement externe, avant le chargement | Dans le système cible, après le chargement |
| Données brutes conservées dans la cible | Non, en général | Oui |
| Contexte adapté | Schéma stable, données à filtrer ou à masquer avant stockage | Cloud, gros volumes, besoins d'analyse évolutifs |
| Exemples d'outils | Talend, Informatica, SSIS | Fivetran ou Airbyte (extraction et chargement), dbt (transformation) |

#### 1.5 L'orchestration

Un orchestrateur planifie les tâches d'un pipeline, gère leur ordre d'exécution, relance celles qui échouent et envoie des alertes. Apache Airflow est l'un des plus utilisés : il représente un pipeline sous la forme d'un **DAG** (graphe orienté acyclique), c'est-à-dire un enchaînement de tâches sans boucle.

> **À noter :** Airflow ne transforme pas les données lui-même. Il déclenche et surveille les outils qui le font (scripts Python, requêtes SQL, dbt, Spark, etc.).

#### 1.6 Les bonnes pratiques

- **Idempotence** : relancer un pipeline avec les mêmes données donne le même résultat, sans créer de doublons
- **Contrôles qualité** : vérifier les valeurs manquantes, les doublons et les formats
- **Supervision** : conserver des logs et être alerté en cas d'échec
- **Sécurité** : ne jamais écrire de mots de passe dans le code et protéger les données personnelles

### 2. Exemple professionnel

L'entreprise e-commerce de la séance 1 veut suivre ses ventes chaque matin. Elle met en place un pipeline ELT exécuté toutes les nuits :

1. **Extraction** : récupérer les commandes de la veille (base PostgreSQL), les données de navigation (fichiers JSON) et les dépenses publicitaires (API)
2. **Chargement** : copier ces données brutes dans le Data Warehouse
3. **Transformation** : supprimer les doublons, harmoniser les devises et calculer le chiffre d'affaires par jour et par produit, en SQL
4. **Contrôle** : vérifier qu'aucune commande n'a un montant négatif ou un client manquant
5. **Restitution** : actualiser le tableau de bord Power BI

Airflow lance ces étapes dans l'ordre à 2 h du matin et alerte l'équipe data en cas d'échec.

Exemple de transformation en SQL (PostgreSQL) :

```sql
CREATE TABLE ventes_par_jour AS
SELECT
    CAST(date_commande AS DATE) AS jour,
    produit_id,
    COUNT(DISTINCT commande_id) AS nb_commandes,
    SUM(quantite * prix_unitaire) AS chiffre_affaires
FROM lignes_commande
WHERE statut = 'payee'
GROUP BY CAST(date_commande AS DATE), produit_id;
```

## Séance 3 : Le stockage des données (Data Warehouse, Data Lake, Lakehouse)

### 1. Théorie

#### 1.1 Pourquoi un stockage dédié à l'analyse ?

Les applications (site web, caisse, CRM) écrivent dans des bases conçues pour les opérations du quotidien. Lancer de grosses analyses sur ces bases risque de les ralentir. On copie donc les données dans un stockage dédié à l'analyse.

| Critère | OLTP (transactionnel) | OLAP (analytique) |
|---|---|---|
| Objectif | Gérer les opérations du quotidien | Analyser l'activité |
| Requêtes | Courtes, sur quelques lignes | Longues, sur des millions de lignes |
| Données | Surtout l'état actuel | Historique sur plusieurs années |
| Exemple de question | Quelle est l'adresse du client 125 ? | Quel est le chiffre d'affaires par région depuis 3 ans ? |
| Exemples d'outils | PostgreSQL, MySQL, Oracle | BigQuery, Snowflake, Amazon Redshift |

#### 1.2 Le Data Warehouse (entrepôt de données)

Le Data Warehouse stocke des données nettoyées et structurées, prêtes pour l'analyse. Le schéma est défini **avant** l'écriture des données : c'est le **schema-on-write**.

- **Avantages** : données fiables, requêtes SQL rapides, bien adapté à la BI
- **Limites** : peu adapté aux images, vidéos et textes libres, moins souple quand les besoins changent

Un **Data Mart** est un sous-ensemble du Data Warehouse dédié à un métier, par exemple les ventes ou les ressources humaines.

#### 1.3 Le Data Lake (lac de données)

Le Data Lake stocke tous les types de données dans leur format d'origine, à faible coût. Le schéma est appliqué **au moment de la lecture** : c'est le **schema-on-read**.

- **Avantages** : accepte tous les formats, économique pour les gros volumes, adapté au Machine Learning
- **Limites** : qualité non garantie, demande plus de compétences techniques
- **Exemples d'outils** : Amazon S3, Azure Data Lake Storage, Google Cloud Storage

> **Attention :** sans documentation ni règles de gestion, un Data Lake devient un **Data Swamp** (marécage de données) : personne ne sait ce qu'il contient ni si les données sont fiables.

#### 1.4 Le Lakehouse

Le Lakehouse combine les deux approches : le stockage économique du Data Lake et la fiabilité du Data Warehouse. Il repose sur des formats de table ouverts, comme **Delta Lake** ou **Apache Iceberg**, qui ajoutent aux fichiers du lac :

- des transactions fiables (ACID)
- un contrôle du schéma
- un historique des versions

#### 1.5 Comparaison

| Critère | Data Warehouse | Data Lake | Lakehouse |
|---|---|---|---|
| Types de données | Surtout structurées | Tous | Tous |
| Schéma | À l'écriture | À la lecture | Contrôlé au niveau des tables |
| Coût du stockage | Plus élevé | Faible | Faible |
| Utilisateurs principaux | Analystes, métiers | Data engineers, data scientists | Tous ces profils |
| Usage principal | BI, reporting | Machine Learning, exploration | BI et Machine Learning |

#### 1.6 Organiser les données en couches

L'architecture en médaillon, courante dans les Lakehouses, organise les données en trois niveaux de qualité :

- **Bronze** : données brutes, telles que reçues
- **Silver** : données nettoyées, dédoublonnées et harmonisées
- **Gold** : données agrégées, prêtes pour les tableaux de bord

Parcours des données : Sources → Bronze → Silver → Gold → Power BI

#### 1.7 Le schéma en étoile

Dans un Data Warehouse, les données sont souvent modélisées en étoile :

- une **table de faits** au centre, qui contient les mesures (quantité, montant)
- des **tables de dimensions** autour, qui décrivent le contexte (client, produit, date, magasin)

#### 1.8 Optimiser le stockage

- **Format en colonnes** : un format comme Parquet permet de lire uniquement les colonnes utiles, contrairement au CSV
- **Partitionnement** : découper les données, par exemple par date, pour ne lire que la partie nécessaire

### 2. Exemple professionnel

L'entreprise e-commerce des séances précédentes veut maintenant exploiter aussi les photos de produits et les avis clients. Son Data Warehouse ne suffit plus. Elle met en place un Lakehouse :

1. **Bronze** : commandes, fichiers JSON de navigation, avis clients et photos, conservés dans leur format d'origine
2. **Silver** : commandes dédoublonnées, devises harmonisées, avis rattachés aux produits
3. **Gold** : ventes par jour, par produit et par région

Les analystes utilisent la couche Gold dans Power BI. Les data scientists utilisent les couches Bronze et Silver pour analyser les avis et recommander des produits.

Exemple de requête sur un schéma en étoile :

```sql
SELECT
    d.annee,
    m.region,
    SUM(f.montant) AS chiffre_affaires
FROM fait_ventes AS f
JOIN dim_date AS d ON f.date_id = d.date_id
JOIN dim_magasin AS m ON f.magasin_id = m.magasin_id
GROUP BY d.annee, m.region
ORDER BY d.annee, chiffre_affaires DESC;
```
