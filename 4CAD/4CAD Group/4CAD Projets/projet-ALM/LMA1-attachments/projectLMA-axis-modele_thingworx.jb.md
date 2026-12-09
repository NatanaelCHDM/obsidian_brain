

![[LMA-modele-twx.png]]
# Les composants

## Project
### 🔹 LMA_Project
## ThingTemplates
### 🔹 LMA_LicenseTemplate
**Rôle :** modèle logique des licences.  
**Propriétés :**
- ID_Licence (string)
- Nom_Client (string)
- Date_Expiration (datetime)
- Statut (string)
- Seuil_Alerte (integer)  
    **Services :**
- `CheckStatus()` → calcule statut selon la date
- `IsExpired()` → booléen selon date actuelle
- `GetDaysRemaining()` → jours restants
---
## ThingShapes
### 🔹 LMA_AlertableShape
**Rôle :** ajoute comportement d’alerte aux Templates ou Things.  
**Propriétés :**
- Seuil_Alerte (int)
- Derniere_Notification (datetime)  
    **Services :**
- `TriggerAlert()` → enregistre dans AlertStream
- `SendAlertEmail()` → appelle `AlertManager.SendEmail()`
---
## Things
### 🔹 LMA_LicenseManager
**Rôle :** orchestrateur de la logique métier.
**Services principaux :**
1. `ImportLicenses(file)` → lit CSV, valide format, remplit `LicenseDataTable`.
2. `ValidateLicense(data)` → vérifie ID unique, format date.
3. `CheckAllStatuses()` → parcourt `LicenseDataTable`, met à jour `Statut`.
4. `GetAllLicenses()` → renvoie la liste complète pour `Dashboard_MU`.
5. `GetLicenseByID(id)` → renvoie les infos pour `Detail_MU`.
6. `DeleteLicense(id)` → suppression (optionnelle).
---
### 🔹 LMA_AlertManager
**Rôle :** gestion des notifications et reporting.
**Services :**
- `SendEmail(to, subject, body)` → envoi de mail via SMTP.
- `LogAlert(data)` → écrit dans `AlertStream`.
- `ExportAlertsCSV()` → exporte les alertes du mois.
- `NotifyExpiringLicenses()` → parcourt les licences proches du seuil.
---

## DataShapes
### 🔹 LMA_LicenseDataShape

ID, Client, Date_Expiration, Statut
### 🔹 LMA_AlertLogDataShape

Date, ID_Licence, Type_Alert, Message, Status

---
## DataTables
### 🔹 LMA_LicenseDataTable
	- contient toutes les licences
### 🔹 LMA_ClientDataTable
	- contient clients et leurs paramètres d’alerte
---
## Streams
### 🔹 LMA_AlertStream
	- journalise toutes les alertes envoyées
---
## Mashups
## 🔹 LMA_Dashboard_MU
	- affiche tableau + filtres + graphiques
## 🔹 LMA_Detail_MU
	- détail d’une licence + historique
## 🔹 LMA_Import_MU
	- import CSV ou saisie manuelle








# Brouillon


## Idée 4
Excellente idée 👏 — c’est une **bonne pratique de nommage ThingWorx** d’utiliser un **préfixe projet (trigramme)** pour garder tous tes composants regroupés logiquement.  
Cela facilite la maintenance, les recherches, et évite les collisions de noms entre projets.

Voici donc ton modèle complet **renommé avec le trigramme `LMA_`**, tout en conservant la cohérence métier :

---

### 🧩 **Structure du projet renommée avec le préfixe `LMA_`**

### **Project**

- `LMA_Project`
    

---

### **ThingTemplates**

- `LMA_LicenseTemplate`
    
- `LMA_ClientTemplate` _(si tu le conserves plus tard pour gérer les clients)_
    

---

### **ThingShapes**

- `LMA_AlertableShape`
    

---

### **Things**

- `LMA_LicenseManager`
    
- `LMA_AlertManager`
    
- `LMA_DataManager`
    
- `LMA_ReportManager`
    

---

### **DataShapes**

- `LMA_LicenseDataShape`
    
- `LMA_AlertLogDataShape`
    

---

### **DataTables**

- `LMA_LicenseDataTable`
    
- `LMA_ClientDataTable`
    

---

### **Streams**

- `LMA_AlertStream`
    

---

### **ValueStream**

- `LMA_LicenseValueStream` _(si tu traces les modifications de licences)_
    

---

### **Mashups**

- `LMA_Dashboard_MU`
    
- `LMA_Detail_MU`
    
- `LMA_Import_MU`
    

---

### **Master Mashup**

- `LMA_MainMaster_MU`
    

---

### **State Definition**

- `LMA_LicenseStatusStateDef`
    

---

### **Style Definition**

- `LMA_LicenseStyleDef`
    

---

### **Media (icônes, visuels)**

- `LMA_IconsSet`
    

---

### **Menu**

- `LMA_MainMenu`
    

---

### **Security**

- `LMA_AdminsGroup`
    
- `LMA_ClientsGroup`
    
- `LMA_Organization`
    
- `LMA_AppKey`
    

---

### **Localization**

- `LMA_FR_LocaleTable`
    

---

### 🔍 **Rappel du rôle de chaque préfixe**

|Type|Exemple|Utilité du préfixe|
|---|---|---|
|**Project**|`LMA_Project`|Contient tous les composants du projet Licence Management|
|**Thing / Template / Shape**|`LMA_LicenseManager`|Lié à la logique métier — préfixe aide à regrouper tous les scripts/services du projet|
|**Data**|`LMA_LicenseDataTable`|Structure de données persistante — LMA évite mélange avec d’autres projets de l’instance|
|**UI**|`LMA_Dashboard_MU`|Regroupe les écrans et facilite les recherches par nom|
|**Security**|`LMA_Organization`|Aligne les droits spécifiques au projet|
|**Localization / Style / State**|`LMA_LicenseStatusStateDef`|Garde la cohérence UI/UX du projet|

---

Souhaites-tu que je te fasse la **liste complète avec description + services + propriétés** pour chaque **Thing** et **Template renommé**, afin d’avoir une version “documentation technique” prête à copier dans ThingWorx ?  
Ça te servirait de base directe pour la création des entités dans Composer.



## Idée 3
LicenseManagementProject
├── LicenseTemplate
├── AlertableShape
├── LicenseDataShape
├── AlertLogDataShape
├── LicenseDataTable
├── ClientDataTable
├── AlertStream
├── LicenseManager
├── AlertManager
├── Dashboard_MU
├── Detail_MU
├── Import_MU
└── LicenseStatusStateDef







Organization :
- 4CAD_Organization
Localization Table :
- FR_LocaleTable
Application Key :
- LicenseAppKey
Directory Service : 
- LDAP_Conexion









Thing Templates
Thing Shapes
Data Shapes
Networks
Mashups
Master Mahups
Gadgets
Menu
Media
Style Definitions
State Definitions
Data Tables
Streams
Value Streams
Data Tags
Blogs
Users Group
Users
Organizations
Application Keys
Directory Services
Localization Tables


### 🧩 1. Composants **utiles et nécessaires** à ton projet

| Type de composant                 | Nom recommandé             | Rôle / Fonction principale                                                                     | Liens avec autres composants                       |
| --------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Project**                       | `LicenseManagementProject` | Conteneur principal regroupant tous les éléments du projet (Things, Mashups, DataShapes, etc.) | Contient tous les composants suivants              |
| **ThingTemplate**                 | `LicenseTemplate`          | Modèle de base d’un Thing Licence (définit propriétés, services communs)                       | Hérité par les instances de licences               |
| **ThingTemplate**                 | `ClientTemplate`           | Modèle de base d’un client (nom, email, seuil personnalisé)                                    | Relié aux licences via l’ID client                 |
| **ThingShape**                    | `AlertableShape`           | Regroupe les attributs liés aux alertes (seuil, fréquence, canal)                              | Appliqué à `LicenseTemplate`                       |
| **DataShape**                     | `LicenseDataShape`         | Structure de données pour une licence : ID, date validité, client, statut, etc.                | Utilisé par DataTable et services                  |
| **DataShape**                     | `AlertLogDataShape`        | Structure pour historiser les alertes envoyées                                                 | Utilisé par un Stream                              |
| **DataTable**                     | `LicenseDataTable`         | Contient toutes les licences enregistrées                                                      | Alimentée par import CSV ou saisie manuelle        |
| **DataTable**                     | `ClientDataTable`          | Contient les infos des clients                                                                 | Reliée à `LicenseDataTable` (clé étrangère client) |
| **Stream**                        | `AlertStream`              | Enregistre les alertes envoyées et leur statut                                                 | Alimenté par Thing `AlertManager`                  |
| **Thing**                         | `LicenseManager`           | Gère la logique métier : import, validation, calcul statut, envoi alerte                       | Accède aux DataTables et Stream                    |
| **Thing**                         | `AlertManager`             | Envoi des mails, génération des rapports CSV                                                   | Relié au serveur SMTP via un service               |
| **ValueStream**                   | `LicenseValueStream`       | Trace les modifications de licences (historique)                                               | Attaché à `LicenseDataTable`                       |
| **Mashup**                        | `Dashboard_MU`             | Tableau de bord global (liste + graphiques)                                                    | Connecté à `LicenseManager`                        |
| **Mashup**                        | `Detail_MU`                | Détail d’une licence                                                                           | Connecté à `LicenseDataTable`                      |
| **Mashup**                        | `Import_MU`                | Interface d’import CSV ou manuel                                                               | Appelle un service de `LicenseManager`             |
| **Master Mashup**                 | `MainMaster_MU`            | Contient le menu de navigation et intègre les 3 sous-écrans                                    | Accueille `Dashboard_MU`, `Detail_MU`, `Import_MU` |
| **Menu**                          | `MainMenu`                 | Barre de navigation entre les écrans (Tableau de bord / Détail / Import)                       | Intégré dans `MainMaster_MU`                       |
| **Style Definition**              | `LicenseStyleDef`          | Définit le style visuel commun (couleurs, états OK/Alerte/Expiré)                              | Appliqué sur les widgets                           |
| **State Definition**              | `LicenseStatusStateDef`    | Définit les états visuels (ex : vert/jaune/rouge selon statut)                                 | Relié à la propriété `Statut`                      |
| **Media**                         | `Icons_LicenseSet`         | Ensemble d’icônes (import, alertes, etc.)                                                      | Utilisé dans le menu et les boutons                |
| **User Group**                    | `AdminsGroup`              | Groupe d’utilisateurs administrateurs (accès total)                                            | Lié aux droits d’accès des Things                  |
| **User Group**                    | `ClientsGroup`             | Groupe d’utilisateurs simples (consultation uniquement)                                        | Restreint au Dashboard                             |
| **Organization**                  | `4CAD_Organization`        | Structure hiérarchique des utilisateurs                                                        | Contient `AdminsGroup` et `ClientsGroup`           |
| **Localization Table**            | `FR_LocaleTable`           | Libellés, messages et alertes en français                                                      | Utilisé dans les mashups                           |
| **Application Key**               | `LicenseAppKey`            | Authentifie les appels API si besoin externe                                                   | Relié au `LicenseManager`                          |
| **Directory Service (optionnel)** | `LDAP_Connexion`           | Si liaison avec Active Directory (authentification)                                            | Connecte les utilisateurs réels                    |

---

### ⚙️ 2. Liens logiques entre composants (hiérarchie simplifiée)

```
LicenseManagementProject
│
├── ThingTemplates
│   ├── LicenseTemplate
│   └── ClientTemplate
│
├── ThingShapes
│   └── AlertableShape
│
├── DataShapes
│   ├── LicenseDataShape
│   └── AlertLogDataShape
│
├── DataTables
│   ├── LicenseDataTable
│   └── ClientDataTable
│
├── Streams
│   └── AlertStream
│
├── Things
│   ├── LicenseManager
│   └── AlertManager
│
├── Mashups
│   ├── Dashboard_MU
│   ├── Detail_MU
│   ├── Import_MU
│   └── MainMaster_MU
│
├── UI
│   ├── Menu : MainMenu
│   ├── StyleDefinitions : LicenseStyleDef
│   ├── StateDefinitions : LicenseStatusStateDef
│   └── Media : Icons_LicenseSet
│
├── Security
│   ├── UserGroups : AdminsGroup / ClientsGroup
│   ├── Organization : 4CAD_Organization
│   └── ApplicationKey : LicenseAppKey
│
└── Localization
    └── FR_LocaleTable
```

---

### 📊 3. Logique fonctionnelle entre composants (résumé des flux internes)

1. **Import / Saisie manuelle**
    
    - `Dashboard_MU` ou `Import_MU` → appelle `LicenseManager.ImportLicenses()`
        
    - `LicenseManager` → écrit dans `LicenseDataTable`
        
    - Historique des changements → `LicenseValueStream`
        
2. **Calcul du statut / alertes**
    
    - `LicenseManager.CheckStatus()` lit dans `LicenseDataTable`
        
    - Si échéance proche → écrit dans `AlertStream`
        
    - Puis appelle `AlertManager.SendEmail()`
        
3. **Consultation UI**
    
    - `Dashboard_MU` lit depuis `LicenseDataTable` via `LicenseManager.GetAllLicenses()`
        
    - `Detail_MU` lit depuis `LicenseDataTable` (filtrée sur ID)
        
4. **Reporting**
    
    - `AlertManager.ExportCSV()` → génère fichier depuis `LicenseDataTable`
        
    - Enregistre activité → `AlertStream`
        

---

Souhaites-tu que je t’en fasse la **version graphique pour Draw.io** (sous forme de schéma à copier directement) ?  
Je peux te la structurer en blocs : _Données / Logique / Interfaces / Sécurité_.



## Idée 2
Projects
- LicenseManagementProject
ThingTemplate
- LicenseTemplate
ThingShape
- AlertableShape
DataShape
- LicenseDataShape
- AlertLogDataShape
DataTable
- LicenseDataTable
- ClientDataTable
Stream
- AlertStream
Things
- LicenseManager
- AlertManager
Mashups
- Dashboard_MU
- Detail_MU
- Import_MU
Master Mashup :
- MainMaster_MU
Menu :
- MainMenu
Style Definition :
- LicenseStyleDef
State Definition :
- LicenseStatusStateDef
Media :
- Icons_LicenseSet


## Idée 1
Projects :
- LicenseManagementProject
ThingTemplates :
- LicenseTemplate
- ClientTemplate
ThingShapes :
- AlertableShape
Datashapes :
- LicenseDataShape
- AlertLogDataShape
DataTables :
- LicenseDataTable
- ClientDataTable
Streams :
- AlertStream
Things :
- LicenseManager
- AlertManager
ValueStream :
- LicenseValueStream
Mashup :
- Dashboard_MU
- Detail_MU
- Import_MU
Master Mashup :
- MainMaster_MU
Menu :
- MainMenu
Style Definition :
- LicenseStyleDef
State Definition :
- LicenseStatusStateDef
Media :
- Icons_LicenseSet
User Group :
- ClientsGroup



