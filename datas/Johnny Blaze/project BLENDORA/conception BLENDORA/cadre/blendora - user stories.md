# EPIC 1 — Authentification & Onboarding
## Feature 1.1 — Chargement & Session
- En tant qu’utilisateur, je veux voir un écran de chargement au démarrage.
- En tant qu’utilisateur, je veux être redirigé automatiquement si ma session est encore valide.
- En tant que système, je vérifie la validité du token au lancement.
- En tant que système, je redirige vers connexion si aucune session active.
## Feature 1.2 — Connexion
- En tant qu’utilisateur, je veux saisir mon email.
- En tant qu’utilisateur, je veux saisir mon mot de passe.
- En tant qu’utilisateur, je veux cliquer sur "Se connecter".
- En tant qu’utilisateur, je veux accéder à mon compte si mes identifiants sont corrects.
- En tant qu’utilisateur, je veux voir un message d’erreur si les identifiants sont incorrects.
- En tant qu’utilisateur, je veux accéder à la page création de compte.
- En tant qu’utilisateur, je veux accéder à la page mot de passe oublié.
- En tant que système, je valide les identifiants.
- En tant que système, je génère un JWT après connexion réussie.
## Feature 1.3 — Création de compte
- En tant qu’utilisateur, je veux renseigner mes informations personnelles.
- En tant qu’utilisateur, je veux définir un mot de passe sécurisé.
- En tant qu’utilisateur, je veux confirmer mon mot de passe.
- En tant qu’utilisateur, je veux créer mon compte.
- En tant que système, je valide les champs obligatoires.
- En tant que système, je vérifie l’unicité de l’email.
- En tant que système, je hash le mot de passe.
- En tant que système, je crée un nouvel utilisateur en base.
- En tant que système, je connecte automatiquement l’utilisateur après inscription.
## Feature 1.4 — Mot de passe oublié
- En tant qu’utilisateur, je veux saisir mon email pour réinitialiser mon mot de passe.
- En tant qu’utilisateur, je veux recevoir un lien de réinitialisation.
- En tant que système, je génère un token temporaire de réinitialisation.
- En tant que système, j’envoie un email de réinitialisation.
---
# EPIC 2 — Accueil & Contenu
## Feature 2.1 — Page Accueil
- En tant qu’utilisateur, je veux voir les actualités principales.
- En tant qu’utilisateur, je veux accéder à toutes les actualités.
- En tant qu’utilisateur, je veux voir le prochain événement.
- En tant qu’utilisateur, je veux naviguer via la barre de navigation.
- En tant que système, j’affiche les actualités récentes.
- En tant que système, j’affiche le prochain événement programmé.
## Feature 2.2 — Actualités
- En tant qu’utilisateur, je veux voir les événements précédents.
- En tant qu’utilisateur, je veux voir des articles.
- En tant qu’utilisateur, je veux voir les derniers couples formés.
- En tant que système, je récupère les événements passés.
- En tant que système, je récupère les articles.
- En tant que système, je récupère les couples formés.
## Feature 2.3 — Détail événement passé
- En tant qu’utilisateur, je veux voir les photos d’un événement passé.
- En tant qu’utilisateur, je veux voir les informations d’un événement passé.
- En tant que système, je récupère les données détaillées de l’événement.
## Feature 2.4 — Détail couple formé
- En tant qu’utilisateur, je veux voir la photo d’un couple.
- En tant qu’utilisateur, je veux lire leur témoignage.
- En tant que système, je récupère les données du couple formé.
---
# EPIC 3 — Événements
## Feature 3.1 — Liste des événements
- En tant qu’utilisateur, je veux filtrer les événements par mois.
- En tant qu’utilisateur, je veux voir la liste des événements disponibles.
- En tant que système, je récupère les événements à venir.
## Feature 3.2 — Détail événement
- En tant qu’utilisateur, je veux voir la description complète d’un événement.
- En tant qu’utilisateur, je veux voir le prix, le lieu et l’heure.
- En tant qu’utilisateur, je veux m’inscrire à un événement.
- En tant que système, je vérifie les places disponibles.
- En tant que système, j’enregistre l’inscription de l’utilisateur.
---
# EPIC 4 — Profil & Matching
## Feature 4.1 — Profil personnel
- En tant qu’utilisateur, je veux voir mes informations personnelles.
- En tant qu’utilisateur, je veux accéder à mon profil via la barre de navigation.
- En tant que système, je récupère les informations du profil connecté.
## Feature 4.2 — Profil match
- En tant qu’utilisateur, je veux voir la photo de mon match.
- En tant qu’utilisateur, je veux consulter les informations de mon match.
- En tant qu’utilisateur, je veux lancer une discussion avec mon match.
- En tant que système, je récupère les informations du match.
- En tant que système, je crée un groupe de discussion lié au match.
---
# EPIC 5 — Messagerie
## Feature 5.1 — Liste des discussions
- En tant qu’utilisateur, je veux voir la liste de mes groupes de discussion.
- En tant qu’utilisateur, je veux accéder à une discussion.
- En tant que système, je récupère les groupes associés à l’utilisateur.
## Feature 5.2 — Discussion de groupe
- En tant qu’utilisateur, je veux voir les messages du groupe.
- En tant qu’utilisateur, je veux envoyer un message.
- En tant qu’utilisateur, je veux voir le nom et l’icône du groupe.
- En tant que système, je stocke les messages envoyés.
- En tant que système, je diffuse les messages aux membres du groupe.
## Feature 5.3 — Paramètres du groupe
- En tant qu’utilisateur, je veux voir la liste des membres du groupe.
- En tant qu’utilisateur, je veux voir les rôles (admin/user).
- En tant qu’utilisateur, je veux voir les fichiers partagés.
- En tant qu’utilisateur, je veux quitter un groupe.
- En tant qu’utilisateur, je veux signaler un membre.
- En tant que système, je supprime l’utilisateur du groupe lorsqu’il le quitte.
- En tant que système, j’enregistre un signalement de membre.