
![[LMA-diag-sequence.png]]




![[LMA-diag-sequence-fonct.png]]

Thingworx client
Thingworx App

MVC
1 - 1.1 - 1.2
2e schéma
Présentation

# Légende
## Import des licences
Créer / enrichir la base de données des licences valides.

- (1) **Import CSV / saisie manuelle** : L’administrateur choisit d’importer un fichier CSV (avec plusieurs licences) ou de saisir une licence à la main dans le Mashup “Import”.
	
- (2) **Validation du format et unicité ID** : L’interface appelle un service ThingWorx (`ValidateLicenses()`). Ce service vérifie que chaque ID Licence est unique et que les dates sont valides.
	
- (3) **Vérification et insertion en base** : Si tout est correct, ThingWorx insère les licences dans la **DataTable_Licences** via un service (`InsertLicenseData()`).
	
- (4) **Confirmation stockage** : La base renvoie un message de succès ou une erreur (doublon, format invalide).
	
- (5) **Message de retour utilisateur** : L’interface UI affiche un message (“Import réussi”, ou “Erreur sur ligne 4 : date invalide”).

---
## Consultation / Tableau de bord
Permettre à l’utilisateur de **visualiser et filtrer** les licences dans une vue synthétique.

- (6) **Requête d’affichage du tableau** : Le client ou l’administrateur ouvre le tableau de bord → la UI appelle le service `GetAllLicenses()`.
	
- (7) **Lecture en base** : ThingWorx interroge la **DataTable_Licences** pour récupérer toutes les licences stockées.
	
- (8) **Retour des données filtrées** : La base renvoie les données : ID, client, date de fin, statut calculé, jours restants.
	
- (9) **Affichage et filtres dans le tableau** : L’interface UI affiche les licences sous forme de DataGrid, avec filtres actifs (client, statut, date).


---

## Vérification automatique & alertes
**Automatiser les alertes** et maintenir les données à jour sans action humaine.

- (10) **Timer journalier déclenché** : Un **Timer ThingWorx** s’exécute chaque jour (service planifié `CheckLicensesDaily()`).
	
- (11) **Vérification des dates d’expiration** : Le service parcourt toutes les licences → calcule `joursRestants = dateFin - dateActuelle`.
	
- (12) **Détection seuil / création alerte** : Si `joursRestants ≤ seuilAlerte`, une **alerte** est créée dans la DataTable_Alertes.
	
- (13) **Enregistrement de l’alerte** : ThingWorx enregistre l’alerte : ID licence, date, type (Email), statut (“à envoyer”).
	
- (14) **Envoi de l’email** : ThingWorx appelle le service `SendEmailAlert()` → connexion au serveur SMTP.
	
- (15) **Réception par le client** : Le client reçoit un mail d’alerte (“Votre licence X expire dans 5 jours”).
	
- (16) **Confirmation d’envoi** : SMTP confirme à ThingWorx que le mail a été transmis (statut mis à jour = “envoyé”).
	
- (17) **Mise à jour du widget visuel** : L’UI met à jour les compteurs (ex. “3 licences en alerte”, “1 expirée”).

---

## Export CSV / Reporting
Offrir au client ou à l’administrateur **un rapport exportable** pour archivage ou suivi externe.

- (18) **Demande d’export CSV** : L’administrateur clique sur “Exporter” dans le tableau de bord.
	
- (19) **Lecture des licences à exporter** : ThingWorx exécute un service `ExportLicensesToCSV()` pour récupérer les données souhaitées.
	
- (20) **Génération du fichier CSV** : Le service génère le fichier (colonnes : ID, Client, Date fin, Statut).
	
- (21) **Téléchargement côté utilisateur** : Le fichier CSV est renvoyé à l’interface et téléchargé automatiquement.

---

## Résumé logique par couche (MVC)

| Couche                         | Exemples d’étapes concernées    | Rôle                                                        |
| ------------------------------ | ------------------------------- | ----------------------------------------------------------- |
| **Vue (Interface UI)**         | 1, 5, 6, 9, 17, 18, 21          | Interaction avec l’utilisateur, affichage, boutons, filtres |
| **Contrôleur (ThingWorx App)** | 2, 3, 7, 10, 11, 12, 14, 19, 20 | Logique métier : vérifications, calculs, timers, services   |
| **Modèle (Base de données)**   | 3, 4, 7, 8, 13, 19              | Stockage des entités : Licence, Client, Alerte              |
| **Service externe (SMTP)**     | 14, 15, 16                      | Gestion de l’envoi d’emails hors ThingWorx                  |
