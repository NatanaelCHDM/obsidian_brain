# Retro-documentation de l'architecture NeuralES

  

## 1. Objet du document

  

Ce document reconstitue l'architecture observable du projet NeuralES a partir de son arborescence, de ses points d'entree et de ses scripts de lancement. Il decrit l'etat actuel du depot ; il ne propose pas une architecture cible.

  

L'objectif est de repondre a trois questions :

  

1. Comment le depot est-il decoupe ?

2. Quelle responsabilite porte chaque grande branche ?

3. Comment les applications clientes rejoignent-elles le backend et la base de donnees ?

  

Cette approche permet de distinguer les faits observes dans le code des choix d'architecture deduits de l'organisation des fichiers.

  

## 2. Vue d'ensemble reconstituee

  

NeuralES est un monorepo multi-client. Il regroupe un backend commun et plusieurs interfaces :

  

- `backend/` : API FastAPI, logique applicative, domaine, persistance et traitement EEG ;

- `neurales-web/` : client web Vue 3 avec Vite ;

- `desktop/` : client desktop Python avec PySide6 ;

- `neurales-mobile/` : client mobile Expo / React Native ;

- `neurales-web/src-tauri/` : enveloppe desktop Tauri de l'application web ;

- `docs/` : documentation technique, architecture et retro-documentation ;

- `scripts/` : automatisation et outils de support ;

- fichiers racine : installation, lancement global, schema SQL, CI et conventions.

  

```mermaid

flowchart LR

    Web[neurales-web<br/>Vue 3 / Vite]

    Tauri[neurales-web/src-tauri<br/>Tauri]

    Desktop[desktop<br/>PySide6]

    Mobile[neurales-mobile<br/>Expo / React Native]

    API[backend/app<br/>FastAPI]

    EEG[backend/app/core<br/>Traitement EEG]

    Data[backend/app/data<br/>SQLAlchemy / PostgreSQL]

    Tunnel[Tunnel SSH<br/>PuTTY ou OpenSSH]

  

    Web -->|HTTP REST + WebSocket| API

    Tauri -->|HTTP REST + WebSocket| API

    Desktop -->|HTTP REST + WebSocket| API

    Mobile -->|HTTP REST| API

    API --> EEG

    API --> Data

    Tunnel --> Data

```

  

Le backend est le point de convergence des clients. Les clients ne doivent pas acceder directement aux repositories ou aux modeles SQLAlchemy.

  

## 3. Arborescence significative

  

```text

NeuralES/

├── backend/

│   ├── app/

│   │   ├── api/

│   │   │   ├── routes/       # Endpoints HTTP et WebSocket

│   │   │   └── schemas/      # Contrats d'entree/sortie API

│   │   ├── application/

│   │   │   ├── dtos/         # Objets d'echange applicatifs

│   │   │   ├── exceptions/   # Erreurs applicatives

│   │   │   ├── ports/        # Interfaces vers l'infrastructure

│   │   │   └── use_cases/    # Operations metier

│   │   ├── config/            # Configuration et variables d'environnement

│   │   ├── core/              # Services techniques transversaux

│   │   ├── data/

│   │   │   ├── models/       # Modeles ORM SQLAlchemy

│   │   │   ├── repositories/ # Acces aux donnees

│   │   │   └── sleep_edf/    # Donnees EDF locales

│   │   ├── domain/

│   │   │   └── entities/     # Entites metier

│   │   └── main.py            # Creation de l'application FastAPI

│   ├── migrations/            # Evolutions SQL

│   ├── tests/                 # Tests backend

│   ├── requirements.txt       # Dependances runtime

│   └── run*.ps1 / run.bat     # Demarrage backend et tunnel

├── neurales-web/

│   ├── src/

│   │   ├── api/              # Appels HTTP vers le backend

│   │   ├── components/       # Composants Vue reutilisables

│   │   ├── layouts/          # Structures de pages

│   │   ├── pages/             # Ecrans fonctionnels

│   │   ├── router/            # Navigation

│   │   ├── stores/            # Etat applicatif Pinia

│   │   ├── types/             # Types TypeScript

│   │   └── utils/             # Validations et fonctions partagees

│   ├── src-tauri/             # Packaging Tauri

│   ├── package.json           # Scripts npm et dependances

│   └── vite.config.ts         # Configuration Vite

├── neurales-mobile/

│   ├── app/                   # Routes Expo Router

│   ├── src/api/               # Acces API mobile

│   ├── src/store/             # Etat mobile

│   └── package.json           # Scripts Expo

├── desktop/

│   ├── app/pages/             # Ecrans PySide6

│   ├── app/ui/                # Widgets et vues partagees

│   ├── app/session.py         # Etat de session client

│   └── app/main.py            # Point d'entree desktop

├── docs/                      # Documentation du projet

├── scripts/                   # Automatisation

├── .github/workflows/         # Controle continu

├── setup.ps1                  # Preparation multi-technologies

├── run.bat                    # Lancement backend + web

├── schema.sql                 # Schema initial PostgreSQL

└── CHANGELOG.md               # Historique des evolutions

```

  

Cette arborescence montre une separation par responsabilite et par client, et non un simple regroupement de fichiers par type.

  

## 4. Backend : reconstruction des couches

  

### 4.1 Point d'entree et exposition

  

`backend/app/main.py` construit l'objet `FastAPI`, configure CORS et enregistre les routeurs importes depuis `backend/app/api/__init__.py`.

  

Les routeurs regroupent les contrats exposes :

  

- authentification ;

- organisations ;

- patients ;

- dispositifs ;

- resultats et sessions ;

- acquisition ;

- analytics ;

- EEG ;

- health check.

  

La presence de `eeg_router` dans `app/api/__init__.py`, puis son montage dans l'application FastAPI, montre que le streaming EEG est une interface du backend et non une logique implantee dans les clients.

  

### 4.2 Application et domaine

  

La branche `application/` contient les cas d'utilisation et les ports. Elle represente les operations metier et les interfaces attendues par le coeur applicatif.

  

La branche `domain/` contient les entites metier. Elle est separee de `data/` afin que les objets metier ne dependent pas directement des details SQLAlchemy.

  

Cette separation est coherente avec l'architecture hexagonale documentee dans `backend/ARCHITECTURE.md` :

  

```text

API -> Application -> Domain

              ^

              |

          Data / ports

```

  

Le symbole `^` represente ici une dependance d'implementation : les repositories de `data/` satisfont les ports utilises par l'application.

  

### 4.3 Persistance

  

La branche `data/` regroupe :

  

- `db.py` : creation du moteur et fourniture des sessions SQLAlchemy ;

- `models/` : representation ORM des tables ;

- `repositories/` : operations CRUD et conversions ;

- `sleep_edf/` : ressources EEG locales utilisees par le streaming de demonstration ou d'analyse.

  

Les migrations SQL sont placees dans `backend/migrations/`. Le fichier racine `schema.sql` fournit le schema initial, tandis que les fichiers numerotes de `migrations/` portent les evolutions successives observees dans le depot.

  

### 4.4 Service EEG

  

`backend/app/core/eeg_processor.py` est isole dans `core/` car il s'agit d'un service technique partage. Il charge les EDF, calcule les puissances de bandes et retourne un score de fatigue.

  

La route EEG prepare le flux et la fenetre glissante, puis delegue le calcul au processeur. Cette repartition evite que la logique FFT soit dupliquee dans la route ou dans les clients.

  

## 5. Clients et flux de donnees

  

### 5.1 Client web

  

Le point d'entree `neurales-web/src/main.ts` assemble trois elements :

  

1. l'application Vue `App.vue` ;

2. l'etat global Pinia avec `createPinia()` ;

3. le routeur avec `router`.

  

Les appels vers le backend sont centralises dans `neurales-web/src/api/` et utilisent le client HTTP commun defini dans `src/api/http.ts`. Les pages consomment ensuite les stores et composants, au lieu de reconstruire la connexion HTTP dans chaque ecran.

  

Flux observe :

  

```text

Page Vue -> Store Pinia -> module src/api -> HTTP/WebSocket -> FastAPI

```

  

### 5.2 Client desktop Python

  

Le point d'entree `desktop/app/main.py` cree l'application PySide6, charge le theme QSS puis affiche `LoginWindow`.

  

Les pages fonctionnelles se trouvent dans `desktop/app/pages/`, tandis que les composants visuels partageables se trouvent dans `desktop/app/ui/`. La presence de `session.py` indique que le client conserve un etat d'authentification local necessaire aux appels vers l'API.

  

Flux observe :

  

```text

Page PySide6 -> session / client HTTP ou WebSocket -> FastAPI

```

  

### 5.3 Client mobile

  

`neurales-mobile/` est un client Expo / React Native. Son `package.json` utilise `expo-router/entry` et ses sources sont reparties entre `app/` pour les routes et `src/` pour les API et le store.

  

Le mobile est donc une application cliente distincte, avec ses propres dependances et son propre cycle de build. Il partage le backend mais ne partage pas directement les modules Python du dossier `backend/`.

  

### 5.4 Packaging Tauri

  

`neurales-web/src-tauri/` enveloppe le frontend web dans une application desktop native. Le fichier de configuration Tauri appelle le build frontend avant la construction de l'application native.

  

Le packaging Tauri ne remplace pas le dossier `desktop/` : il s'agit de deux clients desktop differents :

  

- `desktop/` : interface native Python / PySide6 ;

- `neurales-web/src-tauri/` : interface Vue executee dans une enveloppe Tauri.

  

## 6. Cycle de demarrage reconstitue

  

Le demarrage global sous Windows est orchestre par `run.bat` :

  

1. il verifie que l'environnement backend existe ;

2. il declenche `setup.ps1` si necessaire ;

3. il ouvre le processus backend avec le script de tunnel SSH ;

4. il ouvre le processus frontend avec `neurales-web/run.ps1`.

  

Le script `setup.ps1` confirme la coexistence des technologies : Python pour le backend et le desktop, Node.js/npm pour le web et PuTTY/OpenSSH pour l'acces PostgreSQL via tunnel.

  

```mermaid

sequenceDiagram

    participant Dev as Developpeur

    participant Setup as setup.ps1

    participant Run as run.bat

    participant Backend as FastAPI

    participant Web as Vite/Vue

    participant DB as PostgreSQL

  

    Dev->>Run: Lancer le projet

    Run->>Setup: Si venv absent

    Setup-->>Run: Environnements prets

    Run->>Backend: backend/run_with_plink.ps1

    Backend->>DB: Tunnel SSH local:5433

    Run->>Web: neurales-web/run.ps1

    Web->>Backend: REST + WebSocket

    Backend-->>Web: JSON et flux EEG

```

  

## 7. Decoupage des responsabilites

  

| Responsabilite                       | Emplacement principal                   | Ce qui est observe                  |
| ------------------------------------ | --------------------------------------- | ----------------------------------- |
| Entrer dans l'API                    | `backend/app/main.py`                   | Creation FastAPI, CORS et routeurs  |
| Exposer les fonctions metier         | `backend/app/api/routes/`               | Endpoints HTTP et WebSocket         |
| Orchestrer les cas d'utilisation     | `backend/app/application/`              | Use cases, DTOs et ports            |
| Representer le metier                | `backend/app/domain/`                   | Entites independantes de SQLAlchemy |
| Acceder aux donnees                  | `backend/app/data/`                     | Session DB, modeles et repositories |
| Traiter l'EEG                        | `backend/app/core/`                     | EDF, FFT et score de fatigue        |
| Afficher l'application web           | `neurales-web/src/`                     | Pages, composants, stores et API    |
| Afficher l'application native Python | `desktop/app/`                          | Pages PySide6 et widgets partages   |
| Afficher l'application mobile        | `neurales-mobile/app/` et `src/`        | Routes Expo et acces API            |
| Preparer l'execution                 | `setup.ps1`, `run.bat`, scripts `run.*` | Installation, lancement et tunnel   |
  

## 8. Constats de retro-documentation

  

### 8.1 Ce que l'arborescence prouve

  

- Le projet est organise comme un monorepo multi-client.

- Le backend est la frontiere commune entre les interfaces et la persistance.

- Les responsabilites backend sont separees en API, application, domaine, donnees et services techniques.

- Les clients possedent leurs propres dependances et points d'entree.

- Les scripts racine assemblent plusieurs environnements sans melanger leur code source.

- Les tests backend et la CI se trouvent a proximite des composants qu'ils controlent.

  

### 8.2 Ce que l'arborescence ne permet pas d'affirmer seule

  

- Elle ne prouve pas qu'un deploiement cloud est automatise.

- Elle ne prouve pas que toutes les migrations SQL sont executees automatiquement au demarrage.

- Elle ne prouve pas qu'un SLA ou une supervision de production est en place.

- Elle ne garantit pas que chaque client est maintenu au meme niveau fonctionnel.

- Elle ne remplace pas les tests d'integration entre frontend, API et PostgreSQL.

  

Ces points doivent etre verifies dans les scripts, la CI et l'environnement d'execution, et non deduits uniquement du nom des dossiers.

  

## 9. Synthese

  

L'architecture finale de NeuralES peut etre resumee ainsi :

  

```text

Clients web / mobile / desktop

            |

            | REST et WebSocket

            v

       API FastAPI

            |

      +-----+------+

      |            |

  Services EEG   Couche metier

      |            |

      +-----+------+

            |

     Repositories SQLAlchemy

            |

       PostgreSQL

```

  

La retro-documentation met en evidence une architecture en couches cote backend et une architecture multi-client cote produit. Le choix structurant est la centralisation des traitements et des donnees dans l'API, tandis que les applications web, mobile et desktop restent des consommateurs specialises du meme service.