# 📗 Cahier des charges app mobile

# **📘️ Cahier des Charges – Application Blendora**

# **(Version Développeur)**

# **1. 🎯 Objectif Général**

Développer une application mobile iOS & Android pour faciliter les rencontres humaines authentiques à travers des événements et des groupes de discussion affinés, avec des jeux relationnels pour créer du lien.

**L’app permet :**

- Un profil rapide à créer, mais subtil (intentions, affinités…)
- Une interface fluide, moderne et communautaire
- Des événements géolocalisés, en 3 formats : 💶 Standard (5€ – auberge espagnole) 💎 Immersifs (payants avec activité encadrée) 🔐 Sélectifs (sur candidature et validation)
- Des groupes internes par événement (infos pratiques, fiches, discussion)
- Des groupes permanents autour de l’âge, de la personnalité ou d’un intérêt
- Un matching post-événement avec messagerie si intérêt mutuel
- Un onglet “Groupes de discussion” mis en avant dès l’accueil
- Des jeux relationnels pour apprendre à se connaître
- Une rubrique communautaire “Histoires +1” pour raconter les belles (ou drôles) rencontres
- Un système de signalement clair et efficace
- Un back-office admin complet

# **2. 💥 Environnement & Technologies recommandés**

- Plateforme : iOS + Android via **Flutter/Dart**
- Back-end : Nest.js
- Base de données : MongoDB
- Sécurité / auth : argon2, JWT (jsonwebtoken)
- Documentation API : Swagger Nest
- Versionning / collaboration : Github
- Banque d'images : Cloudinary

# **3. 👤 Gestion de Compte**

**Création de profil :**

- Connexion via :
    - Google
    - Apple ID
    - Email (à ajouter plus tard)
- Champs à remplir :
    - Prénom
    - Âge (ou date de naissance)
    - Genre (libre)
    - Ville
    - Centres d’intérêts
    - Intention relationnelle
    - Tranche d’âge ciblée
    - Bio courte (facultatif)

**Profil utilisateur :**

- Public :
    - Prénom
    - Âge
    - Intérêts communs
    - Badge “Déjà venu” ✅
- Privé :
    - Email
    - Historique de participation

# **4. 📍 Interface d’Accueil**

**Deux onglets principaux :**

- 🎉 Événements : liste des événements à venir selon ta localisation
- 💬 Groupes de discussion : espaces d’échange par âge, affinité ou centre d’intérêt

L’utilisateur choisit dès l’arrivée dans l’app vers quel type d’expérience il souhaite aller.

# **5. 🗕️ Fiche Événement**

Chaque événement contient :

- Titre
- Date & heure
- Ville (adresse masquée jusqu’à inscription)
- Format :
    - 💶 Standard (5€ - auberge espagnole / chacun apporte quelque chose)
    - 💎 Immersif
    - 🔐 Sélectif
- Description + déroulé
- Photo de couverture
- Infos pratiques
- Bouton :
    - “S’inscrire” (standard / immersif)
    - “Candidater” (sélectif – formulaire à remplir)

# **6. ✅ Participation & inscription**

**Format Standard :**

- Prix : 5€
- Concept : auberge espagnole (chacun apporte à boire ou manger)
- Inscription directe avec paiement (via Stripe / Apple Pay / Google Pay)

**Format Immersif :**

- Inscription avec fiche + paiement
- Activité guidée ou animée

**Format Sélectif :**

- Formulaire de candidature à remplir
- Validation manuelle à J-15
- Statut visible (“en attente”, “accepté”, “refusé”)

# **7. 🔒 Groupes internes aux événements**

Accessible uniquement aux inscrits :

1. Infos importantes (admin/modérateurs uniquement)
2. Discussions entre participants
3. Fiches relationnelles à remplir avant l’événement

Participants peuvent :

- Voir les autres inscrits
- Accéder à leurs profils (prénom, âge, intérêts)
- Se préparer via les fiches partagées

# **8. 💬 Messagerie post-événement**

- Active uniquement après participation commune
- Invitation à discuter à envoyer manuellement
- Messagerie simple activée après acceptation
- Option bloquer / signaler

# **9. 🧠 Jeux de connexion**

- Jeux disponibles avant / pendant / après événement
- Formats :
    - Cartes à questions (3 niveaux)
    - Défis ou missions à remplir sur place
    - QR code à scanner pour lancer une “connexion aléatoire”
    - Jeux thématiques (ex : introvertis, confiance, etc.)

# **10. 🌐 Groupes de discussion (hors événements)**

Groupes permanents accessibles dans l’onglet dédié :

- Par tranche d’âge
- Par centre d’intérêt ( payant a voir )
- Par approche personnelle (introversion, dev perso, etc.) ( payant a voir )

Fonctionnalités :

- Discussions internes
- Voir les membres
- Notifications ciblées (nouveaux messages, nouveaux membres…)

# **11. ⚠️ Signalement & sécurité**

- Signaler un :
    - Profil
    - Message
    - Groupe
- Motifs proposés : comportement, harcèlement, faux compte, etc.
- Back-office pour traitement rapide
- Possibilité de bloquer un utilisateur
- Suspension ou suppression de compte par modération

# **12. 🛠️ Back-office & Admin Web**

- Création / gestion des événements
- Validation candidatures
- Paiements & abonnements
- Modération des discussions & signalements
- Envoi de notifications ciblées
- CRM simplifié

# **13. 🗓️ Roadmap Déploiement**

|**Étape**|**Durée estimée**|**Détail**|
|---|---|---|
|UX/UI design & maquettes|2–3 semaines|Univers Blendora|
|Dev MVP|6–8 semaines|Profils + événements + groupes|
|Test communauté pilote|2 semaines|Feedback utilisateurs proches|
|Version bêta publique|1 mois|Intégration messagerie, paiement|
|Déploiement officiel|T4 2025|Groupes affinitaires & jeux activés|

# **14. 📔 Rubrique “Histoires +1”**

Espace communautaire pour partager des anecdotes :

- Rencontres réussies
- Moments drôles
- Fails bienveillants
- Anonymat possible
- Soumis à modération

Objectif : humaniser l’expérience Blendora et créer une mémoire collective.

# **✅ Synthèse finale**

|**Module**|**Détail**|
|---|---|
|Création de compte|Google, Apple ID, infos relationnelles|
|Accueil|Choix entre “Événements” ou “Groupes de discussion”|
|Événements|Formats à 5€, immersifs, ou sur sélection|
|Groupes événementiels|Infos pratiques, échanges, fiches|
|Groupes affinitaires|Par âge, centre d’intérêt, dev perso|
|Jeux relationnels|Cartes, défis, QR codes|
|Messagerie|Post-événement uniquement|
|Rubrique “Histoires +1”|Témoignages de la communauté|
|Signalement & sécurité|Rapide, efficace, modéré|
|Back-office admin|Événements, users, candidatures, stats, push|