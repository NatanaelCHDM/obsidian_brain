
KickRank




IOT : Dans l'api, il faudra ajouter une route pour incrémenter les buts


Conception :
- [ ] Choix des technos
	- BDD : Postgres
	- Front : React
	- Back : Express
- [ ] Visualisation du résultat (maquette)
- [ ] Démarrage de l'environnement
- [ ] Définition des missions 

Développement :



Pas de push autorisé
Que des merges autorisé


Architecture :
- /backend
- /backend-data
- /frontend
- /bdd



1. Page Connexion
2. Page Création de compte
3. Page Dashboard (statistique)
4. Page Création de match/tournois
5. Page Leaderboard match (match et tournois)
6. Page Leaderboard Elo (statistiques perso)
7. Page Profil


Choix des technos

| Domaine | Techno              |
| ------- | ------------------- |
| Front   | Vite.js (React)     |
| Back    | typescript/ nest.js |
| BDD     | Postgres/Drizzle    |




Drizzle


Profil
Match 
Tournois


Table USER
- id TEXT
- name TEXT
- email TEXT
- emailVerified BOOLEAN
- image TEXT
- createdAt TIMESTAMP
- updateAt TIMESTAMP

table SESSION
- id TEXT
- expiresAt TIMESTAMP
- token TEXT
- createdAt TIMESTAMP
- updateAt TIMESTAMP
- isAdress TEXT
- userAgent TEXT
- userId TEXT

table ACCOUNT
- id TEXT
- accountId TEXT
- providerId TEXT
- userId TEXT
- accessToken TEXT
- refreshToken TEXT
- idToken TEXT
- accessTokenExpiresAt TIMESTAMP
- refreshTokenExpiresAt TIMESTAMP
- scope TEXT
- password TEXT
- createdAt TIMESTAMP
- updatedAt TIMESTAMP

table VERIFICATION
- id TEXT
- identifier TEXT
- value TEXT
- expiresAt TIMESTAMP
- createdAt TIMESTAMP
- updateAt TIMESTAMP

table MATCH

table TOURNEMENTS




**une table match**
un champ saison dans match
un champ lieu dans match
un champ table_id dans match
un champ duree_secondes dans match
un champ note_match dans match

**une table match_participant**
match_id
user_id
buts
buts_contre_son_camp
assists
arrets
possession_secondes
ping_ms
resultat

**une table elo_history**
user_id
match_id
elo_avant
elo_apres
variation_elo


