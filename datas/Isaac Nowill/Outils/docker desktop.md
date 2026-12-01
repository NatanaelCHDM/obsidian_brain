---
Sujet: Docker Desktop
Type: Cours
Date:
Source:
Context: Ynov Toulouse Campus
Persona:
tags:
---

// docker-cheatsheet.ts

export const dockerCheatsheetHtml = `
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <title>Mémo Docker Desktop</title>
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.5;
      padding: 1.5rem;
      max-width: 900px;
      margin: 0 auto;
      background: #0b1020;
      color: #e5e7eb;
    }
    h1, h2, h3 {
      color: #f9fafb;
      margin-top: 1.5rem;
    }
    h1 {
      border-bottom: 1px solid #374151;
      padding-bottom: 0.5rem;
    }
    code {
      font-family: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      background: #111827;
      padding: 0.15rem 0.35rem;
      border-radius: 4px;
      font-size: 0.9rem;
    }
    pre {
      background: #020617;
      border-radius: 6px;
      padding: 0.75rem 1rem;
      overflow-x: auto;
      border: 1px solid #1f2937;
      margin: 0.5rem 0 1rem 0;
    }
    pre code {
      background: transparent;
      padding: 0;
    }
    ul {
      margin: 0.25rem 0 0.75rem 1.25rem;
    }
    .section {
      margin-bottom: 1.25rem;
    }
    .hint {
      font-size: 0.85rem;
      color: #9ca3af;
      margin-top: 0.25rem;
    }
  </style>
</head>
<body>
  <h1>🐳 Mémo Docker Desktop – commandes essentielles</h1>

  <div class="section">
    <h2>1. Voir containers, images, volumes</h2>

    <h3>Containers</h3>
    <pre><code>docker ps          # containers en cours d'exécution
docker ps -a       # tous les containers (y compris arrêtés)</code></pre>

    <h3>Images</h3>
    <pre><code>docker images      # images locales</code></pre>

    <h3>Volumes</h3>
    <pre><code>docker volume ls   # volumes Docker</code></pre>
  </div>

  <div class="section">
    <h2>2. Lancer, arrêter, redémarrer un container</h2>

    <pre><code>docker run -d -p 8080:80 --name mon_container mon_image
docker start mon_container
docker stop mon_container
docker restart mon_container</code></pre>

    <p class="hint">
      <code>-p 8080:80</code> : port hôte 8080 → port 80 du container.
    </p>
  </div>

  <div class="section">
    <h2>3. Changer les ports d'un container</h2>
    <p>On ne peut pas modifier le mapping de ports d'un container déjà créé : il faut le recréer.</p>

    <pre><code>docker stop mon_container
docker rm mon_container
docker run -d -p 9090:80 --name mon_container mon_image</code></pre>
  </div>

  <div class="section">
    <h2>4. Logs et shell dans un container</h2>

    <h3>Voir les logs</h3>
    <pre><code>docker logs mon_container
docker logs -f mon_container   # suivi en temps réel</code></pre>

    <h3>Entrer dans le container</h3>
    <pre><code>docker exec -it mon_container bash
# ou si bash n'est pas dispo
docker exec -it mon_container sh</code></pre>
  </div>

  <div class="section">
    <h2>5. Nettoyage : containers, images, système</h2>

    <h3>Supprimer un container / une image</h3>
    <pre><code>docker rm mon_container
docker rmi mon_image</code></pre>

    <h3>Tout nettoyer (dangereux)</h3>
    <pre><code>docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)</code></pre>

    <h3>Prune (nettoyage intelligent)</h3>
    <pre><code>docker system prune</code></pre>
  </div>

  <div class="section">
    <h2>6. Docker Compose (si utilisé)</h2>

    <pre><code>docker compose up -d        # lancer en arrière-plan
docker compose down         # arrêter et supprimer les containers
docker compose up -d --build  # rebuild + relance</code></pre>
  </div>

  <div class="section">
    <h2>7. Copie de fichiers</h2>

    <h3>Host → Container</h3>
    <pre><code>docker cp ./fichier.txt mon_container:/app/</code></pre>

    <h3>Container → Host</h3>
    <pre><code>docker cp mon_container:/app/logs.txt ./</code></pre>
  </div>

  <div class="section">
    <h2>8. Inspecter</h2>

    <pre><code>docker inspect mon_container
docker inspect mon_image</code></pre>
  </div>
</body>
</html>
`;


# To Clean
$ docker image ls

1. Démarrer les containers
docker-compose up -d

2. Trouver le nom du container Thingworx
docker ps

3. Voir les logs et version
docker logs <nom_du_container> | grep "ThingWorx Platform version"

## Ce que tu dois faire maintenant :

Pour lire les logs (et ainsi voir la version et l’instance ID) :

`docker logs twx91-platform-1 | grep "ThingWorx Platform version"`

Tu peux aussi élargir la recherche (pour voir plus d’infos) :

`docker logs twx91-platform-1 | grep -i "version"`

Ou juste :

`docker logs twx91-platform-1`

puis faire défiler dans le terminal pour voir les premières lignes de démarrage où la version est affichée.



# Séance : Débuter avec Docker Desktop
Intervenant : Informatique sans Complexes


## Introduction
Pour lancer un conteneur, on part d'une image
Une image c'est le fichier qui contient tout ce qu'il faut pour démarrer ton conteneur

Il en existe des publiques mais aussi des privés

Répository

Docker vient du monde Linux, donc tout est faisable sur ligne de commande


Exercice :
Utilisation d'une image publique du serveur Apache

## Objectif du cours

- Vérifier la version de Docker
- Lancer un container
- Vérifier les container qui fonctionnent
- Arrêter un container
- Relancer un container arrêter
- Détruire un container

## Application


`$ Docker`
`$ Docker --version`

### 1 - Récupérer l'image en ligne :
https://hub.docker.com/_/httpd

### 2 - Parametrer le conteneur

Nous allons devoir maper des ports du conteneur à des ports de notre PC pour pouvoir y acceder

`$ docker run -p 80:80 httpd`
80 pour le port local
80 pour le port à l'intérieur du conteneur



# Séance : Contenu d'un Conteneur
Intervenant : Charles Gepetto
## 1. Installation Docker Desktop

### 🟦 Windows

1. Vérifie que tu es sur **Windows 10 64-bit Pro/Enterprise** ou **Windows 11**.
    
    - Pour Windows Home → il faut activer **WSL2**.
        
2. Télécharge **Docker Desktop** : [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
    
3. Installe en laissant les options par défaut.
    
4. Redémarre ton PC si demandé.
    
5. Vérifie dans PowerShell :
    
    ```
    docker --version
    docker run hello-world
    ```
    

### 🍏 macOS

1. Vérifie ta version macOS (Monterey, Ventura ou +).
    
2. Télécharge Docker Desktop pour Mac (Intel ou Apple Silicon M1/M2 selon ton processeur).
    
3. Ouvre le `.dmg`, glisse Docker dans Applications.
    
4. Lance Docker Desktop (une petite baleine 🐳 apparaît dans la barre du haut).
    
5. Vérifie dans le terminal :
    
    ```
    docker --version
    docker run hello-world
    ```
    

### 🐧 Linux (Ubuntu exemple)

1. Désinstalle les anciennes versions si besoin :
    
    ```
    sudo apt-get remove docker docker-engine docker.io containerd runc
    ```
    
2. Installe les paquets nécessaires :
    
    ```
    sudo apt-get update
    sudo apt-get install ca-certificates curl gnupg lsb-release
    ```
    
3. Ajoute la clé GPG Docker :
    
    ```
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker.gpg
    ```
    
4. Ajoute le dépôt officiel :
    
    ```
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
    
5. Installe Docker :
    
    ```
    sudo apt-get update
    sudo apt-get install docker-ce docker-ce-cli containerd.io
    ```
    
6. Vérifie :
    
    ```
    docker --version
    docker run hello-world
    ```
    

---

	## 3. Fiche A4 – Checklist + Commandes essentielles ✅

### 📝 Checklist rapide

-  Installer Docker Desktop
    
-  `docker --version`
    
-  `docker run hello-world`
    
-  Créer un projet + `Dockerfile`
    
-  `docker build -t mon-app .`
    
-  `docker run -p 3000:3000 --name mon-app -d mon-app`
    
-  Vérifier sur `http://localhost:3000`
    
-  `docker logs -f mon-app`
    
-  `docker exec -it mon-app /bin/sh`
    
-  Utiliser `docker-compose up -d` pour multi-services
    

### 📌 Commandes principales

- **Lister images** → `docker images`
    
- **Lister conteneurs en cours** → `docker ps`
    
- **Lister tous les conteneurs** → `docker ps -a`
    
- **Arrêter un conteneur** → `docker stop nom`
    
- **Supprimer un conteneur** → `docker rm nom`
    
- **Supprimer une image** → `docker rmi nom:tag`
    
- **Nettoyer tout** → `docker system prune -a` (⚠️ supprime images inutilisées)

## 2. Nouveau projet

Crée un dossier `my-docker-app` avec cette structure :

```
my-docker-app/
│── server.js
│── package.json
│── Dockerfile
│── .dockerignore
│── docker-compose.yml
```
Tu as un dossier `my-docker-app/` qui contient 5 types de fichiers :
- **`server.js`** → le code du serveur (logique de ton appli).
- **`package.json`** → décrit ton projet Node.js et ses dépendances.
- **`Dockerfile`** → explique à Docker comment construire une image de ton appli.
- **`.dockerignore`** → dit à Docker quels fichiers il doit ignorer (comme `.gitignore`).
- **`docker-compose.yml`** → permet de lancer plusieurs services (ton app et une base MySQL).

👉 Ensemble, ces fichiers forment un **mini projet complet** : une application web + un environnement Docker.

---

## 🟦 3. `server.js` — le serveur web

```js
const express = require("express"); // On importe Express (framework Node)
const app = express();              // On crée une appli Express
const PORT = 3000;                  // Port de ton serveur

// Route GET sur "/"
app.get("/", (req, res) => {
  res.send("🚀 Bonjour depuis Docker !"); // Réponse envoyée au navigateur
});

// On démarre le serveur
app.listen(PORT, () => {
  console.log(`Serveur en marche sur http://localhost:${PORT}`);
});
```

➡️ Ça veut dire : quand tu vas sur `http://localhost:3000`, tu reçois le texte.

🔧 **Si tu veux une page HTML/CSS** :

1. Crée un dossier `public/` avec `index.html` et `style.css`.
2. Modifie `server.js` comme ça :

```js
const express = require("express");
const app = express();
const PORT = 3000;

// On dit à Express de servir le dossier public
app.use(express.static("public"));

app.listen(PORT, () => {
  console.log(`Site dispo sur http://localhost:${PORT}`);
});
```

3. Mets ton HTML/CSS dans `public/`.  
    👉 Résultat : ton serveur affichera une vraie page web.
    

---

## 🟦 4. `package.json` — description du projet

```json
{
  "name": "my-docker-app",
  "version": "1.0.0",
  "description": "Petit serveur Node.js dans Docker",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

➡️ Il dit :

- "mon projet s’appelle `my-docker-app`"
- "quand je tape `npm start`, ça lance `node server.js`"
- "j’ai besoin d’**express** pour tourner"

---

## 🟦 5. `Dockerfile` — recette pour Docker

```dockerfile
FROM node:18           # On part d’une image officielle Node.js
WORKDIR /app           # On crée un dossier de travail
COPY package*.json ./  # On copie package.json
RUN npm install        # On installe les dépendances
COPY . .               # On copie tout le reste
EXPOSE 3000            # On dit à Docker qu’on écoute sur le port 3000
CMD ["npm", "start"]   # Commande exécutée au démarrage
```

➡️ Ce fichier est **le plan** pour construire une image qui contient ton serveur.

---

## 🟦 6. `.dockerignore`

```
node_modules
npm-debug.log
Dockerfile
docker-compose.yml
```

➡️ On dit à Docker de **ne pas copier** certains fichiers (car inutiles ou trop lourds).  
Exemple : `node_modules` sera regénéré dans le conteneur → donc inutile de l’envoyer.

---

## 🟦 6. `docker-compose.yml` — orchestration

```yaml
services:
  web:
    build: .                # Construit l’image depuis ton Dockerfile
    ports:
      - "3000:3000"         # Mappe le port 3000 du conteneur -> 3000 de ton PC
    volumes:
      - .:/app              # Monte ton code local dans /app (pratique en dev)
      - /app/node_modules   # Garde node_modules du conteneur
    environment:
      - NODE_ENV=development

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: myappdb
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```

➡️ Ici tu déclares **deux services** :

1. `web` → ton serveur Node.js (construit depuis ton Dockerfile).
    
2. `db` → une base de données MySQL, qui tourne en parallèle.
    

---

## 🟦 7. Comment tout tourne ensemble

- `docker-compose up -d` → démarre `web` et `db`.
- Ton code local (`my-docker-app/`) est monté dans le conteneur grâce à `volumes`.
- Tu peux donc modifier ton `server.js` sans reconstruire l’image à chaque fois.
- `http://localhost:3000` → ton serveur Node.
- Port `3306` → MySQL dispo pour ton app (si tu ajoutes un client).


---

## 🟦 8. Comment modifier pour un site HTML/CSS

👉 Exemple : tu veux afficher une page `index.html` avec du CSS.

1. Crée un dossier `public/` :
    

```
my-docker-app/
│── public/
│   ├── index.html
│   ├── style.css
│── server.js
│── package.json
│── Dockerfile
│── .dockerignore
│── docker-compose.yml
```

2. `index.html`
    

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Mon site dans Docker</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>🚀 Bonjour depuis Docker !</h1>
  <p>Ceci est une vraie page HTML/CSS servie par Express.</p>
</body>
</html>
```

3. `style.css`
    

```css
body {
  font-family: Arial, sans-serif;
  background-color: #f0f0f0;
  text-align: center;
  padding-top: 50px;
}
h1 {
  color: darkblue;
}
```

4. `server.js` (mis à jour) :
    

```js
const express = require("express");
const app = express();
const PORT = 3000;

// Sert automatiquement les fichiers dans /public
app.use(express.static("public"));

app.listen(PORT, () => {
  console.log(`Site dispo sur http://localhost:${PORT}`);
});
```

👉 Résultat : quand tu relances `docker-compose up -d`, tu auras un vrai site web.

---

✨ Résumé :
- `server.js` = cerveau de ton app.
- `package.json` = carnet d’identité.
- `Dockerfile` = plan de construction de ton conteneur.
- `docker-compose.yml` = chef d’orchestre pour lancer plusieurs services.
- Tu peux facilement passer d’un texte brut à une page web en ajoutant `/public`.






# To Clean
$ docker image ls

1. Démarrer les containers
docker-compose up -d

2. Trouver le nom du container Thingworx
docker ps

3. Voir les logs et version
docker logs <nom_du_container> | grep "ThingWorx Platform version"

## Ce que tu dois faire maintenant :

Pour lire les logs (et ainsi voir la version et l’instance ID) :

`docker logs twx91-platform-1 | grep "ThingWorx Platform version"`

Tu peux aussi élargir la recherche (pour voir plus d’infos) :

`docker logs twx91-platform-1 | grep -i "version"`

Ou juste :

`docker logs twx91-platform-1`

puis faire défiler dans le terminal pour voir les premières lignes de démarrage où la version est affichée.




Noah JACOB, développer

# 1. Découverte
## 1. C'est quoi Docker
Conteneurisation

Fonctionnement Classique
On a notre machine OS et on download App/App/App
sauf qu'elles dépendent du système
et des fois on ne peut en télécharger qu'une seule

Fonctionnement avancé
Système d'exploitation
VMM : Virtual Machine Monitor
ça va simuler un OS par app
génial mais très lourd

Fonctionnement Docker
Système d'exploitation OS
Docker
App/App/App

Pk Docker ? Super simple
on peut gérer chaque application
ça règle le problème d'environnement

les inconvénients :
ça va être compliqué pour un gros projet
les bases de données
les logs


## 3. Comment ça fonctionne Docker
**La cuisine**
les images sont **les recettes** : template du conteneur, elles peuvent être publiques, privées
EN partant de la recette, on peut faire des **plats** : le **docker** 
des volumes sont les réfligérateurs
	les volumes bindements : permet de partager des fichiers avec l'hôte

**Le menu** : Docker compose

## 4. Docker Desktop





# 2. Mise en Pratique

# 3. Approfondissement






Persona : [[Isaac Nowill]]
Date : 20-04-2026
Tags : #sketch #formation #cours


Jérémy ANGULO

Cours : se démerder, trouver des solutions par soit même

1. Java
2. Electron
3. Projet
4. Projet
5. Projet

Il va falloir s'occuper du site gestionnaire aussi



# 2026-04-21

git fetch
git reset --hard origin/main


Page 1 : HomePage
**Page 2 : Note (Natanael)**
**Page 3 : Kanban (Natanael)**
Page 4 : Calendar
Page 5 : AdvancedSearch





# Sources :

Drive du cours :
https://drive.google.com/drive/u/1/folders/1WpDW4w3c0SCRxRSEhAzF9H83X_AywnbC

Dépot git du projet final avec Soulayman :
https://github.com/Soulayman-A/Aura





export default function Page() {

  return (

    <main

      contentEditable

      suppressContentEditableWarning

      className="min-h-screen px-100 py-10 focus:outline-none prose prose-neutral max-w-none"

    >

      Commencez à écrire ici...

    </main>

  );

}



          <a
            className="flex h-12 w-full items-center justify-center rounded-full border border-solid border-black/[.08] px-5 transition-colors hover:border-transparent hover:bg-black/[.04] dark:border-white/[.145] dark:hover:bg-[#1a1a1a] md:w-[158px]"
            href="/notePage"
          >
            Note Page
          </a>





barre d'outils :
- B : bold
- I : italic
- U : underligned
- S : barré
- H : dropdown pour choisir la taille du text H1-H6

Je veux que la barre d'outils soit située en bas sur un rectangle


utiliser le local storage, avec un ID


on va réadapter le contenu de la barre d'outil :
- Titre "FORMAT"
- Bouton : "B" en gras - bold
- Bouton : "I" en italic - italic
- Bouton : "U" souligné - underligned
- Bouton : "S" barré - barré
- Titre "BLOC"
- Bouton : "H" - dropdown pour choisir la taille du text (H1 : 90px ; H2 : 70px ; H3 : 50px ; H4 : 30px)
- Bouton : création d'une liste
- Bouton : mise en place d'un bloc de code
- Bouton : ajout d'un séparateur de type ---
- Titre "CALLOUT"
- Bouton checkbox : [x]




Avancement :
Jour 1 :
- Création de l’architecture du projet et push du front et back sur le git
- mise en place de l'environnement
- création du désign du projet

Jour 2 :

- Mise en place des pages AccueilPage, CalendarPage, NotePage
- début de la création des services fronts


Jour 3 :

Jour 4 :



requête API pour Jules




TasksPage.tsx, il faut faire une page de style kanban
Créer un écran Kanban, ce n’est pas juste afficher trois colonnes.  
Un vrai tableau Kanban implique **des fonctionnalités précises**, côté UX comme côté logique.

Voici **la liste complète et réaliste** des fonctionnalités à prévoir pour un écran Kanban moderne.
**1. Structure du tableau**
- Colonnes (ex : À faire, En cours, Terminé)
- Possibilité d’ajouter, renommer ou supprimer une colonne
- Ordre des colonnes modifiable (drag & drop)
**2. Gestion des cartes (les tâches)**
- Création d’une carte
- Édition d’une carte (titre, description, tags…)
- Suppression d’une carte
- Déplacement d’une carte entre colonnes (drag & drop)
- Réorganisation des cartes dans une même colonne
**3. Interaction utilisateur**
- Drag & drop fluide (ex : via React DnD ou dnd-kit)
- Animation lors du déplacement
- Indicateur visuel de la zone où la carte va tomber
- Hover states (mettre en avant la carte sélectionnée)
🧠 **4. Données et logique**
- Sauvegarde automatique des modifications (local ou API)
- Mise à jour en temps réel si plusieurs utilisateurs (optionnel)
- Gestion des IDs uniques pour cartes et colonnes
- Validation des données (titre obligatoire, etc.)
**5. UI / UX**
- Design clair et lisible
- Couleurs par colonne ou par tag
- Icônes pour ajouter une carte ou une colonne
- Menu contextuel sur une carte (modifier, dupliquer, supprimer)
- Indicateur du nombre de cartes par colonne
**6. Fonctionnalités avancées (optionnelles mais utiles)**
- Recherche / filtrage des cartes
- Tags / labels colorés
- Priorité (haute, moyenne, basse)
- Date limite / deadline
- Assignation à un utilisateur
- Checklist dans une carte
- Upload de fichiers dans une carte
- Historique des actions (log)
**8. Ce qui est indispensable pour une première version (MVP)**
Si tu veux aller vite, voici le strict minimum :
- 3 colonnes fixes
- Ajouter une carte
- Modifier une carte
- Supprimer une carte
- Drag & drop entre colonnes
- Sauvegarde locale ou API


CalendarPage.tsx

SearchPage.tsx

ArchivePage.tsx



étape suivante, ce qu'il faut c'est qu'il y ai un échange entre components/Pages/NotePage.tsx et entre components/NoteMenu.tsx, je veux que chaque titre (Titre 1, Titre 2 ...) qui est défini dans la zone de texte apparaisse comme une liste dans le bloc 1 :
      {/* Bloc 1 */}
      <div className="bg-[var(--surface)] border shadow-md rounded-l p-4">
        <h3 className="text-sm font-semibold text-zinc-600 mb-2">SOMMAIRE</h3>
        <p className="text-xs text-zinc-500">Contenu du bloc 1</p>
      </div>


hello





Pour l'oral :
présentation de 5min
montrer fonctionnelle : 2min

10min de questions
- compréhension de code






**hello**




Bruxelle
