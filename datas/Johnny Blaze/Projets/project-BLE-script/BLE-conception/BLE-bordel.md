


# RoadMap

## Informatique

### Conception
Nous avons réaliser (expliquer à quoi sert chaque fichier et quelles conclusion)
- Etude de l'existant
- Liste des livrables
- Notes de cadrages
- Schéma de la BDD
- Diagramme de contexte
- Diagramme de Séquence


- [x] 00_Vision_Probleme
- [x] 01_Cadrage_Initial
- [x] 02_Besoins_Utilisateurs
- [x] 03_Cahier_des_Charges
- [x] 04_RGPD_Securite
- [ ] 05_UX_UI_Maquettes
- [ ] 06_Architecture_Choix_Techniques
- [ ] 07_Modele_de_Donnees
- [ ] 08_PoC_Fonctionnel_API_Matching
- [ ] 09_MVP_Fonctionnel_Version2
- [ ] 10_Test_Validation
- [ ] 11_Stabilisation_Qualite
- [ ] 12_Deploiement_Pilote
- [ ] 13_Backlog_Roadmap_Evolutions


- [x] 00_Vision_Probleme
- [x] 01_Objectif_Contexte
- [x] 02_Besoin_Utilisateurs
- [ ] 03_Perimetre_MVP
- [ ] 04_Exigences_Fonctionnelles
- [ ] 05_UserStories_Backlog
- [ ] 06_Architecture_Technique
- [ ] 07_Modele_Donnees
- [ ] 08_Securite_Ethique
- [ ] 09_Plan_Tests_Qualite
- [ ] 10_Plannification_Risques
- [ ] 11_Glossaire
- [ ] 12_MCD
- [ ] 13_MLD
- [ ] 14_MPD

### Développement
- [x] environnement
- [x] BDD
- [ ] API 
- [ ] logique métier 
- [ ] app fonctionnelle 
- [ ] polish

faire la conception
définir ce que l'équipe va faire
définir ce qu'on va devoir présenter

## Audiovisuel
18 fev

# Starter Pack

| Domaine                    | Technologie                |
| -------------------------- | -------------------------- |
| Frontend / mobile          | Flutter/Dart               |
| Backend                    | Nest.js                    |
| Base de données            | MongoDB                    |
| Sécurité / auth            | argon2, JWT (jsonwebtoken) |
| Documentation API          | Swagger Nest               |
| Versioning / collaboration | GitHub                     |
| Banque d'images            | Cloudinary                 |

Une fois que le docker est lancé :
-> Swagger : http://localhost:3310/api

langue des variables : ANGLAIS

# Démarche


- [ ] **VS Code** → via navigateur (code.visualstudio.com)
	- [ ] lien pour la page d'installation : https://code.visualstudio.com/download
	- [ ] Extension Flutter Dart
	
- [ ] **Git** → via navigateur (site git-scm.com)
	- [ ] lien pour la page d'installation : https://git-scm.com/install/
	- [ ] Git clone du projet
		- [ ] fichier .env
		- [ ] fichier docker.yml
		- [ ] terminal : npm i
	
- [ ] **Docker Desktop**
	- [ ] lien pour la page d'installation : https://docker-desktop.en.softonic.com
	- [ ] docker compose up
	
- [ ] **MongoDB Compass**
	- [ ] récupérer l'adresse dans le fichier .env
	- [ ] mongodb://root:root@localhost:27017/blendora?authSource=admin
	
- [ ] **Visual Studio**
	- [ ] https://visualstudio.microsoft.com/fr/
	- [ ] choisir : Développement Desktop en C++


- [ ] Flutter
- [ ] SDK Flutter
### Ouvre :
- Menu Démarrer
- Tape : **Variables d’environnement**
- Clique : _Modifier les variables d’environnement système_
### 2️⃣ Clique sur :
- **Variables d’environnement**
### 3️⃣ Dans "Variables utilisateur"
- Sélectionne `Path`
- Clique **Modifier**
- **Nouveau**
- Ajoute :


## Les Features

### Quelles Features
Features :
- auth
	- user
	la logique qui sert à se connecter
	le bouton se connecter : public
- event
	- events
	- standards : les conditions 
- groupe
	- room
	- room_member
	- messages
		qu'un utilisateur puisse avoir plusieurs groupes et qu'un groupe puisse avoir plusieurs utilisateurs
- Match
	- match
- profil
	- question
	- answer
		que l'administrateur puisse adapter et ajouter des questions
- news
	- news

### Comment Feature

```
./feature.sh <folder-name>
./files.sh
```

ça va créer les dossiers et les fichiers
```
./files.sh <file-name> <feature-name>
```

- **./domains/schema**
	- propriétés du tableau
		  @Prop({ type: String, require: true })
			fisrtname: string;
- **./domains/entity**
	- entity :
		  @ApiProperty({
			    example: '68b4d59919d9b7a94b4fde21',
			    description: 'The unique identifier of the users',
			  })
			  private readonly id: Users;
	  - constructor
	  - getter
	  - setter
- **./domains/dtos**

./modules/implementation/mappers



./app.module.ts
	sous "MongooseModule" écrire le nom du module de la feature

./files.sh events events


On ne relance pas le docker compose

Ouvrir un git bash
![[Jackson Walker/attachements/Pasted image 20251223201535.png|300]]
![[Jackson Walker/attachements/Pasted image 20251223201613.png|300]]



La photo : on stocke la photo sur un cloud
auth.module.ts



# Prompts

## Prompt - jsp
définit moi les fonctionnalitées à mettre dans l'API
Pour toute question, demander sur Node Modules
template clean archi api node

## Prompt - jsp2
Rappel :

/blendora-api
--/dist
--/node_modules
--/src
----/code
----/features
----app.module.ts
----main.ts
--.end.sample
--.gitignore
--.prettierrc
--Dockerfile.dev
--feature.sh
--files.sh
--nest-cli.json
--package-lock.json
--package.json
--README.md
--tsconfig.build.json
--tsconfig.json
.env
docker-compose.yml

## Prompt - jsp3
adapte-moi le contenu du fichier Étape 0 - Vision et problème pour mon projet Blendora à la place de Neural ES :


rédige moi ce qui est demandé, dans la réponse que tu vas fournir en te basant sur ce modèle : 

## Prompt - jsp4
...

# Ressources


## Liens
https://github.com/Zickenheiner/blendora-api

[[BLE_source_tables.jb]]


## Codes


```bash
npx degit Zickenheiner/my-nest-app-template <name_project>
```

```
./feature.sh <folder-name>
./files.sh
```

```
./files.sh <file-name> <feature-name>
```

# Notes à Organiser

- c'est du Nest
- posters papier
- OVH sites de groupes
- Discord
- école d'acteur



flutter config --android-sdk "C:\Users\natan\applications"



V0

V1
- [ ] visualisation des articles
- [ ] visualisation des événements
- [ ] paiement des événements



Pour se servir de mon téléphone 


flutter --version
flutter devices
flutter doctor
Parfait ! J'ai analysé la situation. Voici ce que j'ai trouvé et ce que vous devez faire :
État actuel :
✅ Flutter 3.38.5 est installé
✅ Projet Flutter existe et est prêt (flutter_application_1)
❌ Android SDK n'est pas configuré ← C'est le problème
❌ Le téléphone n'est pas détecté par Flutter

Étapes pour voir l'app sur votre téléphone Android :
1️⃣ Étape Android (IMPORTANTE) - 5 min
Option A : Si vous avez Android Studio
2️⃣ Préparer le téléphone Android - 2 min
Activer le mode Développeur :

Paramètres > À propos du téléphone > numéro de build (7 appuis)
Activer le Débogage USB :

Paramètres > Options de développement > Débogage USB (cocher)
Connecter le câble USB au PC

3️⃣ Vérifier la connexion
4️⃣ Lancer l'app sur le téléphone
La première compilation prendra 1-3 minutes, ensuite l'app s'affichera tout seul sur le téléphone ! 🎉

Quel est votre prochain problème ?

Avez-vous Android Studio installé ?
Si oui, trouvez-vous le chemin du SDK Android ?
Je peux automatiser les étapes si vous me confirmez cela.



simon roth
cabee pauline

DJ Mars