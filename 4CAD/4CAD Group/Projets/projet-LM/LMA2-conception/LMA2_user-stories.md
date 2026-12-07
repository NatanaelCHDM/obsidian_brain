





# Consultation et pilotage des licences
## Accès au Dashboard (UI)
### En tant qu’utilisateur, je veux accéder à l'interface Dashboard  
Visualiser l’état global des licences dès l’ouverture de l’application.
## Affichage des données du tableau de bord (Système)
### En tant qu’utilisateur, je veux voir la liste des licences avec leurs informations principales
Consulter rapidement l’état de chaque licence. (UI, même si les données viennent du système)
### En tant qu’utilisateur, je veux visualiser des indicateurs statistiques
(total, actives, alertes, expirées) Suivre rapidement la santé du parc de licences. (UI)
### En tant que système, je veux calculer les indicateurs statistiques
Fournir des données cohérentes et à jour au Dashboard.
## Recherche et filtrage des licences (UI)
### En tant qu’utilisateur, je veux rechercher une licence par `id_licence`
Retrouver rapidement une licence précise.
### En tant qu’utilisateur, je veux filtrer les licences par nom de client  
Consulter les licences associées à un client donné.
### En tant qu’utilisateur, je veux filtrer les licences par statut  
(OK / Alerte / Expirée) Identifier rapidement les licences à risque ou expirées.
### En tant qu’utilisateur, je veux filtrer les licences par date d’expiration
Anticiper les échéances à venir.
### En tant qu’utilisateur, je veux réinitialiser tous les filtres
Revenir à une vue globale du parc de licences.
## Pop-ups d’analyse (Système)
### En tant qu’utilisateur, je veux afficher une pop-up de statistiques  
(graphes + timeline) Analyser la répartition et l’évolution des licences.
### En tant que système, je veux fournir les données statistiques nécessaires
Alimenter les graphiques et la timeline.
### En tant qu’utilisateur, je veux afficher une pop-up listant les alertes
Suivre les notifications liées aux licences.
### En tant qu’utilisateur, je veux fermer les pop-ups via un bouton “X” 
Revenir facilement au tableau de bord.
## Export (Système)
### En tant qu’utilisateur, je veux exporter la liste des licences au format CSV
Exploiter les données en dehors de l’application.
# Gestion détaillée d’une licence
## Consultation d’une licence (UI)

### En tant qu’utilisateur, je veux consulter toutes les informations d’une licence
Comprendre son état et ses paramètres.
### En tant qu’utilisateur, je veux consulter les paramètres d’alerte associés
Comprendre comment et quand les alertes sont déclenchées.
## Modification et suppression (Système)
### En tant qu’utilisateur, je veux modifier les informations d’une licence
(client, date d’expiration, email) Maintenir des données à jour.
### En tant que système, je veux vérifier la cohérence des données après modification
Garantir l’intégrité des informations liées à la licence.
### En tant qu’utilisateur, je veux supprimer une licence  
Retirer une licence devenue obsolète.
## Paramètres d’alerte (Système) <- ça c'est à vérifier
### En tant qu’utilisateur, je veux modifier les paramètres d’alerte
(activation, seuil) Adapter les notifications à mes besoins.
### En tant que système, je veux appliquer les règles d’alerte selon les paramètres
Déclencher les alertes au bon moment.
## Paramètres complémentaires (UI)
### En tant qu’utilisateur, je veux afficher une pop-up des paramètres supplémentaires
(type d’entité, produit, version) Consulter les informations avancées de la licence.
### En tant qu’utilisateur, je veux modifier les paramètres supplémentaires
Compléter ou corriger les informations associées.
# Ajout et import de licences
## Ajout manuel d’une licence (System)
### En tant qu’utilisateur, je veux saisir manuellement les informations d’une licence  
Créer rapidement une nouvelle licence.
### En tant que système, je veux créer automatiquement les champs calculés  
(ID licence, dates, seuil par défaut, statut, IDs client) Garantir une création cohérente et normalisée.
## Paramètres complémentaires à la création (UI)
### En tant qu’utilisateur, je veux renseigner des paramètres supplémentaires
(type d’entité, produit, version) Compléter les informations métier dès la création.
# Automatisation et notifications
## Récap mensuel des licences (Système)
### En tant que système, je veux envoyer chaque 1er du mois un email récapitulatif 
(licences OK / en alerte / expirées) Informer l’utilisateur de l’état global de son parc de licences.
# Navigation dans l’application
## Navigation entre écrans (UI)
### En tant qu’utilisateur, je veux accéder à l’écran Détail depuis le Dashboard
Afin de consulter une licence spécifique.
### En tant qu’utilisateur, je veux revenir au Dashboard depuis l’écran Détail
Afin de poursuivre ma navigation.
### En tant qu’utilisateur, je veux accéder à l’écran Import depuis le Dashboard
Afin d’ajouter de nouvelles licences.
### En tant qu’utilisateur, je veux revenir au Dashboard depuis l’écran Import
Afin de conserver une navigation fluide.




# EPIC — Ajout et import de licences
## Feature 1 — Ajout manuel d’une licence (UI + System)
### US 1.1 En tant qu’utilisateur, je veux saisir manuellement les informations d’une licence
Créer rapidement une nouvelle licence.
### US 3.1 En tant qu’utilisateur, je veux sélectionner un fichier CSV à importer
Importer plusieurs licences en une seule action.
## Feature 2 — Paramètres complémentaires à la création (UI)
### US 2.1 En tant qu’utilisateur, je veux renseigner des paramètres supplémentaires
(type d’entité, produit, version) Compléter les informations métier dès la création.
## ✅ Feature 3 — Import de licences par fichier CSV (UI + System)
### US 1.2 En tant que système, je veux créer automatiquement les champs calculés
(ID licence, dates, seuil par défaut, statut, IDs client) Garantir une création cohérente et normalisée.
### US 3.2 En tant que système, je veux vérifier que le fichier est au format CSV
Empêcher l’import de fichiers non conformes.
### US 3.3 En tant que système, je veux vérifier que les noms de colonnes du fichier correspondent à la convention attendue  
Garantir la compatibilité avec le modèle de données.
### US 3.4 En tant que système, je veux analyser chaque ligne du fichier CSV
(types de données, champs obligatoires, dates valides, emails valides) Éviter l’insertion de données incorrectes.
### US 3.5 En tant que système, je veux compter le nombre de lignes valides du fichier
Vérifier que le nombre de licences créées correspond au nombre attendu.
### US 3.6 En tant que système, je veux créer les licences et clients à partir du fichier CSV
Automatiser l’import en respectant les règles métier.
### US 3.7 En tant que système, je veux calculer automatiquement les champs dérivés pour chaque licence importée
(jours restants, statut, dates, seuil par défaut) Maintenir une cohérence avec la création manuelle.
### US 3.8 En tant que système, je veux refuser ou isoler les lignes invalides et fournir un message de retour
Permettre à l’utilisateur de corriger les données.
### US 3.9 En tant qu’utilisateur, je veux voir un message de succès ou d’erreur après l’import
Savoir si l’opération s’est correctement déroulée.




# EPIC 4 — Automatisation, données et notifications
## Feature 4.1 — Initialisation et gestion automatique de la base de données
### US 4.1.1 En tant que système, je veux initialiser automatiquement la base de données au démarrage de l’application  
Créer les entités, paramètres par défaut et structures nécessaires.
### US 4.1.2 En tant que système, je veux créer automatiquement les valeurs par défaut lors de l’ajout d’une licence  
(seuil d’alerte = 30 jours, statut initial = OK, dates système) Assurer l’uniformité des données.
### US 4.1.3 En tant que système, je veux recalculer automatiquement le statut d’une licence
(OK / Alerte / Expirée) en fonction de la date d’expiration, garantir un statut toujours à jour.
### US 4.1.4 En tant que système, je veux historiser les dates de création et de modification  
Afin d’assurer la traçabilité des données.
## Feature 4.2 — Détection automatique des alertes et expirations
### US 4.2.1 En tant que système, je veux détecter automatiquement lorsqu’une licence entre en période d’alerte  
Déclencher les actions associées.
### US 4.2.2 En tant que système, je veux détecter automatiquement lorsqu’une licence devient expirée  
Mettre à jour son statut et les notifications.
## Feature 4.3 — Notifications par email sur événement licence
### US 4.3.2 En tant que système, je veux envoyer un email lorsqu’une licence passe en statut Alerte et/ou Expirée
Informer l’utilisateur avant expiration, et/ou de l’expiration effective.
## Feature 4.4 — Récapitulatif mensuel automatique
### US 4.4.1 En tant que système, je veux envoyer chaque 1er du mois un email récapitulatif des licences  
(nombre de licences OK / en alerte / expirées)Donner une vision globale à l’utilisateur.










# Base




Rédaction des US
Fonctionnalitées
- system : Affichage du mashup **Dashboard**
- system : Affichage des données du **tableau de bord - licences**
- system : Affichage des données **indicateurs statistiques** (total / Actives / Alertes / Expirées)
- user : Champ VARCHAR pour recherche **id_licence** (**Tableau de bord - Licences**)
- user : Champ VARCHAR pour recherche **clientNom** (**Tableau de bord - Licences**)
- user : Checkboxes (x3) : **ok** / **Alerte** / **Expirée** (**Tableau de bord - Licences**)
- user : Datepicker (**Tableau de bord - Licences**)
- user : Bouton **reset** filtres (**Tableau de bord - Licences**)
- system : Lien pour le mashup **Detail** (**Tableau de bord - Licences**)
- user : Bouton lien **Add+** dirigeant vers mashup **Import**
- user : Bouton **export** pour exporter les licences (**Tableau de bord - Licences**)
- user : Bouton lien pop-up **Voir les Stats**
- system : Affichage pop-up **Voir les Stats** : statistiques graphiques + timeline
- user : Bouton "X" pour sortir de la pop-up (**Voir les Stats**)
- user : Bouton lien pop-up **Voir les Alertes**
- system : Affichage pop-up **Voir les Alertes** : les backlogs des alertes
- user : Bouton "X" pour sortir de la pop-up (**Voir les Alertes**)

- system : Affichage du mashup **Detail**
- system : Affichage des données liées à la licence ()
- user : Paramétrage des données liées à la licence (remplace clientNom / remplace dateExpiration / remplace clientEmail / Modifier la licence / Supprimer licence)
- system : après la modification des paramètres liés à la licence, je veux vérifier l'exactitude des autres champs 
- system : Affichage des données liées à la notification
- user : Paramétrage des données liées à la notification (activeAlert / seuilAlerte / Modifier alerte)
- user : Bouton lien pop-up **Voir Paramètres Supp**
- user : Affichage pop-up **Voir Paramètres Supp** : paramétrage (type_entite / Nom du Produit / Version)
- user : Bouton "Modifier" (**Voir Paramètres Supp**)
- user : Bouton "X" pour sortir de la pop-up (**Voir Paramètres Supp**)
- user : Bouton lien "Retour" dirigeant vers mashup Dashboard

- system : Affichage du mashup Import
- user : Champ id_licence (Saisie Manuelle)
- user : Champ clientNom (Saisie Manuelle)
- user : Champ dateExpiration (Saisie Manuelle)
- user : Champ clientEmail (Saisie Manuelle)
- user : Champ nombreUtilisateurs (Saisie Manuelle)
- user : Bouton "Add+" pour soumettre la Saisie Manuelle
- user : Bouton lien pop-up **Voir Paramètres Supp**
- user : Affichage pop-up **Voir Paramètres Supp** : paramétrage (type_entite / Nom du Produit / Version)
- user : Bouton "Add+" (**Voir Paramètres Supp**)
- user : Bouton "X" pour sortir de la pop-up (**Voir Paramètres Supp**)
- user : Bouton lien "Retour" dirigeant vers mashup Dashboard


- user : en tant qu'utilisateur je veux pouvoir créer un nouvel enregistrement en remplissant les champs : 
	- table Licence (licence key / dateExpiration / nombreUtilisateurs / alertActive), 
	- table Client (clientNom / clientEmail)
- system : en tant que système je veux remplir les champs vides en calculant : 
	- table Licence (ID_licence / date de création / date_derniere_modification / seuil_alerte (30) / statut enum), 
	- table Client (ID_Client / date de création)
-  system : chaque 1er du mois j'envoie par mail à l'utilisateur un recap de ses licences (combien ont expirées, combien sont en alerte combien sont en OK)


Pour la partie système : BDD
- CRUD table Licence
- CRUD table Client
- CRUD table Notification
- CRUD table Utilisateur
- CRUD table Groupe
- CRUD table Produit




- table Licence
- table Client
- table Notification
- table Utilisateur
- table Groupe
- table Produit


BOZA - hecha a mi



# Consultation et pilotage des licences
## Accès au tableau de bord des licences
### En tant qu’utilisateur je veux accéder à l'interface Dashboard 
Visualiser l’état global des licences dès l’ouverture de l’application.
### En tant qu’utilisateur je veux voir la liste des licences avec leurs informations principales
Consulter rapidement l’état de chaque licence.
### En tant qu’utilisateur je veux visualiser des indicateurs statistiques
(Total, Actives, Alertes, Expirées) Suivre rapidement la santé du parc de licences.
## Recherche et filtrage des licences
### En tant qu’utilisateur je veux rechercher une licence par `id_licence`
Retrouver rapidement une licence précise.
### En tant qu’utilisateur je veux filtrer les licences par nom de client
Consulter les licences associées à un client donné.
### En tant qu’utilisateur je veux filtrer les licences par statut
(OK, Alerte, Expirée) Identifier rapidement les licences à risque ou expirées.
### En tant qu’utilisateur je veux filtrer les licences par date d’expiration
Anticiper les échéances à venir.
### En tant qu’utilisateur je veux pouvoir réinitialiser tous les filtres
Revenir à une vue globale du parc de licences.
## Analyse et visualisation avancée
### En tant qu’utilisateur je veux afficher une pop-up de statistiques
(graphiques et timeline) Analyser la répartition et les échéances des licences.
### En tant qu’utilisateur je veux afficher une pop-up listant les alertes générées
Suivre les notifications liées aux licences.
## Navigation et export

### En tant qu’utilisateur je veux accéder à l'interface Détail depuis le tableau de bord
Consulter ou modifier une licence spécifique.
### En tant qu’utilisateur je veux exporter la liste des licences au format CSV
Exploiter les données en dehors de l’application.
### En tant qu’utilisateur je veux accéder à l'interface Import via un bouton
Ajouter de nouvelles licences.
# Gestion détaillée d’une licence
## Consultation des informations de licence
### En tant qu’utilisateur je veux consulter toutes les informations d’une licence
Comprendre son état et ses paramètres.
### En tant qu’utilisateur je veux consulter les paramètres d’alerte associés à une licence
Comprendre comment et quand les alertes sont déclenchées.
## Modification et suppression
### En tant qu’utilisateur je veux modifier les informations d’une licence
(client, date, email) Maintenir des données à jour.
### En tant qu’utilisateur je veux supprimer une licence
Retirer une licence devenue obsolète.
### En tant qu’utilisateur je veux modifier les paramètres d’alerte
(activation, seuil) Adapter les notifications à mes besoins.
## Paramètres complémentaires
### En tant qu’utilisateur je veux afficher une pop-up des paramètres supplémentaires
(type d’entité, produit, version) Consulter les informations avancées de la licence.
### En tant qu’utilisateur je veux modifier les paramètres supplémentaires d’une licence
Compléter ou corriger les informations associées.
# Ajout et import de licences
## Ajout manuel d’une licence
### En tant qu’utilisateur je veux saisir les informations d’une licence manuellement
Créer rapidement une nouvelle licence.
### En tant qu’utilisateur je veux renseigner des paramètres supplémentaires lors de la création d’une licence
Compléter les informations métier.
## Navigation import

### En tant qu’utilisateur je veux revenir au Dashboard depuis l’écran Import ou Détail
Poursuivre la navigation sans perte de contexte.










