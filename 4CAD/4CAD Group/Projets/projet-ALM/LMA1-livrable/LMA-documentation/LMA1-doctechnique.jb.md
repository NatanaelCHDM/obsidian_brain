# Documentation Technique – Mini Projet License Management

**Composant : LMA_LicenseTemplate, LMA_AlertableShape, LMA_LicenseManager**

---

## 1. ThingTemplate : LMA_LicenseTemplate

Le **LMA_LicenseTemplate** représente le modèle de base pour toutes les licences. Chaque licence héritera de ce template, qui définit les services essentiels liés au calcul du statut et à la gestion des dates d’expiration.

Chaque service de ce template a pour objectif de manipuler les données propres à une licence sans dépendre des autres composants, garantissant ainsi une logique métier cohérente et isolée.

### Services principaux

- **CheckStatus(licenseID)** :  
    Ce service vérifie l’état actuel de la licence selon la date d’expiration et le seuil d’alerte défini. Le résultat est renvoyé sous forme d’infotable contenant toutes les informations pertinentes et les changements de statut.
    
    ```
    +-------------------+
    | CheckStatus        |
    +-------------------+
    | Input: licenseID   |
    | Output: Infotable  |
    +-------------------+
          |
          v
    [Calcul du statut selon dateExpiration et alertSeuil]
          |
          v
    [Renvoi de LMA_ResultShape]
    ```
    
- **GetDaysRemaining(licenseID)** :  
    Calcule le nombre de jours restant avant l’expiration. Ce service est crucial pour la génération des alertes et l’affichage de la timeline des licences.
    
- **GetExpiringLicenses()** :  
    Retourne toutes les licences dont l’expiration est proche, c’est-à-dire inférieure ou égale au seuil d’alerte.
    
- **GetLicenseInfo(licenseID)** :  
    Récupère l’ensemble des informations d’une licence spécifique, permettant de peupler les vues détaillées dans les Mashups.
    
- **IsExpired(licenseID)** :  
    Vérifie si la licence est déjà expirée. Retourne `true` si la date d’expiration est dépassée, sinon `false`.
    

> **Règle métier** : tous les services du template ne modifient jamais les données persistées directement, mais se contentent de calculer et renvoyer les états et informations utiles.

---

## 2. ThingShape : LMA_AlertableShape

Le **LMA_AlertableShape** est un composant transposable sur tout Thing nécessitant une gestion d’alertes. Il fournit des services pour enregistrer des alertes, les récupérer et envoyer des notifications.

### Services principaux

| Service           | Logique / Fonction                                                                 |
| ----------------- | ---------------------------------------------------------------------------------- |
| addValues         | Ajoute une entrée dans le stream d’alerte pour test ou simulation.                 |
| GetAlertByLicense | Récupère toutes les alertes liées à une licence spécifique.                        |
| SendAlertEmail    | Envoie un email de notification via AlertManager.SendEmail.                        |
| TriggerAlert      | Crée une entrée dans **AlertStream** pour signaler qu’une alerte a été déclenchée. |

```
[Licence] --> TriggerAlert --> [AlertStream] --> SendAlertEmail --> Client
```

> **Règle métier** : tout Thing qui peut déclencher une alerte doit inclure LMA_AlertableShape pour centraliser les alertes.

---

## 3. Thing : LMA_LicenseManager

Le **LicenseManager** est le cœur de l’application. Il centralise toutes les licences, orchestre les services, et sert d’interface principale pour les Mashups.

Il hérite des propriétés et services de **LMA_LicenseTemplate** et **LMA_AlertableShape**, garantissant que chaque licence manipulée bénéficie des fonctionnalités métier et alertes.

### Logique globale

1. **Ajout de licences** :  
    `AddNewLicense` ou `ProcessUploadedCSV` insèrent de nouvelles entrées dans la DataTable.
    
2. **Vérification des licences** :  
    `CheckAllLicenses`, `CheckStatus`, `IsExpired`, `GetDaysRemaining` calculent le statut et déclenchent les alertes si nécessaire.
    
3. **Gestion des alertes** :  
    `TriggerAlert` et `SendAlertEmail` notifient les clients lorsque le seuil est dépassé.
    
4. **Consultation et filtrage** :  
    `GetAllLicenses`, `GetLicenseByFilter`, `GetAllClients`, `GetAllStatuts` permettent aux Mashups de filtrer et afficher dynamiquement les licences.
    
5. **Reporting / export** :  
    `ExportLicenseCSV`, `GetLicenseStats`, `GetLicenseStats2` fournissent les données pour le reporting ou l’export.
    

### Exemple de flux ASCII

```
CSV Upload / Saisie -> ProcessUploadedCSV -> AddNewLicense -> LMA_LicenseDataTable
                         |
                         v
                   CheckAllLicenses
                         |
       ---------------------------------------
       |                                     |
  TriggerAlert -> AlertStream -> SendEmail   GetLicenseStats -> Mashup display
```

### Services clés

- **AddNewLicense** : Ajoute une licence en validant l’unicité, appliquant les paramètres d’alerte et insérant dans la DataTable.
    
- **UpdateLicenseSettings** : Met à jour les données principales d’une licence existante.
    
- **UpdateAlertSettings** : Met à jour les paramètres d’alerte d’une licence spécifique.
    
- **GetNextLicense** : Fournit les trois prochaines licences à expirer pour la timeline.
    
- **ExportLicenseCSV** : Génère un fichier CSV pour reporting mensuel.
    

>  **Règle métier** : le LicenseManager est le seul composant capable d’écrire dans la DataTable centrale, garantissant la cohérence des données.

---

## 4. Illustrations et supports visuels
Les visuels sont insérés directement dans le corps de la documentation pour **illustrer les flux et les interfaces au moment où ils sont décrits**, ce qui facilite la compréhension immédiate des services et de la logique métier sans devoir passer d’une section à l’autre.



---

## 5. Services de filtrage et consultation

### GetAllLicenses(filtreClient, filtreStatut, filtreDate)

Ce service retourne toutes les licences présentes dans la DataTable en appliquant éventuellement un ou plusieurs filtres. Il est utilisé principalement par les Mashups pour afficher le tableau de bord dynamique.

```
[DataTable] --(filtreClient/Statut/Date)--> GetAllLicenses --> [Infotable filtrée] --> Mashup Grid
```

>  **Règle métier** : si un filtre n’est pas renseigné, le service renvoie toutes les licences pour ce critère.

---

### GetLicenseByFilter(filtreClient, filtreStatut, dateDepart, dateFin)

Plus précis que `GetAllLicenses`, ce service permet de combiner plusieurs filtres pour obtenir un sous-ensemble de licences correspondant à plusieurs critères à la fois. Il est essentiel pour les vues détaillées ou les rapports spécifiques.

```
[DataTable] --> GetLicenseByFilter(filtreClient, filtreStatut, dateRange)
           --> [Infotable filtrée]
```

>  **Règle métier** : la combinaison de filtres est appliquée de manière AND, toutes les conditions doivent être remplies pour inclure la licence dans le résultat.

---

### GetAllClients

Retourne la liste de tous les clients existants dans le système. Utile pour remplir les menus déroulants dans les Mashups.

```
[DataTable] --> GetAllClients --> [Liste unique clients] --> Dropdown Mashup
```

>  **Règle métier** : chaque client ne doit apparaître qu’une seule fois, même si plusieurs licences leur sont associées.

---

### GetAllStatuts

Retourne les trois statuts possibles (`OK`, `Alerte`, `Expirée`). Utilisé pour les filtres ou les indicateurs du dashboard.

---

## 6. Services de statistiques et reporting

### GetLicenseStats

Calcule les statistiques simples : nombre total de licences, nombre de licences OK, Alerte et Expirée.

```
+-------------------------+
| GetLicenseStats         |
+-------------------------+
| -> total, ok, alerte,   |
|    expiree              |
+-------------------------+
          |
          v
[Widget Gauges Mashup]
```

>  **Règle métier** : les statuts sont calculés en temps réel selon la date d’expiration et le seuil d’alerte.

---

### GetLicenseStats2

Calcule des statistiques avancées sous forme de tableau à double entrée (par exemple, répartition par client et par statut).

```
[DataTable] --> GetLicenseStats2 --> [Infotable client x statut] --> Piechart / Mashup
```

---

### GetNextLicense

Renvoie les trois prochaines licences à expirer. Utile pour la timeline sur le dashboard.

```
[DataTable] --> GetNextLicense --> firstLicense, secondLicense, thirdLicense --> Timeline Mashup
```

---

## 7. Services de gestion des licences

### DeleteLicense(licenseID, securityCheck)

Supprime une licence de la DataTable après vérification de sécurité (par ex., confirmation utilisateur). Ce service est critique pour garantir l’intégrité des données.

```
[DataTable] --(DeleteLicense)--> [DataTable mise à jour]
```

>  **Règle métier** : aucune suppression ne doit se faire sans vérification `securityCheck=true`.

---

### UpdateLicenseSettings(licenseID, clientNom, dateReelle)

Met à jour les informations principales d’une licence existante.

```
[Infotable licence] --> UpdateLicenseSettings --> DataTable
```

>  **Règle métier** : seules les propriétés modifiables (nom, date réelle) peuvent être mises à jour via ce service.

---

### UpdateAlertSettings(licenseID, alertActive, alertSeuil, alertEmail, clientEmail)

Permet de modifier les paramètres d’alerte d’une licence spécifique.

```
[Infotable licence] --> UpdateAlertSettings --> AlertProperties mise à jour
```

>  **Règle métier** : si `alertActive=false`, aucune alerte ne sera générée, même si la licence approche de sa date d’expiration.

---

### ProcessUploadedCSV(filePath STRING)

Lit un fichier CSV, extrait les informations et appelle `AddNewLicense` pour chaque ligne. Ce service facilite l’import massif de licences.

```
[CSV file] --> ProcessUploadedCSV
           --> AddNewLicense(xN)
           --> DataTable mise à jour
```

>  **Règle métier** : le service valide la structure du CSV et ignore toute ligne invalide ou duplicata.

---

### returnTrue / returnFalse

Services utilitaires pour contrôler la visibilité de widgets dans les Mashups.

```
[Condition] --> returnTrue / returnFalse --> Mashup Widget Visible/Invisible
```

---

### ExportLicenseCSV

Génère un fichier CSV complet des licences présentes dans la DataTable, utilisé pour les rapports mensuels ou la sauvegarde hors ThingWorx.

```
[DataTable] --> ExportLicenseCSV --> CSV File
```

---

## 8. Logique globale du système – Schéma ASCII

```
              +--------------------+
              | CSV Upload / Input |
              +--------------------+
                        |
                        v
             +----------------------+
             | ProcessUploadedCSV   |
             +----------------------+
                        |
                        v
                +---------------+
                | AddNewLicense |
                +---------------+
                        |
          ---------------------------------
          |                               |
  +----------------+               +-----------------+
  | CheckAllLicenses|              | UpdateLicense   |
  +----------------+               +-----------------+
          |                               |
          v                               v
     [AlertTrigger]                  [DataTable Update]
          |
          v
     SendAlertEmail
          |
          v
        Client Notification
```

---

