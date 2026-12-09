
![[LMA-diag-contexte.png]]







# Légende du Diagramme de Contexte

## 1. Présentation générale

Le diagramme de contexte illustre les principales interactions entre l’application **License Management**, développée sur la plateforme **ThingWorx**, et son environnement externe.  
Il permet d’identifier les acteurs, les systèmes connectés, ainsi que les flux d’informations échangés.  
Ce schéma définit le périmètre fonctionnel global du projet et constitue la base de référence pour les futures étapes de conception technique.

---

## 2. Description des acteurs externes

|**Acteur**|**Rôle / Description**|
|---|---|
|**Administrateur (4CAD / interne)**|Utilisateur disposant des droits complets sur l’application. Il effectue l’import des licences (via fichiers CSV ou saisie manuelle), gère la configuration du seuil d’alerte, consulte le tableau de bord global et réalise des exports de données.|
|**Client / Utilisateur final**|Utilisateur externe ayant accès à une vue filtrée de ses propres licences. Il peut consulter l’état de validité, les dates d’expiration et les éventuelles alertes liées à ses licences.|
|**Source CSV**|Fichier externe contenant les informations de licences à importer dans le système (ID Licence, Nom Client, Date de fin de validité). Ce flux est unidirectionnel vers l’application.|
|**Serveur de messagerie (SMTP)**|Système externe chargé de l’envoi automatique des notifications par email en cas d’échéance proche ou de licence expirée.|
|**Base de données interne (DataTables ThingWorx)**|Composant interne à la plateforme ThingWorx assurant le stockage, la mise à jour et la lecture des données de licences, des historiques d’alertes et des paramètres configurés.|

---

## 3. Description des flux d’informations

|**N°**|**Flux**|**Origine**|**Destination**|**Description du contenu / objectif**|
|---|---|---|---|---|
|1|Import de licences CSV|Source CSV|ThingWorx|Transfert d’un fichier contenant la liste des licences à intégrer (ID, Date, Client).|
|2|Saisie manuelle de licence|Administrateur|ThingWorx|Ajout d’une nouvelle licence via le formulaire d’import manuel.|
|3|Consultation du tableau de bord|Client / Administrateur|ThingWorx|Requête d’affichage des licences et indicateurs via l’interface utilisateur.|
|4|Affichage des licences et statuts|ThingWorx|Client / Administrateur|Transmission des données filtrées : ID, Date de fin, Statut, Jours restants, etc.|
|5|Calcul automatique du statut|Process interne|ThingWorx|Évaluation du statut d’une licence selon la date d’expiration et le seuil d’alerte.|
|6|Envoi d’alerte email|ThingWorx|Serveur SMTP|Transmission d’une notification automatique en cas d’échéance proche ou dépassée.|
|7|Export CSV|ThingWorx|Administrateur|Génération et téléchargement d’un fichier récapitulatif des licences (toutes ou filtrées).|
|8|Sauvegarde et lecture des données|ThingWorx|DataTables internes|Écriture ou récupération des données de licences, historiques et paramètres.|

---

## 4. Interprétation du schéma

Le cœur du système est représenté par **l’application License Management (ThingWorx)**, qui centralise :
- L’import et la gestion des licences,
- Le calcul automatique de leurs statuts,
- L’affichage des informations dans les interfaces utilisateur,
- L’envoi automatisé d’alertes,
- Et la sauvegarde des données dans les DataTables internes.

Les **acteurs externes** interagissent avec l’application via des flux clairement définis :
- Les **administrateurs** pilotent et mettent à jour les données,
- Les **clients** consultent les informations relatives à leurs licences,
- Les **systèmes externes** (CSV, SMTP) assurent respectivement l’entrée et la sortie d’informations.

L’ensemble de ces flux permet d’assurer un **suivi complet, automatisé et visuellement accessible** du parc de licences.



