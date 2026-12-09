




- [x] DCU : diagramme de cas d'utilisation
- [x] Diagramme d'activité : agencer tes 
- [x] Diagramme de séquence
- [x] Schéma de BDD
- [x] Visuels des écrans



Diagramme d'activité
- tu ouvres l'app
	- tu veux exporter les licences
		- tu exportes
	- tu veux importer une licence
		- importation manuelle
		- importation CSV
	- tu veux voir plus d'informations
		- Général : pop-up stats
		- Détail : licence



Activitée : enregistrement d'une nouvelle licence :


Description du Diagramme d'activité :

décris moi les blocs que je dois mettre pour réaliser mon diagramme d'activité, où l'activité en question sera l'enregistrement d'une nouvelle licence, quand on démarre l'application, nous arrivons sur l'écran tableau de bord, puis nous appuyons sur le bouton Ajouter une licence, qui nous renvoie sur l'écran import, à partir de là deux choix s'offrent à nous :
- soit on remplie des champs manuellement afin de créer un nouvel enregistrement de licence, 
	- il faut remplir le champ id_licence, il faut qu'il soit unique (donc il faut vérifier qu'il n'existe pas déjà dans la table LICENCE), 
	- ensuite, l'utilisateur doit remplir une date d'expiration (à valider avec la date actuelle, il faut que la date d'expiration soit dans le futur), 
	- le nom du client, si le nom du client n'est pas encore connu du système (si on ne peut pas le trouver dans la table CLIENT) alors on cré un nouvel enregistrement dans cette table attribuant un nouvel id à pour ce nouveau client, 
	- et pour finir : le mail pour pouvoir envoyer la notification (il faut que le champ contienne @ pour pouvoir être validé), à partir de ces informations on va remplir les colonnes suivantes : 
		- jours restants (à partir de Date d'expiration), 
		- statut : OK / Alerte / Expirée (à partir de Date d'expiration, seuil d'alerte par défaut à 30j), 
		- date Création (rentrer la date actuelle)

- soit on décide de faire un import CSV, mais attention le contenu du fichier devra suivre la convention établie pour le projet (avoir le même format avec les mêmes enregistrements, les mêmes noms de colonnes) sinon le fichier n'est pas traité, si jamais il est bien traité on vérifie les informations en faisant les calculs sur les colonnes suivantes : 
		- jours restants (à partir de Date d'expiration), 
		- statut : OK / Alerte / Expirée (à partir de Date d'expiration, seuil d'alerte par défaut à 30j), 
		- date Création (rentrer la date actuelle)




Remplissage érroné 
(licence pré-existante)

Format csv
non conforme


Etat de transition

C'est quoi les profils ?
Associer des droits

Imaginons qu'un nouveau alternant arrive, il n'aura pas besoin de tous 

Données externes, il va falloir réfléchir à une bdd externe
bdd postgree classique
juste des appels sql classique

Thing-bdd -> template : Database

services :
- run services
- run command







Nom
Nature
inspiration
Origine
Anecdote
