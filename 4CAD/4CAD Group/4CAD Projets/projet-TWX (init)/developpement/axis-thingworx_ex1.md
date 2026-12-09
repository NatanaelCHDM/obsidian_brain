
# Projet_ThingWorx_Gestion_Parc_Machines_Industrielles


# 🏭 **Projet ThingWorx – Gestion d’un Parc de Machines Industrielles**

## 🎯 **Objectif général**

Développer, sur ThingWorx Composer, une application complète de **supervision industrielle** pour gérer un **parc de machines**, en intégrant la collecte de données temps réel, les alertes, les dashboards, la sécurité, les extensions, et la connexion à des sources externes.

Ce projet suit une **progression modulaire** correspondant aux fonctionnalités clés de ThingWorx, de la création d’objets simples jusqu’à l’administration complète d’une solution connectée.

---

## 🗂️ **CONTEXTE DU SCÉNARIO**

Une usine dispose de plusieurs machines (pompes, moteurs, compresseurs) et souhaite :
- surveiller en temps réel leur température, consommation, et état de fonctionnement,
- recevoir des alertes en cas d’anomalie,
- historiser les données pour le suivi de maintenance,
- permettre à différents utilisateurs (techniciens, superviseurs) d’accéder aux informations selon leurs droits.

---

## 🧭 **CHRONOLOGIE DU PROJET**

### 🔹 **MODULES 1 à 3 – Démarrage et Préparation**
#### 1️⃣ Introduction à ThingWorx Composer
- Ouvrir ThingWorx Composer et explorer les menus **Modeling**, **Monitoring**, **Security**, **Visualization**.
- Créer un **projet** :
    - **Nom** : `ParcMachines_Projet`
    - **Description** : "Application de supervision et gestion du parc de machines industrielles."
#### 2️⃣ Connexion Utilisateur
- Vérifier la connexion avec ton utilisateur administrateur (`Administrator`).
- Créer un utilisateur secondaire :
    - **Nom** : `tech_maintenance`
    - **Mot de passe** : `Technologiapassword123`
    - **Description** : "Technicien chargé de la maintenance des équipements."
#### 3️⃣ Import / Export
- Exporter le projet (`ParcMachines_Projet`) pour créer une **sauvegarde initiale** (`ParcMachines_Init.twx`).
---
### 🔹 **MODULES 4 à 6 – Organisation du projet**
#### 4️⃣ Extensions
- Installer l’extension `ptc-google-maps-extension` (ou `ptc-chart-widgets-extension`).
- Vérifier que le widget apparaît dans les mashups.
#### 5️⃣ Model Tags
- Créer un **Model Tag** :
    - **Nom** : `Industrie.Machines`
    - **Description** : "Tag pour toutes les entités liées aux machines industrielles."
#### 6️⃣ Création du Projet
- Associer toutes les entités créées à `ParcMachines_Projet` et au tag `Industrie.Machines`.
---
### 🔹 **MODULES 7 à 10 – Structure des objets**
#### 7️⃣ Entités
- Créer un **Thing Template** et un **Thing Shape** pour modéliser les machines.
#### 8️⃣ Thing Shape : `TS_MachineMetrics`

| Propriété           | Type     | Description                                |
| ------------------- | -------- | ------------------------------------------ |
| Température         | Number   | Température instantanée de la machine (°C) |
| ConsommationEnergie | Number   | Consommation électrique actuelle (kWh)     |
| EtatFonctionnement  | String   | État ("En marche", "Arrêt", "Erreur")      |
| DerniereMaintenance | DateTime | Date de la dernière maintenance            |
#### 9️⃣ Thing Template : `TT_MachineIndustrielle`
- Hérite de `GenericThing`
- Implémente la shape `TS_MachineMetrics`
- Lier un **Value Stream** (à venir).
#### 🔟 Création des objets (Things)
Créer 3 machines :

| Nom                  | Template               | Description                  |
| -------------------- | ---------------------- | ---------------------------- |
| Machine_Pompe1       | TT_MachineIndustrielle | Pompe hydraulique principale |
| Machine_Moteur2      | TT_MachineIndustrielle | Moteur du convoyeur          |
| Machine_Compresseur3 | TT_MachineIndustrielle | Compresseur d’air            |

---
### 🔹 **MODULES 11 à 15 – Services et Sources**
#### 11️⃣ ThingWorx REST API
- Activer les services REST pour `Machine_Pompe1`.
- Créer une **clé d’application** : 
    - **Nom** : `AppKey_Superviseur`
    - **Utilisateur lié** : `superviseur_usine`
    Key ID : 61e4fc55-089f-472a-861a-6c6e037d77f7
#### 12️⃣ Applications Composites (Mashups)
- Créer un mashup de test : `Mashup_TestConnexions` avec un simple affichage de texte “Connexion réussie”.
#### 13️⃣ Collaboration

- Créer un **blog** : `Blog_InfosUsine` (annonces internes).
    
- Créer un **wiki** : `Wiki_ProcéduresMaintenance` (documentation technique).
    

#### 14️⃣ Services

Sur le template `TT_MachineIndustrielle`, créer :

- **Service** : `CalculerConsommationTotale`
    
    - **Retour** : Number
        
    - **Logique** : somme de la consommation d’énergie de toutes les machines.
        

#### 15️⃣ Sources externes

- Créer une **Thing** simulant une API météo :
    
    - **Nom** : `Source_Meteo`
        
    - **Propriétés** : `TemperatureAmbiante` (Number), `Humidite` (Number)
        
    - Simuler des valeurs via un service de mise à jour automatique.
        

---

### 🔹 **MODULES 16 à 20 – Données et alertes**

#### 16️⃣ Data Shapes

Créer un Data Shape `DS_AlertesMachine` :

|Nom du champ|Type|Description|
|---|---|---|
|NomMachine|String|Nom de la machine concernée|
|TypeAlerte|String|Type d’alerte déclenchée|
|Valeur|Number|Valeur mesurée|
|Horodatage|DateTime|Moment de l’événement|

#### 17️⃣ Infotables

- Créer une infotable `AlertesActives` basée sur `DS_AlertesMachine`.
    

#### 18️⃣ SQL

- Créer un service utilisant une requête SQL simple pour récupérer les 10 dernières alertes depuis un Stream.
    

#### 19️⃣ Liaisons de Propriétés

- Lier `Température` ↔ `TempératureAmbiante` de `Source_Meteo` (simulation).
    

#### 20️⃣ Alertes

- Créer une alerte sur `Température` :
    
    - Nom : `AlerteTempératureCritique`
        
    - Seuil : > 80°C
        
- Créer une **Subscription** : à chaque changement de température au-dessus du seuil, écrire dans le Stream `Stream_AlertesMachines`.
    

---

### 🔹 **MODULES 21 à 27 – Historisation et stockage**

#### 21️⃣ à 26️⃣ Flux et Value Streams

- Créer un **Value Stream** `VS_MachineData` et l’associer au `TT_MachineIndustrielle`.
    
- Créer un **Stream** `Stream_AlertesMachines` basé sur `DS_AlertesMachine`.
    

#### 27️⃣ Data Tables

- Créer une Data Table `DT_HistoriqueMaintenance` :
    
    - Colonnes : `Machine`, `DateMaintenance`, `Technicien`, `Commentaire`
        

---

### 🔹 **MODULES 28 à 30 – Manipulations et Réseaux**

#### 28️⃣ Manipulation des Infotables

- Créer un service `ListerAlertesCritiques` qui filtre l’infotable `AlertesActives`.
    

#### 29️⃣ Événements & Subscriptions

- Créer un abonnement pour envoyer une alerte visuelle sur le mashup lorsqu’un événement critique se produit.
    

#### 30️⃣ Réseaux

- Créer un **réseau** `Reseau_UsineNord` contenant les trois machines.
    

---

### 🔹 **MODULES 31 à 39 – Visualisation et supervision**

#### 31️⃣ Techniques de liaison

- Créer des liaisons entre les widgets du mashup (`Value Display`, `Chart`, `Grid`).
    

#### 32️⃣ Dépôts de fichiers

- Créer un **File Repository** : `Repo_RapportsMaintenance`.
    

#### 33️⃣ Master

- Créer un **Master Mashup** : `Master_Usine` (barre de menu + logo).
    

#### 34️⃣ Menus

- Créer un menu `Menu_ParcMachines` : Accueil | Historique | Alertes.
    

#### 35️⃣ Media

- Importer une image de fond pour le dashboard (`usine_background.png`).
    

#### 36️⃣ Style

- Créer une **Style Definition** : `Style_TemperatureHaute` (texte rouge, gras).
    

#### 37️⃣ État

- Créer une **State Definition** : `Etat_Machine` (Vert = OK, Rouge = Erreur, Gris = Arrêt).
    

#### 38️⃣ Monitoring

- Ouvrir la page **Monitoring** et vérifier les logs et statuts des Things.
    

#### 39️⃣ Localisation

- Ajouter une propriété `Position` (Location) à chaque machine et afficher sur la carte (widget Google Maps).
    

---

### 🔹 **MODULES 40 à 47 – Sécurité et administration**

#### 40️⃣ Utilisateurs

Créer :

- `tech_maintenance`
    
- `superviseur_usine`
    

#### 42️⃣ Clés d’application

- Créer `AppKey_Superviseur` pour autoriser les appels REST.
    

#### 43️⃣ Organisations

- Créer :
    
    - `OrganisationUsineNord`
        
    - `OrganisationUsineSud`
        

#### 44️⃣ Directory Services

- Simuler un service d’annuaire (LDAP ou interne).
    

#### 45️⃣ Configuration de la sécurité

- Le technicien peut **modifier ses machines**, le superviseur peut **tout voir**.
    

#### 46️⃣ Visibilité

- Configurer la visibilité des objets selon les organisations.
    

#### 47️⃣ Dashboards

Créer un **Dashboard principal** : `Dashboard_Maintenance`

- Affiche :
    
    - Température moyenne du parc
        
    - Dernières alertes
        
    - Historique de maintenance
        
    - Carte de localisation
        

---

## 📦 **LIVRABLES ATTENDUS**

1. Export complet `.twx` du projet
    
2. Capture d’écran du **mashup principal**
    
3. Export JSON d’un appel REST (`GetDerniereTempérature`)
    
4. Export du Stream des alertes
    
5. Document PDF ou Markdown contenant :
    
    - Les entités créées
        
    - Les services et scripts
        
    - Le schéma global de ton application ThingWorx
        

---

Souhaites-tu que je te prépare la **version “fiche d’évaluation projet”** (avec critères de réussite et barème par module, ex : “+2 pts si l’alerte fonctionne”, “+3 pts si le mashup affiche les données réelles”) ?  
Cela permettrait de t’en servir comme **support de validation ou TP noté**.
















# 💼 **Projet – Plateforme de gestion d’un parc de machines industrielles**

## 🎯 **Objectif :**

Créer une application ThingWorx complète pour surveiller, gérer et visualiser les données de plusieurs machines industrielles. Cette application devra inclure la modélisation des machines, la collecte et l'affichage de données, la génération d'alertes, la sécurité, et des dashboards utilisateur.

---

## 📚 **Contexte théorique :**

Une entreprise possède plusieurs machines (pompes, moteurs, compresseurs) réparties sur différents sites. Elle souhaite :

- Suivre en temps réel des données comme la température, l'état, la consommation
    
- Être alertée en cas de panne ou de dépassement de seuil
    
- Consulter l'historique de données
    
- Créer des tableaux de bord pour la maintenance
    
- Gérer différents profils d’utilisateurs
    

---

## 🔧 **Travail à réaliser (reprend les modules)**

Tu devras créer et manipuler les éléments suivants dans ThingWorx Composer :

---

### ✅ **1. Démarrage & structure**

- Utilise **ThingWorx Composer** (Module 1)
    
- Crée un **projet complet** structuré (Module 6)
    
- Crée des **Model Tags** pour organiser ton contenu (Module 5)
    

---

### 🏗️ **2. Modélisation**

- Crée des **Thing Templates** pour les types de machines (Module 9)  
    ➤ Exemple : `TemplateMachineIndustrielle`
    
- Crée des **Thing Shapes** pour les propriétés communes (Module 8)  
    ➤ Exemple : température, consommation, état
    
- Crée plusieurs **Things** concrets (Module 10)  
    ➤ Exemple : `Pompe1`, `Moteur2`, etc.
    
- Utilise des **entités prédéfinies** si nécessaire (Module 21)
    

---

### 🔌 **3. Connexions & extensions**

- Ajoute au moins **une extension** pour étendre les fonctionnalités (Module 4)
    
- Utilise les **utilitaires d’import/export** pour sauvegarder ton projet (Module 3)
    
- Simule une **connexion d’utilisateurs** (Module 2)
    

---

### 📊 **4. Données & services**

- Crée des **Value Streams** pour historiser les données (Module 26)
    
- Utilise des **Data Shapes** pour structurer les données (Module 16)
    
- Affiche les données dans des **Infotables** (Module 17)
    
- Implémente des **Services** pour traiter les données (Module 14)
    
- Crée des **requêtes et commandes SQL** dans une **Data Table** (Modules 18 & 27)
    
- Utilise des **liaisons de propriété** entre objets (Module 19)
    

---

### 🚨 **5. Événements & alertes**

- Configure des **alertes** sur les seuils critiques (Module 20)
    
- Utilise des **événements et abonnements** pour automatiser des actions (Module 29)
    
- Simule des **timers** pour envoyer des données à intervalles réguliers (Module 23)
    

---

### 🌐 **6. API & sources externes**

- Expose ou consomme des données via l’**API REST de ThingWorx** (Module 11)
    
- Intègre une **source externe** (fictive ou réelle, ex. météo) (Module 15)
    

---

### 📈 **7. Visualisation & mashups**

- Crée un **Mashup principal** pour visualiser l’état des machines (Module 12)
    
- Ajoute des **dashboards interactifs** pour la maintenance (Module 47)
    
- Ajoute un menu de navigation (Module 34)
    
- Applique des **styles**, **états visuels**, **icônes/media** (Modules 35, 36, 37)
    

---

### 👥 **8. Sécurité & utilisateurs**

- Crée plusieurs **utilisateurs** avec rôles différents (Module 40)
    
- Définis des **organisations**, droits et visibilité (Modules 43, 46)
    
- Gère les **clés d’application** pour accès via API (Module 42)
    
- Configure la **sécurité** (Module 45)
    

---

### 📦 **9. Bonus (facultatif mais formateur)**

- Utilise les **flux (Streams)** pour suivre les événements machines (Modules 22, 25)
    
- Ajoute des **réseaux (Networks)** pour représenter l’organisation par site (Module 30)
    
- Implémente une **page de monitoring** en temps réel (Module 38)
    
- Simule de la **localisation** des équipements (Module 39)
    
- Crée un **blog ou wiki** pour documenter ton application (Module 13)
    
- Utilise un **dépôt de fichiers** pour stocker des docs techniques (Module 32)
    

---

## 📝 **Livrables attendus**

1. Structure du projet ThingWorx (export ou captures d’écran)
    
2. Capture(s) du Mashup principal
    
3. Exemple de flux de données simulé
    
4. Une documentation rapide du fonctionnement (PDF ou wiki interne)
    
5. Export complet du projet (.xml) si possible
    

---

Tu veux que je te crée une **checklist à cocher module par module** ou un **template de document de suivi** pour ce projet ?



---

# 🛠️ **Projet ThingWorx – Gestion d’un parc de machines industrielles**

---

## 📦 **Objectif du projet**

Mettre en place une application ThingWorx permettant de :

- Créer des modèles de machines,
    
- Suivre des données en temps réel,
    
- Générer des alertes,
    
- Visualiser les données sur un dashboard,
    
- Gérer les utilisateurs et la sécurité.
    

---

## 📋 **Liste de tâches détaillées**

---

### 🔹 **1. STRUCTURE DU PROJET**

-  Créer un **projet** nommé : `ParcMachines_Projet`
    
-  Créer un **Model Tag** nommé : `Industrie.Machines`
    
-  Appliquer ce tag à **toutes les entités** du projet
    

---

### 🔹 **2. EXTENSION & PRÉPARATION**

-  Installer l'extension : `ptc-google-maps-extension` (ou toute autre extension de widget graphique)
    
-  Utiliser l’outil d’**import/export** pour sauvegarder le projet après chaque étape
    

---

### 🔹 **3. TEMPLATES, SHAPES ET THINGS**

#### Thing Shape

-  Créer une **Thing Shape** nommée : `TS_MachineMetrics`
    
    - Propriétés à créer :
        
        - `Température` (Number)
            
        - `ConsommationEnergie` (Number)
            
        - `EtatFonctionnement` (String)
            
        - `DernierMaintenance` (DateTime)
            

#### Thing Template

-  Créer un **Thing Template** nommé : `TT_MachineIndustrielle`
    
    - Hérite de : `GenericThing`
        
    - Implémente la shape : `TS_MachineMetrics`
        

#### Things

-  Créer **3 objets machines** :
    
    - `Machine_Pompe1` (basé sur `TT_MachineIndustrielle`)
        
    - `Machine_Moteur2` (basé sur `TT_MachineIndustrielle`)
        
    - `Machine_Compresseur3` (basé sur `TT_MachineIndustrielle`)
        

---

### 🔹 **4. COLLECTE DE DONNÉES**

#### Value Stream

-  Créer un **Value Stream** : `VS_MachineData`
    
-  Lier ce Value Stream au `TT_MachineIndustrielle`
    

#### Data Shape

-  Créer un **Data Shape** nommé : `DS_AlertesMachine`
    
    - Champs :
        
        - `NomMachine` (String)
            
        - `TypeAlerte` (String)
            
        - `Valeur` (Number)
            
        - `Horodatage` (DateTime)
            

---

### 🔹 **5. SERVICES**

-  Créer un **Service** sur `TT_MachineIndustrielle` :
    
    - Nom : `CalculerConsommationTotale`
        
    - Retour : Number
        
    - Logique : additionner la propriété `ConsommationEnergie` de toutes les machines
        

---

### 🔹 **6. ALERTES ET ÉVÉNEMENTS**

-  Définir une **alerte** sur la propriété `Température` :
    
    - Seuil : > 80°C
        
    - Nom : `AlerteTempératureCritique`
        
-  Créer un **abonnement** (`Subscription`) sur chaque machine :
    
    - Événement : `DataChange` sur `Température`
        
    - Action : écrire une entrée dans un **Stream** (voir ci-dessous)
        

---

### 🔹 **7. FLUX DE DONNÉES**

#### Stream

-  Créer un **Stream** nommé : `Stream_AlertesMachines`
    
    - Utilise `DS_AlertesMachine` comme Data Shape
        

---

### 🔹 **8. DASHBOARD / MASHUP**

#### Mashup principal

-  Créer un **Mashup** : `Mashup_ParcMachines`
    
    - Composants à intégrer :
        
        - Liste des machines (`List`)
            
        - Données en temps réel (`Gauge`, `Value Display`)
            
        - Historique (`Line Chart`)
            
        - Alertes (`Grid`)
            
        - Carte de localisation (via extension)
            
-  Créer un **Menu** : `Menu_ParcMachines`
    
    - Avec les entrées : Accueil, Historique, Alertes
        
-  Créer un **Dashboard** : `Dashboard_Maintenance`
    
    - Affiche :
        
        - Dernière maintenance
            
        - Moyenne de température
            
        - Prochaine maintenance estimée
            

---

### 🔹 **9. UTILISATEURS & SÉCURITÉ**

-  Créer **2 utilisateurs** :
    
    - `tech_maintenance`
        
    - `superviseur_usine`
        
-  Créer **2 organisations** :
    
    - `OrganisationUsineNord`
        
    - `OrganisationUsineSud`
        
-  Attribuer :
    
    - `tech_maintenance` à `OrganisationUsineNord`
        
    - `superviseur_usine` à `OrganisationUsineSud`
        
-  Définir des **permissions** :
    
    - Le technicien peut **voir et modifier** ses machines
        
    - Le superviseur peut **voir toutes les machines**
        

---

### 🔹 **10. API REST (EXPOSITION DES DONNÉES)**

-  Activer les services REST pour `Machine_Pompe1`
    
    - Créer une **clé d’application** : `AppKey_Superviseur`
        
    - Créer un service REST : `GetDerniereTempérature`
        

---

### 🔹 **11. BONUS (optionnel)**

-  Créer un **blog interne** nommé : `Blog_InfosUsine`
    
-  Ajouter un **wiki** : `Wiki_ProcéduresMaintenance`
    
-  Simuler une **source externe** (ex : température ambiante via API)
    
-  Ajouter une **fonction de localisation** aux machines (propriété `Position` avec coordonnées GPS)
    
-  Ajouter un **Timer** qui met à jour les données toutes les minutes
    

---

## 📤 **Livrables attendus**

- Export `.twx` du projet complet
    
- Capture d’écran du mashup principal
    
- Export ou contenu du Stream
    
- Extrait JSON de requête REST et réponse
    
- Fichier PDF ou Markdown documentant :
    
    - Les entités créées
        
    - La logique de fonctionnement
        
    - Les services développés
        

---

Souhaite-tu que je te fournisse ce contenu au format `.docx` ou `.pdf` prêt à remplir ?



# Bonus
## Requête d'origine :
Rédige moi une consigne pour un projet concret qui me fera m'entrainer sur thingworx, en suivant ces fonctionnalités :

MODULE 1 : INTRODUCTION À THINGWORX COMPOSER​
MODULE 2 : CONNEXION UTILISATEUR​
MODULE 3 : UTILITAIRES D'IMPORTATION ET D'EXPORTATION THINGWORX​
MODULE 4 : AJOUT D'EXTENSIONS POUR AMÉLIORER LES FONCTIONNALITÉS DE THINGWORX​
MODULE 5 : CRÉATION DE MODEL TAGS​
MODULE 6 : CRÉATION DE PROJETS​
MODULE 7 : CARACTÉRISTIQUES DES ENTITÉS​
MODULE 8 : FORMES D’OBJETS (THING SHAPES) ET PROPRIÉTÉS​
MODULE 9 : MODÈLES D’OBJETS (THING TEMPLATES)​
MODULE 10 : CRÉER DES OBJETS​
MODULE 11 : THINGWORX REST API​
MODULE 12 : APPLICATIONS COMPOSITES (MASHUPS)​
MODULE 13 : COLLABORER AVEC DES BLOGS ET DES WIKIS​
MODULE 14 : SERVICES​
MODULE 15 : CONSOMMER DES SOURCES D'INFORMATIONS EXTERNES​
MODULE 16 : FORMES DE DONNÉES (DATA SHAPES)​
MODULE 17 : PRÉSENTATION DE L’INFOTABLE​
MODULE 18 : CRÉATION DE REQUÊTES SQL ET DE COMMANDES SQL​
MODULE 19 : LIAISONS DE PROPRIÉTÉ ET VALEURS DE PROPRIÉTÉ​
MODULE 20 : ALERTES​
MODULE 21 : MODÈLES D'OBJETS PRÉDÉFINIS​
MODULE 22 : LES FLUX (STREAMS)​
MODULE 23 : OBJETS DE MINUTERIE PRÉDÉFINIES (TIMERS)​
MODULE 24 : CRÉATION DE BALISES DE DONNÉES (DATA TAGS)​
MODULE 25 : ENREGISTREMENT DES DONNÉES DANS LES FLUX​
MODULE 26 : LES FLUX DE VALEURS (VALUE STREAMS)​
MODULE 27 : LES DATA TABLES​
MODULE 28 : MANIPULATION DES INFOTABLES​
MODULE 29 : ÉVÉNEMENTS ET ABONNEMENTS (EVENTS & SUBSCRIPTIONS)​
MODULE 30 : RÉSEAUX (NETWORKS)​
MODULE 31 : TECHNIQUES DE CONNEXION ET DE LIAISON​
MODULE 32 : DÉPÔTS DE FICHIERS ET TRANSFERT DE FICHIERS​
MODULE 33 : MASTER​
MODULE 34 : MENUS​
MODULE 35 : MEDIA​
MODULE 36 : DÉFINITIONS DE STYLE​
MODULE 37 : DÉFINITIONS D'ÉTAT​
MODULE 38 : SURVEILLANCE (MONITORING)​
MODULE 39 : LOCALISATION​
MODULE 40 : UTILISATEURS​
MODULE 42 : CLÉS D'APPLICATION​
MODULE 43 : ORGANISATIONS​
MODULE 44 : SERVICES D’ANNUAIRE (DIRECTORY SERVICES)​
MODULE 45 : CONFIGURER LA SÉCURITÉ​
MODULE 46 : ORGANISATIONS ET VISIBILITÉ DES PARAMÈTRES​
MODULE 47 : TABLEAUX DE BORD (DASHBOARDS)​

​propose moi plusieurs thèmes d'exercice sur un cas théorique ou reel qui soit utile, où je dois faire chacun des objets dis dans les modules, je choisi ensuite