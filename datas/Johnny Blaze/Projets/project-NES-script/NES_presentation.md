
# NeuralES — Document fonctionnel et technique

  

## 1. Présentation générale

  

NeuralES est une plateforme de traitement et d'analyse de signaux EEG destinée à estimer la fatigue mentale. Le projet est multi-plateforme :

  

- `backend` : API Python FastAPI + traitement EEG + persistance PostgreSQL.

- `neurales-web` : frontend Vue 3 + Vite, avec packaging Tauri pour Desktop.

- `desktop` : application native Python / PySide6.

- `neurales-mobile` : application mobile Expo / React Native.

- `docs` : documentation technique et guides.

  

L'objectif principal est de collecter, traiter et afficher des données EEG, d'estimer un score de fatigue, et d'exposer une interface pour les utilisateurs médicaux et patients.

  

---

  

## 2. Architecture globale

  

### 2.1 Vue d'ensemble

  

1. **Frontend web/mobile/desktop** appelle le **backend FastAPI** via HTTP/REST et WebSocket.

2. **Backend** orchestre l'authentification, la gestion des organisations, des patients, des dispositifs, des sessions et des métriques EEG.

3. **Traitement EEG** est effectué côté backend via `MNE` et `NumPy`.

4. **Stockage** : PostgreSQL pour les données métier et tokens de rafraîchissement.

5. **Tauri** sert à emballer la webapp en application desktop native (`neurales-web/src-tauri`).

  

---

  

## 3. Détail par composant

  

### 3.1 Backend (`backend`)

  

#### 3.1.1 Structure principale

  

- `backend/app/main.py`

  - Point d'entrée FastAPI.

  - Configure les middlewares CORS.

  - Monte les routes `auth`, `organisations`, `eeg`, `acquisition`, `patients`, `results`, `devices`, `analytics`, `health`.

  

- `backend/app/config/settings.py`

  - Définition de la configuration centralisée.

  - Variables d'environnement : DB, JWT, refresh cookie, CORS, paramètres EEG.

  

- `backend/app/data/db.py`

  - Création du moteur SQLAlchemy.

  - `SessionLocal` et dépendance FastAPI `get_db()`.

  

- `backend/app/core/eeg_processor.py`

  - Charge les fichiers `.edf` via MNE.

  - Calcule la puissance de bande Theta/Alpha en FFT.

  - Génère un score de fatigue normalisé 0–100.

  

- `backend/app/api/routes/`

  - Contient les endpoints métier du backend.

  

- `backend/requirements.txt`

  - Liste des dépendances : FastAPI, Uvicorn, SQLAlchemy, MNE, NumPy, python-jose, passlib, psycopg2, etc.

  

---

  

#### 3.1.2 Endpoints principaux

  

##### 3.1.2.1 Authentification

  

- `POST /auth/login`

  - Authentifie un utilisateur métier.

  - Vérifie l'email + mot de passe via hash PBKDF2.

  - Retourne un access token JWT.

  - Émet un refresh token stocké dans un cookie HTTP-only.

  

- `POST /auth/refresh`

  - Rafraîchit le token d'accès via le cookie de refresh.

  - Invalide l'ancien refresh token et en crée un nouveau.

  

- `POST /auth/logout`

  - Révoque le refresh token et supprime le cookie.

  

- `GET /auth/me`

  - Renvoie les informations de l'utilisateur connecté.

  

- `POST /auth/patient-login`

  - Authentification patient via nom/prénom/date de naissance + mot de passe.

  - Retourne un token JWT de type `patient_access`.

  

- `GET /auth/patient/me`

  - Renvoie le profil patient depuis le token patient.

  

##### 3.1.2.2 Organisations

  

- `POST /organisations`

- `GET /organisations`

- `GET /organisations/{id}`

- `PATCH /organisations/{id}`

- `DELETE /organisations/{id}`

  

Ces routes utilisent des cas d'utilisation métier (`application/use_cases/*.py`) pour séparer la logique.

  

##### 3.1.2.3 Acquisition

  

- `POST /acquisition/start`

  - Démarre une session d'acquisition EEG.

  - Crée une session en base et initialisation de l'état `active_sessions` en mémoire.

  

- `POST /acquisition/stop`

  - Arrête la session d'acquisition.

  - Met à jour l'enregistrement de la session en base.

  

- `GET /acquisition/{session_id}/live`

  - Retourne l'état en temps réel d'une session.

  

##### 3.1.2.4 EEG

  

- `GET /eeg/datasets`

  - Liste les jeux de données EEG disponibles localement.

  

- `WS /eeg/stream`

  - Stream WebSocket temps réel.

  - Calcule la fatigue toutes les `chunk_seconds`.

  - Utilise un fichier EDF local : `sleep_edf/SC4001E0-PSG.edf` ou `eegmat`.

  

##### 3.1.2.5 Patients / Sessions / Dispositifs

  

- `POST/GET/PUT/DELETE /patients`

- `POST/GET/PUT/DELETE /results`

- `POST/GET/PUT/DELETE /devices`

  

Ces routes sont protégées par JWT et vérifient l’organisation de l’utilisateur.

  

##### 3.1.2.6 Analytics

  

- `GET /analytics/sessions/{session_id}/quality`

- `GET /analytics/sessions/{session_id}/eeg`

- `GET /analytics/sessions/{session_id}/fatigue-score`

- `GET /analytics/patients/{patient_id}/history`

- `GET /analytics/sessions/{session_id}/alerts`

  

Ces routes fournissent des vues analytiques sur les sessions en cours ou passées.

  

##### 3.1.2.7 Healthcheck

  

- `GET /health`

  - Vérifie la connectivité à la base de données.

  

---

  

#### 3.1.3 Modèles et persistance

  

- `app/data/models/` contient les modèles SQLAlchemy.

  

- `UserModel`

  - `t_utilisateur` : utilisateur métier.

  - Champs : `user_id`, `nom`, `prenom`, `email`, `etat_compte`, `organisation_id`, `password_hash`.

  

- `PatientModel`

  - `t_patient` : fiches patients.

  - Champs : `patient_id`, `identifiant_interne`, `nom`, `prenom`, `date_naissance`, `numero_securite_sociale`, `sexe`, `service`, `medecin_referent`, `password_hash`, etc.

  - Supporte `service_id`, `medecin_referent_id`, `deleted_at` pour soft delete.

  

- `RefreshTokenModel`

  - `t_refresh_token` : refresh tokens JWT stockés et révoqués.

  

- Repositories : `UserRepository`, `PatientRepository`, `RefreshTokenRepository`, `SessionRepository`, `DeviceRepository`, `OrganisationRepositorySQLImpl`, etc.

  - Ils encapsulent les opérations DB SQLAlchemy.

  

- `application/use_cases/`

  - Exemples : `create_organisation`, `get_organisation`, `list_organisations`, `update_organisation`, `delete_organisation`.

  - Permettent d’isoler la logique métier de l’API.

  

---

  

#### 3.1.4 Traitement EEG

  

- `backend/app/core/eeg_processor.py`

  - Charge le fichier EDF.

  - Sélectionne des canaux EEG.

  - Calcule la FFT et la puissance de bande Theta/Alpha.

  - Produit un score de fatigue.

  

- Algorithme principal :

  1. Charger EDF via MNE.

  2. Sélectionner canaux (`Fpz-Cz`, `Pz-Oz`, ou `EEG Fz` / `EEG Pz`, etc.).

  3. Appliquer une fenêtre de Hanning.

  4. Calculer la puissance spectrale du signal.

  5. Calculer ratio Theta / Alpha.

  6. Normaliser sur 0–100 selon `fatigue_ratio_min` / `max`.

  

- `backend/app/api/routes/eeg.py` utilise ce processor pour streamer en continu via WebSocket.

  

---

  

#### 3.1.5 Exécution

  

- `backend/run.ps1` / `backend/run_with_plink.ps1`

  - Créent/activent le venv.

  - Lancement de `python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`.

  - `run_with_plink.ps1` ouvre un tunnel SSH vers PostgreSQL.

  

- `README.md` explique le démarrage rapide.

  

---

  

### 3.2 Frontend web (`neurales-web`)

  

#### 3.2.1 Structure

  

- `src/main.ts`

  - Initialise Vue et Pinia.

  - Monte le routeur.

  

- `src/App.vue`

  - Choisit le layout selon la route (`AuthLayout` pour `/login`, `MainLayout` sinon).

  - Démarre un worker de synchronisation.

  

- `src/router/index.ts`

  - Définit la navigation SPA.

  - Routes principales : `/login`, `/acquisition`, `/results`, `/dashboard`, `/devices`, `/patients`, etc.

  - Protection des routes : redirige vers `/login` si non authentifié.

  

- `src/stores/auth.store.ts`

  - Store Pinia pour l’authentification.

  - Gère `login`, `refresh`, `fetchMe`, `logout`.

  - Stocke le token d’accès en mémoire et dans `localStorage` pour Tauri.

  

- `src/api/http.ts`

  - Instance Axios avec `baseURL` et `withCredentials`.

  - Intercepteur de requêtes pour ajouter le Bearer token.

  - Intercepteur de réponses pour gérer les 401.

  

- `src/api/auth.api.ts`

  - Abstraction de l’authentification.

  - En mode web, appelle le backend `/auth`.

  - En mode Tauri, invoque les commandes Rust `desktop_login`, `desktop_refresh`, `desktop_me`, `desktop_logout`.

  

- `src/pages/` et `src/layouts/`

  - Pages de l’application métier : acquisition, patients, résultats, dashboard, demo.

  - Layout principal avec barre de navigation.

  

- `src/services/`

  - Contient des services transverses. Exemple: `sync.worker` dans `App.vue`.

  

#### 3.2.2 Technos utilisées

  

- `Vue 3` + `Vite`.

- `Pinia` pour l’état.

- `Vue Router` pour la navigation SPA.

- `Axios` pour communiquer avec le backend.

- `uPlot` pour tracer les données EEG (performance graphique).

- `Three.js` pour rendu 3D (indique des visualisations avancées, potentiellement cerveau/sonde).

- `@tauri-apps/api` pour Tauri desktop.

  

#### 3.2.3 Tauri

  

- `src-tauri/tauri.conf.json`

  - Configure l’URL de dev et le dossier `frontendDist`.

  - Permet de lancer la webapp dans une fenêtre native.

  

- `src-tauri/src/lib.rs`

  - Expose les commandes Tauri.

  - Initialise `AppState`.

  

- `src-tauri/src/controllers/auth_controller.rs`

  - Commandes Tauri pour l’auth desktop local.

  

- `src-tauri/src/services/auth_service.rs`

  - Auth locale Tauri.

  - Utilise des identifiants codés (`admin@neurales.com` / `admin123`).

  - Stocke l’utilisateur en mémoire et renvoie un token local.

  

Cette partie sert à créer une version desktop native de la webapp, mais elle est distincte du backend central.

  

---

  

### 3.3 Application desktop Python (`desktop`)

  

#### 3.3.1 Structure

  

- `desktop/app/main.py`

  - Point d’entrée Qt.

  - Charge le style QSS.

  - Ouvre `LoginWindow`.

  

- `desktop/app/pages/*.py`

  - Pages UI : login, dashboard, patients, sessions, résultats, administration.

  

- `desktop/app/session.py`

  - Stocke le token JWT en mémoire.

  - Ajoute le header Authorization aux requêtes.

  

- `desktop/app/ressources/`

  - Contient thème `theme.qss` et HTML/ressources UI.

  

#### 3.3.2 Authentification

  

- `desktop/app/pages/login.py`

  - Envoie un POST vers `http://127.0.0.1:8000/auth/login`.

  - Récupère le `access_token` et le stocke via `session.set_token`.

  - Toutes les requêtes suivantes ajoutent `Authorization: Bearer <token>`.

  

#### 3.3.3 API consommées

  

- `auth/login` pour se connecter.

- `patients` pour gérer les dossiers patients.

- `devices` / `results` selon les pages.

- `acquisition` pour démarrer/arrêter les sessions.

  

Ce client desktop dépend du backend Python pour l’API métier.

  

---

  

### 3.4 Application mobile (`neurales-mobile`)

  

#### 3.4.1 Structure

  

- `app/` : pages et routing Expo Router.

- `src/api/` : client Axios et endpoints.

- `src/store/` : état d’authentification avec `zustand`.

  

#### 3.4.2 Authentification

  

- `src/api/auth.ts`

  - `patientLogin()` appelle `POST /auth/patient-login`.

  - `getPatientMe()` appelle `GET /auth/patient/me`.

  

- `src/store/auth.ts`

  - Sauvegarde le token dans `expo-secure-store`.

  - Charge le token au démarrage.

  

Cette appli est conçue pour les patients, pas pour les utilisateurs métier.

  

#### 3.4.3 API consommées

  

- `POST /auth/patient-login`

- `GET /auth/patient/me`

- `GET /auth/patient/results`

- `GET /auth/patient/results/{id}`

  

---

  

## 4. Diagramme de flux fonctionnel

  

1. **Utilisateur métier**

   - Se connecte via frontend web ou desktop Python.

   - Le frontend appelle `POST /auth/login`.

   - Backend vérifie `UserRepository` et renvoie JWT.

   - Frontend utilise JWT pour toutes les requêtes protégées.

  

2. **Patient**

   - Se connecte via appli mobile.

   - Mobile appelle `POST /auth/patient-login`.

   - Backend vérifie `PatientRepository` et renvoie un token patient.

  

3. **Acquisition EEG**

   - L’utilisateur métier démarre une session : `POST /acquisition/start`.

   - Backend crée une session DB et la marque active.

   - Client Web se connecte au WebSocket `WS /eeg/stream`.

   - Backend lit un EDF, calcule la fatigue, envoie des paquets JSON.

  

4. **Analyse / Dashboard**

   - Le frontend appelle `GET /analytics/...`.

   - Backend retourne des métriques, score de qualité, données EEG simulées.

  

---

  

## 5. Technologie par composant

  

### 5.1 Frontend

  

- **Vue 3** : framework UI.

- **Vite** : bundler et dev server.

- **Pinia** : store global.

- **Vue Router** : navigation SPA.

- **Axios** : communication HTTP.

- **uPlot** : graphiques timeseries.

- **Three.js** : rendu 3D avancé.

- **Tailwindcss** : utilitaires CSS.

- **Tauri** : packaging desktop natif.

  

### 5.2 Backend

  

- **Python 3.9+** : langage serveur.

- **FastAPI** : framework web asynchrone.

- **Uvicorn** : serveur ASGI.

- **SQLAlchemy 2.x** : ORM.

- **PostgreSQL** : base de données.

- **MNE** : traitement EEG.

- **NumPy** : calcul scientifique.

- **python-jose** : JWT.

- **passlib** : hashing passwords.

  

---

  

## 6. Sécurité et stockage

  

### 6.1 Authentification

  

- Backend métier : token JWT d'accès + refresh cookie.

- Patient : token JWT `patient_access` envoyé par header.

- Desktop Python : utilise le backend pour login.

- Tauri Desktop (web packaged) : possède une auth locale distincte en Rust.

  

### 6.2 Stockage

  

- Base principale : PostgreSQL.

- Tokens refresh : table `t_refresh_token`.

- Sessions live : état en mémoire `active_sessions` dans `acquisition.py`.

- Fichiers EEG : stockés localement dans `backend/app/data/sleep_edf` / `eegmat`.

  

---

  

## 7. Lancement et exécution

  

### 7.1 Backend

  

```powershell

cd backend

python -m venv venv

venv\Scripts\Activate.ps1

pip install -r requirements.txt

Copy-Item .env.example .env

python -m uvicorn app.main:app --reload

```

  

OU via script:

  

```powershell

cd backend

.\run.ps1

```

  

### 7.2 Web

  

```powershell

cd neurales-web

npm install

npm run dev

```

  

### 7.3 Desktop Python

  

```powershell

cd desktop

.\run.ps1

```

  

### 7.4 Mobile

  

```bash

cd neurales-mobile

npm install

npm run web

```

  

---

  

## 8. Notes importantes

  

- Le mode Tauri desktop embarque un service local Rust distinct du backend.

- Les identifiants codés dans `neurales-web/src-tauri/src/services/auth_service.rs` sont uniquement pour démonstration.

- En production, il faut activer `AUTH_COOKIE_SECURE=True` et remplacer les secrets dans `.env`.

- Le streaming EEG repose sur des fichiers EDF locaux, pas sur un casque réel dans le code.

  

---

  

## 9. Points d'amélioration

  

- Ajouter des tests unitaires / d'intégration.

- Clarifier la séparation entre `desktop` Python natif et Tauri desktop.

- Externaliser le service d'authentification Tauri si besoin d'un fonctionnement desktop réel.

- Ajouter un vrai stockage d'historique EEG et un modèle de session plus complet.

  

---

  

## 10. Arborescence synthétique

  

- `backend/` : API métier + EEG.

  - `app/main.py`, `app/config/settings.py`, `app/data/db.py`, `app/core/eeg_processor.py`.

  - `app/api/routes/*.py` : endpoints.

  - `app/data/models/*` : SQLAlchemy.

  - `app/data/repositories/*` : accès DB.

  - `app/application/use_cases/*` : logique métier.

  

- `neurales-web/` : frontend web + Tauri desktop.

  - `src/main.ts`, `src/App.vue`, `src/router/index.ts`, `src/stores/auth.store.ts`.

  - `src/api/*` : abstraction HTTP.

  - `src-tauri/` : runtime desktop Rust.

  

- `desktop/` : app native Python.

  - `app/main.py`, `app/pages/`, `app/session.py`, `app/ressources/`.

  

- `neurales-mobile/` : client mobile.

  - `app/` pages Expo.

  - `src/api/` Axios.

  - `src/store/` auth with SecureStore.

  

- `docs/` : guides et architecture.

  

---

  

## 11. Conclusion

  

NeuralES est une solution hybride qui combine :

  

- Backend Python / FastAPI pour les données, l'authentification et le traitement EEG.

- Frontend Vue pour l'interface principale.

- Deux formes de desktop : Python natif et Tauri webpack.

- Mobile Expo pour usage patient.

  

Ce document couvre les composants essentiels, les flux d'authentification, les routes API et les modules techniques.