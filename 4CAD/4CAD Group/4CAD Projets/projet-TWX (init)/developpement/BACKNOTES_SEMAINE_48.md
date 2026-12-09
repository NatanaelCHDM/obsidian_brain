

Missions à réaliser au retour :

1. [x] LMA_LicenseDataTable > Services > GetDataTableEntries
	- Relire les enregistrements
	
2. [x] LMA_Dashboard_MU > Design > View Mashup
	- Vérifier Tableau Principal
	
3. LMA_LicenseManager > Services
	- [x] ResetLicenseTable - _NE FONCTIONNE PLUS_
		je n'arrive pas à supprimer les enregistrements : Holly, Nice, Greatest
	- [ ] ImportCSVFile - _A METTRE EN PLACE_
4. Attaquer LMA_Detail_MU



# REVIEW de la production

- Things
	- LMA_LicenseManager
		- Services
			- [x] AddNewLicense
			- [ ] addTestLicense - _TEST_
			- [x] ApplyDateRangeFilter
			- [x] CheckAllLicenses
			- [x] ExportLicenseCSV
			- [x] GetAllClients
			- [ ] GetAllLicenses - _TEST_
			- [x] GetAllStatuts
			- [ ] GetLicenseByFilter - _A RENOMMER_
			- [x] GetLicenseStats
			- [ ] GetLicenseStats2 - _A RENOMMER_
			- [x] GetNextLicense
			- [ ] ResetLicenseTable - _TEST_
			- [ ] UpdateAlertSettings

- Thing Templates
	- LMA_LicenseTemplate
		- Services
			- [x] CheckStatus
			- [ ] GetDaysRemaining
			- [ ] GetExpiringLicenses - _TEST_
			- [ ] GetLicenseInfo - _TEST_
			- [x] IsExpired
		- Properties
			- clientEmail
			- clientNom
			- dateExpiration
			- dateReelle
			- licenseID
			- licenseStatut

- Thing Shapes
	- LMA_AlertableShape
		- Services
			- [ ] addValues - _TEST_
			- [x] GetAlertByLicense
			- [ ] SendAlertEmail - _EN ATTENTE_
			- [x] TriggerAlert
		- Properties
			- alertActive
			- alertEmail
			- alertSeuil

- Data Shapes
	- [ ] LMA_AlertLogDataShape - _UTILITE A VERIFIER_
		- timestamp
		- licenseID
		- alertType
		- message
	- [ ] LMA_CheckStatusResult - _UTILITE A VERIFIER_
		- licenseID
		- message
		- statutFinal
		- checkStatut
		- statutPrecedent
		- dateReelle
		- dateExpiration
		- joursRestants
	- [ ] LMA_LicenseDashboard - _UTILITE A VERIFIER_
		- ID_de_Licence
		- Date_d_Expiration
		- Jours_Restants
		- Statut_de_la_Licence
		- Nom_du_Client
	- [ ] LMA_LicenseDataShape - _UTILITE A VERIFIER_
		- licenseID
		- licenseStatut
		- dateExpiration
		- dateReelle
		- clientEmail
		- clientNom
		- alertSeuil
		- alertEmail
		- alertActive
	- [ ] LMA_LicenseStatsShape - _UTILITE A VERIFIER_
		- total
		- ok
		- alerte
		- expiree
	- [ ] LMA_LicenseStatsShape2 - _UTILITE A VERIFIER_
		- label
		- value
	- [x] LMA_ResultShape
		- process
		- message
		- data

- Mashups
	- [x] LMA_Dashboard_MU
		- [x] Indicateurs Clés
		- [x] Tableau Principal
		- [x] Visualisation
		- [x] Téléchargement CSV
	- [ ] LMA_Import_MU
		- [ ] Import CSV
		- [x] Import Manuel
		- [x] Paramétrage Alerte
	- [ ] LMA_Detail_MU
		- [ ] Appel License
		- [ ] Paramétrage Alerte
		- [ ] Tableau des Alertes
		- [ ] Détail sur la License

- Schedulers
	- [x] LMA_LicenseScheduler

- DataTables
	- [x] LMA_LicenseDataTable

- Streams
	- [x] LMA_AlertStream