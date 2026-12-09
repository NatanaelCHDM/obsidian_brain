


## Idée 2
Projects
- LMA2_project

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



Montée en version :
- de notre côté ou ensemble ? on le fera quand ? quand on commencera le dév ?
- pour ma souris Dell
- pardon, est-ce que tu avais des questions ?



jsonb pour postgree, il le traite mieux

organiser façon MVC



Modèle :
- bdd
- mail
- api
- micro-service

Controller
- dashboard
- estion des alertes

Vue 
- Mashup


Controller
- LMA_LicenseDataTable
- LMA_ClientDataTable
- LMA_AlertStream

Modèle
- LMA_LicenseManager
- LMA_AlertManager
- LMA_TT_LicenseTemplate

Vue
- LMA_Dashboard
- LMA_Import
- LMA_Detail
- LMA_MashupMaster
- LMA_MainMenu
- LMA_StyleDef
- LMA_Media




Nom du projet : LMA_

Thing ou mashup pas besoin
TT
TS
Mashup
MasterMashup : MM
PopUp : Popup
Config

Différentes tuiles
mashups containers
Timeline

Il va nous mettre en place le Thingworx



deux trucs en parallèles
- faire le point avec Bastien

écrire les spécifications fonctionnelles, que l'on suivra ensuite, qu'est-ce qui a faire

quand tout sera terminé on fera un planning poker ensemble, pour donner un point de complexité et pouvoir dire à Christopher ce sera terminé en tant



LMA_TS_Produit
- `ProduitExiste(nomProduit)`
- `GetProduitsActifs`
- `GetLicencesByProduit`
LMA_TS_Licence
- `LicenceExiste(idLicence)`
- `CalculerJoursRestants(dateExpiration)`
- `DeterminerStatut(dateExpiration, seuilAlerte)`
- `InitialiserLicence (calcule jours restants, détermine statut, renseigne date création)`
- `GetLicencesFiltrees(client, statut, date)`
- `GetLicencesAlerte`
- `GetLicencesExpirees`
LMA_TS_Client
- `ClientExiste(nomClient)`
- `GetClientByNom`
- `CreerClientSiInexistant(nomClient)`
- `GetLicencesByClient`
LMA_TS_AttributionLicence
- `AttribuerLicenceClient`
- `VerifierAttributionExistante`
- `HistoriserAttribution`
LMA_TS_Notification

Les tables
- Licence
- Client
- AttributionLicence
- Notification
- (table de lien:Produit)





Thing:LMA_Controller
- [ ] ThingShape:LMA_TS_Licence
	- [ ] GetLicences ()
	- [ ] GetFilter ()
	- [ ] AddLicence ()
	- [ ] DeleteLicence ()
	- [ ] UpdateLicence ()
	- [ ] GetLicenceByID ()
- [ ] ThingShape:LMA_TS_Client
	- [ ] GetClients ()
	- [ ] GetClientByName ()
	- [ ] GetClientByID ()
	- [ ] GetClientAttribution ()
	- [ ] AddClient ()
	- [ ] UpdateClient ()
	- [ ] DaleteClient ()
- [ ] ThingShape:LMA_TS_Notification
	- [ ] GetHistory ()
	- [ ] GetTypeNotification ()
- [ ] ThingShape:LMA_TS_Produit
	- [ ] GetNoun ()
	- [ ] GetVersion ()
- [ ] ThingShape:LMA_TS_Attribution
	- [ ] GetInformationAttributs ()

Thing:LMA_Model
- DataShape:LMA_DT_Licence
- DataShape:LMA_DT_Client
- DataShape:LMA_DT_Notification
- DataShape:LMA_DT_Produit
- DataShape:LMA_DT_Attribution
- DataTable:LMA_DT_Licence
- DataTable:LMA_DT_Notification

Thing:LMA_View
- Mashup:LMA_Dashboard_MU
- Mashup:LMA_Details_MU
- Mashup:LMA_Import_MU
- MasterMashup:LMA_MainMaster
- Mashup:LMA_Popup


Il a fini de créer l'environnement de dev
mais il nous reste des trucs à cadrer

Il nous avait expliqué qu'il allait faire le squelette, comme on n'aurai qu'à intégrer la partie LicenceManager

Il a valider le Kickoff

DATA - TECH - INT - Licence Manager

Quelles remarques par rapport à la base de données :
- historique d'alerte : faire un pop-up des backlog
- chaque mois un mail de synthèse : à l'heure où tu reçois le mail tu as ... synthèse des stats, recap des expirations, système de groupes, 
- Tables : Licence / Produit / Client / Notification / AttributionLicence / Groupe / Utilisateur





Revoir le wireframe
Revoir la bdd
Revoir les services

Ajouter combien d'utilisateurs

User Dev
User
Group
Comment créer/modifier un group
//  //  mail





















Prends ces spécifications techniques et transforme-les pour faire une suite d'User Stories (Epic, Features, User Story)


mettre la croix pour les pop-up

fonctionnalitées système

Nav

User Stories format



dans license

Epic / Features / user stories


utilisateur classique
accès aux fonct ais pas aux licences
user reader



Dossier de validation

DVA





valider

un système design
un fichier qui regroupe tous les composants



spond
Imsporterthanyou
372995




l'alerte peut-elle être désactivé ou non ?



stand-up 22/01



- Revoir les titres et l'ordre des users stories sur Azure Devops
- Diagramme de séquence
- Dashboard sur Azure Devops

Cette après-midi on se fait un point sur la compléxité


retirer le nom mettre en order

diagramme de séquence
- il nous manque de la précision


- connexion
- paramètrage
- analyse + formatage
- generation



1. Saisie manuelle et Import CSV
2. mail alerte
3. paramétrage



Outil, pas l'IA
incohérence, des choses qui ont été oubliée

Le format des EPIC
le en tant que
il faut que ce soit une seule phrase
"afin de" pas utile, c'est trop long

gestion système des alerte
En tant que Système, le 31 j'exécute

un epic ou feature qui regroupe toute la navigation
un epic de navigation
un epic pour la bdd (mettre à jour, pour les tests...)
un epic pour le système

Mettre en archive les licences

Paramètres supplémentaires




