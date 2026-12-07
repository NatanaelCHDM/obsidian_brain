
# 1 - Road Map
Bon donc la liste des livrables est la suivante :
- [x] 1. Application fonctionnelle
- [x] 2. Modèle de Données
- [x] 3. Architecture technique
- [x] 4. Code Source
- [x] 5. Documentation Utilisateur
- [x] 6. Documentation Technique
- [x] 7. Cahier de tests / validation



sachant que l'application fonctionne, dans un premier temps nous allons nous occuper du modèle de données ThingWorx, j'en avais déjà réalisé un mais je veux le revoir depuis zéro, de quoi est-ce que tu as besoin comme informations pour le faire ?

# 2 - Toutes le entitées

Thing Shape:**LMA_AlertableShape**
Data Shape:**LMA_AlertLogDataShape**
Thing:**LMA_AlertManager**
Thing:**LMA_AlertStream**
Data Shape:**LMA_CheckStatusResult**
Mashup:**LMA_Dashboard_Dark**
Mashup:**LMA_Dashboard_MU**
Mashup:**LMA_Detail_MU**
Mashup:**LMA_Import_MU**
Thing Shape:**LMA_ImportResultShape**
Data Shape:**LMA_LicenseDashboard**
Data Shape:**LMA_LicenseDataShape**
Thing:**LMA_LicenseDataTable**
Thing:**LMA_LicenseManager**
Thing:**LMA_LicenseScheduler**
Data Shape:**LMA_LicenseStatsShape**
Data Shape:**LMA_LicenseStatsShape2**
Thing Template:**LMA_LicenseTemplate**
Media:**LMA_logo_import**
Mashup:**LMA_MainMaster_MU**
Menu:**LMA_MainMenu**
Data Shape:**LMA_NextLicense**
Data Shape:**LMA_ResultShape**
Style Definition:**LMA_style**
Mashup:**LMA_Test_MU**
User:**LMA_user**





Thing Template:**LMA_LicenseTemplate**

Thing:**LMA_AlertManager**
Thing:**LMA_AlertStream**
Thing:**LMA_LicenseDataTable**
Thing:**LMA_LicenseManager**
Thing:**LMA_LicenseScheduler**

Thing Shape:**LMA_ImportResultShape**
Thing Shape:**LMA_AlertableShape**

Data Shape:**LMA_AlertLogDataShape**
Data Shape:**LMA_CheckStatusResult**
Data Shape:**LMA_LicenseDashboard**
Data Shape:**LMA_LicenseDataShape**
Data Shape:**LMA_LicenseStatsShape**
Data Shape:**LMA_LicenseStatsShape2**
Data Shape:**LMA_NextLicense**
Data Shape:**LMA_ResultShape**

Mashup:**LMA_Dashboard_MU**
Mashup:**LMA_Detail_MU**
Mashup:**LMA_Import_MU**
Mashup:**LMA_MainMaster_MU**

Menu:**LMA_MainMenu**

User:**LMA_user**


# 3 - Le Contenu des Entitées
_Project_
- [ ] LMA_Project

## Les entitées :

_ThingTemplates_
- [ ] LMA_LicenseTemplate
	- Rôle : modèle logique des licences.
	- **Properties**
		- clientEmail STRING
		- clientNom STRING
		- dateExpiration STRING
		- dateReelle DATETIME
		- licenseID STRING
		- licenseStatut STRING
	- *Services*
		- CheckStatus(licenseID STRING) → result INFOTABLE(LMA_ResultShape)
			- va vérifier le que le statut de la license correspond bien aux dates d'expiration et seuil d'Alerte, 
			- va renvoyer une infotable informative avec les changementes et les données importantes 
		- GetDaysRemaining(licenseID STRING) → result NUMBER
			- va renvoyer le nombre de jours restants avant l'expiration de la license
		- GetExpiringLicenses() → result INFOTABLE(LMA_ResultShape)
			- va renvoyer les prochaines tables à expirer
		- GetLicenseInfo(licenseID STRING) → result INFOTABLE(LMA_ResultShape)
			- va renvoyer toutes les données liées à licenseID
		- IsExpired(licenseID STRING) → result BOOLEAN
			- va renvoyer la vérification comme quoi la licence n'est pas entrain d'expirer

_ThingShapes_
- [ ] LMA_AlertableShape
	- Rôle : ajoute comportement d’alerte aux Templates ou Things.
	- *Properties*
		- alertActive BOOLEAN
		- alertEmail BOOLEAN
		- alertSeuil NUMBER
	- *Services*
		- addValues(licenseID STRING) 
			- → role : service de test pour ajouter des enregistrements dans le stream
			- → result STRING
		- GetAlertByLicense(licenseID STRING) 
			- → role : va renvoyer les alertes liées à licenseID
			- → result INFOTABLE(LMA_AlertLogDataShape)
		- SendAlertEmail(licenseID STRING, subject STRING, body STRING) 
			- → role : appelle AlertManager.SendEmail()
			- → result STRING
		- TriggerAlert(licenseID STRING) 
			- → role : enregistre dans AlertStream
			- → result STRING
- [ ] LMA_ImportResultShape - *A REVOIR*
	- *Properties*
		- licenseID STRING

_Things_
- [ ] LMA_AlertManager - *A REVOIR*
- [ ] LMA_LicenseManager
	- Rôle : orchestrateur de la logique métier.
	- *Properties*
		- inherite LMA_LicenseTemplate properties
		- inherite LMA_AlertableShape properties
	- *Services*
		- AddNewLicense(licenseID STRING, dateReelle DATETIME, clientNom STRING, clientEmail STRING, alertSeuil NUMBER, alertEmail BOOLEAN, alertActive BOOLEAN) 
			- → role : ajouter une nouvelle license, nouvel enregsitrement dans le datatable
			- → result INFOTABLE()
		- ApplyDataRangeFilter(startDate DATETIME, endDate DATETIME, sourceTable INFOTABLE()) 
			- → role : appliquer le filtre Date
			- → result INFOTABLE()
		- CheckAllLicenses() 
			- → role : va revoir minutieusement chaque licence et ses valeurs
			- → result STRING
		- DebugLicenseWorkflow() 
			- → role : dev-tool, à supprimer, service servant à rechercher un bug majeur
			- → result INFOTABLE()
		- DeleteLicense(licenseID STRING, securityCheck BOOLEAN) 
			- → role : supprimer la licence sélectionnée avec licenseID
			- → result INFOTABLE()
		- ExportLicenseCSV() 
			- → role : exporter la datatable sous forme de fichier CSV
			- → result STRING
		- ExtractLicenseIDFromRow(row INFOTABLE()) 
			- → role : service utile dans le mashup, servant à récupérer uniquement licenseID
			- → result STRING
		- GetAllClients() 
			- → role : service servant à mettre en place une liste de tous les clients enregistrés
			- → result INFOTABLE()
		- GetAllLicenses(filtreClient STRING, filtreStatut STRING, filtreDate STRING) 
			- → role : service servant à renvoyer l'entiéreté de la datatable
			- → result INFOTABLE()
		- GetAllStatuts() 
			- → role : renvoyer une table contenant les 3 statuts "OK", "Alerte", "Expiree"
			- → result INFOTABLE()
		- GetLicenseByFilter(filtreClient STRING, filtreStatut STRING, dateDepart DATETIME, dateFin DATETIME) 
			- → role : sert à renvoyer la table triée avec les 3 filtres (par client, par statut et par date)
			- → result INFOTABLE()
		- GetLicenseDetailsByID(licenseID STRING) 
			- → role : sert à renvoyer toutes les DATAS de la licence sélectionnée
			- → result INFOTABLE()
		- GetLicenseStats() 
			- → role : renvoie les statistiques sous forme de tableau à une entrée
			- → result INFOTABLE()
		- GetLicenseStats2() 
			- → role : renvoie les statistiques sous forme de tableau à double entrée
			- → result INFOTABLE()
		- GetNextLicense() 
			- → role : va renvoyer les 3 prochaines licences qui expireront
			- → result INFOTABLE()
		- ProcessUploadedCSV(filePath STRING) 
			- → role : va parser et gérer le contenu du fichier CSV passé en argument, afin de faire appel à AddNewLicense(...)
			- → result INFOTABLE()
		- returnFalse() 
			- → role : va returner false, utilité : visibilité des widgets
			- → result BOOLEAN
		- returnTrue() 
			- → role : va returner true, utilité : visibilité des widgets
			- → result BOOLEAN
		- UpdateAlertSettings(licenseID STRING, alertActive BOOLEAN, alertSeuil NUMBER, alertEmail BOOLEAN, clientEmail STRING) 
			- → role : va mettre à jour les INPUT remplis
			- → result INFOTABLE()
		- UpdateLicenseSettings(licenseID STRING, clientNom STRING, dateReelle DATETIME) 
			- → role : va mettre à jour les INPUT remplis
			- → result INFOTABLE()

_DataShapes_
- [ ] LMA_AlertLogDataShape
	- *Field Definition*
		- timestamp DATETIME
		- message STRING
		- alertType STRING
		- licenseID STRING
- [ ] LMA_CheckStatusResult
	- *Field Definition*
		- licenseID STRING
		- message STRING
		- statutFinal STRING
		- checkStatut BOOLEAN
		- statutPrecedent STRING
		- dateReelle DATETIME
		- dateExpiration STRING
		- joursRestants NUMBER
- [ ] LMA_LicenseDashboard - *A REVOIR*
	- *Field Definition*
		- ID_de_License STRING
		- Date_d_Expiration STRING
		- Jours_Restants STRING
		- Statut_de_la_Licence STRING
		- Nom_du_Client STRING
- [ ] LMA_LicenseDataShape
	- *Field Definition*
		- licenseID STRING
		- licenseStatut STRING
		- dateExpiration STRING
		- dateReelle DATETIME
		- clientEmail STRING
		- clientNom STRING
		- alertSeuil NUMBER
		- alertEmail BOOLEAN
		- alertActive BOOLEAN
- [ ] LMA_LicenseStatsShape
	- *Field Definition*
		- total NUMBER
		- ok NUMBER
		- alerte NUMBER
		- expiree NUMBER
- [ ] LMA_LicenseStatsShape2
	- *Field Definition*
		- label STRING
		- value NUMBER
- [ ] LMA_NextLicense
	- *Field Definition*
		- firstLicense STRING
		- secondLicense STRING
		- thirdLicense STRING
- [ ] LMA_ResultShape
	- *Field Definition*
		- process BOOLEAN
		- message STRING
		- data STRING

_Stream_
- [ ] LMA_AlertStream
	- *General Information*
		- Data Shape:LMA_AlertLogDataShape

_Data Table_
- [ ] LMA_LicenseDataTable
	- *General Information*
		- Data Shape:LMA_LicenseDataShape

_Scheduler_
- [ ] LMA_LicenseScheduler
	- *General Information*
		- Run As User:LMA_user
		- Schedule: 0 0 12 1/1 *

_Mashup_
- [ ] LMA_Dashboard_MU
	- *Widget Explorer*
		- section : indicateurs clés
			- gauge-total
			- VD_Total
			- gauge-ok
			- VD_ok
			- gauge-alerte
			- VD_Alerte
			- gauge-expiree
			- VD_Expiree
		- section : "camembert"
			- piechart-stats
			- stats-titre
		- section : frise chronologique
			- label-nextexpiration-1
			- label-nextexpiration-2
			- label-nextexpiration-3
			- label-titre-next-expiration
		- section : tableau de bord des licences
			- dropdown-client
			- dropdown-statut
			- datepicker-start
			- datepicker-end
			- button-refresh
			- button-filtre-apply
			- grid-licenses
		- section : bottom
			- button-actualiser
			- button-export-csv
			- data-export-csv
	- *Data Services*
		- GetLicenseStats
		- GetAllStatuts
		- GetAllClients
		- GetLicenseByFilter
		- GetLicenseStats2
		- GetNextLicense
		- ExportLicensesCSV
		- ExtractLicenseIDFromRow
		- CheckAllLicenses
- [ ] LMA_Detail_MU
	- *Widget Explorer*
		- section : intitulé
			- label-mashup-title
			- label-licenseID
		- section : license settings
			- label-title-section-datas
			- label-ask-licenseID
			- textfield-res-licenseID
			- label-ask-clientNom
			- textfield-res-clientNom
			- label-ask-dateExpiration
			- datepicker-res-dateExpiration
			- label-ask-licenseStatut
			- textfield-res-licenseStatut
			- button-applySettings
			- checkbox-verify
		- section : alert settings
			- label-titre-alertUpdate
			- label-ask-alertActive
			- togglebutton-alertActive
			- label-ask-alertSeuil
			- numericentry-alertSeuil
			- label-ask-alertEmail
			- checkbox-alerteEmail
			- label-ask-clientEMail
			- textfield-clientEmail
			- button-alert-update
			- checkbox-result
		- section : alert grid
			- grid-alertes
		- section : bottom
			- button-modifier
			- button-renvoie-alert
			- button-suppr
			- button-checksuppr
			- checkbox-checksuppr
	- *Data Services*
		- GetLicenseInfo
		- UpdateAlertSettings
		- UpdateLicenseSettings
		- GetAlertByLicense
		- TriggerAlert
		- DeleteLicense
		- returnFalse
		- returnTrue
- [ ] LMA_Import_MU
	- *Widget Explorer*
		- section : import manuel
			- label-ask-licenseID
			- textfield-ask-licenseID
			- label-ask-dateExpiration
			- datepicker-ask-dateExpiration
			- label-ask-clientNom
			- textfield-ask-clientNom
			- button-import
			- checkbox-verification
		- section : import csv
			- img-logo-upload
			- label-title-upload
			- fileupload
		- section : alert settings
			- label-title-alert-settings
			- label-ask-alertActive
			- togglebutton-ask-alertActive
			- label-ask-alertSeuil
			- numericentry-ask-alertSeuil
			- label-ask-alertEmail
			- checkbox-ask-alertEMail
			- label-ask-clientNom
			- textfield-ask-clientNom
			- button-validation
			- checkbox-verification
	- *Data Services*
		- AddNewLicense
		- CheckAllLicenses
		- UpdateAlertSettings
		- ProcessUploadedCSV

*Master*
- [ ] LMA_MainMaster_MU
	- *Widget Explorer*
		- menu
		- page-mashup

_Menu_
- [ ] LMA_MainMenu
	- *Menu Definition*
		- Mashup:LMA_Dashboard_MU
		- Mashup:LMA_Import_MU

_User_
- [ ] LMA_user


# 4 - Les Services


_ThingTemplates_
- [ ] LMA_LicenseTemplate
	- *Services*
		- CheckStatus(licenseID STRING) → result INFOTABLE(LMA_ResultShape)
			- va vérifier le que le statut de la license correspond bien aux dates d'expiration et seuil d'Alerte, 
			- va renvoyer une infotable informative avec les changementes et les données importantes 
		- GetDaysRemaining(licenseID STRING) → result NUMBER
			- va renvoyer le nombre de jours restants avant l'expiration de la license
		- GetExpiringLicenses() → result INFOTABLE(LMA_ResultShape)
			- va renvoyer les prochaines tables à expirer
		- GetLicenseInfo(licenseID STRING) → result INFOTABLE(LMA_ResultShape)
			- va renvoyer toutes les données liées à licenseID
		- IsExpired(licenseID STRING) → result BOOLEAN
			- va renvoyer la vérification comme quoi la licence n'est pas entrain d'expirer

_ThingShapes_
- [ ] LMA_AlertableShape
	- *Services*
		- addValues(licenseID STRING) 
			- → role : service de test pour ajouter des enregistrements dans le stream
			- → result STRING
		- GetAlertByLicense(licenseID STRING) 
			- → role : va renvoyer les alertes liées à licenseID
			- → result INFOTABLE(LMA_AlertLogDataShape)
		- SendAlertEmail(licenseID STRING, subject STRING, body STRING) 
			- → role : appelle AlertManager.SendEmail()
			- → result STRING
		- TriggerAlert(licenseID STRING) 
			- → role : enregistre dans AlertStream
			- → result STRING

_Things_
- [ ] LMA_LicenseManager
	- *Services*
		- AddNewLicense(licenseID STRING, dateReelle DATETIME, clientNom STRING, clientEmail STRING, alertSeuil NUMBER, alertEmail BOOLEAN, alertActive BOOLEAN) 
			- → role : ajouter une nouvelle license, nouvel enregsitrement dans le datatable
			- → result INFOTABLE()
		- ApplyDataRangeFilter(startDate DATETIME, endDate DATETIME, sourceTable INFOTABLE()) 
			- → role : appliquer le filtre Date
			- → result INFOTABLE()
		- CheckAllLicenses() 
			- → role : va revoir minutieusement chaque licence et ses valeurs
			- → result STRING
		- DebugLicenseWorkflow() 
			- → role : dev-tool, à supprimer, service servant à rechercher un bug majeur
			- → result INFOTABLE()
		- DeleteLicense(licenseID STRING, securityCheck BOOLEAN) 
			- → role : supprimer la licence sélectionnée avec licenseID
			- → result INFOTABLE()
		- ExportLicenseCSV() 
			- → role : exporter la datatable sous forme de fichier CSV
			- → result STRING
		- ExtractLicenseIDFromRow(row INFOTABLE()) 
			- → role : service utile dans le mashup, servant à récupérer uniquement licenseID
			- → result STRING
		- GetAllClients() 
			- → role : service servant à mettre en place une liste de tous les clients enregistrés
			- → result INFOTABLE()
		- GetAllLicenses(filtreClient STRING, filtreStatut STRING, filtreDate STRING) 
			- → role : service servant à renvoyer l'entiéreté de la datatable
			- → result INFOTABLE()
		- GetAllStatuts() 
			- → role : renvoyer une table contenant les 3 statuts "OK", "Alerte", "Expiree"
			- → result INFOTABLE()
		- GetLicenseByFilter(filtreClient STRING, filtreStatut STRING, dateDepart DATETIME, dateFin DATETIME) 
			- → role : sert à renvoyer la table triée avec les 3 filtres (par client, par statut et par date)
			- → result INFOTABLE()
		- GetLicenseDetailsByID(licenseID STRING) 
			- → role : sert à renvoyer toutes les DATAS de la licence sélectionnée
			- → result INFOTABLE()
		- GetLicenseStats() 
			- → role : renvoie les statistiques sous forme de tableau à une entrée
			- → result INFOTABLE()
		- GetLicenseStats2() 
			- → role : renvoie les statistiques sous forme de tableau à double entrée
			- → result INFOTABLE()
		- GetNextLicense() 
			- → role : va renvoyer les 3 prochaines licences qui expireront
			- → result INFOTABLE()
		- ProcessUploadedCSV(filePath STRING) 
			- → role : va parser et gérer le contenu du fichier CSV passé en argument, afin de faire appel à AddNewLicense(...)
			- → result INFOTABLE()
		- returnFalse() 
			- → role : va returner false, utilité : visibilité des widgets
			- → result BOOLEAN
		- returnTrue() 
			- → role : va returner true, utilité : visibilité des widgets
			- → result BOOLEAN
		- UpdateAlertSettings(licenseID STRING, alertActive BOOLEAN, alertSeuil NUMBER, alertEmail BOOLEAN, clientEmail STRING) 
			- → role : va mettre à jour les INPUT remplis
			- → result INFOTABLE()
		- UpdateLicenseSettings(licenseID STRING, clientNom STRING, dateReelle DATETIME) 
			- → role : va mettre à jour les INPUT remplis
			- → result INFOTABLE()


ThingTemplates:**LMA_LicenseTemplate**

> Modèle de base pour toutes les licences, définit les services essentiels liés au statut et au calcul de dates.

| Service             | Input            | Output                     | Logique / Fonction                                                                                                                                                                        |
| ------------------- | ---------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CheckStatus         | licenseID STRING | INFOTABLE(LMA_ResultShape) | Vérifie l’état actuel de la licence (OK, Alerte, Expirée) selon la date d’expiration et le seuil d’alerte. Renvoyer un infotable contenant les infos utiles et les changements de statut. |
| GetDaysRemaining    | licenseID STRING | NUMBER                     | Calcule le nombre de jours restants avant expiration. Utile pour afficher la durée restante ou déclencher alertes.                                                                        |
| GetExpiringLicenses | -                | INFOTABLE(LMA_ResultShape) | Récupère toutes les licences dont la date d’expiration approche (par exemple <= seuil Alerte).                                                                                            |
| GetLicenseInfo      | licenseID STRING | INFOTABLE(LMA_ResultShape) | Récupère toutes les informations d’une licence spécifique.                                                                                                                                |
| IsExpired           | licenseID STRING | BOOLEAN                    | Vérifie si la licence est déjà expirée (true/false).                                                                                                                                      |

> ⚡ Remarque : Tous ces services manipulent uniquement les données de la licence et calculent des états/infos.

---

ThingShapes:**LMA_AlertableShape**

> Shape pour gérer les alertes associées aux licences. Permet d’enregistrer des alertes, les récupérer et envoyer des mails.

|Service|Input|Output|Logique / Fonction|
|---|---|---|---|
|addValues|licenseID STRING|STRING|Service test pour ajouter une entrée dans le stream d’alerte (simule des alertes).|
|GetAlertByLicense|licenseID STRING|INFOTABLE(LMA_AlertLogDataShape)|Récupère toutes les alertes liées à une licence.|
|SendAlertEmail|licenseID STRING, subject STRING, body STRING|STRING|Envoie un email via le MailServer (appel à AlertManager.SendEmail).|
|TriggerAlert|licenseID STRING|STRING|Crée une entrée dans le **AlertStream**, pour signaler qu’une alerte a été déclenchée.|

> ⚡ Remarque : LMA_AlertableShape est incluse dans tout Thing qui peut générer des alertes (ex: LMA_LicenseManager ou des licences individuelles).

---

Thing:**LMA_LicenseManager**

> Thing principal qui gère toutes les licences, les datatables, les filtres, et les statistiques.

|Service|Input|Output|Logique / Fonction|
|---|---|---|---|
|AddNewLicense|licenseID, dateReelle, clientNom, clientEmail, alertSeuil, alertEmail, alertActive|INFOTABLE|Ajoute un nouvel enregistrement dans la datatable des licences.|
|ApplyDataRangeFilter|startDate, endDate, sourceTable INFOTABLE|INFOTABLE|Filtre les licences selon une plage de dates.|
|CheckAllLicenses|-|STRING|Passe en revue toutes les licences et vérifie leur statut. Peut déclencher des alertes.|
|DebugLicenseWorkflow|-|INFOTABLE|Service temporaire pour tests/débogage.|
|DeleteLicense|licenseID, securityCheck BOOLEAN|INFOTABLE|Supprime la licence sélectionnée après vérification de sécurité.|
|ExportLicenseCSV|-|STRING|Exporte la datatable sous forme CSV.|
|ExtractLicenseIDFromRow|row INFOTABLE|STRING|Service utilitaire pour extraire le licenseID d’une ligne d’infotable.|
|GetAllClients|-|INFOTABLE|Liste tous les clients enregistrés dans le système.|
|GetAllLicenses|filtreClient, filtreStatut, filtreDate|INFOTABLE|Retourne toutes les licences filtrées selon les critères.|
|GetAllStatuts|-|INFOTABLE|Renvoie les statuts possibles : OK, Alerte, Expirée.|
|GetLicenseByFilter|filtreClient, filtreStatut, dateDepart, dateFin|INFOTABLE|Retourne la table triée selon filtres multiples.|
|GetLicenseDetailsByID|licenseID|INFOTABLE|Récupère toutes les données d’une licence spécifique.|
|GetLicenseStats|-|INFOTABLE|Statistiques simples (ex: nombre de licences par statut).|
|GetLicenseStats2|-|INFOTABLE|Statistiques avancées, tableau à double entrée.|
|GetNextLicense|-|INFOTABLE|Retourne les 3 prochaines licences à expirer.|
|ProcessUploadedCSV|filePath STRING|INFOTABLE|Lit un CSV, extrait les données et appelle AddNewLicense pour chaque ligne.|
|returnFalse / returnTrue|-|BOOLEAN|Utilitaires pour visibilité ou binding dans Mashups.|
|UpdateAlertSettings|licenseID, alertActive, alertSeuil, alertEmail, clientEmail|INFOTABLE|Met à jour les paramètres d’alerte pour une licence.|
|UpdateLicenseSettings|licenseID, clientNom, dateReelle|INFOTABLE|Met à jour les données principales d’une licence.|

---

# 5 - Documentation Utilisateur


Dashboard Mashup
Le mashup LMA_Dashboard_MU se décline en 5 sections :
1. Les indicateurs clés seront le nombre de licences au total, le nombre de licences opérationnelles (OK), le nombre de licences en état d'alerte, le nombre de licences ayant expirées
2. Le graphique en pourcentage sera un camembert qui réalisera une répartition des statuts
3. La frise chrono des prochaines licences sert à exposer les 3 prochaines licences qui se rapprochent de la date d'expiration
4. Le tableau de bord est la pièce maitresse de l'application, c'est le tableau qui va répertorier les licences installées, on y retrouvera un tableau contenant les colonnes suivantes : ID de Licence / Date d'Expiration / alertSeuil / Statut de la Licence / Nom Client / Alerte Activée, sur la partir supérieur du tableau nous pouvons retrouver les boutons qui servent à mettre en place des filtres, selectionner par client de la licence, selectionner par statut de licence, selectionner un creneau de dates, puis appliquer les filtres choisi
5. boutons bottom : bouton actualiser qui actualise la page, et bouton Export CSV qui téléchargera sur votre appareil un fichier .csv ayant comme nom la date d'aujourd'hui


Import Mashup
Le mashup LMA_Import_MU se décline en 3 sections
1. Importation manuelle, afin d'inserer une nouvelle licence dans le logiciel il ne nous faut que 3 informations licenseID pour la désigner correctement, date d'expiration afin de pouvoir calculer son statut, le nom du client pour aider à la différenciation, une fois les 3 champs remplis correctement, nous appuyons sur le bouton "import" et le service àdéqua est appelé pour renvoyer le résultat de vérification pour savoir si tout c'est bien passé
2. Importation fichier CSV, utilisation d'un widget nommé data export qui affiche un champ pour le "file repository", un champ pour "Path on Repository", le bouton "choose file" et enfin le bouton "Upload"
3. Paramètres d'alerte au moment de création de la table, les paramètres des alertes sont modificable


Detail Mashup
Pour y accéder il faut être dans le mashup principal, le Dashboard, puis cliquer sur la ligne (licence) à laquelle nous souhaitons avoir accès plus en détails
Le mashup LMA_Detail_MU se décline en 5 sections
- le titre de la licence pour être sûr d'avoir bien accédé à la licence qui m'interesse
- paramètres de la licence partie qui est visible et près-rempli avec les infos de la licence, mais modifiable uniquement à condition de cliquer le bouton "modifier" dans les boutons bottoms, une fois ce dernier appuyé, il sera possible pour l'utilisateur de modifier le nom du client et la date de validité, on ne touche pas à la licenseID ni au statut de  la licence puisqu'il est calculé automatiquement
- paramètres des alertes près-rempli par les données concernant les alertes
- tableau de bord des alertes, qui va afficher les colonne suivantes : date de l'alerte / définition / Statut Actuel, rattaché au stream
- Boutons bottom : les boutons Modifier / Renvoyer l'alerte / supprimer la licence, le bouton modifier va permettre de débloquer les paramètres de la licence, le bouton Renvoyer Alerte qui donc renverra  une alerte dans le stream, le bouton Supprimer la Licence qui va faire apparaitre un nouveau bon supprimer et une vérification checkbox (si ce n'est pas coché, le service ne s'execute pas)


Navigation
La navigation s'effectue grâce à LMA_MainMaster_MU et LMA_MainMenu