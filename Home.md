# Wiki — Microsoft Fabric Data Agent
## Guide Step-by-Step : De l'activation de la capacité au déploiement multi-canal

> **Statut :** Preview (certaines fonctionnalités)  
> **Mis à jour :** Mars 2026  
> **Auteur :** Michel MAMA TOULOU

> **Sources officielles :** [Microsoft Learn – Fabric Data Science](https://learn.microsoft.com/en-us/fabric/data-science/)

---

## Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Prérequis globaux](#2-prérequis-globaux)
3. [Étape 1 — Activer la capacité Microsoft Fabric](#3-étape-1--activer-la-capacité-microsoft-fabric)
4. [Étape 2 — Configurer les paramètres Tenant (Admin Portal)](#4-étape-2--configurer-les-paramètres-tenant-admin-portal)
5. [Étape 3 — Créer et configurer un Workspace](#5-étape-3--créer-et-configurer-un-workspace)
6. [Étape 4 — Préparer les sources de données](#6-étape-4--préparer-les-sources-de-données)
7. [Étape 5 — Créer le Fabric Data Agent](#7-étape-5--créer-le-fabric-data-agent)
8. [Étape 6 — Configurer le Data Agent](#8-étape-6--configurer-le-data-agent)
9. [Étape 7 — Tester et itérer](#9-étape-7--tester-et-itérer)
10. [Étape 8 — Publier le Data Agent](#10-étape-8--publier-le-data-agent)
11. [Étape 9 — Partager et gérer les permissions](#11-étape-9--partager-et-gérer-les-permissions)
12. [Étape 10 — Déploiement : Copilot Power BI](#12-étape-10--déploiement--copilot-power-bi)
13. [Étape 11 — Déploiement : Microsoft 365 Copilot & Teams](#13-étape-11--déploiement--microsoft-365-copilot--teams)
14. [Étape 12 — Déploiement : Microsoft Copilot Studio](#14-étape-12--déploiement--microsoft-copilot-studio)
15. [Étape 13 — Déploiement : Microsoft Foundry](#15-étape-13--déploiement--microsoft-foundry)
16. [Étape 14 — Utilisation programmatique (API / Notebook)](#16-étape-14--utilisation-programmatique-api--notebook)
17. [Tableau de référence des permissions](#17-tableau-de-référence-des-permissions)
18. [Limites connues et bonnes pratiques](#18-limites-connues-et-bonnes-pratiques)
19. [Dépannage (Troubleshooting)](#19-dépannage-troubleshooting)
20. [Références officielles](#20-références-officielles)

---

## 1. Vue d'ensemble

Le **Fabric Data Agent** est un artefact Microsoft Fabric qui transforme des données d'entreprise en une expérience de Q&R conversationnelle. Il utilise l'API **Azure OpenAI Assistant** en arrière-plan pour :

- Interpréter les questions en langage naturel
- Identifier automatiquement la bonne source de données (Lakehouse, Warehouse, KQL Database, Power BI Semantic Model, Ontologie)
- Générer et exécuter des requêtes SQL/DAX/KQL sécurisées
- Retourner une réponse structurée et lisible par l'humain

```
Utilisateur (langage naturel)
        ↓
   Fabric Data Agent
        ↓
   Azure OpenAI (orchestration)
        ↓
   Source de données (Lakehouse / Warehouse / PBI / KQL / Ontologie)
        ↓
   Résultat structuré → Utilisateur
```


   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/e383344ee5e6c32a51cdc92d814e9d65e9694c7a/images/dataagentrecap.jpg" width="75%">


### Canaux de déploiement disponibles

| Canal | Type | Statut |
|-------|-------|--------|
| Fabric (interface native) | Q&R direct | GA |
| Copilot Power BI | Intégration Copilot | Preview |
| Microsoft 365 Copilot / Teams | Agent Store | Preview |
| Microsoft Copilot Studio | Connected Agent | Preview |
| Azure AI Foundry | Knowledge Source | Preview |
| API / Notebook Fabric | Programmatique | GA |

---

## 2. Prérequis globaux

Avant de commencer, vérifier que les éléments suivants sont en place :

### Licences / Capacité

- ✅ Capacité **Fabric F2 ou supérieure** (recommandé : F4+ pour la production)
- ✅ **OU** Power BI Premium per capacity (P1 ou supérieur) avec Microsoft Fabric activé
- ✅ Pour le déploiement M365/Teams : licence **Microsoft 365 Copilot**

> 💡 Un **Fabric Trial** (60 jours gratuit) est disponible pour tester les fonctionnalités.

### Rôles requis

| Rôle | Périmètre |
|------|-----------|
| Fabric Administrator | Configuration tenant et capacité |
| Workspace Admin | Création du workspace et des items |
| Workspace Member/Contributor | Création du Data Agent |
| Azure AI Developer (RBAC) | Intégration Azure AI Foundry |

### Sources de données (au moins une)

- Lakehouse
- Warehouse
- Power BI Semantic Model (avec XMLA endpoints)
- KQL Database
- Ontologie

---

## 3. Étape 1 — Activer la capacité Microsoft Fabric

### 3.1 Créer une capacité Fabric (si inexistante)

1. Connectez-vous au **[portail Azure](https://portal.azure.com)**
2. Recherchez **Microsoft Fabric** dans la marketplace
3. Sélectionnez le SKU souhaité (minimum **F2** pour les Data Agents)
4. Choisissez la région — **important** : la région du Data Agent et celle des données doivent être dans la même zone géographique
5. La capacité apparaît automatiquement dans le tenant Fabric associé à la subscription

### 3.2 Activer Fabric sur une capacité existante

1. Dans **Microsoft Fabric**, cliquez sur l'icône ⚙️ (paramètres) en haut à droite
2. Sélectionnez **Admin portal**
3. Naviguez vers **Capacity settings** → onglet **Fabric capacity**
4. Sélectionnez votre capacité
5. Dans l'onglet **Delegate tenant settings**, sous **Microsoft Fabric**, développez **Users can create Fabric items**
6. Activez le toggle et cliquez **Apply**

### 3.3 Activer Fabric au niveau tenant

1. Dans l'**Admin Portal**, aller dans **Tenant settings**
2. Section **Microsoft Fabric** → **Users can create Fabric items**
3. Activer pour toute l'organisation ou pour des groupes de sécurité spécifiques
4. Cliquer **Apply**

> ⚠️ Les modifications de paramètres tenant peuvent prendre **jusqu'à 1 heure** pour prendre effet.

---

## 4. Étape 2 — Configurer les paramètres Tenant (Admin Portal)

Cette étape est critique : sans ces paramètres, le Data Agent ne fonctionnera pas.

### 4.1 Accès à l'Admin Portal

1. Connectez-vous à [app.fabric.microsoft.com](https://app.fabric.microsoft.com) avec un compte **Fabric Administrator**
2. Cliquez sur l'icône ⚙️ → **Admin portal**
3. Dans la navigation gauche, sélectionnez **Tenant settings**

### 4.2 Paramètres Copilot & Azure OpenAI à activer

Naviguez vers la section **Copilot and Azure OpenAI Service** :

| Paramètre | Description | Action requise |
|-----------|-------------|----------------|
| **Copilot and Azure OpenAI Service** | Active l'accès aux fonctionnalités AI | ✅ Activer |
| **Cross-geo processing for AI** | Requis si votre région est hors EU/US | ✅ Activer (si applicable) |
| **Cross-geo storing for AI** | Stockage de l'historique de conversation hors région | ✅ Activer (si applicable) |
| **Standalone Copilot experience** | Requis pour utiliser le Data Agent dans Copilot Power BI | ✅ Activer |

> 📍 Si votre capacité est dans la **zone EU ou US**, les paramètres cross-geo ne sont pas nécessaires.

### 4.3 Paramètres Fabric Data Agent

Dans la section **Fabric data agent** :

| Paramètre | Description | Action requise |
|-----------|-------------|----------------|
| **Fabric data agent creation** | Autorise les utilisateurs à créer des Data Agents | ✅ Activé par défaut — vérifier |

### 4.4 Paramètres Power BI / XMLA (si Semantic Model)

Dans la section **Integration settings** :

| Paramètre | Description | Action requise |
|-----------|-------------|----------------|
| **XMLA Endpoints** | Requis pour les sources Power BI Semantic Model | ✅ Activer si source PBI |

### 4.5 Activation dans le portail Power BI Admin

Pour que le Data Agent soit accessible dans **Copilot Power BI** :

1. Aller dans le **Power BI Admin Portal**
2. **Tenant settings** → **Copilot**
3. Activer **Standalone Copilot experience**

---

## 5. Étape 3 — Créer et configurer un Workspace

### 5.1 Créer un nouveau workspace

1. Dans Fabric, cliquez sur **Workspaces** dans la navigation gauche  
2. Cliquez sur **+ New workspace**

   <img src="https://raw.githubusercontent.com/Michel-MAMA/fabric-data-agent/57be8cb080df52b7f45dbbe836724ed5d835374f/images/Workspace%20creation.png" width="25%">

3. Donnez un nom descriptif (ex : `WS-DataAgent-Production`)

   <img src="https://raw.githubusercontent.com/Michel-MAMA/fabric-data-agent/57be8cb080df52b7f45dbbe836724ed5d835374f/images/Name%20the%20workspace.png" width="50%">

4. Dans les paramètres avancés, sélectionnez le **mode licence** :
   - **Fabric capacity** → sélectionnez votre capacité F2+  
   - **Premium capacity** → sélectionnez votre capacité P1+  

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/workspace-licence-assignment.png" width="50%">



### 5.2 Assigner la capacité au workspace

1. Dans les **paramètres du workspace** → **License info**
2. Cliquer **Edit** et sélectionner votre capacité Fabric
3. Sauvegarder

### 5.3 Gestion des accès workspace

| Rôle Workspace | Permissions |
|----------------|-------------|
| **Admin** | Contrôle total |
| **Member** | Peut créer et modifier des items, dont le Data Agent |
| **Contributor** | Peut créer des items |
| **Viewer** | Lecture seule |

> 💡 Attribuez au minimum le rôle **Member** aux utilisateurs qui devront créer ou éditer le Data Agent.

---

## 6. Étape 4 — Préparer les sources de données

Le Data Agent supporte **jusqu'à 5 sources de données** en combinaison libre.

### 6.1 Option A — Lakehouse (recommandé pour démarrer)

#### Créer un Lakehouse

1. Dans le workspace, cliquer **+ New item**

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/create%20item%20for%20noteboke.png" width="50%">

2. Rechercher **Lakehouse** et le créer

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/3d5fa4940e2f7e0fab7eb9762b6984783b50d8eb/images/lakehouse.png" width="50%">

3. Nommer le Lakehouse (ex : `LH_SalesData`)

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/3d5fa4940e2f7e0fab7eb9762b6984783b50d8eb/images/name_create_lh.png" width="50%">

#### Charger les données via Notebook (exemple AdventureWorks)

1. Créer un **Notebook** dans le workspace

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/create%20item%20for%20noteboke.png" width="50%">

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/b674a29475992511092d6b0e60ae9c2dc03cc427/images/create_notebook.png" width="50%">

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/b674a29475992511092d6b0e60ae9c2dc03cc427/images/notebook.png" width="50%">


2. Dans l'Explorer, sélectionner **+ Data sources** et lier le Lakehouse

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/f8624aacc0edc4fb5be4a027165b2a3284d6475e/images/add_lh2nb.png" width="50%">

3. Coller le code suivant dans une cellule :

```python
import pandas as pd
from tqdm.auto import tqdm

base = "https://synapseaisolutionsa.z13.web.core.windows.net/data/AdventureWorks"

# Charger la liste des tables
df_tables = pd.read_csv(f"{base}/adventureworks.csv", names=["table"])

for table in (pbar := tqdm(df_tables['table'].values)):
    pbar.set_description(f"Uploading {table} to lakehouse")
    df = pd.read_parquet(f"{base}/{table}.parquet")
    spark.createDataFrame(df).write.mode('overwrite').saveAsTable(table)
```

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/5f07b4eea9c267d13490b93b70e320b4d598aa7f/images/paste_code2nb.png" width="100%">

4. Cliquer **Run all**

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/runall.png" width="50%">

5. Après exécution, **arrêter la session Notebook** (Notebook toolbar → Stop session)

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/stopsession.png" width="50%">

> ⚠️ Ne pas laisser un Notebook tourner indéfiniment — cela consomme de la capacité Fabric.

### 6.2 Option B — Warehouse

1. Créer un **Warehouse** dans le workspace
2. Charger les données via pipelines Data Factory ou scripts SQL
3. Vérifier que l'utilisateur qui configure le Data Agent a au moins `SELECT` sur les tables pertinentes

### 6.3 Option C — Power BI Semantic Model

1. Le Semantic Model doit être publié dans le workspace
2. L'utilisateur doit avoir la permission **Build** (Read seul est insuffisant)
3. Les XMLA endpoints doivent être activés dans les tenant settings (voir étape 2)

### 6.4 Option D — KQL Database

1. Créer une **KQL Database** dans le workspace (via Real-Time Intelligence)
2. Charger les données via Event Stream, Data Factory ou scripts KQL
3. Attribuer le rôle **Reader** aux utilisateurs du Data Agent

---

## 7. Étape 5 — Créer le Fabric Data Agent

### 7.1 Création de l'item

1. Dans votre workspace, cliquer **+ New item**

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/create%20item%20for%20noteboke.png" width="50%">

2. Dans l'onglet **All items**, rechercher **Fabric data agent**
3. Sélectionner l'option

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/data%20agent%20item.png" width="50%">

### 7.2 Nommer le Data Agent

1. Une fenêtre s'ouvre pour saisir le nom

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/dataagentcreation.png" width="50%">

2. Choisir un nom descriptif (ex : `DA-SalesInsights`, `DA-HRAnalytics`)
3. Cliquer **Create**

L'interface du Data Agent s'ouvre avec :
- Un **panneau Explorer** à gauche (sources de données)
- Un **chat de test** au centre
- Des **boutons de configuration** à droite

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/dataagent%20interface.png" width="50%">

---

## 8. Étape 6 — Configurer le Data Agent

### 8.1 Ajouter les sources de données

1. Dans le panneau Explorer, cliquer **+ Data sources**

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/data%20agent%20data%20source.png" width="50%">

2. Sélectionner le type de source (Lakehouse, Warehouse, PBI Semantic Model, KQL Database, Ontologie)
3. Naviguer vers la source souhaitée et cliquer **Add**
4. Répéter pour chaque source (maximum 5 sources)

### 8.2 Sélectionner les tables pertinentes

1. Une fois la source ajoutée, cliquer sur son nom dans l'Explorer
2. La liste des tables disponibles s'affiche
3. Cocher **uniquement les tables nécessaires** — limiter aux tables pertinentes améliore la précision

> 💡 Exemple de sélection pour AdventureWorks :
> - `dimcustomer` — données démographiques clients
> - `dimdate` — données temporelles
> - `dimgeography` — données géographiques
> - `dimproduct`, `dimproductcategory`
> - `factinternetsales`, `factresellersales`

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/table%20selected.png" width="50%">

### 8.3 Ajouter des instructions (Data Agent Instructions)

Les instructions guident l'IA dans le choix de la bonne source et dans l'interprétation des questions.

1. Cliquer sur **Data agent instructions** (bouton à droite)

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/669a096eeaa90aab7c6605d2b90537b87e0821f1/images/agent%20instruction.png" width="50%">

2. Le panneau des instructions s'ouvre
3. Rédiger des instructions claires, par exemple:  

```
Cette source de données contient des informations de ventes AdventureWorks.

- Pour les questions sur les clients, utiliser la table dimcustomer
- Pour les analyses temporelles, utiliser dimdate
- Pour les données géographiques, utiliser dimgeography
- Pour les ventes internet, utiliser factinternetsales
- Pour les ventes revendeurs, utiliser factresellersales

Retourner les résultats en français si la question est en français.
```

> 💡 **Bonnes pratiques pour les instructions :**
> - Définir le vocabulaire métier spécifique à l'organisation
> - Indiquer quelle source privilégier pour quel type de question
> - Spécifier les unités, devises, ou formats attendus

### 8.4 Ajouter des exemples de requêtes (Few-shot Learning)

Les exemples de paires question/requête améliorent significativement la précision des réponses.

1. Cliquer sur **Setup** (bouton à gauche fenêtre explorer)
2. Sélectionner la source de données concernée
3. Cliquer **Add or Edit Example Queries**
4. Ajouter des paires question → SQL/KQL

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/Dataagentquery.png" width="50%">

**Exemple pour un Lakehouse :**

```
Question: Quel est le chiffre d'affaires total par mois pour cette année ?

SELECT
    YEAR(OrderDate) AS Year,
    MONTH(OrderDate) AS Month,
    SUM(SalesAmount) AS MonthlySales,
    SUM(SUM(SalesAmount)) OVER (
        PARTITION BY YEAR(OrderDate)
        ORDER BY YEAR(OrderDate), MONTH(OrderDate)
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS CumulativeTotal
FROM factinternetsales
GROUP BY YEAR(OrderDate), MONTH(OrderDate)
ORDER BY Year, Month
```

```
Question: Quels sont les 10 produits les plus vendus ?

SELECT TOP 10
    p.EnglishProductName,
    SUM(f.SalesAmount) AS TotalSales
FROM factinternetsales f
JOIN dimproduct p ON f.ProductKey = p.ProductKey
GROUP BY p.EnglishProductName
ORDER BY TotalSales DESC
```

> ⚠️ L'ajout d'exemples n'est **pas supporté** pour les sources Power BI Semantic Model.
> Chaque source peut recevoir **jusqu'à 100 exemples**.

---

## 9. Étape 7 — Tester et itérer

### 9.1 Tester dans l'interface native

1. Utiliser le **chat central** pour poser des questions en langage naturel
2. Exemples de questions à tester :
   - "Quel est le total des ventes du mois dernier ?"
   - "Quels clients ont acheté plus de 5 fois ?"
   - "Montre-moi les ventes par région géographique"

### 9.2 Basculer entre version Draft et Published

- Pendant le développement, vous travaillez sur la **version Draft**
- Après publication, vous pouvez tester en parallèle **Draft vs Published**
- Le bouton de bascule est disponible en haut de l'interface

### 9.3 Itération et amélioration

- Ajouter des exemples de requêtes pour les cas d'usage fréquents
- Affiner les instructions si l'IA choisit la mauvaise source
- Collaborer avec les futurs utilisateurs pour recueillir leurs questions types
- Tester avec différents types de questions (simples, complexes, multi-tables)

---

## 10. Étape 8 — Publier le Data Agent

La publication crée une **version en lecture seule** partageable avec d'autres utilisateurs.

### 10.1 Processus de publication

1. Cliquer sur le bouton **Publish** en haut de l'interface

2. La fenêtre **Publish data agent** s'ouvre

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/publish.png" width="50%">

3. Rédiger une **description détaillée** de l'agent, par exemple :

```
Cet agent permet d'interroger les données de ventes AdventureWorks.
Il répond aux questions sur les clients, les produits, les territoires de vente
et les tendances temporelles. Les données couvrent les ventes internet et revendeurs.
Pour des questions sur les métriques financières, interrogez directement cet agent.
```

> 💡 La description devient le `description_for_model` utilisé par Microsoft 365 Copilot pour décider quand invoquer l'agent. Une description précise et riche est essentielle.

4. Cliquer **Publish**
5. L'URL publiée apparaît dans les paramètres de l'agent sous **Settings → Publishing**

### 10.2 Mettre à jour la description sans republier

1. Aller dans **Settings** → **Publishing**
2. Modifier la description
3. Sauvegarder sans déclencher une nouvelle publication complète

### 10.3 Republication après modifications

Après avoir amélioré le Draft, republier pour mettre à jour la version partagée :

1. Vérifier le Draft en mode test
2. Comparer Draft vs Published avec les mêmes questions

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/draft%20publish.png" width="50%">

3. Si satisfaisant, cliquer **Publish** à nouveau

---

## 11. Étape 9 — Partager et gérer les permissions

### 11.1 Partager le Data Agent

1. Dans le workspace ou depuis l'interface du Data Agent, cliquer **Share**
2. Saisir les adresses email des utilisateurs ou groupes de sécurité
3. Sélectionner le niveau de permission approprié

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/5f07b4eea9c267d13490b93b70e320b4d598aa7f/images/share%20permission.png" width="50%">

### 11.2 Modèles de permissions du Data Agent

| Permission | Capacités |
|-----------|-----------|
| **(Aucune sélection)** | Interroger uniquement la version **Published** — pas d'accès aux configurations |
| **View details** | Voir les configurations (Draft + Published), interroger l'agent — sans modification |
| **Edit and view details** | Accès complet : voir, modifier et interroger les versions Draft et Published |

### 11.3 Permissions requises sur les sources de données

Les utilisateurs doivent également avoir accès aux données sous-jacentes :

| Source | Permission minimale | Notes |
|--------|---------------------|-------|
| **Power BI Semantic Model** | **Build** (Read seul insuffisant) | Read seul bloque les requêtes générées |
| **Lakehouse** | Read sur l'item Lakehouse | Write non requis |
| **Warehouse** | Read / SELECT sur les tables | |
| **KQL Database** | Rôle Reader | |
| **Ontologie** | Read sur l'ontologie + Read sur la source liée | |

> ⚠️ Le Data Agent respecte intégralement la **Row-Level Security (RLS)** et la **Column-Level Security (CLS)** définies sur les sources de données.

> 📋 **Principe du moindre privilège :** N'accordez que les permissions strictement nécessaires. Pour les Semantic Models, accordez **Build** sans assigner de rôle workspace plus large.

### 11.4 Partager avant publication

Si vous partagez avant de publier :
- Les utilisateurs avec **(aucune permission)** ne peuvent **pas interroger** l'agent (pas encore de version Published)
- Les utilisateurs avec **View details** ou **Edit and view details** peuvent accéder à la version Draft

---

## 12. Étape 10 — Déploiement : Copilot Power BI

### 12.1 Prérequis spécifiques

- Paramètre **Standalone Copilot experience** activé dans le Power BI Admin Portal
- L'agent doit être **Published**

### 12.2 Accéder au Data Agent depuis Copilot Power BI

1. Dans Fabric/Power BI, cliquer sur le bouton **Copilot** dans la navigation gauche

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/copilotstandalone.png" width="10%">

2. Dans la zone de chat en bas, cliquer **Add items for better results**
3. Sélectionner **Data agents** dans la fenêtre
4. Choisir votre Data Agent dans la liste (seuls les agents accessibles sont visibles)
5. Cliquer **Confirm**

### 12.3 Utilisation multi-items

Vous pouvez combiner dans le même chat Copilot :
- Plusieurs Data Agents
- Des rapports Power BI
- Des Semantic Models

### 12.4 Interaction

Posez vos questions directement dans le chat Copilot. L'orchestrateur détermine automatiquement quel item utiliser selon le contexte de la question.

---

## 13. Étape 11 — Déploiement : Microsoft 365 Copilot & Teams

### 13.1 Prérequis spécifiques

- Licence **Microsoft 365 Copilot** ou abonnement commercial Office 365
- L'agent doit être **Published**
- L'administrateur M365 doit avoir activé **Copilot extensibility**
- Tous les tenant settings Fabric doivent être actifs (voir Étape 2)

### 13.2 Processus de déploiement

Après publication du Data Agent dans Fabric, il apparaît automatiquement dans l'**Agent Store** de Microsoft 365 Copilot.

> ⏱️ Quelques secondes à minutes peuvent être nécessaires pour l'apparition dans le store.

### 13.3 Utiliser le Data Agent dans M365 Copilot / Teams

1. Ouvrir **Microsoft 365 Copilot** (dans Teams ou sur [microsoft365.com](https://microsoft365.com))
2. Dans la navigation gauche, chercher votre agent dans la liste ou via l'**Agent Store**
3. Cliquer sur l'agent pour ouvrir une conversation dédiée
4. **OU** dans le chat principal, taper `@` suivi du nom de l'agent pour le mentionner

### 13.4 Partager avec des collègues dans Teams

1. Sélectionner le nom de l'agent
2. Cliquer **Share**
3. Copier le lien et l'envoyer en chat 1:1, en conversation de groupe, ou dans un canal Teams

> ⚠️ Les destinataires doivent avoir accès au Data Agent **ET** aux sources de données sous-jacentes.

### 13.5 Optimiser les réponses M365 Copilot

Pour minimiser les reformulations de M365 Copilot, ajouter dans la description de publication :

```
Les résultats de cet agent doivent être retournés tels quels, sans résumer,
reformuler ou ajouter d'interprétation supplémentaire.
```

### 13.6 Vérification administrative M365

Si les agents n'apparaissent pas :
1. L'admin M365 doit vérifier que **Copilot extensibility** est activé
2. Aller dans **Microsoft 365 Admin Center** → **Settings** → **Integrated apps**
3. Vérifier les paramètres de gestion des agents Copilot

---

## 14. Étape 12 — Déploiement : Microsoft Copilot Studio

Cette intégration permet de déployer votre Data Agent dans **Teams, des sites web, et Microsoft 365 Copilot** via un agent personnalisé Copilot Studio.

### 14.1 Prérequis spécifiques

- Licence **Microsoft 365 Copilot** + licence utilisateur pour la gestion des agents
- L'agent Fabric doit être **Published** avec une description riche
- Le Data Agent et Copilot Studio doivent être sur le **même tenant**
- Se connecter avec le **même compte** sur Fabric et Copilot Studio
- Permission **Read** minimum sur le Data Agent
- Permission pour créer et modifier des agents dans Copilot Studio

### 14.2 Créer un agent dans Copilot Studio

1. Aller sur [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)
2. Sélectionner l'**environnement** Power Platform cible
3. Dans le panneau gauche, cliquer **Create** → **+ New agent**
4. Donner un **nom** et une **description** à votre agent custom
5. Sauvegarder les modifications

### 14.3 Connecter le Fabric Data Agent

1. Dans l'agent Copilot Studio, aller dans l'onglet **Agents** (panneau supérieur)
2. Cliquer **+ Add**
3. Sélectionner **Microsoft Fabric** dans la catégorie *Choose how you want to extend your agent*
4. Si une connexion Fabric existe déjà → sélectionner **Next**
5. Sinon → **Create new connection** pour créer une connexion Fabric ↔ Copilot Studio
6. Dans la liste, sélectionner le **Fabric Data Agent** voulu → **Next**
7. Ajuster la description si nécessaire → **Add agent**

### 14.4 Configurer l'authentification

Dans les détails du Data Agent connecté, choisir l'un des modes :

| Mode | Description | Usage recommandé |
|------|-------------|------------------|
| **User authentication** | Chaque utilisateur final s'authentifie avec ses propres droits | Production (recommandé) |
| **Agent author authentication** | L'auteur de l'agent s'authentifie pour tous | Démonstrations |

> ✅ En mode **User authentication**, l'utilisateur doit avoir accès au Data Agent ET aux sources de données.

### 14.5 Activer l'orchestration générative

1. Dans Copilot Studio, cliquer **Settings** (en haut du panneau de test)
2. Sous **Orchestration**, sélectionner l'option d'orchestration générative
3. Sauvegarder

### 14.6 Tester dans Copilot Studio

Utiliser le panneau de chat à droite pour valider que les questions sont bien routées vers le Fabric Data Agent.

### 14.7 Déployer vers Teams

1. Dans Copilot Studio, aller dans **Channels**
2. Sélectionner **Teams and Microsoft 365 Copilot**
3. Cliquer **Add channel**
4. Une fois activé, cliquer **See agent in Teams** → Teams s'ouvre avec l'agent

> ⚠️ La fonctionnalité de l'agent custom avec le Fabric Data Agent connecté n'est **pas encore supportée** directement dans Microsoft 365 Copilot via ce chemin — utiliser le canal Teams à la place.

---

## 15. Étape 13 — Déploiement : Microsoft Foundry

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/5f0b3e9dafab831385cdf4bcca00a4b1e1d4764e/images/microsoft-foundry.jpg" width="100%">

Cette intégration permet à vos agents Azure AI d'utiliser le Data Agent comme **source de connaissance** avec un accès sécurisé par identité (On-Behalf-Of).

### 15.1 Prérequis spécifiques

- L'agent Fabric doit être **Published** (récupérer l'URL publiée)
- Le Data Agent Fabric et Azure AI Foundry doivent être sur le **même tenant**
- Se connecter avec le **même compte** sur Fabric et Foundry

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/foundrycreation.png" width="50%">

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/foundrycreation2.png" width="50%">

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/foundrydataagent.png" width="50%">

- Rôle **Azure AI Developer** (RBAC) minimum pour les développeurs et utilisateurs finaux

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/permission%20foundry.png" width="50%">

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/77e425a23251210aa5f3b8c221e74e9b263bafad/images/azure%20ai%20developer.png" width="50%">

- Permission **Read** minimum sur le Data Agent Fabric

> ⚠️ **Limitation actuelle :** Seule l'authentification utilisateur (OBO) est supportée. Les Service Principal Names (SPN) ne sont pas supportés.

### 15.2 Récupérer les IDs du Data Agent Fabric

L'URL publiée du Data Agent a le format suivant :

```
https://fabric.microsoft.com/groups/<workspace_id>/aiskills/<artifact_id>
```

Extraire le **workspace_id** et l'**artifact_id** depuis cette URL — ils sont nécessaires pour créer la connexion dans Foundry.

Pour retrouver l'URL :
1. Dans le Data Agent Fabric → **Settings**

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/67a5f2f13f034d54da6c98a9108e1c0338194563/images/dataagentsettings.png" width="50%">

2. Section **Publishing** → copier l'URL de l'endpoint publié

   <img src="https://github.com/Michel-MAMA/fabric-data-agent/blob/67a5f2f13f034d54da6c98a9108e1c0338194563/images/workspaceid_artefactid.png" width="50%">


### 15.3 Ajouter le Data Agent via l'interface Foundry (UI)

1. Aller sur le **[portail Azure AI Foundry](https://ai.azure.com)**
2. Ouvrir votre projet Foundry
3. Dans le panneau gauche, sous **Build and Customize**, sélectionner **Agents**
4. Sélectionner un agent existant ou créer un **New Agent**
5. Dans le Setup panel à droite, faire défiler jusqu'à la section **Knowledge**
6. Cliquer **Add** → sélectionner **Microsoft Fabric**
7. Créer une nouvelle connexion :
   - **workspace-id** : ID du workspace Fabric (cocher **Is Secret**)
   - **artifact-id** : ID du Data Agent (cocher **Is Secret**)
   - Nommer la connexion
   - Choisir si disponible pour tous les projets ou uniquement ce projet
8. Sélectionner la connexion créée → confirmer

### 15.4 Ajouter le Data Agent par code (Python SDK)

```python
import os
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential
from azure.ai.agents.models import FabricTool, ListSortOrder

# Connexion au projet Foundry
project_client = AIProjectClient(
    endpoint=os.environ["PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential()
)

agents_client = project_client.agents

# Créer l'agent avec le Fabric Data Agent comme outil
fabric_connection_id = os.environ["FABRIC_CONNECTION_ID"]
fabric_tool = FabricTool(connection_id=fabric_connection_id)

agent = agents_client.create_agent(
    model="gpt-4o-mini",  # Modèle pour l'orchestration uniquement
    name="Fabric Sales Agent",
    instructions="""
    Pour toutes les questions relatives aux ventes, clients ou produits,
    utiliser l'outil Fabric pour interroger les données.
    """,
    tools=fabric_tool.definitions,
)

# Créer un thread et envoyer une question
thread = agents_client.threads.create()
message = agents_client.messages.create(
    thread_id=thread.id,
    role="user",
    content="Quel est le total des ventes du trimestre dernier ?"
)

# Exécuter l'agent
run = agents_client.runs.create_and_process(
    thread_id=thread.id,
    agent_id=agent.id
)

if run.status == "failed":
    print(f"Erreur : {run.last_error}")

# Afficher les résultats
messages = agents_client.messages.list(
    thread_id=thread.id,
    order=ListSortOrder.ASCENDING
)
for msg in messages:
    if msg.text_messages:
        print(f"{msg.role}: {msg.text_messages[-1].text.value}")
```

### 15.5 Instructions Foundry recommandées

Dans la configuration de l'agent Foundry, ajouter des instructions explicites :

```
Pour les données clients, produits et ventes, utiliser systématiquement l'outil Fabric.
Ne pas tenter de répondre aux questions de données sans invoquer l'outil Fabric.
```

> 💡 **Conseil :** Utiliser `gpt-4o-mini` comme modèle d'orchestration Foundry — il est recommandé pour réduire les coûts et la latence. Le modèle utilisé par Foundry **n'affecte pas** le modèle interne du Data Agent Fabric.

### 15.6 Alignement géographique

> ⚠️ **Critique :** La région du projet Foundry et la région de la capacité Fabric doivent être dans la **même zone géographique** (ex : les deux en West Europe). Un mismatch de région provoque des erreurs de création d'agent.

---

## 16. Étape 14 — Utilisation programmatique (API / Notebook)

### 16.1 Via un Notebook Fabric (OpenAI SDK)

Après publication, l'agent expose une API compatible OpenAI Assistants. Depuis un Notebook Fabric :

```python
%pip install "openai==1.70.0"
%pip install "synapseml==1.0.5"
%pip install pandas tqdm
```

```python
import typing as t
import time
import uuid
from openai import OpenAI
from openai._models import FinalRequestOptions
from openai._types import Omit
from openai._utils import is_given
from synapse.ml.mlflow import get_mlflow_env_config

# URL de l'agent publié (récupérée dans Settings → Publishing)
base_url = "https://<votre-base-url-publiée>"
question = "Quel est le total des ventes par région ?"

configs = get_mlflow_env_config()

class FabricOpenAI(OpenAI):
    def __init__(self, api_version: str = "2024-05-01-preview", **kwargs: t.Any) -> None:
        self.api_version = api_version
        default_query = kwargs.pop("default_query", {})
        default_query["api-version"] = self.api_version
        super().__init__(
            api_key="",
            base_url=base_url,
            default_query=default_query,
            **kwargs,
        )

    def _prepare_options(self, options: FinalRequestOptions) -> None:
        headers: dict[str, str | Omit] = (
            {**options.headers} if is_given(options.headers) else {}
        )
        options.headers = headers
        headers["Authorization"] = f"Bearer {configs.driver_aad_token}"
        if "Accept" not in headers:
            headers["Accept"] = "application/json"
        if "ActivityId" not in headers:
            headers["ActivityId"] = str(uuid.uuid4())
        return super()._prepare_options(options)

def pretty_print(messages):
    print("--- Conversation ---")
    for m in messages:
        print(f"{m.role}: {m.content[0].text.value}")

fabric_client = FabricOpenAI()

# Initialiser la session
assistant = fabric_client.beta.assistants.create(model="not used")
thread = fabric_client.beta.threads.create()
fabric_client.beta.threads.messages.create(
    thread_id=thread.id, role="user", content=question
)
run = fabric_client.beta.threads.runs.create(
    thread_id=thread.id, assistant_id=assistant.id
)

# Attendre la complétion avec timeout
terminal_states = {"completed", "failed", "cancelled", "requires_action"}
poll_interval = 2
timeout_seconds = 300
start_time = time.time()

while run.status not in terminal_states:
    if time.time() - start_time > timeout_seconds:
        raise TimeoutError(f"Timeout après {timeout_seconds}s (status={run.status})")
    run = fabric_client.beta.threads.runs.retrieve(
        thread_id=thread.id, run_id=run.id
    )
    print(f"Status: {run.status}")
    time.sleep(poll_interval)

# Afficher les résultats
response = fabric_client.beta.threads.messages.list(
    thread_id=thread.id, order="asc"
)
pretty_print(response)

# Nettoyage
fabric_client.beta.threads.delete(thread_id=thread.id)
```

### 16.2 Bonnes pratiques API

- Toujours implémenter un **timeout** (300s recommandés)
- Polling interval minimum : **2-5 secondes**
- **Supprimer les threads** après usage pour libérer les ressources
- **Arrêter la session Notebook** après exécution

---

## 17. Tableau de référence des permissions

### Permissions Data Agent

| Niveau | Peut interroger | Peut voir les configs | Peut modifier | Accès Draft | Accès Published |
|--------|----------------|----------------------|---------------|-------------|-----------------|
| Aucune (défaut) | ✅ Published | ❌ | ❌ | ❌ | ✅ |
| View details | ✅ | ✅ | ❌ | ✅ | ✅ |
| Edit and view details | ✅ | ✅ | ✅ | ✅ | ✅ |

### Permissions sources de données

| Source | Permission minimale | Permission pour modifier |
|--------|---------------------|--------------------------|
| Power BI Semantic Model | **Build** | N/A (lecture seule via agent) |
| Lakehouse | **Read** | Write (non requis) |
| Warehouse | **SELECT** sur tables | DML/DDL (non requis) |
| KQL Database | Rôle **Reader** | Rôles supérieurs (non requis) |
| Ontologie | **Read** + Read sur la source liée | N/A |

### Permissions Azure AI Foundry

| Rôle RBAC | Périmètre | Accès |
|-----------|-----------|-------|
| Azure AI Developer | Projet Foundry | Créer/tester des agents avec Fabric |
| Azure AI User | Projet Foundry | Utiliser les agents |
| Azure AI Administrator | Service Foundry | Administration complète |

---

## 18. Limites connues et bonnes pratiques

### Limites techniques actuelles

| Limitation | Détail |
|-----------|--------|
| **Sources de données max** | 5 sources par Data Agent |
| **Exemples de requêtes max** | 100 exemples par source |
| **Réponses limitées** | Maximum 25 lignes × 25 colonnes par réponse |
| **Semantic Models + exemples** | Non supporté (examples uniquement pour Lakehouse/Warehouse/KQL) |
| **Foundry : 1 seul Fabric Agent** | Un seul Fabric Data Agent par agent Foundry |
| **Mêmes régions obligatoires** | La source de données et le Data Agent doivent être dans la même région capacité |
| **Authentification SPN** | Non supportée (uniquement OBO/identité utilisateur) |
| **Conservation historique** | 28 jours maximum si non supprimé manuellement |

### Bonnes pratiques

1. **Instructions précises** : Plus les instructions sont spécifiques, plus les réponses sont pertinentes
2. **Exemples variés** : Couvrir les cas d'usage complexes avec des exemples SQL réalistes
3. **Tester avant de publier** : Toujours valider en mode Draft avant de republier
4. **Arrêter les notebooks** : Éviter les notebooks en cours d'exécution inutilement
5. **Moindre privilège** : N'attribuer que les permissions strictement nécessaires
6. **Description riche** : Une description détaillée améliore l'invocation automatique par M365 Copilot
7. **Aligner les régions** : Capacity Fabric, sources de données, et projet Foundry dans la même zone géographique

---

## 19. Dépannage (Troubleshooting)

### L'agent ne répond pas aux questions

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| "Copilot extensibility not enabled" | Paramètre M365 désactivé | Contacter l'admin M365 pour activer Copilot extensibility |
| L'agent n'apparaît pas dans l'Agent Store | Agent non publié ou délai d'indexation | Vérifier la publication, attendre quelques minutes |
| Réponse vide ou erreur d'autorisation | Permissions insuffisantes sur la source | Vérifier les permissions (Build pour PBI, Read pour Lakehouse) |
| "Cross-geo" error | Paramètres tenant désactivés | Activer Cross-geo processing/storing dans Admin Portal |

### Intégration Foundry

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| "Create assistant failed" | Mismatch de région | Aligner région Foundry et capacité Fabric |
| Réponse transiente échouée | Bug intermittent côté Microsoft | Implémenter une logique de retry |
| Agent Fabric non invoqué | Instructions Foundry insuffisantes | Ajouter des instructions explicites d'invocation du Fabric tool |
| SPN authentication error | SPN non supporté | Utiliser l'authentification utilisateur (OBO) uniquement |

### Intégration Copilot Studio

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| Fabric Data Agent absent de la liste | Agent non publié ou mauvais compte | Publier l'agent, vérifier le compte de connexion |
| Erreur de tenant | Tenants différents | Vérifier que Fabric et Copilot Studio sont sur le même tenant |
| Orchestration génère de mauvaises réponses | Orchestration générative désactivée | Activer l'orchestration générative dans Settings |

---

## 20. Références officielles

| Ressource | URL |
|-----------|-----|
| Concept Data Agent | https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent |
| Créer un Data Agent | https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent |
| Tutoriel end-to-end (AdventureWorks) | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-end-to-end-tutorial |
| Partage et permissions | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-sharing |
| Paramètres tenant | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-tenant-settings |
| Paramètres Copilot tenant | https://learn.microsoft.com/en-us/fabric/admin/service-admin-portal-copilot |
| Activer Fabric (tenant) | https://learn.microsoft.com/en-us/fabric/admin/fabric-switch |
| Gérer les capacités | https://learn.microsoft.com/en-us/fabric/admin/capacity-settings |
| Déploiement M365 Copilot | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-365-copilot |
| Déploiement Copilot Studio | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio |
| Déploiement Azure AI Foundry | https://learn.microsoft.com/en-us/fabric/data-science/data-agent-foundry |
| Foundry Agent + Fabric Tool | https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric |
| Vue d'ensemble Copilot in Fabric | https://learn.microsoft.com/en-us/fabric/fundamentals/copilot-fabric-overview |




