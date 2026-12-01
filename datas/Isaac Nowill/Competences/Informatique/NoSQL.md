---
Sujet: NoSQL
Type: Cours
Date: 2026-06-04T12:00:00
Source: Mikael GUY
Context: Ynov Toulouse Campus
Persona:
tags:
---

04-06-2026
Mikael GUY


NoSQL créer en 1970
tables structuré, schémas fixes, langage SQL

Les limites du SQL :
- Volume (milliard de données)
- Vélocité
- Variété
- Distribution

Séries temporelles : un graphique de données en fonction du temps
SGBD : Service de Gestion de Base de Donnée
ACID : (modèle de transaction)
BASE : (modèle de transaction)

Scalabilité horizontale : plusieurs machines qui fournissent le même travail
Scalabilité verticale : faire grandir le serveur

Sharding : données découpées selon clé SHARD
Réplication : les mêmes données existent sur plusieurs noeuds


ACID : 
- Atomicité : blanc ou noir
- Cohérence : les règles sont toujours respectées
- Isolation : on fait la queue pas la course
- Durabilité (sql)
BASE : (nosql)
- Basically Available : le système répond toujours
- Soft state : l'état peut être en transit
- Eventually consistent :

## Comment choisir SQL ou NoSQL ?

Le théorème CAP : Consistency / Availability - Partition Tolerance
On ne peut pas garantir la cohérence et la disponibilité en cas de 

Les Bases documentaire
NoSQL : Json
Sql : sql

Neo4g

MongoDB
Ex: Adobe, Netflix, ubisoft
Hyper flexible, c'est que du json natif, scalabilité horizontale

| SQL      | MongoDB    |
| -------- | ---------- |
| Database | Database   |
| Table    | Collection |
|          | Document   |
Agrégation

Redis
Base clé valeur

Caractérisques :
- Très rapide
- Données stockées en RAM
- Souvent utilisée comme cache
Cas d'usage
- Session
- Cache API
- Compteur temps réel

Les sessions sont stockées en front normalement

Structure classique : 
Structure

Quand l'utilisé : PVT
- Est-ce que je peux Perdre la donnée ?
- Est-ce que je dois avoir Vite la donnée ?
- Temporaire ?


Front -> Back ->
- SQL -> Métier
- NoSQL -> Logs Analytics
- Redis -> Cache



Netflix
Duolingo
Spotify
Twitter

Vous êtes une équipe de consultants recrutés pour repenser l'architecture de données de Spotify.

**Vous devez :**

1. Proposer un **schéma d'architecture** montrant les composants principaux
2. Décider **quelles données vont dans quelle base** (PostgreSQL, MongoDB, Redis)
3. **Justifier chaque choix** — pourquoi cette base pour ces données, et pas une autre ?


- Un **titre musical** et un **épisode de podcast** ont des structures très différentes — le schéma n'est pas le même
- L'**historique d'écoute** est massif : Spotify enregistre des centaines de millions d'écoutes par jour
- Les **classements** (Top 50) doivent être rapides à consulter — c'est une page très visitée
- Les **abonnements Premium** impliquent des paiements récurrents : intégrité des données obligatoire
- La **lecture en cours** doit reprendre exactement où on s'est arrêté, sur n'importe quel appareil

Une table titre
Une table podcast
Une table historique d'écoute
Une table classement
Une table utilisateur (premium ou pas)
Schéma d'architecture de Spotify


| Attribut              | type |
| --------------------- | ---- |
| titre musical         |      |
| episode de podcast    |      |
| historique d'écoute   |      |
| classement            |      |
| abonnement premium    |      |
| lecture en cours      |      |
| catalogue musical     |      |
| playlist              |      |
| comptes et abonnement |      |
| recherche             |      |
| suivis d'artistes     |      |



Schéma d'archi :
- [ ] choix de la stack justifiées
- [ ] schéma BDD (3)
- [ ] le modèle de données
- [ ] fonctionnalitées de l'app



Voici la **liste complète des tables** que ton schéma de BDD doit contenir, organisée par domaine, en respectant une logique de base de données relationnelle.  
Chaque table commence par un **Guided Link**, comme demandé.



**table user**
- id (clé primaire)
- username ou display_name
- email (si tu ne le mets pas dans authentification)
- country
- date_creation
- avatar_url (optionnel)
- birthdate (optionnel)
**table authentification**
- id (clé primaire)
- user_id (clé étrangère vers users)
- email (si tu veux séparer email et profil)
- password_hash (jamais le mot de passe en clair)
- password_salt (si tu utilises un système avec salt)
- last_login
- two_factor_enabled (optionnel)
- failed_attempts (optionnel)
- is_active (compte désactivé ou non)
**table titre**
**table podcast**
**table artiste**
**table album**


---

## 🧩 **Comptes & Paiements**

- **users** — informations des utilisateurs (identité, email, mot de passe hashé, pays, date de création)  
- **subscriptions** — type d’abonnement (Free, Premium, Family), dates, statut  
- **user_subscriptions** — lien user ↔ abonnement (utile pour Family ou historique)  
- **artists_follow** — suivi d’artistes (user_id, artist_id, date)

---

## 🎵 **Catalogue musical**

- **artists** — nom, bio, images  
- **albums** — titre, artiste, date, cover  
- **tracks** — BPM, tonalité, durée, paroles, album_id, artist_id  
- **podcasts** — titre, description, RSS, image  
- **podcast_episodes** — chapitres, durée, transcription, numéro d’épisode  
- **genres** — genres musicaux  
- **track_genres** — relation many‑to‑many entre titres et genres

---

## 🎧 **Playlists**

- **playlists** — nom, propriétaire, type (perso, collaboratif, algorithmique)  
- **playlist_tracks** — ordre des titres dans la playlist  
- **playlist_collaborators** — utilisateurs autorisés à modifier une playlist

---

## 📜 **Historique**

- **listening_history** — titre écouté, durée écoutée, appareil, date  
- **playback_position** — position de lecture pour reprendre sur un autre appareil

---

## ⚡ **Temps réel**

- **charts** — Top 50 mondial / pays, date, type  
- **chart_entries** — position, track_id, nombre d’écoutes  
- **realtime_counters** — compteurs d’écoutes en direct  
- **sessions** — sessions actives, device, expiration  
- **auth_tokens** — tokens d’authentification sécurisés

---

## 🧱 **Résumé compact (toutes les tables)**

- **users**  
- **subscriptions**  
- **user_subscriptions**  
- **artists_follow**  
- **artists**  
- **albums**  
- **tracks**  
- **genres**  
- **track_genres**  
- **podcasts**  
- **podcast_episodes**  
- **playlists**  
- **playlist_tracks**  
- **playlist_collaborators**  
- **listening_history**  
- **playback_position**  
- **charts**  
- **chart_entries**  
- **realtime_counters**  
- **sessions**  
- **auth_tokens**

---

Si tu veux, je peux aussi te générer :  
- **le schéma ASCII complet de la BDD**  
- **les relations entre toutes les tables**  
- **un export SQL CREATE TABLE**