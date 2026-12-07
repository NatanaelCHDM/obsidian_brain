

/*
// ---------------------
// FILTRE STATUT (LISTE MULTIPLE)
// filtreStatut doit être une INFOTABLE avec colonne "statut"
// ---------------------
if (filtreStatut && filtreStatut.rows.length > 0) {
    var orBlock = { type: "OR", filters: [] };

    for (var i = 0; i < filtreStatut.rows.length; i++) {
        orBlock.filters.push({
            type: "EQ",
            fieldName: "licenseStatut",
            value: filtreStatut.rows[i].statut
        });
    }

    mainQuery.filters.filters.push(orBlock);
}

// ---------------------
// FILTRE DATE MIN
// ---------------------
if (dateMin) {
    mainQuery.filters.filters.push({
        type: "GE",
        fieldName: "dateExpiration",
        value: dateMin
    });
}

// ---------------------
// FILTRE DATE MAX
// ---------------------
if (dateMax) {
    mainQuery.filters.filters.push({
        type: "LE",
        fieldName: "dateExpiration",
        value: dateMax
    });
}


// 3️⃣ Si aucun filtre activé → renvoyer toute la table
if (mainQuery.filters.filters.length === 0) {
    result = all;
}

// 4️⃣ Exécuter la Query
var filtered = Resources["InfoTableFunctions"].Query({
    t: all,
    query: mainQuery
});

// 5️⃣ Si aucun résultat → renvoyer toute la table
if (filtered.rows.length === 0) {
    result = all;
} else {
    result = filtered;
}
*/


GetAllClients
GetAllLicenses
GetLicensesByClient

- GetFilteredLicenses
	- INPUT
		- filtreClient
		- filtreStatut
		- dateMin
		- dateMax
	- OUTPUT
		- INFOTABLE

- GetAllLicenses


- Ce que je dois obtenir :
	Afficher l'INFOTABLE avec tous les enregistrements
	Mettre en place des filtres :
	- filtreClient
	Pour cela il va falloir répertorier (listeClients) tous les clients inscrits dans la table (clientNom) puis l'user rempli le filtreClient au travers d'un INPUT et donc le service n'affiche que les enregistrements qui contiennent le filtreClient, si jamais filtreClient est vide ou s'il n'est pas trouvé dans la listeClients alors on affiche l'entiéreté des enregistrements
	Comment est-ce que je fais pour le mettre en place, actuellement j'ai les services suivants :
	- GetAllLicenses
	- GetLicenseByClient
	dit moi juste comment je le mets en place, en clair quels sont les services que je dois créer si jamais je dois en faire plus ou pas, mais ce qui m'intéresse c'est surtout de savoir pour chaque service qu'est-ce qui sera demandé comme INPUT et qu'est-ce qui sera renvoyé comme OUTPUT


- Parfait maintenant refais moi la même chose mais imaginons que cette fois nous ayons à filtre :
	- filtreClient (clientNom)
	- filtreStatut (licenseStatut, peut décider de selectionner "OK" et/ou "Alerte" et/ou "Expirée")
	- filtreDate (dateExpiration, dateMin / dateMax)


- adapte moi ce service TriggerAlert :
  L'idée c'est de prendre licenseID en INPUT pour récupérer l'enregistrement correspondant et donc de récupérer "seuilAlerte" et "dateExpiration" pour produire la vérification puis de le rentrer dans le stream seulement si le statut c'est "Alerte" ou "Expirée", rappelle toi de ce message d'erreur : 

- Rédige moi le code pour CheckAllLicenses, il y a différents objectifs 
	- il doit récupérer chaque enregistrement dans LMA_LicenseDataTable
	- pour chaque enregistrement il appelle CheckStatus(licenseID) pour vérifier que chaque statut convient bien à sa date d'expiration
	- si c'est le cas result="good", sinon (si CheckStatus met à jour licenseStatus) alors appeler TriggerAlerte

- ce qu'il faudra mettre en place c'est que CheckAllLicenses doit s'activer 1 fois toutes les 15 minutes

- Comment ça assigner un Thing ? dans quel onglet (General Information, Properties and Alerts, Services, Events, Subscription, Permissions, Change History, View Relationships)

- Je suis entrain de faire le schéduler

- je suis entrain d'essayer cette ligne :     // Appel du service CheckStatus sur le Thing LMA_LicenseManager
	var allLicensesStatus = Things["LMA_LicenseManager"].CheckStatus("c41dfc30-e9854ff1-a83a-abce5607d0db");
	Mais il me semble qu'elle est fausse, ce qu'il faut c'est appeler CheckStatus(licenseID STRING) avec un argument, comment est-ce que je fais ?
	Voici le message que je reçois pour le moment : Error executing service CheckAllLicenses. Message :: Invalid parameter type for service : [CheckStatus] on LMA_LicenseManager - See Script Error Log for more details.






Donc LMA_LicenseTemplate à les properties suivantes :
- [x] licenseID
- [x] licenseStatut (OK, Alerte, Expirée)
- [x] dateExpiration
- [x] clientNom
- [x] clientEmail
ThingShape associé : LMA_AlertableShape
- [x] seuilAlerte (adapter chaque seuil en fonction de l'importance)
- [x] derniereAlerte (date)

Plutôt que de faire 2 Data Table, une seule data table me parait jouable, pour mon projetde licence management je ne pense pas avoir besoin de plus d'informations, qu'est-ce que tu en penses ?

Ensuite du coup les services :
LMA_LicenseManager :
- [x] addTestLicense ()
- [x] ResetLicenseTable ()
- [x] GetAllLicenses ()
- [x] GetLicenseByClient (clientEmail)
- [x] GetLicenseByStatus (licenseStatut)
LMA_LicenseTemplate :
- [x] CheckStatus ()
- [x] GetDaysRemaining ()
- [x] GetExpiringLicenses ()
- [x] GetLicenseInfo ()
- [x] IsExpired ()
LMA_AlertableShape :
- [x] addValues ()
- [x] TriggerAlert ()
- [x] GetAlertByLicense ()
- [ ] SendAlertEmail ()





4CAD / MES 03 l'ensemble

let licenseID = "c41dfc30-e9854ff1-a83a-abce5607d0db";
let alertType = "Expirée";
let message = "jen ai marre";

let licenseID = "c41dfc30-e9854ff1-a83a-abce5607d0db";
let alertType = "Alerte";
let message = "Nouvelle alerte2";




timestamp = 	2025-11-17 11:27:33.909
licenceID = undefined
alertType = OK
message = Pas d'alerte, la date d'expiration excède les 30 jours


it@4cad.fr
# Notes Personnelles

# Idées & esquisses

# Scripts / prototypes


# OpenIA test




## Liste des livrables finaux






## 🧭 Vue d’ensemble du projet "License Management"

Objectif :

> Suivre des licences logicielles (ID + date de fin + client), afficher leur statut (OK / Alerte / Expirée), envoyer des alertes email, et permettre import/export.

---

## 🔶 ÉTAPE 0 – Cadre du projet

Avant de produire quoi que ce soit, il faut **poser le cadre** :
### 🔹 Livrables finaux attendus :
1. **Modèle de données ThingWorx**
       - ThingTemplate, Thing, DataShape, ThingShape, etc.
2. **Mashups UI**
	- Tableau de bord global
	- Écran détail licence
    - Écran import licences
3. **Services JavaScript**
    - CRUD + logique métier + calcul du statut
4. **Alertes et planification**
    - Timer / Scheduler pour vérifier les expirations
    - Envoi d’emails
5. **Documentation**
    - Technique (modèles, services, structure)
    - Utilisateur (comment importer, filtrer, exporter)

---

## 🧩 ÉTAPE 1 – Phase de **pré-conception / étude**

👉 **Objectif : Comprendre, concevoir et justifier avant d’implémenter.**

### 1️⃣ Étude de l’existant

- Recherche rapide de **dashboards de gestion de licences** (type SaaS ou ITSM).
    
- Regarde l’existant dans des outils comme :
    
    - ServiceNow / GLPI / ManageEngine (interface gestion licences)
        
    - Dashboards type PowerBI : timeline d’expiration, barres de statut.
        
- Objectif : **définir ton design cible** et les **types de visualisation** pertinents (tableau, timeline, jauges, etc.)
    

### 2️⃣ Diagrammes à produire

Pour un dossier propre :

|Type de schéma|Objectif|Outil possible|
|---|---|---|
|**Diagramme de contexte**|Montrer les flux (import CSV, interface utilisateur, alertes mail)|Draw.io / Whimsical|
|**Diagramme de classes (modèle de données)**|Montrer les entités (Licence, Client, Alerte)|Draw.io / Lucidchart|
|**Diagramme de séquence**|Montrer le flux “vérification quotidienne”|Draw.io|
|**Arborescence des Mashups**|Navigation entre les écrans|Papier ou figma|
|**Wireframes UI**|Prototype visuel simple (sans design final)|Figma / Papier|

---

## 🧱 ÉTAPE 2 – Conception fonctionnelle

👉 **Ce que tu dois définir et rédiger avant développement.**

### 🔸 A. Spécifications fonctionnelles (document texte)

Sections à inclure :

1. **Objectif du projet**  
    Phrase simple, rappel du besoin métier.
    
2. **Fonctionnalités principales**
    
    - Import (CSV, manuel, validation)
        
    - Tableau principal
        
    - Statuts automatiques
        
    - Alertes email
        
    - Export CSV
        
3. **Règles de gestion**
    
    - Statut calculé selon la date
        
    - Seuil d’alerte configurable (30 jours)
        
    - ID Licence unique
        
4. **Interfaces prévues**
    
    - Écran 1 : Dashboard licences
        
    - Écran 2 : Détail
        
    - Écran 3 : Import
        
5. **Scénarios utilisateur**
    
    - Exemple : “Un utilisateur importe 10 licences, dont 2 expirent bientôt → 2 alertes générées automatiquement”.
        

➡️ Document à nommer :  
`Spécifications Fonctionnelles - License Management.docx`

---

## ⚙️ ÉTAPE 3 – Conception technique (avant ThingWorx)

👉 **C’est ici que tu traduis tes specs en modèle ThingWorx.**

### 🔸 A. Modèle de données (schéma + définition)

|Élément|Type ThingWorx|Description|
|---|---|---|
|Licence_DS|DataShape|Définit les champs (ID, DateFin, Client, Statut, EmailClient)|
|Licence_TMPL|ThingTemplate|Template de base pour les licences|
|Licence_MGR|Thing|Gestionnaire central : contient les services + timers|
|Client_DS (optionnel)|DataShape|Si tu veux un référentiel de clients|

### 🔸 B. Services à prévoir (JavaScript ThingWorx)

|Fonction|Type|Description|
|---|---|---|
|`importLicensesFromCSV(fileRepository, fileName)`|Service|Lecture CSV et création de licences|
|`validateLicenseData(data)`|Service|Validation (unicité, date valide)|
|`calculateStatus(dateFin)`|Service|Retourne "OK", "ALERTE", "EXPIRÉ"|
|`updateAllStatuses()`|Timer service|Exécuté quotidiennement|
|`sendAlertEmails()`|Service|Envoi d’alertes|
|`exportLicensesToCSV()`|Service|Génération CSV|
|`getLicenses(filter)`|Service|Pour l’affichage filtré dans le mashup|

---

## 🖥️ ÉTAPE 4 – Conception UI / Mashups

### Écrans à prévoir :

|Écran|Objectif|Contenu|
|---|---|---|
|**Dashboard**|Vue globale|Grille + filtres + compteurs (OK / Alerte / Expirée)|
|**Détail Licence**|Consultation / édition|Champs : ID, client, date, statut|
|**Import Licences**|Upload ou saisie manuelle|Bouton “Importer CSV” + validation + message succès|

📘 **Recommandé** : faire des **wireframes Figma ou papier** avant d’aller dans ThingWorx.

---

## 🕒 ÉTAPE 5 – Planification et suivi

|Phase|Durée|Livrables|Objectif|
|---|---|---|---|
|Conception|1 semaine|Spécifications + schémas|Cadrer le projet|
|Développement|2-3 semaines|Implémentation ThingWorx|Services + UI|
|Tests / Validation|1 semaine|Jeux de tests|Vérifier alertes, filtres|
|Mise en prod|1 semaine|Package export ThingWorx + doc|Déploiement final|

---

## 🧾 Documents à produire (avant le dev)

|Document|Format|Contenu attendu|
|---|---|---|
|**Note de cadrage**|Word|Objectif, périmètre, contexte|
|**Spécifications fonctionnelles**|Word|Description détaillée des écrans, règles|
|**Spécifications techniques**|Word / PDF|Modèle de données, services ThingWorx|
|**Diagrammes (contextes, séquences)**|PNG / Draw.io|Architecture fonctionnelle|
|**Wireframes UI**|Figma / PDF|Esquisses visuelles des mashups|
|**Plan de tests**|Excel / Word|Cas de test pour chaque fonctionnalité|

---

## 🧠 Étape suivante à faire **immédiatement**

➡️ **Phase pré-conception à lancer maintenant :**

1. Rédiger ta **note de cadrage projet** (2 pages max)
    
2. Faire un **diagramme de contexte**
    
3. Faire un **modèle de données initial (diagramme de classes)**
    
4. Définir les **règles de gestion précises (calcul des statuts, seuil d’alerte)**
    
5. Faire un **wireframe rapide du tableau de bord**
    

Une fois ces 5 éléments validés → tu passes à la conception technique ThingWorx.

---

Souhaites-tu que je te fasse un **modèle vierge de “note de cadrage + spécifications fonctionnelles”** à remplir pour ton projet ?  
Je peux te générer un document Word structuré avec les sections prêtes à compléter.







# Définir objectif projet
_introduction dans [[LMA1-livrable.jb]]_
# Lister livrables finaux
_Contenu dans [[LMA_liste_livrable]]_
# Benchmark interface licences
_Contenu dans [[projectLMA-axis-etude_benchmark.jb]]_
	
- [[projectLMA-axis-etude_existant.jb]]
# Identifier types de visualisation

[[projectLMA-axis-modele_visualisations.jb]]

# Diagramme de contexte
_Contenu dans [[projectLMA-axis-diagramme_contexte.jb]]_

# Diagramme de classes / modèle de données
## - Définir modèle de données ThingWorx

# Diagramme de séquence

# Arborescence mashups

# Wireframes UI

# Rédiger spécifications fonctionnelles
## - Définir règles de gestion


# Rédaction des Spec techniques
## Lister services JavaScript

## Définir timers / planification

## Lister mashups


# _Suite DEV_




# Contexte :
## 1. Contexte et Objectif 
- Suivi d’un parc de licences (avec ID et date de fin de validité). 
- Alerte proactive auprès du client en cas d’échéance proche. 
- Interface utilisateur pour visualiser et gérer les licences. 

## 2. Périmètre Fonctionnel 
### 2.1 Import des licences 
- Import manuel d’une ou plusieurs licences via : 
	- Interface graphique (upload CSV ou saisie manuelle). 
	- Champs obligatoires : ID Licence, Date de fin de validité, **Nom Client . 
- Validation des données (format date, unicité ID. 

### 2.2 Suivi et Visualisation 
- Écran principal : Tableau de bord des licences avec : 
	- Liste des licences ID, date d’expiration, statut). 
	- Filtrage par client, date, statut. 
- Statut calculé automatiquement : 
	- OK :  > 30 jours avant expiration. 
	- Alerte :  < 30 jours avant expiration. 
	- Expirée : date dépassée. 
- Graphiques (optionnel) : 
	- Répartition des licences par statut. 
	- Échéances à venir (timeline). 

### 2.3 Notifications / Alertes 
- Définir seuil d’alerte (par défaut  30 jours). 
- Envoi d’alerte : 
	- Email . 
	- Widget visuel (optionnel). 
- Possibilité d’exporter la liste des licences en CSV. 

## 3. Périmètre Technique
A définir par le partenaire 
Mise en place du MVC 

## 4. Interfaces Utilisateur 
- Écran 1 : Tableau de bord global 
	- Liste des licences + filtres. 
	- Indicateurs clés (nombre expirées, en alerte) (optionnel). 
- Écran 2 : Détail licence 
	- Informations complètes. 
	- Historique des alertes (optionnel). 
- Écran 3 : Import 
	- Upload CSV ou saisie manuelle. 

## 5. Alertes et Reporting 
- Fréquence de vérification : quotidienne. 
- Rapport mensuel : export CSV des licences expirées ou en alerte. 

## 6. Livrables 
- Modèle de données ThingWorx. 
- Mashups UI. 
- Services JavaScript / ThingWorx). 
- Documentation utilisateur et technique. 

## 7. Planning 
- Phase 1 : Conception (1 semaine). 
- Phase 2 : Développement (23 semaines). 
- Phase 3 : Tests et validation (1 semaine). 
- Phase 4 : Mise en production (1 semaine). 

## 8. Exemples de licence 
- Exemple 1 
	- ID Licence : "c41dfc30-e9854ff1-a83a-abce5607d0db" 
	- Date de fin de validité : "20251002" 
	- Nom Client : "4CAD / MES 03 l'ensemble"


# Modèle ThingWorx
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
### 🔹 LMA_Dashboard_MU
	- affiche tableau + filtres + graphiques
### 🔹 LMA_Detail_MU
	- détail d’une licence + historique
### 🔹 LMA_Import_MU
	- import CSV ou saisie manuelle
---
## State Definition
### 🔹 LMA_LicenseStatusStateDef
    - **OK** → vert
    - **Alerte** → orange
    - **Expirée** → rouge





# Les étapes de conception

### 🔹 **LMA_LicenseDataShape** (type : _Data Shape_)

**Pourquoi d’abord ?**  
Le _DataShape_ définit la structure (champs + types) des licences — c’est la **base du modèle de données**. En le créant en premier tu peux ensuite :

- créer les **DataTables** et les lier proprement à ce schéma ;
    
- définir les **inputs/outputs** des services (Import, GetAll, GetByID) avec le bon DataShape ;
    
- construire les **Mashups** en sachant exactement quelles colonnes / types afficher et valider.
    

Bref : sans DataShape stable, tout le reste (tables, services, UI) risque d’avoir des incohérences — on commence par la structure.

Voici le détail complet des champs à définir :

|**Name**|**Description**|**Base Type**|**Has Default Value**|**Is Primary Key**|
|---|---|---|---|---|
|**ID_Licence**|Identifiant unique de la licence|String|❌|✅|
|**Nom_Client**|Nom du client détenteur de la licence|String|❌|❌|
|**Date_Expiration**|Date de fin de validité|DateTime|❌|❌|
|**Statut**|Statut calculé (OK / Alerte / Expirée)|String|✅ (OK)|❌|
|**Seuil_Alerte**|Nombre de jours avant expiration pour déclencher alerte|Integer|✅ (30)|❌|

> ✅ Petite vérification : pense à bien nommer les champs sans espaces et avec majuscule initiale cohérente (`CamelCase`).

---

Rien d’autre à faire sur ce composant pour le moment — tu peux maintenant passer à la **prochaine étape :**

### 🔹 **LMA_LicenseDataTable** (type : _Data Table_)

**Pourquoi ensuite ?**  
Parce qu’elle dépend directement de ton `LMA_LicenseDataShape`.  
Elle va stocker les enregistrements réels de tes licences (c’est ta base de données applicative).  
Une fois qu’elle existe, tu pourras commencer à tester tes imports CSV et tes services métier.

👉 **LMA_LicenseDataTable** est bien une **Data Table**.

---

#### ⚙️ Configuration des **propriétés principales** de la Data Table

|**Name**|**Description**|**Base Type**|**Has Default Value**|**Index**|**Persist**|**Read Only**|**Log**|**Binding**|
|---|---|---|---|---|---|---|---|---|
|**DataShape**|Lien vers la structure des données de licences|_DataShapeName_ → `LMA_LicenseDataShape`|❌|❌|✅|✅|❌|Static|
|**Description**|Description de la table|String|✅ (“Table des licences enregistrées”)|❌|✅|✅|❌|Static|
|**Name**|Nom logique (interne) de la table|String|✅ (“LMA_LicenseDataTable”)|✅|✅|✅|❌|Static|

🧠 **Remarque :**  
Dans ThingWorx, les Data Tables ne possèdent **pas de propriétés personnalisées** comme les Things, mais plutôt une **structure de base** définie par leur **Data Shape**.  
Les champs (ID, Client, Date, etc.) viennent donc **automatiquement du `LMA_LicenseDataShape`** que tu viens de créer.

---

#### ⚙️ Configuration interne de la Data Table

Quand tu crées ta Data Table :

1. Dans **Data Shape**, choisis : `LMA_LicenseDataShape`.
    
2. Coche **Persist Data** ✅ (pour que les données soient conservées).
    
3. Laisse **Enable Logging** désactivé pour l’instant (tu pourras le faire si tu veux tracer les opérations CRUD).
    
4. Sauvegarde.
    

---

#### 📘 Services intégrés utiles

ThingWorx crée automatiquement les services CRUD :

- `AddDataTableEntry`
    
- `UpdateDataTableEntry`
    
- `GetDataTableEntries`
    
- `DeleteDataTableEntries`
    
- etc.
    

Tu n’as donc **aucun service custom à créer ici** pour l’instant.

---

✅ **Étape suivante :**

### 🔹 **LMA_LicenseTemplate** (type : _Thing Template_)

**Pourquoi maintenant ?**  
Parce que c’est le modèle logique de **chaque licence**, qui contiendra les propriétés dynamiques et les petits services utilitaires comme `CheckStatus()` ou `GetDaysRemaining()` que tu réutiliseras dans ton orchestrateur (`LMA_LicenseManager`).

| Élément                 | Valeur                                                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Base Thing Template** | `GenericThing`                                                                                              |
| **Description**         | Modèle logique pour représenter une licence et ses propriétés (ID, client, date, statut).                   |
| **Purpose**             | Servira de base à la création d’instances (licences) ou à la manipulation logique dans le `LicenseManager`. |

---

#### 🧩 Onglet **Properties**

Voici les propriétés à créer :

|**Name**|**Description**|**Base Type**|**Has Default Value**|**Index**|**Persist**|**Read Only**|**Log**|**Binding**|
|---|---|---|---|---|---|---|---|---|
|**ID_Licence**|Identifiant unique de la licence|String|❌|✅|✅|❌|❌|Local|
|**Nom_Client**|Nom du client propriétaire|String|❌|✅|✅|❌|❌|Local|
|**Date_Expiration**|Date de fin de validité|DateTime|❌|✅|✅|❌|❌|Local|
|**Statut**|Statut calculé automatiquement (OK / Alerte / Expirée)|String|✅ ("OK")|✅|✅|❌|❌|Local|
|**Seuil_Alerte**|Nombre de jours avant expiration pour déclencher une alerte|Integer|✅ (30)|❌|✅|❌|❌|Local|

🧠 **Remarques importantes :**

- **Persist = true** : car on veut garder ces valeurs entre les exécutions.
    
- **Index = true** sur les champs de recherche (ID_Licence, Nom_Client).
    
- Pas besoin de **log** pour l’instant.
    

---

#### 🚨 Onglet **Alerts**

Tu peux **préparer** une alerte mais ne l’activer que plus tard.

| **Name**               | **Property Name** | **Condition**      | **Severity** | **Description**                                          |
| ---------------------- | ----------------- | ------------------ | ------------ | -------------------------------------------------------- |
| **notificationAlerte** | Statut            | Equals → "Alerte"  | Medium       | Déclenchée quand une licence approche de son expiration. |
| **expirationAlerte**   | Statut            | Equals → "Expirée" | High         | Déclenchée quand une licence est expirée.                |

Ces alertes pourront être **reliées plus tard** à ton `LMA_AlertManager` pour envoyer des mails.

---
Directrice Sloane
#### 🧠 Onglet **Services**

| Fonction                             | Type                   | Utilité principale                          |
| ------------------------------------ | ---------------------- | ------------------------------------------- |
| `IsExpired`                          | Lecture simple         | Vérifie rapidement si expirée (booléen)     |
| `GetDaysRemaining`                   | Lecture simple         | Donne le nombre de jours restants           |
| `CheckStatus`                        | Écriture / mise à jour | Corrige les statuts dans la base            |
| **`GetLicenseInfo` (nouvelle)**      | Lecture enrichie       | Donne toutes les infos utiles d’une licence |
| **`GetExpiringLicenses` (nouvelle)** | Lecture globale        | Liste les licences à risque                 |

### 🔹 **LMA_LicenseManager** (type : _Thing_)

#### Configuration
Base Thing Template : LMA_LicenseTemplate
Implemented Shapes : LMA_AlertableShape

#### Properties
Set à value of property
- dateExpiration
- licenseID
- nomClient
- seuilAlerte
- statut

#### Alertes
- expirationAlerte
- notificationAlerte
#### Services

- **AddTestLicense**

Tu vas dans LMA_LicenseManager > New Service 
Name : AddTestLicense
INPUT : nothing
OUTPUT : string

Code :
```js

// Récupération de la DataTable
var dt = Things["LMA_LicenseDataTable"];

// Création de l'InfoTable avec le DataShape associé
var newLicense = Resources["InfoTableFunctions"].CreateInfoTableFromDataShape({
    infoTableName: "IT_License",
    dataShapeName: "LMA_LicenseDataShape"
});

// Ajout d'une ligne de test
newLicense.AddRow({
	licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0df",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2026-10-03T00:00:00Z"),
    statut: "Expirée",
    seuilAlerte: 30
});

// Ajout dans la DataTable
dt.AddDataTableEntries({
    values: newLicense
});

logger.info("Licence de test ajoutée !");
result = "Licence de test ajoutée !";



/*
License à checker

    licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0dd",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2025-11-15T00:00:00Z"),
    statut: "OK",
    seuilAlerte: 30

	licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0de",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2026-11-15T00:00:00Z"),
    statut: "Alerte",
    seuilAlerte: 30

	licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0df",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2026-10-03T00:00:00Z"),
    statut: "Expirée",
    seuilAlerte: 30

*/




/*
License parfaites

    licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0da",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2026-12-03T00:00:00Z"),
    statut: "OK",
    seuilAlerte: 30

	licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0db",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2025-11-15T00:00:00Z"),
    statut: "Alerte",
    seuilAlerte: 30

	licenseID: "c41dfc30-e9854ff1-a83a-abce5607d0dc",
    nomClient: "4CAD / MES 03 l'ensemble",
    dateExpiration: new Date("2025-10-03T00:00:00Z"),
    statut: "Expirée",
    seuilAlerte: 30

*/
```


- **ResetLicenseTable

``` js
// INPUTS : 
// - enterLicenseID (STRING) : l'ID de la licence à supprimer
// OUTPUT : STRING (résultat debug)
// exemple : c41dfc30-e9854ff1-a83a-abce5607d0db

// Récupération de la DataTable
var dt = Things["LMA_LicenseDataTable"];

// Lecture de la ligne correspondant au ID fourni
var query = {
    filters: {
        type: "EQ",
        fieldName: "licenseID",
        value: enterLicenseID
    }
};

var it = dt.QueryDataTableEntries({ query: query });

// Vérifier si la licence existe
if (it.rows.length === 0) {
    logger.warn("Licence non trouvée : " + enterLicenseID);
    result = "⚠️ Licence non trouvée : " + enterLicenseID;
} else {
    // Licence trouvée, récupération de la date d'expiration
    var dateExpiration = new Date(it.rows[0].dateExpiration);
    
    // Préparation de l'InfoTable pour la suppression
    var itToDelete = Resources["InfoTableFunctions"].CreateInfoTableFromDataShape({
        infoTableName: "IT_License_Delete",
        dataShapeName: "LMA_LicenseDataShape"
    });

    itToDelete.AddRow({
        licenseID: enterLicenseID
    });

    // Appel du service DeleteDataTableEntries
    try {
        dt.DeleteDataTableEntries({ values: itToDelete });
        logger.info("✅ Licence supprimée : " + enterLicenseID);
        result = "✅ Licence supprimée : " + enterLicenseID + " | DateExpiration : " + dateExpiration;
    } catch (err) {
        logger.error("❌ Erreur lors de la suppression : " + err);
        result = "❌ Erreur lors de la suppression : " + err;
    }
}
```





✅ **Étape suivante :**

