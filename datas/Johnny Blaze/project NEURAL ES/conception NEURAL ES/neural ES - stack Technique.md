



## Frontend

### Vue Router

- Sert à gérer les pages / écrans dans l’application SPA Vue.
- Dans ce projet, il contrôle la navigation entre les routes comme [/login](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html), `/dashboard`, etc.
- Exemple : [index.ts](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) définit les routes publiques et protégées.

### Pinia

- C’est le store global de l’application Vue.
- Il centralise l’état (utilisateur connecté, token, préférences, etc.).
- Ici, [auth.store.ts](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) stocke l’état d’authentification et les actions de login/logout.

### Three.js
- Bibliothèque de rendu 3D dans le navigateur.
- Utilisée pour afficher des visualisations graphiques avancées, probablement des vues de cerveau ou des interfaces 3D dans le frontend.
- Présent dans [package.json](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html), donc le projet a prévu du rendu 3D côté UI.

### uPlot

- Librairie de graphiques très légère et performante.
- Idéale pour tracer des séries temporelles comme des signaux EEG.
- Dans ce projet, elle sert à afficher des courbes de données physiologiques ou des mesures de fatigue.

### Axios

- Client HTTP pour faire des requêtes vers le backend.
- Sert à appeler les API FastAPI : login, refresh, données EEG, résultats, etc.
- Exemple : [http.ts](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) et [auth.api.ts](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html).

---

## Backend

### Python

- Langage principal du backend et de l’application desktop Python.
- Facile pour le calcul scientifique, le traitement de signal (EEG), et la création d’API.
- Le backend Python gère la logique métier, l’authentification, le traitement EEG, et la base de données.
### FastAPI

- Framework Python pour construire des API rapides et asynchrones.
- Fournit les endpoints REST et WebSocket du projet.
- Dans ce dépôt, [main.py](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) crée l’application FastAPI et enregistre les routes [/auth](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html), `/organisations`, `/eeg`, etc.

### SQLAlchemy

- ORM Python pour parler à la base de données sans écrire SQL partout.
- Gère les modèles de données, les sessions, et les requêtes SQL de manière orientée objet.
- Ici, [models](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) contient les tables et [repositories](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) les accès aux données via SQLAlchemy.

---

## Conclusion simple

- `Vue Router` = navigation entre pages.
    
- `Pinia` = état global de l’appli web.
    
- `Three.js` = affichage 3D.
    
- `uPlot` = graphiques de données rapides.
    
- `Axios` = communication HTTP avec le backend.
    
- `Python` = langage serveur + desktop.
    
- [FastAPI](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/7e7950df89/resources/app/out/vs/code/electron-browser/workbench/workbench.html) = framework web/API pour exposer les services.
    
- `SQLAlchemy` = gestion de la base de données en Python.