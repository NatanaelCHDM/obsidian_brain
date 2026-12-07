Documentation d’Installation

# 1. Sommaire

1. Sommaire
2. Périmètre de la documentation
2.1. Objectif du document
2.2. Ce que couvre la documentation
2.3. Ce que la documentation ne couvre pas
3. Prérequis
3.1. Prérequis matériels
3.2. Prérequis logiciels
3.3. Prérequis d’accès
3.4. Prérequis du projet
4. Informations Techniques Relatives à l’Installation
4.1. Structure du ZIP fourni
4.2. Dépendances du projet
4.3. Configuration ThingWorx attendue
4.4. Informations sur l’environnement cible
5. Installation
5.1. Installation de ThingWorx Platform
5.2. Installation de la base de données
5.3. Installation du projet ThingWorx
5.4. Configuration post‑installation
5.5. Vérifications finales

---

# 2. Périmètre de la documentation

### 2.1. Objectif du document

Le présent document a pour objectif de guider pas à pas l’installateur dans la mise en place complète du projet ThingWorx Licence Manager à partir du package fourni sous forme d’archive ZIP. Il décrit l’ensemble des opérations nécessaires pour déployer le projet sur un environnement local ou serveur, afin de le rendre pleinement fonctionnel.

L’ensemble des éléments nécessaires à l’installation est fourni dans l’archive transmise par l’équipe de développement. Cette archive contient tous les composants indispensables au bon fonctionnement du projet, notamment :

- Les entités ThingWorx (Things, Mashups, DataShapes…) à importer dans la plateforme,
    
- Les extensions ThingWorx requises par le projet,
    
- Les scripts SQL permettant de créer ou mettre à jour la structure de la base de données,
    
- La configuration des FileRepositories et des répertoires internes utilisés par l’application,
    
- Éventuellement, des fichiers de configuration complémentaires nécessaires à l’environnement cible.
    

Ce document se concentre exclusivement sur les aspects liés à l’installation du projet. Il ne couvre pas :

- l’utilisation fonctionnelle de l’application (décrite dans la documentation d’utilisation),
    
- la description technique détaillée des composants internes (décrite dans la documentation technique).
    

L’objectif est de fournir une procédure claire, reproductible et indépendante, permettant à tout technicien ou administrateur de déployer le projet ThingWorx à partir du ZIP fourni, sans connaissance préalable du fonctionnement interne de l’application.

### 2.2. Ce que couvre la documentation

- Installation des prérequis logiciels (ThingWorx, Java, Tomcat…)
- Installation de la base de données
- Import du projet ThingWorx
- Configuration minimale pour exécuter le projet
- Vérifications post‑installation

### 2.3. Ce que la documentation ne couvre pas

_(Pour éviter les doublons avec les deux autres docs)_
- **Pas** la description des écrans → doc d’utilisation
- **Pas** la description des services, DataShapes, architecture interne → doc technique
- **Pas** les workflows fonctionnels → doc d’utilisation
- **Pas** les détails de développement → doc technique

---

# 3. Prérequis

### 3.1. Prérequis matériels

Pour installer et exécuter le projet ThingWorx sur un poste local, la configuration matérielle suivante est requise :
- Processeur : 4 cœurs
- Mémoire : 8 Go de RAM
- Stockage : 10 Go d’espace libre
- Disque : SSD recommandé
- Systèmes d’exploitation supportés :
    - Windows 10 / Windows 11
    - Ubuntu 20.04 LTS ou version équivalente

##  3.2. Prérequis logiciels

L’installation du projet nécessite la présence des composants logiciels suivants sur le poste ou le serveur cible :
### **ThingWorx Platform**

- Version requise : **ThingWorx 10.1.0‑b47**
- La plateforme doit être installée et opérationnelle avant l’import du projet.

### **Java / JDK**

ThingWorx nécessite l’installation d’un **JDK (Java Development Kit)** compatible avec la version de la plateforme.
- Version requise : **JDK 17** (recommandé pour ThingWorx 10.x)
- Le JDK doit être installé sur le serveur hébergeant ThingWorx.
- Le chemin du JDK doit être correctement configuré dans Tomcat et dans les variables d’environnement du système.

### **Base de données**

Le projet utilise une base PostgreSQL.
- Version requise : **PostgreSQL 17.0**
- La base doit être accessible depuis ThingWorx et contenir les tables nécessaires au projet.

### **Navigateurs compatibles**

Les navigateurs suivants sont supportés par ThingWorx 10.x :

- Google Chrome (version récente recommandée)
- Microsoft Edge
- Mozilla Firefox

Safari et Internet Explorer ne sont pas supportés.

Voici une version **rédigée, claire et professionnelle** de la section 3.3, incluant la mention que les accès doivent être demandés à **Christopher POULARD** :


## 3.3. Prérequis d’accès

L’installation et la mise en service du projet nécessitent plusieurs niveaux d’accès techniques.  
Ces accès doivent être obtenus **avant** de commencer la procédure d’installation.

Les accès suivants sont requis :

#### **Accès administrateur au serveur**

Un accès administrateur (local ou distant) est nécessaire pour :

- installer ou vérifier les composants logiciels (Java/JDK, Tomcat, services système),
- consulter ou modifier les fichiers de configuration,
- accéder aux répertoires d’installation de ThingWorx.

#### **Accès administrateur ThingWorx (Composer)**

Un compte disposant des droits administrateur est indispensable pour :

- importer les entités du projet,
- installer les extensions,
- configurer les FileRepositories,
- gérer les permissions et les paramètres système.

#### **Accès à la base de données**

Un accès à la base PostgreSQL est requis pour :

- exécuter les scripts SQL fournis,
- vérifier la structure de la base,
- contrôler la connectivité entre ThingWorx et la base de données.

#### **Droits d’écriture dans les FileRepositories**

L’utilisateur doit disposer des droits nécessaires pour :

- créer les répertoires internes utilisés par le projet,
- déposer, lire et supprimer des fichiers dans les FileRepositories.

---

### **Demande d’accès**

L’ensemble de ces accès doit être demandé auprès de :

**Christopher POULARD**  
(Responsable des environnements et des accès nécessaires au projet)


## 3.4. Prérequis du projet

Avant de procéder à l’installation, il est nécessaire de disposer de l’ensemble des éléments constitutifs du projet. Ces éléments sont fournis sous forme d’archive et doivent être disponibles avant de commencer la procédure.

#### **Archive ZIP du projet**

Le projet est livré sous la forme d’un fichier ZIP contenant l’ensemble des ressources nécessaires à son déploiement.  
Cette archive doit être fournie par le collègue en charge du développement ou de la maintenance du projet.

Elle inclut notamment :

- les entités ThingWorx (Things, Mashups, DataShapes, Services, etc.),
- les fichiers de configuration spécifiques au projet,
- les éventuels fichiers complémentaires nécessaires à l’environnement cible.

#### **Scripts SQL**

Certains projets nécessitent l’exécution de scripts SQL afin de :

- créer ou mettre à jour la structure de la base de données,
- initialiser des tables,
- insérer des données techniques ou de configuration.

Ces scripts doivent être fournis avec le projet ou accessibles via la documentation technique associée.

#### **Extensions ThingWorx nécessaires**

Le projet peut dépendre d’extensions ThingWorx spécifiques (widgets, connecteurs, utilitaires).  
Ces extensions doivent être :

- identifiées,
- fournies dans le ZIP ou disponibles via un dépôt interne,
- installées avant l’import des entités du projet.

#### **Documentation technique**

La documentation technique associée au projet doit être disponible afin de :

- vérifier les dépendances (extensions, versions, composants externes),
- comprendre la structure du projet,
- identifier les éléments à configurer après installation.

Elle sert également de référence pour valider que l’environnement cible est compatible avec les exigences du projet.

---

# ✅ **4. Informations Techniques Relatives à l’Installation**

_(Ce qu’il faut comprendre AVANT d’installer le projet)_

### 4.1. Structure du ZIP fourni

- Contenu du ZIP
    - `/Entities/`
    - `/Extensions/`
    - `/SQL/`
    - `/Mashups/`
    - `/FileRepositoryStructure/`
    - `/Config/`
- Rôle de chaque dossier

### 4.2. Dépendances du projet

- Extensions ThingWorx obligatoires
- Drivers JDBC nécessaires
- Versions minimales requises

### 4.3. Configuration ThingWorx attendue

- Persistence Provider configuré
- Base de données connectée
- FileRepositories nécessaires (ex : `LM_RP`)
- Dossiers internes attendus (`LM_CacheRepository`, `LM_BinaryRepository`)
- Paramètres système requis

### 4.4. Informations sur l’environnement cible

- Installation locale vs serveur
- Compatibilité Windows / Linux
- Particularités (ex : droits d’écriture sur les répertoires Tomcat)

---

# ✅ **5. Installation**

_(Les étapes concrètes pour installer le projet sur un poste ou serveur)_

### 5.1. Installation de ThingWorx Platform

- Installation du JDK
- Installation de Tomcat
- Déploiement du WAR ThingWorx
- Configuration du fichier `platform-settings.json`
- Démarrage de ThingWorx
- Vérification de l’accès au Composer

### 5.2. Installation de la base de données

- Création de la base
- Exécution des scripts SQL fournis
- Vérification des tables et vues
- Configuration du Thing Database dans ThingWorx

### 5.3. Installation du projet ThingWorx

- Import des **Extensions**
- Import des **Entities** (XML)
- Import des **Mashups**
- Vérification des DataShapes et Services importés

### 5.4. Configuration post‑installation

- Création des FileRepositories (ex : `LM_RP`)
- Création des dossiers internes
- Configuration des paramètres système
- Configuration des permissions (visibility + runtime)
- Activation des services nécessaires

### 5.5. Vérifications finales

- Test de connexion à la base
- Test des services principaux
- Test du déplacement de fichiers (safeguardBinaryFile)
- Test du statut de licence (checkLicence)
- Test des mashups

---

# 🎉 Résultat

Tu as maintenant une **structure propre**, **complémentaire** des deux autres documents, et **spécifique à l’installation**.

---

Si tu veux, je peux maintenant :

✅ rédiger **chaque section complète**  
ou  
✅ générer **la documentation d’installation entière** en un seul bloc  
ou  
✅ produire une version **Markdown / Word / PDF‑ready**

Tu veux quoi pour la suite ?




---
---
---


1. Introduction
1.1. Objectif du document
1.2. Présentation du projet
1.3. Public visé
1.4. Périmètre de l’installation

2. Pré‑requis techniques
2.1. Configuration matérielle minimale
2.2. Systèmes d’exploitation supportés
2.3. Versions logicielles requises
  • ThingWorx Platform
  • Java / JDK
  • Tomcat
  • Base de données (PostgreSQL / SQL Server)
2.4. Navigateurs compatibles
2.5. Droits et accès nécessaires

3. Architecture du projet
3.1. Architecture logique
3.2. Architecture physique
3.3. Composants principaux
  • Things
  • ThingTemplates
  • ThingShapes
  • DataShapes
  • Services (Model / Controller / UI)
  • FileRepositories
  • Extensions
3.4. Flux de données et interactions

4. Installation de la plateforme ThingWorx
4.1. Installation du serveur d’application
4.2. Déploiement du WAR ThingWorx
4.3. Configuration du fichier platform-settings.json
4.4. Configuration du Persistence Provider
4.5. Configuration de la base de données
4.6. Démarrage et vérifications

5. Installation du projet
5.1. Import des entités (XML)
5.2. Import des extensions nécessaires
5.3. Création et configuration des FileRepositories
5.4. Création des dossiers internes (LM_CacheRepository, LM_BinaryRepository)
5.5. Configuration des paramètres système
5.6. Configuration des utilisateurs et permissions

6. Configuration de la base de données
6.1. Scripts SQL à exécuter
6.2. Création des tables et vues
6.3. Index et optimisations
6.4. Configuration du Thing Database
6.5. Tests de connexion

7. Configuration des services
7.1. Services Model (LM_DB)
7.2. Services Controller (safeguardBinaryFile, removeBinaryFile, checkLicence…)
7.3. Services UI
7.4. Gestion des erreurs et conventions

8. Configuration des Mashups
8.1. Liste des mashups
8.2. Paramètres d’entrée
8.3. Bindings importants
8.4. Navigation entre écrans
8.5. Widgets spécifiques (FileUpload, DropZone…)

9. Gestion des permissions
9.1. Utilisateurs
9.2. Groupes
9.3. Visibility
9.4. Run-time permissions
9.5. Sécurité des FileRepositories

10. Procédure de test
10.1. Tests unitaires des services
10.2. Tests d’intégration
10.3. Tests fonctionnels
10.4. Tests de non‑régression

11. Procédure de mise à jour
11.1. Mise à jour des entités
11.2. Mise à jour de la base de données
11.3. Migration des fichiers binaires
11.4. Bonnes pratiques de versioning

12. Sauvegarde & restauration
12.1. Sauvegarde de la base de données
12.2. Sauvegarde des FileRepositories
12.3. Sauvegarde des entités ThingWorx
12.4. Procédure de restauration complète

13. Dépannage (Troubleshooting)
13.1. Problèmes de connexion BDD
13.2. Problèmes de droits
13.3. Problèmes de FileRepository
13.4. Problèmes de services
13.5. Logs à consulter

14. Annexes
14.1. Glossaire
14.2. Diagrammes UML
14.3. Structure SQL complète
14.4. Liste des DataShapes
14.5. Liste des services exposés










Voici une **liste complète, structurée et professionnelle** des points à aborder dans une **documentation d’installation d’un projet ThingWorx**.  
C’est la structure standard attendue dans une vraie doc d’intégration / déploiement.

---

**✅ 1. Pré-requis techniques**

**Matériel / OS**

- Version du système d’exploitation (Windows Server / Linux)
- Configuration minimale (CPU, RAM, stockage)

**Logiciels nécessaires**

- Version de **ThingWorx Platform** requise
- Version de **Java / JDK** compatible
- Version de **Tomcat** (si utilisé)
- Version de **PostgreSQL / SQL Server / autre BDD**
- Navigateurs compatibles

**Droits & accès**

- Accès administrateur serveur
- Accès administrateur ThingWorx (Composer)
- Accès à la base de données
- Ports réseau nécessaires

---

**✅ 2. Architecture du projet**

**Description globale**

- Architecture logique (Platform, DB, FileRepository, Extensions)
- Architecture physique (serveurs, VM, conteneurs)

**Composants du projet**

- Things
- ThingTemplates
- ThingShapes
- DataShapes
- Services
- Mashups
- FileRepositories
- Extensions utilisées

**Flux de données**

- Diagramme des interactions
- Services Model vs Services Controller
- Appels externes éventuels (API, Webhooks)

---

**✅ 3. Installation de la plateforme ThingWorx**

(Seulement si ton projet inclut l’installation de la plateforme)

- Installation de Tomcat
- Installation du JDK
- Déploiement du WAR ThingWorx
- Configuration du fichier platform-settings.json
- Configuration du stockage (FileRepository, persistence provider)
- Configuration de la base de données
- Démarrage et vérification

---

**✅ 4. Installation du projet**

**Import des artefacts**

- Import des **Entities** (XML)
- Import des **Extensions** nécessaires
- Import des **Mashups**
- Import des **DataShapes**
- Import des **Services Model**

**Configuration initiale**

- Création des FileRepositories (ex : LM_RP)
- Création des dossiers internes (LM_CacheRepository, LM_BinaryRepository)
- Configuration des paramètres système
- Configuration des utilisateurs et permissions

---

**✅ 5. Configuration de la base de données**

**Scripts SQL**

- Création des tables (ex : prism.lm_license, prism.lm_product, etc.)
- Création des vues
- Création des index
- Création des triggers éventuels

**Connexion ThingWorx → BDD**

- Configuration du Thing Database (ex : PostgresDB)
- Tests de connexion
- Vérification des droits (SELECT, INSERT, UPDATE, DELETE)

---

**✅ 6. Configuration des FileRepositories**

- Création du Thing LM_RP
- Structure interne :
- LM_RP/
-    LM_CacheRepository/
-    LM_BinaryRepository/
- Droits d’accès
- Tests de lecture/écriture/suppression

---

**✅ 7. Configuration des services**

**Services Model**

- LM_DB_AddLicense
- LM_DB_UpdateLicenseSettings
- LM_DB_GetLicenseByID
- LM_DB_extendLicense
- LM_DB_UpdateBinaryFile
- LM_DB_InsertLicenseHistory

**Services Controller**

- safeguardBinaryFile
- removeBinaryFile
- checkLicence
- importCSV
- exportCSV

**Services UI**

- Services utilisés par les mashups

---

**✅ 8. Configuration des Mashups**

- Liste des mashups
- Paramètres d’entrée
- Bindings importants
- Widgets spécifiques (DropZone, FileUpload, etc.)
- Navigation entre mashups

---

**✅ 9. Configuration des utilisateurs et permissions**

- Création des utilisateurs
- Création des groupes
- Permissions sur :

- Things
- Services
- Mashups
- FileRepositories
- DataTables

- Sécurité (visibility, run-time permissions)

---

**✅ 10. Tests fonctionnels**

**Tests unitaires**

- Test des services Model
- Test des services Controller
- Test des services UI

**Tests d’intégration**

- Création d’une licence
- Modification d’une licence
- Upload d’un fichier binaire
- Déplacement du fichier via safeguardBinaryFile
- Suppression du fichier via removeBinaryFile
- Vérification du statut via checkLicence

**Tests de non-régression**

---

**✅ 11. Procédure de mise à jour**

- Comment importer une nouvelle version du projet
- Comment mettre à jour les entités sans casser les existantes
- Comment mettre à jour la base de données
- Comment migrer les fichiers binaires

---

**✅ 12. Procédure de sauvegarde & restauration**

- Sauvegarde de la base de données
- Sauvegarde des FileRepositories
- Sauvegarde des entités ThingWorx
- Restauration complète

---

**✅ 13. Dépannage (Troubleshooting)**

- Problèmes de connexion BDD
- Problèmes de droits
- Problèmes de FileRepository
- Problèmes de services qui plantent
- Logs à consulter (ApplicationLog, ScriptErrorLog, Tomcat logs)

---

**🎉 14. Annexes**

- Glossaire
- Diagrammes UML
- Structure SQL complète
- Liste des DataShapes
- Liste des services exposés

---

**💬 Si tu veux, je peux maintenant :**

- **générer un modèle complet de documentation** prêt à remplir
- **rédiger la documentation complète** pour ton projet
- **générer un PDF** via un export

Tu veux que je te génère la doc complète ?