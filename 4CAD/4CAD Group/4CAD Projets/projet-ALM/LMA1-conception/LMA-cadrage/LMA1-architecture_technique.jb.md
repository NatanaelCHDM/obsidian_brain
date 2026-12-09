# Architecture Technique – License Management Application (LMA)

L’application **License Management Application (LMA)** a été conçue pour permettre un suivi précis et complet d’un parc de licences logicielles. Elle assure non seulement le suivi de la validité des licences, mais également une gestion proactive des alertes afin de prévenir les clients en cas d’échéance imminente. L’architecture repose sur le modèle MVC appliqué à ThingWorx, garantissant une séparation claire entre la logique métier, la persistance des données et l’interface utilisateur.

---

## 1. Vue d’ensemble

L’architecture peut se représenter comme un ensemble de couches interactives :

- La **couche présentation**, composée des mashups, offre à l’utilisateur une interface claire pour consulter et manipuler les licences.
    
- La **couche métier** est centralisée autour du **LMA_LicenseManager**, responsable de l’orchestration de toutes les opérations métier.
    
- La **couche modèle**, regroupant les templates, shapes, DataTables et Streams, structure et stocke les informations relatives aux licences et aux alertes.
    

Voici une illustration ASCII simplifiée de la vue d’ensemble :

```
+------------------+        +--------------------+        +----------------+
|  Mashups (UI)    | <----> |  License Manager   | <----> |  DataTables &  |
| Dashboard,       |        | (Orchestrateur)    |        |  Streams       |
| Detail, Import   |        |                    |        |                |
+------------------+        +--------------------+        +----------------+
```

Il est conseillé d’insérer un **schéma graphique** à ce niveau pour montrer les relations entre mashups, orchestrateur et stockage, afin de rendre la structure plus intuitive.

---

## 2. Modèle métier

Au cœur de l’application, le **LMA_LicenseTemplate** définit la logique de base pour une licence. Ce template contient toutes les propriétés nécessaires : l’ID de licence, le nom et l’email du client, la date réelle et la date d’expiration. Le statut de la licence est calculé automatiquement en fonction de ces dates et du seuil d’alerte défini.

Les services du template permettent de :

- Vérifier le statut d’une licence et détecter les changements éventuels.
    
- Calculer le nombre de jours restants avant expiration.
    
- Récupérer les informations détaillées d’une licence.
    
- Identifier rapidement si une licence est expirée ou sur le point d’expirer.
    

Ces fonctionnalités assurent que toute la logique métier est centralisée et réutilisable, évitant ainsi la duplication de code.

```
+---------------------+
| LMA_LicenseTemplate |
+---------------------+
| Properties:         |
| - licenseID         |
| - clientNom         |
| - clientEmail       |
| - dateReelle        |
| - dateExpiration    |
| - licenseStatut     |
+---------------------+
| Services:           |
| - CheckStatus()     |
| - GetDaysRemaining()|
| - GetLicenseInfo()  |
| - IsExpired()       |
+---------------------+
```

Ici, une **capture d’écran du mashup détail** montrant une licence avec son statut calculé aiderait le client à comprendre concrètement les données manipulées.

---

### a) Gestion des alertes

Pour gérer les notifications, une **shape dédiée** nommée **LMA_AlertableShape** a été créée. Elle apporte un comportement d’alerte aux templates et aux Things qui l’héritent. Cette shape contient les propriétés : activation de l’alerte, seuil et envoi par email.

Les services associés permettent :

- De déclencher une alerte.
    
- D’envoyer un email via le manager d’alertes.
    
- De consulter l’historique des alertes pour une licence donnée.
    

```
+--------------------+
| LMA_AlertableShape |
+--------------------+
| Properties:        |
| - alertActive      |
| - alertSeuil       |
| - alertEmail       |
+--------------------+
| Services:          |
| - TriggerAlert()   |
| - SendAlertEmail() |
| - GetAlertByLicense() |
+--------------------+
```

Une petite **capture du mashup avec alertes activées** serait utile pour visualiser cette logique.

---

## 3. License Manager : orchestrateur métier

Le **LMA_LicenseManager** est le cœur de l’application. Il hérite à la fois des propriétés du template de licence et de la shape d’alerte, agissant comme un orchestrateur central. Il gère :

- La création et la suppression des licences.
    
- L’import manuel ou via CSV.
    
- La vérification et la mise à jour du statut de toutes les licences.
    
- Les statistiques et rapports pour le dashboard.
    
- Le filtrage par client, statut ou plage de dates.
    

```
       +----------------------+
       | LMA_LicenseManager   |
       +----------------------+
       | Hérite de:           |
       | - LicenseTemplate    |
       | - AlertableShape     |
       +----------------------+
       | Services principaux  |
       | AddNewLicense()      |
       | CheckAllLicenses()   |
       | GetLicenseStats()    |
       | ProcessUploadedCSV() |
       +----------------------+
```

Pour illustrer cette partie, un **diagramme de flux** montrant les interactions entre le LicenseManager, les mashups et la persistance est fortement recommandé.

---

## 4. Couche de persistance

Toutes les licences sont stockées dans la **DataTable principale LMA_LicenseDataTable**, tandis que les alertes sont historisées dans **LMA_AlertStream**. Les DataShapes assurent une cohérence stricte des données entre services et interface.

```
+------------------------+        +-------------------+
| LMA_LicenseDataTable   |        | LMA_AlertStream   |
+------------------------+        +-------------------+
| licenseID              |        | timestamp         |
| clientNom              |        | licenseID         |
| clientEmail            |        | message           |
| dateReelle             |        | alertType         |
| dateExpiration         |        +-------------------+
| licenseStatut          |
+------------------------+
```

Une capture d’écran d’une licence dans la DataTable et un exemple d’alerte dans le mashup aideront le client à visualiser le stockage et l’historique.

---

## 5. Automatisation

Un **Scheduler** exécute quotidiennement la vérification des licences et déclenche les alertes automatiquement. Cela garantit que l’état du parc est toujours à jour sans intervention manuelle.

```
Scheduler: LMA_LicenseScheduler
    - Exécute quotidiennement CheckAllLicenses()
    - Met à jour statuts et déclenche alertes
```

Une capture d’écran du Scheduler montrant la configuration et l’utilisateur associé (**LMA_user**) est fortement conseillée.

---

## 6. Interfaces utilisateur

L’application propose trois mashups principaux : le dashboard, le détail licence et l’import. Le dashboard centralise les informations sur le parc, avec filtres et graphiques. Le mashup détail permet de consulter et modifier une licence et ses alertes. Le mashup import offre un moyen d’ajouter de nouvelles licences, manuellement ou via CSV.

- Dashboard : filtres, indicateurs clés, graphiques.
    
- Détail licence : modification des données et gestion des alertes.
    
- Import : ajout rapide de licences et paramétrage des alertes.
    

Des **captures d’écran des mashups** illustrant chaque fonctionnalité sont essentielles pour rendre cette section concrète et intuitive pour le client.

---

## 7. Navigation et sécurité

La navigation est gérée par un **master mashup** associé à un **menu principal**, garantissant une expérience fluide. L’utilisateur technique **LMA_user** est configuré pour exécuter les services et le Scheduler, garantissant la sécurité et la traçabilité des opérations.

```
+-----------------+
| LMA_MainMaster  |
+-----------------+
| - menu          |
| - page mashup   |
+-----------------+
```

Un **schéma ou capture du master mashup et du menu** permet de visualiser l’organisation et la navigation.

---

## 8. Conclusion

L’architecture de LMA combine modularité, maintenabilité et automatisation. Les mashups offrent une interface intuitive, le LicenseManager centralise la logique métier, et la persistance via DataTables et Streams assure l’intégrité et l’historique des données. L’ajout de schémas ASCII ou graphiques, ainsi que des captures d’écran des mashups, permet de rendre cette architecture tangible pour un client ou un lecteur technique.