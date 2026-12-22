
# Feature **AUTH**
## Table **USERS**
|Champ|Type|Description|Valeur de test|
|---|---|---|---|
|`_id`|INTEGER|Identifiant technique|`42`|
|`firstname`|STRING|Prénom de l’utilisateur|`Jean`|
|`lastname`|STRING|Nom de l’utilisateur|`Dupont`|
|`picture`|STRING|URL de la photo de profil|`https://cdn.blendora.app/users/42/profile.jpg`|
|`gender`|STRING|Genre|`male`|
|`birthday`|DATE|Date de naissance|`1994-06-18`|
|`city`|STRING|Ville de résidence|`Lyon`|
|`mobile`|STRING|Numéro de téléphone|`+33612345678`|
|`email`|STRING|Email principal|`jean.dupont@blendora.app`|
|`family_situation`|STRING|Situation familiale|`single`|
|`job`|STRING|Profession|`Product Designer`|

## Table **AUTHS**

| Champ               | Type           | Description                 | valeur par défaut (valeur de test)                             |
| ------------------- | -------------- | --------------------------- | -------------------------------------------------------------- |
| `_id`               | INTEGER / UUID | Identifiant technique       | `1001`                                                         |
| `user_id`           | INTEGER        | Lien vers `users._id`       | `42`                                                           |
| `email`             | STRING         | Identifiant de connexion    | `jean.dupont@blendora.app`                                     |
| `password_hash`     | STRING         | Mot de passe chiffré        | `$2b$10$ZP9KQJdYHhP1y8X4eE0LXeA9xM0sQJ9dU6P2aRzY1BfNq6uJZzK1S` |
| `provider`          | STRING         | email / google / apple      | `email`                                                        |
| `provider_uid`      | STRING         | ID externe (Google, Apple…) | `email_jean_dupont_42`                                         |
| `is_email_verified` | BOOLEAN        | Email confirmé              | `true`                                                         |
| `last_login_at`     | DATETIME       | Dernière connexion          | `2025-01-15 09:42:18`                                          |
| `created_at`        | DATETIME       | Création du compte          | `2024-11-03 14:27:00`                                          |
| `updated_at`        | DATETIME       | Mise à jour                 | `2025-01-15 09:42:18`                                          |
| `is_active`         | BOOLEAN        | Compte actif ou suspendu    | `true`                                                         |


# Feature **EVENTS**

## Table **EVENTS**
| Champ         | Type     | Description                | Valeur de test                                                        |
| ------------- | -------- | -------------------------- | --------------------------------------------------------------------- |
| `_id`         | INTEGER  | Identifiant technique      | `10`                                                                  |
| `titre`       | STRING   | Titre de l’événement       | `Soirée rencontres Lyon`                                              |
| `description` | STRING   | Description de l’événement | `Rencontre conviviale autour d’un verre entre célibataires lyonnais.` |
| `type`        | STRING   | Type d’événement           | `afterwork`                                                           |
| `picture`     | STRING   | Image de l’événement       | `https://cdn.blendora.app/events/10/banner.jpg`                       |
| `event_date`  | DATETIME | Date de l’événement        | `2025-02-14 19:30`                                                    |
| `place`       | STRING   | Lieu                       | `Bar Le Sucre, Lyon`                                                  |

	
## Table **EVENT_RULES**

| Champ                   | Type    | Description            | Valeur de test |
| ----------------------- | ------- | ---------------------- | -------------- |
| `_id`                   | INTEGER | Identifiant technique  | `101`          |
| `event_id`              | INTEGER | Lien vers `events._id` | `10`           |
| `max_age`               | INTEGER | Âge maximum autorisé   | `40`           |
| `min_age`               | INTEGER | Âge minimum autorisé   | `25`           |
| `limit_of_places`       | INTEGER | Nombre de places max   | `30`           |
| `number_of_participant` | INTEGER | Participants actuels   | `18`           |
| `gender`                | STRING  | Genre autorisé         | `all`          |
# Feature **GROUPS**
## Table **GROUPS**
| Champ  | Type    | Description           | Valeur de test       |
| ------ | ------- | --------------------- | -------------------- |
| `_id`  | INTEGER | Identifiant technique | `200`                |
| `name` | STRING  | Nom du groupe         | `Groupe Soirée Lyon` |
## Table **GROUP_MEMBERS**
| Champ     | Type    | Description            | Valeur de test |
| --------- | ------- | ---------------------- | -------------- |
| `_id`     | INTEGER | Identifiant technique  | `301`          |
| `room_id` | INTEGER | Lien vers `groups._id` | `200`          |
| `user_id` | INTEGER | Lien vers `users._id`  | `42`           |
## Table **MESSAGES**
| Champ     | Type    | Description            | Valeur de test                       |
| --------- | ------- | ---------------------- | ------------------------------------ |
| `_id`     | INTEGER | Identifiant technique  | `401`                                |
| `room_id` | INTEGER | Lien vers `groups._id` | `200`                                |
| `user_id` | INTEGER | Auteur du message      | `42`                                 |
| `text`    | STRING  | Contenu du message     | `Hâte de vous rencontrer vendredi !` |
| `date`    | DATE    | Date d’envoi           | `2025-02-10`                         |
# Feature **MATCHING**
## Table **MATCHES**
| Champ      | Type   | Description          | Valeur de test |
| ---------- | ------ | -------------------- | -------------- |
| `_id`      | STRING | Identifiant du match | `match_9001`   |
| `user1_id` | STRING | Premier utilisateur  | `user_42`      |
| `user2_id` | STRING | Second utilisateur   | `user_57`      |
# Feature **PROFILE**
## Table **PROFILE_QUESTIONS**
| Champ      | Type    | Description           | Valeur de test                  |
| ---------- | ------- | --------------------- | ------------------------------- |
| `_id`      | INTEGER | Identifiant technique | `501`                           |
| `question` | STRING  | Question de profil    | `Quel est ton loisir préféré ?` |
## Table **PROFILE_ANSWER**
| Champ         | Type    | Description                       | Valeur de test             |
| ------------- | ------- | --------------------------------- | -------------------------- |
| `_id`         | INTEGER | Identifiant technique             | `601`                      |
| `answer`      | STRING  | Réponse utilisateur               | `La randonnée en montagne` |
| `question_id` | INTEGER | Lien vers `profile_questions._id` | `501`                      |
| `user_id`     | INTEGER | Lien vers `users._id`             | `42`                       |
# Feature **NEWS**
## Table **NEWS**
| Champ         | Type    | Description            | Valeur de test                                             |
| ------------- | ------- | ---------------------- | ---------------------------------------------------------- |
| `_id`         | INTEGER | Identifiant technique  | `701`                                                      |
| `title`       | STRING  | Titre de l’actualité   | `Nouvelle fonctionnalité Match`                            |
| `description` | STRING  | Contenu de l’actualité | `Découvrez notre nouveau système de matching intelligent.` |
| `picture`     | STRING  | Image associée         | `https://cdn.blendora.app/news/701/banner.jpg`             |


# Written tables
Les tables

- **auth**
	- **users**
		- _ id INTEGER
		- firstname STRING
		- lastname STRING
		- picture STRING
		- gender STRING
		- birthday DATE
		- city STRING
		- mobile STRING
		- email STRING
		- family_situation STRING
		- job STRING
	- **auths**
		- 

- **events**
    - **events**
	    - _ id INTEGER
	    - titre STRING
	    - description STRING
	    - type STRING
	    - picture STRING
	    - date DATE
	    - time TIME
	    - place STRING
    - **event_rules**
	    - _ id INTEGER
	    - event_id INTEGER
	    - max_age INTEGER
	    - min_age INTEGER
	    - limit_of_places INTEGER
	    - number_of_participant INTEGER
	    - gender STRING

- **groups**
	- **groups**
		- _ id INTEGER
		- name STRING
	- **group_members** 
		- _ id INTEGER
		- room_id INTEGER
		- user_id INTEGER
	- **messages**
		- _ id INTEGER
		- room_id INTEGER
		- user_id INTEGER
		- text STRING
		- date DATE

- **matching**
    - **matches**
		- _ id STRING
		- user1_id STRING
		- user2_id STRING

- **profile**
	- **profile_questions**
		- _ id INTEGER
		- question STRING
	- **profile_answers**   
		- _ id INTEGER
		- answer STRING
		- question_id INTEGER
		- user_id INTEGER

- **news**
	- **news**
		- _ id INTEGER
		- title STRING
		- description STRING
		- picture STRING
