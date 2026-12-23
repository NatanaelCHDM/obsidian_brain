---
Persona:
Date: 2026-04-27
Tags:
---
l'effet pratfall
# Sujet IA  |  DU 29/09 AU --/--/----
https://gitlab.com/4cad-group/delivery/data/internal/poc/heritage
[https://gitlab.com/4cad-group/delivery/data/internal/poc/heritage](https://gitlab.com/4cad-group/delivery/data/internal/poc/heritage/4rag)


[SharePoint Heritage](https://4cadplm.sharepoint.com/sites/Delivery-SegmentDATA-TBDusecaseMGtech/Documents%20partages/Forms/AllItems.aspx?viewid=05919a23%2D506b%2D40aa%2Db3e5%2D78febbabfc34&newTargetListUrl=%2Fsites%2FDelivery%2DSegmentDATA%2DTBDusecaseMGtech%2FDocuments%20partages&viewpath=%2Fsites%2FDelivery%2DSegmentDATA%2DTBDusecaseMGtech%2FDocuments%20partages%2FForms%2FAllItems%2Easpx&ovuser=a2683351%2D48fe%2D4188%2D8be2%2Ddf31b840c35c%2Cnchereaudemedina%404cad%2Efr&TeamsCID=fcfd036e%2Dc779%2D4367%2D8010%2D2475f54f0c9a&OR=Teams%2DHL&CT=1791272250201&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI0OS8yNjA5MDMxNTgyMCIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D)

[https://www.sbert.net/index.html](https://www.sbert.net/index.html "https://www.sbert.net/index.html")

Ara Canal

## SEMAINE 52  |  DU 21 AU 23/12/2026

### Mercredi 23 Décembre 2026

Effectue les changements suivants :

Dans l'onglet chatRAG :

- un sous-onglet dans chatRAG sur la barre latérale gauche, pour pouvoir faire des runs (c'est à dire insérer un fichier avec des questions sous un format prédéfini afin que que le chat réponde directement à toutes les questions
    
- d'ailleurs pour les stats de chaque question c'est trop encombrant, je voudrais que tu le rendes plus clair et moins intrusif

Pour l'écran Benchmark :
- revoie la partie jeu de questions de référence, je veux pouvoir inserer un jeu de questions sous la forme d'un fichier JSON, stocker plusieurs jeux de questions et selectionner celui que je préfère
- je veux aussi pouvoir choisir le modèle d'embedding que je veux tester et comparer


La page HTML c'était plutôt un artefact

fetch le projet et connecter l'ia pour qu'il adapte le projet à la maquette
demander en react


### Mardi 22 Décembre 2026


Un onglet : EVALUATION
Gérer les runs, une suite de questions et en sortir les métrics

Onglets 
- Sous-onglets

Une alternative : graphana

Les types de graphiques

Faire le run, puis faire une retro-engireeing sur chaque page

génère moi ces pages là à côté en ayant des données bidons, chaque onglet est une page, un fichier uniquement pour le visuel et un vichier avec le visuel

Le générer sur Streamlit python, est-ce qu'il y aurai 
Le générer en react 

Faire un POC finit en 


D'éviter de présenter trop global, en mode brutal


Ecrans :
- Chat RAG
- Recherche vectorielle
- Documents
- Ingestion
- Performances
- Benchmark

Impression écran des runs







### Lundi 21 Décembre 2026

échanger avec Jason, vendredi aprem
- idée : séparer le projet sous forme de couches

Utiliser un claude pour designer une interface
Une interface qui te permette de benchmarker

Lui donner accès à mon git et de faire une maquette

quels sont les points demandés

Depuis zéro, page blanche
spécifié correctement le premier jet
On repart sur la charte graphique







## SEMAINE 51  |  DU 14 AU 18/12/2026

### Vendredi 18 Décembre 2026


En quoi est-ce que la recherche vectorielle va être une pluvalue dans un RAG ?

1 diapo recherche vectorielle
1 diapo docling et hybridchunker


Parfait, je souhaiterais que tu rédiges un prompt pour demander à 4CAD Group design system qu'il me réalise un powerpoint avec deux diapositives, avec le design et selon la charte graphique de 4CAD Group,

Diapositive 1 : présenter le fonctionnement et les avantages de la recherche vectorielle dans un RAG

Diapositive 2 : présenter Docling et HybridChunker
Les deux outils sont utilisés dans l'ingester (approches/4rag-ingester). Docling transforme les PDF en documents structurés. HybridChunker découpe ensuite ces documents en chunks pour l'indexation vectorielle.

Docling : parsing des PDF

La version déclarée est docling>=2.140.0 (pyproject.toml:16).

Fichier principal : src/rag/docling_parser.py

- create_converter() construit un DocumentConverter avec des PdfPipelineOptions :
  - artifacts_path pointe vers models/docling. Les modèles (layout, tables, OCR) sont donc locaux et le fonctionnement est hors ligne.
  - enable_remote_services=False : aucun appel réseau.
  - do_ocr=False est commenté. L'OCR est donc actif par défaut.
- parse_pdf() convertit un PDF en DoclingDocument. Il l'exporte avec export_to_dict() vers data/docling-json/<dataset>/<chemin>.docling.json.
- parse_folder() parcourt récursivement data/pdfs/<dataset>. Avec parse_all=False, il ignore les PDF qui ont déjà un JSON.
- parse_file() traite un seul fichier. api/server.py appelle parse_folder.
- rag/load_models.py télécharge les modèles Docling dans models/docling avec download_models.
- rag_common.py fixe DOCLING_RS_EP à cpu ou auto selon USE_ONLY_CPU. Cette variable choisit l'exécuteur du runtime, CPU ou GPU. Le même réglage existe dans app/src/common/app_common.py.

Le parsing est séparé de l'ingestion. Le JSON Docling sert de cache intermédiaire : on peut re-chunker et ré-indexer sans reparser les PDF, ce qui est l'étape coûteuse.

HybridChunker : découpage

Définition : get_hybrid_chunker() dans src/common/rag_common.py:45 :
HybridChunker(tokenizer=str(EMBEDDING_MODEL_PATH), max_tokens=512)
Le tokenizer est celui du modèle d'embedding local (BGE-m3 d'après docs/architecture/approches.md). Les chunks respectent donc la limite de tokens du modèle réel, avec 512 tokens maximum.

Utilisation : build_chunks() dans src/rag/ingest.py:92.

HybridChunker combine deux stratégies :
1. Il découpe d'abord selon la structure du document (sections, paragraphes, tableaux, listes).
2. Il redécoupe les éléments trop longs pour respecter max_tokens. Il fusionne aussi les petits éléments voisins qui partagent les mêmes titres.

Pour chaque chunk, le code produit deux textes :
- chunker.contextualize(chunk) donne le texte avec les titres de section préfixés. Il est embeddé (embed_text).
- chunk.text est le texte brut. Il est stocké dans le payload sous content.

Le payload Qdrant contient aussi :
- source : le chemin du PDF d'origine.
- chunk_index : la position du chunk dans le document.
- metadata.headings, metadata.pages et metadata.labels : les titres, les pages et les types d'éléments Docling.

L'identifiant du point est un uuid5 de source#index, donc déterministe. Une ré-ingestion écrase les mêmes points au lieu de les dupliquer.

Pipeline complet

PDF  →  Docling (DocumentConverter)  →  .docling.json   (data/docling-json)
     →  DoclingDocument.model_validate
     →  remove_toc()      (supprime les éléments DOCUMENT_INDEX)
     →  HybridChunker     (512 tokens, tokenizer BGE-m3)
     →  embeddings (SentenceTransformer, batch de 64)
     →  Qdrant            (+ export data/chunk/*.chunks.json pour inspection)

remove_toc() est une étape propre au projet. Elle retire la table des matières, détectée par le label DOCUMENT_INDEX, avant le chunking. Sans cela, les lignes de sommaire pollueraient la recherche.

Les points suivants sont à noter :
- browse_json_files supprime puis recrée la collection Qdrant du dataset à chaque ingestion complète.
- Les regex de détection de sommaire (TOC_TITLE_RE, DOT_LEADER_RE, etc.) sont définies dans ingest.py mais ne sont plus utilisées. Seul le label Docling compte aujourd'hui.
- find_toc_items(doc) est appelée avec **detect_kwargs par remove_toc. La signature de find_toc_items n'accepte pas ces arguments. Cela échouerait si on en passait un.

Je peux détailler le HOWTO.md de l'ingester (modifié dans ton working tree) ou proposer des réglages, comme max_tokens, do_ocr ou le nettoyage du code mort.


Question, je suis passionné de worldbuilding, je souhaiterais pouvoir développer mon projet d'univers interconnecté sur une plateforme qui soit suffisamment maléable pour que je puisse intégrer une très grande quantitée de données, autrement dit une bdd qui puisse me servir sur différents plans, je souhaiterais pouvoir écrire toutes mes pensées, toutes mes idées, et surtout que ce soit disponible en ligne, est-ce que tu aurais des idées de plateformes pour présenter mon projet ?



### Jeudi 17 Décembre 2026


La recherche vectorielle c'est ce qu'on ajoute

- Rajouter de la métrique (une diapo avec les performances)
- Diapo 5
Les métriques issues du Benchmark, seraient l'occasion de pas faire peser le poids sur uniquement le design

shanti.martinez@mailo.com



``` prompt

Génère moi un jeu de questions techniques sur les documents PDFs que tu as, je souhaite que les 
les sources plus structurée, le numéro de page
résultat en json
string, bien structrée, 
avec du texte en markdown, lisible par un lecteur, afin d'expliquer quel est l'objectif de chaque question

Afin d'améliorer les tests, générer 5 nouveaux benchmarks de 10 questions chacun.

Avec si possible 2 benchmarks avec les même questions, mais des réponses formulées différements.

Nouveau format:

JSON

```
{  "name": "2 Questions",  "questions": [    {      "number": 1,      "question": "Quelle est la charge nominale et la portée maximale du robot KUKA LBR iiwa 7 R800 ?",      "expected_answer": "La charge nominale du robot KUKA LBR iiwa 7 R800 est de 7 kg et sa portée maximale est de 800 mm.",      "source": ""    },    {      "number": 2,      "question": "Quelle est la pression maximale de fonctionnement autorisée pour le robot KUKA LBR iiwa 50 R1000 ?",      "expected_answer": "Aucune information concernant un modèle LBR iiwa 50 R1000 n'a été trouvée dans la documentation disponible.",      "source": ""    }  ]}
```

Pour les sources, essayer d'avoir un format plus structuré:

JSON

```
{  "documents": [{    "name": "doc1",    "sections": [{      "name": "titre",      "pages": [20,21]    }]  }]}
```

ou dans un format texte de ce genre:

- Document 1 - Chapitre 12 - Pages 15,16 / Document 2 - Chapitre 3 - Pages 18

```



Moins de régulation
son héro : Korée du Sud, Moins de réglementation de l'état
69h semaine

Tout ce qui protège le locataire ça s'envole
Il supprimera la culture de la précaution, le principe de responsabilitée
Il ne dit rien de nouveau, toutes ces idées se sont déjà prit des murs

---

Point suivi




---

La facturation

DA : Demande d'Achat
BL Bon de Livraison
FCIN : 

Latecoère
Milestone
PV

Brave







### Mercredi 16 Décembre 2026
La partie OCR qui prend le plus de temps


Essaie de suivre cette analogie :
- Iron Man peut être associé à Hephaistos, une personne à part qui construit, peut importe que le monde le renie il vit avec un poids sur les épaules mais quoi qu'il arrive il frappe, il forge, il construit
- Captain America peut être associé à Ulysse, le soldat qui ne perd jamais espoir, qui a mis plus d'une décénie pour retrouver celle qui l'aime, qui a enchainé les combats les uns après les autres sans se reposer
- Thor : alors lui pas la moindre idée

J'aimerais créer mon propre super héros :
- Overdrive pourrais être associé à Icarus, je voudrais que ce soit une héroine qui a toujours cru agir pour la bonne cause en devenant leader du marché de pétrole à travers le monde, qui voulait atteindre le soleil et s'est brûlée (a eu un accident qui l'a amputée)
- Firewatch pourrait être associée à Prométhée, ce sera une femme qui fera tout ce qui est en son pouvoir pour protéger les innocents, qui sera puni et sera forcée d'agir avec ruse
- Raijin-man Atlas


Overdrive : Dédale/Icarus
Firewatch : Persée
Raijin-man : Prométhée
Tatum : Diomède

veut racheter tous ses péchés
veut protéger tout le monde
veut trouver qui il est (veut oublier les morts)


Il a ajouté une bibliothèque de dataset via l'interface
Est-ce que je serait capable d'ajouter

Demander à l'IA d'ajouter des documents, ajouter une bibliothèque, je souhaite manipuler et créer des datasets, avoir la possibilité de configurer le dataset

Architecture Arc42

SWOT
Strenght (avantages)
Weakness (limite)
Opportunities (perspectives)
- générer des schéma
Threats (dangers)




### Mardi 15 Décembre 2026

/!\ Commencer par lire les documents tuteur d'ana Paula


Pourquoi
Où
Comment
Quoi
Quand
Qui


Why
Where
How
What
When
Who


3 used cases
- on travaille sur le 2e

1 Use Case : récupérer la donnée des tableaux excels (trad python)
2 Use Case : intérroger les app métier
3 Use Case : créer de la documention à partir de la documentation ancienne (refontes)

L'interface ne permet pas d'avoir une vision One Shot
Aggrégé les différentes métriques

Revoir si jamais il y a une redondance ou pas
Transformer ça en powerpoint

Copilot



Readme
1. Docker build les images
2. Docker compose build
3. Docker compose up
4. Uv sync
5. Uv run streamlit


Générer une diapo Corporate

Modèle il va tourner en local ou en public

Extension chrome
Qwen-


### Lundi 14 Décembre 2026


Rédige-moi une explication en Markdown pour expliquer comment intégrer de nouveaux fichiers dans le projet 4RAG
dans l'ordre il faut vérifier que tout à bien été exécuté



Par ordre de procedure :
1. Lancer le docker : docker compose up -d
2. S'assurer des dépendances : uv sync --all-packages --all-groups
3. Lancer le serveur Local : uv run uvicorn api.server:app --host 0.0.0.0 --port 8001
4. Ajouter les PDFs dans : /home/nchereaudemedina/heritage/4rag/approches/4rag-ingester/data/pdfs/5_pdf/mon-dossier
5. Lancer le traitement des PDFs : uv run approches/4rag-ingester/src/rag/load_models.py
6. Allé sur l'interface : http://localhost:8501/
7. Normalement on verra les nouveaux PDFs, cliquer sur Analyser, Ingérer
8. Allé sur l'interface : http://localhost:8502/



cd app

uv run streamlit run src/app.py


uv sync --all-packages --all-groups
cd app
uv run streamlit run src/app.py
uv run uvicorn api.server:app --host 0.0.0.0 --port 8001
Tester sur : http://localhost:8502/


uv run approches/4rag-ingester/src/rag/load_models.py
Tester sur : http://localhost:8501/

- J'attends des retours

Pour demain plan de présentation du 4RAG
- 30min
- 10-15min pas trop trop dans le détail mais présenter les différents briques

Alimentation on voit ensuite le temps


Je dois pouvoir présenter ce projet 4RAG, quel serait la bonne approche pour présenter ce projet de façon concise, pas uniquement l'aspect technique

[[4RAG presentation plan]]

## SEMAINE 50  |  DU 07 AU 11/12/2026

### Vendredi 11 Décembre 2026


Sofiane aimerais faire un point à la fin de la semaine prochaine
Le client MGTECH qui a relancer Pierrick BESNET, il souhaite réaliser une présentation au client mi-janvier
On va prévoir une première itération de présentation, une synthèse
1. Jason
2. Romain (pas la bonne idée)
3. Clément et Moi
ça va être nous


Romain, veut tester 4RAG avec 8 pdfs qui représentent des sous parties (chaque PDF fait une centaines de pages)
ISA95

Je vais faire une documentation pour expliquer comment on va le faire

Romain à relancer Sofiane pour avoir des documents clients, pour avoir un jeu de données

---

Semaine bien, tests et déboggage


---

Synthèse du projet 4RAG

Je n'ai rien modifié. Les seules requêtes vers Qdrant étaient des lectures. Racine du dépôt : \\wsl.localhost\Ubuntu\home\nchereaudemedina\heritage\4rag. Les chemins ci-dessous sont relatifs à cette racine.

Le point central : le pipeline RAG complet vit dans approches/4rag-ingester/. Le dossier app/ est une interface Streamlit qui appelle cette API. Plusieurs documents du dépôt (HOWTO.md, docs/architecture/approches.md) décrivent une stack différente du code réel (BGE-m3 et PGVector, au lieu de MiniLM et Qdrant). Le code fait foi.

---

[[Claude Code - comprendre ]]


### Jeudi 10 Décembre 2026

TRAITEMENT DU BEUG : MULTI-LANGAGE

Regarder le problème de langue, il a du mal à distinguer les langues
le modèle utilisé quand on va cherche la base
le même modèle qui transforme la question pour aller chercher la réponse
get_embedding_model

lint face
BGEM3
Poser des questions en français sur des documents en anglais

Essaie de remplacer le modèle
pas besoin de rejouer le parse des PDFs mais si l'embedding, il faut se connecter à l'interface Qdrant, localhost://6333... refaire ingérer

---

Une alternative de d'abord traduire et ensuite questionner ?

Est-ce que le langage est stockée quelque part ? Sur la personne que j'interroge est-ce que je traduis ou je ne traduis pas ?

Jalon de la présentation

Sujet de la mission : la traduction

MG - TECH

Il me demande : en quelques points comment je présenterai : le sujet
L'IA, contextualiser, 

Romain va se rapprocher de Jason pour voir les jalons


En résumé, ton responsable semble te demander **une étude de faisabilité sur la recherche multilingue dans votre RAG**, avec comme piste principale **le remplacement du modèle d'embedding par BGE-M3**, puis une comparaison avec une approche basée sur la traduction automatique.




### Mercredi 9 Décembre 2026

5 ans que Romain est chez 4CAD
Richmond
Romain est architect Délivery

Vérifie la trace, d'où ça vient ?
regarder la doc de langchain_qdrant
Problème de Kernel
torch.AcceleratorError: CUDA error: no kernel


- le GPU est reconnu ;
- CUDA est détecté ;
- mais le build PyTorch installé ne contient pas les kernels compatibles avec l'architecture `sm_61` de la Quadro P620 (carte utilisé par le serveur)

Lorsque le modèle d'embedding essayait d'utiliser le GPU, CUDA échouait immédiatement.

### Mardi 8 Décembre 2026

Romain Turpeau

[4 RAG] Présentation du résultat
- Campagne de tests
- A voir mercredi


[CESI] Rentrée et premiers cours

[[mutuelle HENNER]]

J'ai remarqué que sur ton écran tu semblais cliquer sur le logo thingworx visible sur la barre latérale gauche, je n'arrive pas à l'activer​‌

Le logo n'est dispo que sur la version dispo sur la branche dev_v1.1​‌

Je suis passé sur la branche dev_v1.1, est-ce que tu aurais une idée pour pouvoir acceder aux fonctionnalitées de l'extension Project helper​‌



### Lundi 7 Décembre 2026

4Rag
Atelier
Loader
Tradexcel

Pour aujourd'hui personne n'est dispo, 
- Romain est en formation
- Jason occupé avec d'autres projets
- Clément dispo le matin, client, sujet Lyon...

L'objectif est de pouvoir faire une vidéo pour présenter à la direction
On fera sans doute une phase de test pour voir ce qu'i y a à améliorer
- Ex: ça gère mal l'anglais/français

Configurer mon compte Claude

---

Plusieurs extensions VS Code pour Thingworx
Fcad IoT - Project helper
ctrl+MAJ+P

c'est pas à jour, et c'est pas pratique, c'est que de la gestion

Gérer l'import/export par dossier
Revoir les options, celles qui sont utiles et celles qui sont inutiles
On peut peut-être faire des trucs sur les extensions aussi, pouvoir les échanger ou les uploader
Un panneau pour gérer les localisation et les langues

thingworx / tool / vs code / repository
création 
générer vsix


---


Christopher POULARD, nouveau chef de Front-office avec Bruno
L'équipe Back-office, Cyril va arreter d'être Lead-Dev
Aurore quitte le front-office et devient Back et customer Success, et va devenir

On garde le 1-1 avec Aurore
Les 1-1 vont devoir être organisés par la Tutrice, toutes les deux semaines





## SEMAINE 47  |  DU 16 AU 20/11/2026
### Vendredi 20 Novembre 2026

Faire une petite veille et présentation à mon retour

Mettre mes recherches sur l'issues
Faire le transfert de connaissances

Serveur MCP

- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk?utm_source=chatgpt.com) 
- [FastAPI](https://fastapi.tiangolo.com/?utm_source=chatgpt.com) 
- [Pydantic](https://docs.pydantic.dev/?utm_source=chatgpt.com) 
- [Docker](https://docs.docker.com/?utm_source=chatgpt.com) 
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector?utm_source=chatgpt.com)



### Jeudi 19 Novembre 2026

Mode test, depuis 0 sur **proto-integration-llm**
Et on fait un bref retour
Tester que les images fonctionnent

Serveur MCP, pour brancher le copilot dessus
Dev serveur MCP pour exposer 4Rag à différents LLM
Partir depuis la dernière branche de clément, **integration-llm**

On attend que Clément fasse un rebase avant de brancher le MCP

Il va nous falloir des ouvertures de ...
Faire tourner en local ça pourrait fonctionner

On cherche à faire une POC
deux solutions : une solution Copilot et une solution Custom
Présenter le benchmark, 
GED c'est pas encore la même quantité de données

Adrien c'était drôle
Fonction Noah

installation de uv add fastmcp
### Mercredi 18 Novembre 2026

curl -v http://localhost:8001/v1

QDRANT_HOST=localhost
QDRANT_PORT=6333
DATASET_NAME=5_pdf
4RAG_URL=http://localhost:8000
USE_ONLY_CPU=false
OPENAI_BASE_URL=http://192.168.25.77:8001/v1
OPENAI_API_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJkZXYiLCJpYXQiOjE3NzY4NTk2NTAsImV4cCI6MTgwODM5NTY1MH0.eMH7rri0SGw9tK07Y_cScH9-lVx5k7y7unPV5P48ddU
OPENAI_MODEL=cyankiwi/Qwen3.6-35B-A3B-AWQ-4bit

Directeur de Vikor

Investisseur et directeur de Jaya Robotics
Scientifique le plus passionné

### Mardi 17 Novembre 2026

Re, j'ai commité sur une nouvelle branche. Il y a des paramètres à renseigner dans le fichier .env. Je te laisse voir avec Jason, il te donnera les infos nécessaire et surtout l'API_KEY.

feature/proto-rag-ingestion
feature/proto-integration-llm
feat/repo-agent

Aldwin (L)
Il aime les sports de contact et boire des bières avec ses amis

Freeborn (O)
A abandonné sa famille pour la protéger parce qu'il s'est retrouvé recherché par l'armée, il a laissé sa femme et sa fille, il rigole de façon mesquine avec tout le monde, sachant qu'il a plus de connaissances que n'importe qui
Toujours persuadé de faire ce qui est nécessaire, c'est quelqu'un de droit

Bosco (G)
Insupportable, il a énormément de réparti, toujours entrain de se moquer de tout le monde de façon grossière 

Outil pour indexer les pdfs
- apach tika - solaire


### Lundi 16 Novembre 2026

NISING LLM
Je teste et le merge request

Quel est le poids net exact (exprimé en kilogrammes/kg, grammes/g ou livres/lb)du coffret de vissage Desoutter CVI3 ? Quelles sont les techniques, le poids brut et les unités de masse associées ?

https://bauldeury.com/index.html

L'alecton

## SEMAINE 46  |  DU 09 AU 10/11/2026

### Mardi 10 Novembre 2026


### Lundi 9 Novembre 2026

https://colab.research.google.com/notebooks/bigquery.ipynb#scrollTo=SeTJb51SKs_W

## SEMAINE 45  |  DU 02 AU 06/11/2026
### Vendredi 6 Novembre 2026

Pour lancer un docker :
1. Docker BUILD
2. Docker UP

ça fait un check de ce que j'ai comme hardware


Les Mobs Minecraft
La Pat Patrouille
Zootopia

Redéfinir les dépendances
10:02 lancement du parse

Tout se passe bien, j'ai pu avancer sur le Rag et faire du debug


### Jeudi 5 Novembre 2026

uv sync
uv sync --all-groups

Dans rag_comon.py, j'ai besoin de remplacer :

def get_embedding_model():
    return SentenceTransformer(str(EMBEDDING_MODEL_PATH), local_files_only=True)

par :

def get_embedding_model():
    return SentenceTransformer(str(EMBEDDING_MODEL_PATH), local_files_only=True, device="cpu")


rm -rf .venv
rm -rv .venv

1905

data/pdfs/5_pdf/ConnexLab/Desoutter








### Mercredi 4 Novembre 2026


- [ ] Rédiger un PR : La doc n'est pas bonne

Remettre à jour ma clé SSH

nchereaudemedina@NCHE-CLGK473:~/heritage$ ssh-keygen -t ed25519 -C "nchereaudemedina@4cad.fr"
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/nchereaudemedina/.ssh/id_ed25519): 
Created directory '/home/nchereaudemedina/.ssh'.
Enter passphrase (empty for no passphrase): hello
Enter same passphrase again: hello
Your identification has been saved in /home/nchereaudemedina/.ssh/id_ed25519
Your public key has been saved in /home/nchereaudemedina/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:JL8c/PkcOusOd3O6vo+9D+DYBA3jDWOzRUePr+a7fuI nchereaudemedina@4cad.fr
The key's randomart image is:
+--[ED25519 256]--+
|          B.o.o  |
|         o @ . o |
|      . . + o . .|
|       =   .   . |
|        S   o   .|
|       . + * . . |
|        + = * =  |
|         o.= X...|
|         o=+O*EB.|
+----[SHA256]-----+

nchereaudemedina@NCHE-CLGK473:~/heritage$ cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKgssNTpC80wjgBDfXU2SYPnCxNAF4bw/pPeNUm4qW8s nchereaudemedina@4cad.fr

feature/proto-rag-ingestion



curl -LsSf https://astral.sh/uv/install.sh | sh
uv add docling
uv add sentence-transformers
uv add qdrant-client


1 sur 8 milliards


- [x] Les monstres marins : Kung Fu Panda
- [x] Les dragons : Crash of Cars

  

def get_embedding_model():

    return SentenceTransformer(str(EMBEDDING_MODEL_PATH), local_files_only=True)


### Mardi 3 Novembre 2026

Faire un count des fichiers Json

Auto-formation

Pour mercredi : retester le HOWTO et trouver une evolve, une idée rapide à mettre en place, un fichier qui va analyser et afficher le nombre de segments que j'ai, on va tenter le debug au max

### Lundi 2 Novembre 2026

Tester copilot depuis un terminal
Export d'un agent .yaml

Re-pusher le fichier HowTo

uv sync




## SEMAINE 44  |  DU 26 AU 30/10/2026

### Vendredi 30 Octobre 2026
Pas de point
lundi, le point sera décalé

### Jeudi 29 Octobre 2026

Demander à IT si jamais je suis autoriser à utiliser Microsoft ENTRA
La réponse : NON


### Mercredi 28 Octobre 2026

- création d'agent copilot : tu consigne un copilot, il faut le connecter au REPO

2 agents, un sur le SharePoint PDF et l'autre qui aura accès à rien

voici le contenu de ./4rag/benchmark/src/benchmark/run.py :

./4rag/benchmark/src/benchmark/run.py
./4rag/benchmark/src/benchmark/interface.py
./4rag/benchmark/src/benchmark/__init__.py
./4rag/benchmark/pyproject.toml

Quand je clique sur ajouter un nouveau client on me propose :
- Teams + Microsoft 365
- Site web de démonstration
- Application
	- Code incorporé (avec du code HTML)
	- Microsoft 365 Agents SDK (avec un lien)
Une petite description sur mon écran : Canaux disponibles avec vos paramètres d’authentification actuels.

### Mardi 27 Octobre 2026

Il faut associer de la documentation

- [x] docs/benchmark/evaluation/readme.md (en quoi ça consiste, le lien des PDF, à quoi correspond chaque PDF)
- [x] data set à la place d'instructions

Connecter le GB10, il est assez important pour qu'on s'en serve


Il faut que je rédige le contenu du fichier readme.md
docs/benchmark/evaluation/readme.md (en quoi ça consiste, le lien des PDF, à quoi correspond chaque PDF)



Il faut que tu te bases les fichier pdf suivants :
- CVI3 System - Installation and Upgrade Manual_FR_6159924840-02-Series NA-FR.pdf
- CVINet Web - CVINet OpenProtocolAdapter - CVINet Notifier - Changelog 3.9.0.3 MyDesoutterCloud.pdf
- CVINET WEB V 3.6.X - Installation manual EN_6159920400-07-Series--EN.pdf
- Desoutter Protocol Manual V22.pdf
- OpenProtocol_Specification - Release 1.6 - Rev 03.pdf

Pour me rédiger des questions à poser directement dans le chat pour mon agent IA

J'ai lancé un merge request qui n'a pas fonctionné car mon collaborateur à mis uns sécurité, il fallait que je cré un document qui remplisse de la documentation pour décrire mes changements, hors je ne l'ai pas fait, du coup mon merge request est toujours en attente, maintenant j'ai effectué les bons changements, je voulais relancer un nouveau merge request, on m'a dit non car justement mon merge request précédent est toujours là, donc ma question c'est : que fais-je pour passer la dernière version de ma branche ?




### Lundi 26 Octobre 2026

- [x] Merge Request
- [ ] Lancer agent copilot depuis le repo
- [x] Création d'un agent copilot

Quand on aura fait tous les deux des merges requests, on fera des 


Inspirations :
- Pokoyo
- Cyrano de Bergerac
- Madagascar




4 esclaves qui veulent partir, qui se retrouvent en chasse d'un monde inconnu, d'un monde libre
**A chercher :**
- [ ] la maison de l'esclavage
- [ ] le pays inconnu
- [ ] la liste des rois (Macron, Nunez, Bardella, Lepen, Zemmour)
- [ ] les péripéties: ils tentent de s'enfuir, ils créent des actes révolutionnaires (ils détruisent un château), il se font attraper et envoyer au centre du royaume pour se faire torturer sur la voie publique, mais sur le chemin, ils tombent du bateau, ils se retrouvent sur l'archipel des monstres
Ces 4 esclaves, au cours de leur poursuite vont inspirer le monde entier qui va se soulever petit à petit, on parle d'un soulèvement de masse du peuple contre l'autorité, les seigneurs vont se 

Ce qu'on veut qu'il y ai un chaos 


Evaluation_RAG_5pdf.json
Evaluation_RAG_5pdf.md


Tramadol 100mg, combien de temps entre deux doses pour une femme adulte ?

## SEMAINE 43  |  DU 22 AU 23/10/2026

### Vendredi 23 Octobre 2026

rebase depuis le main

j'aurais pu faire ça
j'aurais été pu 




### Jeudi 22 Octobre 2026

Modifications du docker, donc faire un rebase du main
streamlint

faire un rebase
je peux statch mes commits (les cacher) puis
mettre 





## SEMAINE 42  |  DU 12 AU 16/10/2026
### Vendredi 16 Octobre 2026

docker wsl
on va faire un docker wsl
on télécharge l'image Ubuntu
edit clone le repo

squash commit

on crée une clé SSH sur wsl


init/docker-streamlit

- [ ] clé SSH
- [ ] git clone

nouvelle branche
feat/

jeter un oeil sur la PR

### Jeudi 15 Octobre 2026

Je veux que tu relises correctement :
Evaluation_RAG_17pdf.json
Evaluation_RAG_5pdf.json

et je veux que tu me rédiges :
Evaluation_RAG_17pdf.md
Evaluation_RAG_5pdf.md

avec du texte en markdown, lisible par un lecteur, afin d'expliquer quel est l'objectif de chaque question


On commit les json et md, dans 4rag/benchmark
Un pointeur vers les pdf

pouvoir automatiser, depuis son repo python on puisse le lancer
choisir l'output qu'on veut
Le nom du modèle

Faire un autre json avec model_name, prompt, version de l'agent...

On va se faire un fichier d'output avec les métadonnées, model, prompt, version, date...
- [x] télécharger Python
- [ ] json output, le plus structuré possible pour comparer les LLM agents
- [ ] regarder comment exécuter l'agent depuis un script


Python 3.13
Librairy UV (ça évite les requirments, ça limite les problèmes de packages)



Il s'agit ici de prendre du recul sur la période écoulée pour pouvoir faire un bilan. Quels ont été les faits marquants de l'année, les satisfactions, les difficultés rencontrées, les évènements particuliers ?
- Bilan de la période écoulée : Bilan Collaborateur
- Evaluation Globale




### Mercredi 14 Octobre 2026


- [x] télécharger ANTIGRAVITY
- [ ] Vérification de l'issue
- [ ] Création d'agents copilot


[[agents_ia]]



- La fausse attaque
- Le pacte

Contre quoi est-ce qu'il se bat ?
Qu'est-ce qu'il aime faire ? se balader
C'est quoi son rêve ? avoir 100 amis


- [ ] revoir le fichier .md pour qu'il explique
- [ ] comment mettre en place un système qui va évaluer l'IA
- [ ] faire la liste des IA à tester


- [ ] préparer les 5min
- [x] mettre à jour outlook
- [x] mettre à jour kantata


Skyscanner


### Mardi 13 Octobre 2026

Mettre les pdfs avec les benchmarks


Faire un fichier de configuration pour venir te connecter
commencer la création d'agents copilot



connexLab

Si j'ai des amélioration pour le benchmark, est-ce que ça répond à l'issue


- ce qui existe (le plus accessible, le plus perfectionné, )
- des exemples d'applications
- fonctionnement
- éthique

2 dienne aerospace






### Lundi 12 Octobre 2026

Pas de ça dans le JSON
pas de pollution

1. ajouter les sources
2. nettoyer vraiment les fichiers, supprimer les commentaires


Evaluer la façon de la quelle c'est découpé, c'est bon pour le RAG ?



Etape 1 :
rédige-moi les 31 points évoqués dans le fichier "To Test.md" tests mais en seulement 20 points qui couvrent tous 31 points évoqués, tu appeleras ce nouveau fichier "Evalualition_RAG_17pdf.md"

Il faudra pouvoir retrouver :
- conversationNumber
- question
- response
- source

Etape 3 :
En rédigeant au format JSON


- Anna
- Marino
- Cedric



9h45
remplir
43 Rue du Dix Avril, 31500

- NOM_PRENOM_DOSSIER_VALDATION.pdf
- [x] Dossier de validation
- NOM_PRENOM_DOSSIER_ADMIN.pdf
- [ ] fiche individuelle d'entretien de jury d'évaluation
- [x] scan de la carte d'identité
- [x] scan de la carte vitale
- [ ] fiche évaluation entreprise
- [x] CV à jour


Projet IA - MG TECH


CVI3 System - Installation and Upgrade Manual_FR_6159924840-02-Series NA-FR.pdf
CVINet Web - CVINet OpenProtocolAdapter - CVINet Notifier - Changelog 3.9.0.3 MyDesoutterCloud.pdf
CVINET WEB V 3.6.X - Installation manual EN_6159920400-07-Series--EN.pdf
Desoutter Protocol Manual V22.pdf
OpenProtocol_Specification - Release 1.6 - Rev 03.pdf

## SEMAINE 40  |  DU 05 AU 09/10/2026
### Vendredi 9 Octobre 2026

Benchmark pour ce POC, suffit de l'avoir JSON

Transformer le CSV en JSON
Pas d'indexation
Je peux mettre les données de l'agent :
- Nom
- Config


Le benchmark, le mettre 
Le fichier benchmark qui servira à évaluer tous les modèles entre eux, en JSON


Overdrive
Firewatch
Riujin

Raijin-man
Rujin-man
Fujin-man




### Jeudi 8 Octobre 2026

20 questions pour tester avec 5 pdf
Sentence Transformer
PDF on se cantonne au français


### Mercredi 7 Octobre 2026

- [ ] Appeler SFR
- [ ] Appeler SLK

Quand une mesure devient un objectif elle cesse de devenir une mesure
Le problème du cobra : Payer une prime du cobra
Orthosomnie

Je vais travailler sur le RAG avec Clément, tester des agents custom copilot

Dockling
4CADgroupERPPLM


On démarre le benchmark

Ingestion
Nettoyage
Création d'agents copilot

Merger les trucs pour n'en avoir que 20 à tester

True detective


R-9h30
12h-14h
18h-18h30
20h-21h


NoteBookLM : génère 20 questions en regardant la documentation et en rédigeant au format JSON
1. Mention the relevant source, the page number of the section when possible.

### Mardi 6 Octobre 2026

- La machine SATO est compatible avec quel extension de traitement de réseau ? Cisco
- Pour la machine Desoutter, quel est le type de message qui est envoyé et de quels caractères est-ce qu'il peut être suivi ?

[[questions studio copilot]]

Génération d'un POC MG TECH


Note Book LM, tu lui passe quelques PDF et il te pose des questions très précises

Trouver 20 questions / réponses


### Lundi 5 Octobre 2026


Organisation du dossier
« Combien de fichiers se trouvent directement à la racine de PDF ConnexLab, sans parcourir les sous-dossiers ? »
« Combien de fichiers contient PDF ConnexLab, sous-dossiers inclus ? »
« Quels sont les noms des fichiers situés directement à la racine ? »
« Quels sont les six sous-dossiers de PDF ConnexLab ? »
« Combien de fichiers contient chaque sous-dossier ? »

Propriétés des fichiers
« Quel est le type de chaque fichier présent à la racine ? »
« Qui a créé les fichiers présents à la racine ? »
« Qui les a modifiés en dernier ? »
« Quelle est la date exacte de dernière modification de Test_nat.docx ? »
« Quel est le fichier le plus récemment modifié ? »
« Combien y a-t-il de fichiers PDF et DOCX, sous-dossiers inclus ? »

Contenu documentaire
« Dans quel document trouve-t-on des informations sur le robot KUKA LBR iiwa ? »
« Quels documents concernent le système Desoutter CVI3 ? »
« Quel document est le manuel opérateur de l’imprimante SATO CL4NX/CL6NX ? »
« Dans quel fichier trouve-t-on la documentation du Datalogic Matrix 300N ? »
« Cite le titre exact et la page source d’une caractéristique précise du LBR iiwa. »


- Combien d'axes possèdent le robot Kuka ?

2810399134750
Contorsiona2

## SEMAINE 39  |  DU 28 AU 02/10/2026 
### Vendredi 2 Octobre 2026

### Jeudi 1 Octobre 2026


Les Plugins :
- Excalidraw
- Dataview
- World Builder
- Storyteller Suite
- Buttons
- Custom Class
- Projects
- ProZen
- Style Settings
- Templater


### Mercredi 30 Septembre 2026

StudyAssur : 20,70€

Rez-de-chaussé Droit
43 rue du 10 avril, 31500 Toulouse

752,16
606,47
1237

### Mardi 29 Septembre 2026

197 kWh/m2 . an
7* kgCO2/m2 .an

Et si vous voulez faire un peu de veille pour mardi autour de ces sujets, à votre guise : 

- RAG
- DMN (Decision Model and Notation) 
- Ingestion multisource
- Filtre / Sécurité des données dans un système agentique
# Stand By  |  DU 21/09 AU 29/09/2026

## SEMAINE 38  |  DU 21 AU 25/09/2026

### Vendredi 25 Septembre 2026

Mettre a jour Kantata, mettre des commentaires
Montée en compétence Latécoère



### Jeudi 24 Septembre 2026

Calculation Details à déplacer dans l'onglet Indicator, rendre collapse/expand
Je vais peut-être commencer sur les Widgets


On va prendre ce qui existe sur Azure Devops

Les fichiers se trouvent dans Source

Fichier runtime.tsx
ColumnEditable

Impossible de Editable les deux colonnes (checkbox + settings)

update la nouvelle version

Import Extension
run buildDev

- [x] 1 - Installation de NODE (v24.21.0)
- [ ] 2 - je remets en place mon projet en local
- [ ] 3 - mettre une datagrid
- [ ] 4 - puis je modifie le code 


shitta

tchiyitli

### Mercredi 23 Septembre 2026

Le développement c'est 70% de réflexion
Il faut prendre le temps de l'existant

1-1
- effectuer des testes pour m'assurer de son fonctionnement
revoir avec Evan
faire le tour pour sécuriser au Maximum
Demander à Evan :
- Test
- Clean

Je saisi en tant que montée en compétences


### Mardi 22 Septembre 2026

Stand-by
- 


### Lundi 21 Septembre 2026

- Standby : tester l'application
	- [ ] En tant qu'OPERATEUR
	- [ ] En tant que SUPERVISEUR
	- [ ] En tant que ADMINISTARTEUR



# LATECOERE - Sprint 21  |  DU 03/08 AU 21/08/2026

[https://dev04.4cadiot.com/Thingworx/Composer/#/modeler/details/Mashup~SPINI_Home/design](https://dev04.4cadiot.com/Thingworx/Composer/#/modeler/details/Mashup~SPINI_Home/design "https://dev04.4cadiot.com/thingworx/composer/#/modeler/details/mashup~spini_home/design")

## SEMAINE 37  |  DU 15 AU 18/09/2026

### Vendredi 18 Septembre 2026


UPDATED :
- Mashup:**MES_OEE**
- Mashup:**SPTRS_Tile_StopListOperator**
- Mashup:**SPTRS_Popup_CreateOrUpdate_Stop**

- Thing Shape:SPINI_TS_Deployment
	- Service:addTokenSprint21 (lat_trs_machine_status)



lat_machine_status et non lat_trs_machine_status

13
69
266

btn-primary label-18 label-bold no-round




avant de supprimer 

Tester l'applications, sur pas mal de parties, partie administration, deux écrans planned stop et administration des causes

l'un dit vie=dualité : l'individualité
Lundi vi dualité
L'individu alitté



### Jeudi 17 Septembre 2026

on part de MES_Factory_Selection

- [ ] KDO

La partie graphique va vite finir


Je vais devoir travailler sur la partie opérateur
comme operateur : je pourrais y accéder, il y a le mashup vide

Statut machine x 
MES_OEE


WorkinstallationTabMenu

let helper = '';
if (Things['MES_Helper_Administration'].MES_Type === Things['MES_Helper_Administration'].MESAS) {
    helper = 'MESAS_Helper';
} else {
    helper = 'MESPE_Helper';
}
result = Things[helper].WorkinstallationTabMenu();

RuntimeLocalizationFunctions.GetEffectiveToken({token:"lat_licensesAndUsages"})


"lat_trs_stop"

factoryId

Modifie les bindings pour ne garder que factoryId, lineId et wid et non plus trs_line, trs_workstation et trs_division

"Machine status"
"Scheduled shutdowns"




Sachant que tu vas travailler sur l'onglet "Machine status" est-ce que tu sais quel sera le nom de ton mashup ou tu préfères que je laisse "MES_Admin_Users" que tu modifieras plus tard ?


Bug trouvé en cliquant successivement sur :
1. Planned stops
2. Closing
3. Planned stops
4. Closing

Je crois que le problème vient de Closing

Cyborg : Orang-outan

Mutant : Loutre 1
Mutant : Loutre 2
Mutant : Loutre 3

MESPE_DS_GetMachine

factryId : 13
lineId : 69
workstationId : 266


### Mercredi 16 Septembre 2026

- [x] Kdo Piluc
- [x] Appel SOGEM
- [x] Appel IMMONEA

Point Client : 
- scrap et point client, c'est pas près de leur côté, on met en recette cette semaine mais du coup on mettra votre truc de côté, ils ont dit pas de soucis


3 lines possibles

- [x] SPTRS_Tile_StopList  
- [x] SPTRS_Tile_Calculations_Details (factoryId / lineId / machineId / workstationId)
- [x] SPTRS_Tile_FrequencyPareto
- [x] SPTRS_Tile_Pareto


### Mardi 15 Septembre 2026

- [x] Apparts
- [x] Courses
- [x] Voiture
- [x] Duo

Se connecter en tant que Opérateur
Se connecter en tant que Superviseur
Se connecter en tant que Administrateur


- [ ] En tant que système, je peux décomposer un arrêt non planifié
	- [ ] Mashup:SPTRS_Stop
- [ ] En tant que système, je peux décomposer un arrêt planifié
	- [ ] Mashup:SPTRS_Stop
- [ ] En tant que systeme, je peux recuperer un arret et la cause
	- [ ] Mashup:SPTRS_Stop

- [ ] En tant qu'operateur, je peux declarer un arret et ajouter une cause
	- [ ] 


115
119
Mettre le nom de la machine
display_name à la place de l'id
machineName


Suis l'idée du randonneur, le marcheur, celui qui avance, non pas cartographe, mais qui cré ses propres sentiers

Update :
Thing Shape:SPTRS_TS_Stop_UI -> Service:getStopsTimeline


Le décompose sert à spliter un array
code review : décrire rapidement quels tests

Effectuer des tests

getMachines

Tester le Mashup:SPTRS_Stop en décomposant un arrêt plannifiée
Tester le Mashup:SPTRS_Stop en décomposant un arrêt non-plannifiée

Rappel :
- Demain matin je pars sur la partie opérateur

let displayName = mesUtils.getTokenValue({tokenName: row.token_name});






## SEMAINE 36  |  DU 07 AU 09/09/2026

### Mercredi 9 Septembre 2026


- [x] Autodoc
- [ ] Code Review des tâches
- [ ] Mise à jour des tiquets


Une chanson qui s'appelle les Radottes "Cabron"
radotte chilly pepers
5 


faire le suivi des tickets

TRS - Sprint 21
MeanTime


TRS
TRG
TRE
TQ
TP
DO
MTTR
MTBF

SPTRS_Tile_Time

Theorical production : TheoricalProductionTime
Planned production : PlannedProductionTime
Gross operating machine : GrossOperatingTime



CREATE
- Mashup:**MES_Admin_OEESettings** (basé sur Mashup:MES_Admin_UserSettings)
- Mashup:**MES_Admin_PlannedStop** (basé sur Mashup:MES_Admin_LicenseAndUsage)

UPDATED :
- Mashup:**SPTRS_Tile_CauseTreeAdministration**
- Mashup:**SPTRS_Popup_CreateOrEdit_Cause**
- Thing Shape:MES_TS_Admin_Utils
	- Service:**getMenuTabOEESettings**
- Thing Shape:MES_TS_Localization
	- Service:**getOEETokens**


---

CREATE :
- Mashup:**SPTRS_Indicator**

UPDATED :
- Thing Shape:MES_TS_Menu
	- Service:**getMenuOEE**

On retire la config

Dans l'ordre :
- [ ] TRS
- [ ] TRG
- [ ] TRE
- [ ] DO
- [ ] TP
- [ ] TQ
- [ ] MTBF
- [ ] MTTR

### Mardi 8 Septembre 2026

L'ajout et édition d'une factory avec la gestion de l'affichage TRS, variable isOEEVisible
test dans la bdd

BUG au niveau 


mettre à jour l'arbre des causes
SPINI_TS_Deployment token 21

- [ ] TRS

MES_Home_Leader

Updated :
- ThingTemplate:SPINI_TT_DB

Dans **MES_TS_Menu** tu peux modifier ta partie pour mettre le bon mashup dans le service **getMenuOEE**


MES_Leader_OEE
- **SPTRS_Global**
	- SPTRS_Tile_Time
- **SPTRS_CauseRepartition**
	- SPTRS_Tile_Filters
	- SPTRS_Tile_FrequencyPareto
	- SPTRS_Tile_Donut
- **SPTRS_Stop**
	- SPTRS_Tile_Filters
	- SPTRS_Tile_StopList
	- SPTRS_Tile_StopTimeline
	- SPTRS_Tile_Calculations_Details
- **SPTRS_Indicator**
	- SPTRS_Tile_Filters
	- SPTRS_Tile_Time (x3)
	- SPTRS_Tile_Rate (x8)


### Lundi 7 Septembre 2026

- Mashup:Structure Settings ajout 


Des ajouts sur chaque tiquet qui font que




- [x] Plan train
- [ ] Achat pare choc
- [x] Appel CESI
- [x] Appel YNOV
- [x] Appel Garage


1. Diplôme
2. Voiture
3. Apparts


Accessibles [ici](https://www.figma.com/design/OAIXJYY9wdEFN5kaWVssVn/Latecoere_DesignSystem_V1.0.4?node-id=7614-16848&t=c1rRq23Ex3O1uOpC-1 "https://www.figma.com/design/oaixjyy9wdefn5kawvssvn/latecoere_designsystem_v1.0.4?node-id=7614-16848&t=c1rrq23ex3o1uopc-1") (mdp habituelle) : Section 📈 Sprint 21

RETEX
On réfléchis tous
+Add new feedback


Neverstaydown


l'idée c'est d'adapter le code de ce service, actuellement nous créont une nouvelle colonne "config" qui est tirée du contenu "settings", je voudrais créer une nouvelle colonne "isOEEVisible" 

isOEEVisible: (row.oee === "true"),


Update :
- getAllFactories

faire en sorte de pouvoir le modifier

createOrUpdateFactory

Hapyrus Museum


## SEMAINE 35  |  DU 31 AU 04/09/2026
### Jeudi 3 Septembre 2026

Etat de la matière
- Récupérer **Pays** et **Factory**
- Quand on construit une nouvelle factory
- regarder la colonne settings JSON de la table **factory**
- M'aider de Line

Je vais commencer le filtre pour afficher le TRS correspondant au pays et à la factory

Point avec le client à 10h

Evan, travaille sur la partie historique, stop history


Thing Shape:MES_TS_Base_Objects
- getAllCountries
- **getOEEContries**
- getFactoriesByCountries
- **getOEEFactoriesByCountries**

output result (INFOTABLE -> Data Shape:MES_DS_Country)


Je vais avoir besoin de rédiger le contenu du service getOEEFactoriesByCountries, qui va faire récupérer l'infotable de type MES_DS_Factory, contenant toutes les factory, en faisant appel au service getFactoriesByCountries, mon service getOEEFactoriesByCountries va servir de filtre pour savoir si la factory en question à une OEE associée ou pas, on va aller regarder dans la colonne settings (JSON), l'ouvrir et le programme seras à la recherche de cette ligne 
"oee: true"

Si je la trouve alors je renvoie la country dans result sinon 




Petite question de confirmation, pour savoir si un "country" a une OEE, je regarde dans la colonne "settings" (JSON) et je devrais trouver au minimum ce contenu :

{

    oee: true

}

Est-ce que tu as choisi un autre nom pour la variable à la place de "oee" ?





Thing Shape:MES_TS_Base_Objects
- getAllCountries
- **getOEEContries**
- getFactoriesByCountries
- **getOEEFactoriesByCountries**


Je veux modifier le service getFactoriesByCountries, input :
- contries INFOTABLE
- selectedFactories INFOTABLE
- active BOOLEAN
voici son contenu :

J'aimerais ajouter un nouvel input :
- checkOEE BOOLEAN

si checkOEE est false on effectue le service tel qu'il est au départ
si checkOEE est true, on effectue le service en ajoutant la condition suivante dans la requête :
mise en place d'un filtre pour savoir si la factory en question à une OEE associée ou pas, on va aller regarder dans la colonne settings (JSON), l'ouvrir et le programme seras à la recherche de cette ligne 
"isOEEVisible: true"
et on n'affichera que les lignes qui auront cette dernière ligne dans la 




si jamais l'input checkOEE est égal à true on est sensé vérifier dans la colonne settings si son contenu contient la ligne "isOEEVisible":"true" mais là je le teste 

je veux rédiger un nouveau service getOEEContries, basé sur le contenu de getAllCountries :

la différence c'est que je veux afficher que les lignes de la table countries dont la factory (join) contient le settings->>'isOEEVisible'='true'
	
je veux que tu me rédige le contenu 


rajouter une popup pour pouvoir créer le token


Prochaine mission pouvoir changer settings->>
factory

lat_addToken

950
680




### Mercredi 2 Septembre 2026

getTreePartsEditable

Thing:SPTRS_Cause_Helper
Thing:**MES_OEE_Cause_Helper**

Thing Template:SPTRS_TT_Tree
Thing Template:**MES_OEE_TT_Tree**


Ana et Evan veulent se faire un point seulement


MES_Utils:getTokens


J'ai besoin que tu me rédiges le service THINGWORX getOEETokens donc sans return, qui va faire appel au service getTokens, qui va renvoyer une infotable, il faudra  créer un filtre dans cette infotable : on ne gardera que les enregistrements de la colonne "name" qui commencent par "trs_"

voici le contenu du service getTokens :


Adapte-moi le code getOEETokens pour qu'il fasse appelle à getTokens en remplissant l'input langage:"Default", et ensuite de renvoyer l'infotable reçu et triée dans le rsult, c'est-à-dire l'infotable MES_DS_Localization_Token





### Mardi 1 Septembre 2026

natanael.chdm@gmail.com
Mycarisnotmylife3&

Voir pour la maintenance
Lors de la création de la factory on puisse choisir si on l'affiche ou pas

ajouter dans le populate, rajouter une ligne avec les tokens
Cause of stop
Planned Stop

addTokenSprint21
Seulement OEE
Sélection dans le menu


lat_trs_causeOfStop
lat_trs_plannedStop

Synaptech

Mashup:**MES_Admin_PlannedStop**
MES_Admin_LicenseAndUsage

Mashup:**MES_Admin_Filters**
Mashup:**MES_Admin_PlannedStopList**

label-16 label-regular label-secondary8 dragme
label-25 label-bold


Mashup:SPTRS_Tile_CauseTreeAdministration



### Lundi 31 Août 2026

- [ ] Appel SLK
- [x] Message RH


On attend les écrans de Bastien
On attend le feu vert de Ana pour faire des modifications dans la partie MES


Dans le jeu League of Legends, il y a les régions suivantes :
- Bilgewater
- Iles Obscures
- Bandle
- Zaun
- Piltover
- Noxus
- Freljord
- Le Néant
- Ixtaal
- Ionia
- Shurima
- Targon
- Demacia
Je voudrais que tu me sortes le personnage moteur de chaque moteurs, ainsi que son caractère et ses actes, comme par exemple :

- Les iles obscures : Viego
- Noxus : La Rose Noire


Taux de Rendement Synthétique
MES_Mater_Admin
MES_mai_administration

getMainMenu

Morgan

OEE
MES_Admin
MES_TS_Admin_Utils

SPDAB_Role
SPDAB_Helper_UI
getRoleMenu

Overall Equipment Effectiveness (OEE)



MES_Admin_UserSettings
**MES_Admin_OEESettings**

getMenuTabUserSettings
**getMenuTabOEESettings**
- OUTPUT : INFOTABLE:MES_DS_Admin_Menu


MES_Admin_Users
**MES_Admin_CauseAlerts** (causes des alertes) - SPTRS_Tile_CauseTreeAdministration
MES_Admin_LicenseAndUsage
**MES_Admin_PlannedStop** (arrêts plannifiés)



## SEMAINE 34  |  DU 24 AU 28/08/2026
### Vendredi 28 Août 2026

La mauvaise nouvelle : c'est qu'on est que deux (On est bloqué pour avancé
La bonne nouvelle : c'est qu'on est au moins deux



Forfait vs/ Régis on facture à la journée
chaque jours on y réfléchit soit ils payent plus soit non


DTU : Développement en Temps Unitaire
Forfait : il va payer un montant fixe en jours
Ex: 10 jours
si moins de jours on gagne
si plus de jours on perd


Petite solution : tu peux dupliquer un mashup, intégrer un les modifications
Autre solution : la mise en place de condition de version

MES_Home_Leader
MES_Admin_Home
MES_Home


4238

4339

- L'été des gosses
- La guerre souterraine

SPTS_

Chercher où est-ce qu'on fait appel à WO et le mettre en invisible

Retour d'Alexia le 7 septembre, deux alternants de Nantes qui arrivent

C'est quoi l'art ? C'est élargir les horizons



SPTRS_Tile_Filters
SPTRS_Tile_StopList
{
	"id": "workOrderNumber",
	"title": "[[lat_trs_woNumber]]"
},


### Jeudi 27 Août 2026

sert toi de la variable : doesTokenExist dans ce code :

voici un exemple :
on passe de :
let existsCancel = doesTokenExist("lat_trs_Cancel");
addOrUpdateToken("trs_Cancel", !existsCancel, "Cancel", "fr", "Annuler");

A :
let doesTokenExist= doesTokenExist("lat_trs_Cancel");
addOrUpdateToken("trs_Cancel", !doesTokenExist, "Cancel", "fr", "Annuler");


lat_trs_unjustifiedStops
lat_trs_plannedStops


trs_unjustifiedStops
false
Unjustified stops
fr
Arrêts injustifiés


En tant qu'arret je 

les tiquets en 1 c'est de la vérification
Pas de calculs


lat_trs_unjustifiedStops

surtout avec Christopher
puis avec les RH



### Mercredi 26 Août 2026


Alors le populate fonctionne super bien, un seul problème les values (Token Value) et defaults values (Reference Value) sont vide (=???), comment faire pour les remplire de valeurs cohérentes ? Voici les fichiers qui vont t'aider à mettre à jour le service populate(ou à créer un autre service qui pourra remplir les tokens si tu considères que ça peut faciliter le fonctionnement)

Mon service doit pouvoir être réutilisé pour les déploiement, je reprends les bouts de codes, grâce à ces services

idée d'Ana : 

faire un substring


explique-moi pourquoi est-ce que tu passes à un traitement à l'unité ? Tu ne peux pas effectuer la même action mais avec une boucle ? en te basant sur les valeurs récupérées dans les fichiers SPDAB.xml, SPINI.xml et SPTRS.xml, avant de eme fournir, je veux que tu inspectes les 3 fichiers et que tu me dises si il y a un moyen de récupérer les valeurs ?

Bonne nouvelle le code à fonctionné, par contre pas parfaitement, maintenant quand je vais LocalizationTable:fr > le token lat_trs_Cancel à pour valeur de "Token Value" = "???" et "Reference Value"="Annuler", du coup je suis allé vérifier dans LocalizationTable:Default et quelle ne fut ma surprise en voyant que dans cette table, pour tous les tokens commençant par "lat_trs_" il y a "Token Value" = "(ayant une valeur en français alors que la valeur de défaut doit être en français)" et "Reference Value"="???" est-ce que tu sais comment corriger la LocalizationTable:Default


lat_trs_controls
lat_trs_processPlan

Point

Les importer

1. SP - INI
2. SP - DAB
3. SP - TRS

57649

createMinSchema
createSPINISchema
createEnum
createSPDABSchema
createSPTRSSchema
populateSPDAB
populateSPTRS



getStops

fcad_closing




lat_trs_unjustifiedStops
lat_trs_closing
lat_trs_plannedStops
lat_trs_waitingWo
lat_trs_maintenance
lat_trs_other
lat_trs_unplannedStops
lat_trs_noChainEdgeStock
lat_trs_other
lat_trs_technicalStops
lat_trs_printerStops
lat_trs_Pause
lat_trs_noMorePlastic
lat_trs_plasticStuck

### Mardi 25 Août 2026

97 en local
[[install_TWX_local]]

Je peux le faire sur un autre thingworx en local

Si c'est par teams ça va parce que c'est écrit
Si jamais je pose une question à l'oral, je note


30min : 0,0625
60min : 0,125
3h : 0,375
1j-30min : 0,9375
1j-60min : 0,875

0,625

Projet Interne - Sujet IA : 4RAG
1-1 avec Aurore
Réunion d'équipe

C'est d'y croire seul en étant à deux

exporter ces tokens sous format csv

je pense qu'on va partir sur 3 fonctions, une première fonction qui va servir à repérer tous les tokens commençant par "fcad_" contenu dans chaque fichier, donc je sais que du côté des mashups tu peux reconnaitre les tokens en cherchant "[[fcad_" et dans les services en cherchant "tokens: "fcad_"

Deuxième fonction, à partir de la fonction précédente 



Que pourrait rechercher mon Don Valmarone (mon personage, pirate craint de tous)? Que cherche Luigi dans sa vie (personne réelle de laquelle je m'inspire, chef de restaurant italien) ? A quels autres personnages de la pop culture est-ce qu'il peut être associé mon personnage (pour m'inspirer de leurs rêves) ?



### Lundi 24 Août 2026

Stand-up

un bug, nous avons bien accès 
- point dans l'après-midi bug squash

Sprint 21

81 story point
10 jours
TRS
Starte-packs
Mise en prod plus rapides

Latéco veut cette fonctionnalité pour les mexicains

Ticket : 4319 - Récupérer les tokens utilisés par INI, DAB et TRS pour créer le service de populate
- Récupérer les tokens utilisés dans SPINI, SPDAB et SPTRS
- Remplacer, pour chaque token récupéré, le préfixe **fcad_** par **lat_trs_**
- Créer le service pour ajouter ces tokens


/!\ RELEASE
Pour chaque livraison 2 tickets release
- rc1, c'est le premier, mise en recette
- celui qui n'a pas de rc1, c'est de la prod
On doit anoter toutes les actions que la personne va devoir suivre
Pour chaque production un document pdf à fournir au client
la liste des entitées à redémarrer
la persone qui va déployer doit pouvoir lire la liste des entitées qui ont été modifié
Si jamais on ajoute une **image** il faut le préciser
Dans la recette
Important de noter dans le ticket

- Si jamais il y a des bugs on peut partir sur rc2

sur le wiki : le Déploiement Thingworx depuis Git

Comme le projet est un peu gros, on a commencé à avoir des problèmes de perf
on détaille tout tout tout, pour ne pas avoir besoin de demander à l'équipe dev

Trouver la dernière modification qui a été déploiyée et faire la différence
nous avons besoin d'une confirmation client





# LATECOERE - Sprint 20  |  DU 03/08 AU 21/08/2026

**admin_dev@4cad_latecoere**
``` u*v3wPZjb&xNvT ```

[https://10.2.2.6/Thingworx/Composer](https://10.2.2.6/Thingworx/Composer "https://10.2.2.6/thingworx/composer")

Connexion au firewall impossible : Erreur de communication avec le service Stormshield SSL VPN.

## SEMAINE 33  |  DU 17 AU 21/08/2026
### Vendredi 21 Août 2026

En tant qu'OPERATOR :
- 6208282: STARTED - pdf edit
- 3739863: STOPED - pdf NON edit

isOpPDF_editable
getOperationState

Corriger 
asRetouchStarted
        let currentUser = Resources["CurrentSessionInfo"].GetCurrentUser();
        if (currentUser && Users[currentUser]) {
            let userRole = helperAdmin.getRoleFromUser({isactive: true, userName: currentUser});
            let isOperator = helperAdmin.role_operator === userRole;


Thing Shape:MES_TS_TextRec -> isOperationDisabledTEXTREC

closed plus de mofii
touchup
quand on cloture une opération

pas de end_date et touchup : started
regarder tout ce qui est en production

getFactoryConfig
lineId
division
wid
wonum


je récupère un cha



Dans inspection

3828386 - 0050 textrec

0070 
0070 doc

Je ne sais pas pourquoi il apparaisse pas. Mais tu pourras modifier les infos en base pour le start voir si tu peux modifier le reste. J'ai pas réussi a trouver mieux qui avait des doc / textrec

sauv.



requete pour récupérer 



            SELECT EXISTS (
                SELECT 1
                FROM mes.operation o
                CROSS JOIN LATERAL jsonb_array_elements(o.datatimes) AS elem
                JOIN mes.retouch r
                  ON r.id = (regexp_match(elem->>'state', '^id_(\d+)_TOUCHUP_STARTED$'))[1]::int
                WHERE o.work_order ='${wo}' and o.number = '${op}'
                  AND r.state NOT IN ('INSPECTED', 'CLOSED', 'DONE')
            );






6208282 
0070 




const helperAdmin = Things["MES_Helper_Administration"];
let isOperator = false;
let isUserNotAssignedOnOP = false;
let currentUser = Resources["CurrentSessionInfo"].GetCurrentUser();
if (currentUser && Users[currentUser]) {
    let userRole = helperAdmin.getRoleFromUser({isactive: true, userName: currentUser});
    isOperator = helperAdmin.role_operator === userRole;
    isUserNotAssignedOnOP = me.isUserNotAssignedOnOP({
        wo: wo,
        operation: op,
        readOnly: false 
    });
}


Things["MES_Helper"].


saveEditedDocuments



- [ ] code review
	Updated :
	- Thing Shape:MES_TS_Operation -> isOpPDF_editable
		- ajout du filtre userRole/retouchState/factory
	- Thing Shape:MES_TS_Documents -> saveEditedDocuments
		- filtre

	Creation :
	- Thing Shape:MES_TS_Operation -> asRetouchStarted
		- query qui regarde si une opération à une retouch encore en cours (est STARTED et non-cloturé)

#4251 Mise à jour des filtres d’édition et ajout d’un service détectant les retouches encore en cours.

- [ ] message de commit


### Jeudi 20 Août 2026

on va récuperer les datatimes
il faut vérifier si jamais elles sot en état CLOSED, DONE ou INSPECTED
Pour savoir si jamais il y a une END_DATE

un sevice qui va renvoyer true ou false pour rendre la modification faisable
ensuite on verra la query


- Stand-up : que parler du stand-up

tu vas me modifier ce service pour que le nouveau but soit de renvoyer true or false en allant chercher la colonne end_date, recherche avec ow et op, dans la table mes.retouch, si jamais le contenu est différent de [NULL] alors on renvoie true, sinon false

- En tant que controleller
- Panneau latéral gauche 1 -> 3784817

j'ai modifié :
- isOpPDF_editable
j'ai écris :
- getRetouchState


Il n'y a qu'en tant que Controller que je voir si leWO est en STOP ou START
En tant qu'Operator je peux voir si jamais il est Paused...

Test :
- En tant que controleller
- Panneau latéral gauche 1 -> 3740347 / 0040

Test 2 :
- En tant que controleller
- Panneau latéral gauche 1 -> 7025803 / 0090


### Mercredi 19 Août 2026
- [ ] Appel Centres des Finances Publiques

isOpPDF_editable 
- op = 0030
- wo = 6948550
- selected_file = /Thingworx/FileRepositories/MES_RP/PLM_EDITED_DOCUMENTS/6948550/DOC-FI-OP30-SPRT_COM_RHPAN_M02_BG_EN-C-01 (Official)_0000672_2026-04-29_08_25_21.pdf
- fileExtension = .pdf

- op = 0050
- wo = 6044208
- selected_file = /Thingworx/FileRepositories/MES_RP_PLM/ProcessPlan_Documents/DOC-FI-OP50-RH_PAN_STR_M02-A-01.pdf
- fileExtension = .pdf


getRetouchState donne false
- op = 0050
- wo = 6044208

sql_getRetouches

Nous sommes à 57%... il reste 3 jours

Point Kentata

Clément et 
du temps affecté
comment traiter, 


je ne sais pas comment traiter quand il y a deux enregistrements avec le même work_order

en état PRODUCTION ou INSPECTION

si le start à été cliqué via datatime

6208282

Panneau latéral gauche 1
3740347


regarder les end_date
state sert à informer l'utilisateur

state_touchup_closed
item_inspected

Controller : New Touch Up
Operator : Status Production
Controller : Status Inspection

Operator : Start -> ouvre une popup

work_order = '3740347' AND number = '0020'


#### Consigne 4251
Je veux réaliser la user story suivante : En tant qu'operateur, je peux modifier les documents/text-rec quand je travaille sur une retouche

Voici la consigne :
Demande originale client    
Ajouter la possibilité de modifier les documents et les text-rec quand on travaille sur la touchup ? 

Aujourd'hui on peut pas car le MES considere l'OP "cloturée"

Liée à l'US #4218 sur le temps des touchup.

Je reste dispo pour plus d'info

``@<Ana Paula DUARTE>@<POUCHADON Florent>@<Christopher POULARD>  
  
---
  

Contexte
Aujourd'hui, lorsqu'une opération est clôturée, les documents et les Text Rec associés ne sont plus modifiables.

Cependant, dans le cadre d'une retouche en cours de traitement par la production, l'opérateur peut être amené à compléter ou corriger ces informations alors même que l'opération associée est déjà clôturée.

Il est donc nécessaire de permettre l'édition de ces données pendant le traitement de la retouche.

Description
Lorsqu'une retouche est associée à une opération clôturée :
*   l'opérateur peut modifier les documents associés à l'opération ;
*   l'opérateur peut modifier les Text Rec associés à l'opération.

Cette possibilité devient disponible uniquement après que l'opérateur a cliqué sur **Start** sur la retouche.
Lorsque la retouche est mise en **Pause**, les documents et les Text Rec restent modifiables.
Cette possibilité est disponible uniquement tant que la retouche reste dans le périmètre de la production.

Lorsque la retouche est envoyée à l'inspection, le comportement actuel est conservé.

Comportement attendu
Cas 1 : opération clôturée avec retouche en production non démarrée
Si :
*   l'opération est clôturée ;
*   une retouche à effectuer par la production est associée à l'opération ;
*   l'opérateur n'a pas encore cliqué sur **Start** ;

Alors :
*   les documents ne sont pas modifiables ;
*   les Text Rec ne sont pas modifiables.

Cas 2 : opération clôturée avec retouche en production démarrée
Si :
*   l'opération est clôturée ;
*   une retouche à effectuer par la production est associée à l'opération ;
*   l'opérateur a cliqué sur **Start** ;

Alors :
*   les documents sont modifiables ;
*   les Text Rec sont modifiables.

* * *

Cas 3 : retouche mise en pause
Si :
*   la retouche est en pause ;

Alors :
*   les documents restent modifiables ;
*   les Text Rec restent modifiables.

* * *

Cas 4 : retouche envoyée à l'inspection
Si :
*   la retouche est dans une étape d'inspection ;

Alors :
*   les documents ne sont plus modifiables ;
*   les Text Rec ne sont plus modifiables ;

et les règles actuelles s'appliquent.

il faut faire une query qui va aller voir dans la table mes.operation le champ datetimes JSON, si jamais il est égal à null, on passe à la suite, voici un exemple de contenu dans ce champ :
[
  {
    "state": "STARTED",
    "period": 1,
    "datetime": 1689005122781,
    "username": "0018671"
  },
  {
    "state": "STARTED",
    "period": 2,
    "datetime": 1689005123121,
    "username": "0018671"
  }
]

recupérer le state du tableau json et voir si jamais il y en a qui sont en "CLOSED" ou "INSPECTED", on passe à la ligne suivante
l'idée serait d'aller comparer avec le contenu de la table mes.retouch

state_touchup_closed
state_touchitem_inspected


### Mardi 18 Août 2026

- [x] Appel YNOV
- [x] Appel Casse Auto Pollestre
- [x] Appel Casse Auto Toulouse
- [ ] Appel Carrosserie


606345

3740348

Mashup:MES_NewPairing_Popup
Thing Shape:**MES_TS_WorkOrder**

filter and suppr pairing on closed OF

Nouveau tiquet :
4251 : En tant qu'operateur, je peux modifier les documents/text-rec quand je travaille sur une retouche

NFC Card

panneau lateral droit 1

prendre une OP qui est démarrée
OP_file
0030
6044275
le mécanisme arrive déjà, il faut ajouter la condition,

Donc à condition que l'user ai appuyer sur START on peut modifier, on ne peut plus si jamais on appuis sur PAUSE

table retouche
retouching_sheet je peux prendre en compte le state CLOSED (si c'est CLOSED on s'en fou)
si c'est pas CLOSED on regarde dans la table operation (pour savoir si il a appuyé sur le start (datatimes)) 

LBG

Tile_OperationFIleDisplay
MES_OperationPDF


- pouvoir modifier le fichier
- pouvoir modifier le textrec

à vérifier : PAUSE/CLOSED ou START
Que pour l'opérateur
Pas le controller

#### Service MES_TS_Operation:**getRetouchState**


``` js
// Output par défaut
let result = "NO_RETOUCH";

// Vérification des inputs
if (!wo || !op) {
    result = "NO_RETOUCH";
} else {

    // Récupération des retouches associées à l'OF
    let retouches = me.sql_getRetouches({ of: wo });

    if (retouches && retouches.rows.length > 0) {

        let rows = retouches.rows.toArray();

        // Filtrer les retouches correspondant à l'opération
        let related = rows.filter(r => r.operation === op);

        if (related.length > 0) {

            // Dernière retouche (la plus récente)
            let last = related[related.length - 1];

            // Déduction de l'état métier
            if (last.inspection_flag === true) {
                result = "INSPECTION";
            }
            else if (last.state === "PAUSED") {
                result = "PAUSED";
            }
            else if (last.state === "STARTED") {
                result = "STARTED";
            }
            else {
                result = "NOT_STARTED";
            }
        }
    }
}

// ThingWorx lit uniquement la variable "result"
````



#### Dans le service MES_TS_Operation:**isOpPDF_editable**
ajouter :

```js
// Output par défaut
let result = false;

// 1. Récupération de l'état de l'opération
let tmp = me.getOperationState({
    workOrder: wo,
    operation: op
});

// 2. Vérification de l'affectation utilisateur
let isUserNotAssignedOnOP = me.isUserNotAssignedOnOP({
    wo: wo,
    operation: op,
    readOnly: false 
});

// Si l'utilisateur n'est pas assigné → refus immédiat
if (!isUserNotAssignedOnOP) {
    // 3. Récupération de l'état de la retouche associée
    let retouchState = me.getRetouchState({
        workOrder: wo,
        operation: op
    });

    // 4. Détermination si la retouche permet l'édition
    let canEditBecauseOfRetouch = false;

    // Cas 2 : retouche démarrée
    if (retouchState === "STARTED") {
        canEditBecauseOfRetouch = true;
    }

    // Cas 3 : retouche en pause
    if (retouchState === "PAUSED") {
        canEditBecauseOfRetouch = true;
    }

    // Cas 4 : retouche en inspection → interdit
    if (retouchState === "INSPECTION") {
        canEditBecauseOfRetouch = false;
    }

    // Cas 1 : retouche non démarrée → interdit
    if (retouchState === "NOT_STARTED") {
        canEditBecauseOfRetouch = false;
    }

    // 5. Vérification du fichier sélectionné
    if (!selected_file || selected_file === "") {
        result = false;
    } else {

        // 6. Vérification de l'extension PDF
        if (!fileExtension || (fileExtension.toUpperCase() !== ".PDF" && fileExtension.toUpperCase() !== "PDF")) {
            result = false;
        } else {

            // 7. Logique finale : OP autorisée OU retouche autorise l'édition
            if (Array.from(me.authorized.states).includes(tmp) || canEditBecauseOfRetouch) {
                result = true;
            } else {
                result = false;
            }
        }
    }
} else {
     result = false;
}

// ThingWorx lira la variable "result" comme Output (BOOLEAN)


```


### Lundi 17 Août 2026

- Stand-up
- la fonctionnalité delete existe déjà pour un autre profil, 
	- je vérifie les services, le code qui alimente la table, qui aura
	- role: supervisor

As an operator/controller, i need a searchbar to find the WO to be paired


let isController = Things["MES_Helper_Administration"].role_supervisor === userRole ? true:false;
let isOperator = Things["MES_Helper_Administration"].role_supervisor === userRole ? true:false;

j'aurais besoin de faire en sorte que mon service supprime
Tiquet 3704 : As an operator/controller, i need a searchbar to find the WO to be paired
Updated :
Thing Shape:MES_TS_WorkOrder -> getTargetWOFromWO
ajout des lignes 6-7 :
	let isController = Things["MES_Helper_Administration"].role_controller === userRole ? true:false;
	let isOperator = Things["MES_Helper_Administration"].role_operator === userRole ? true:false;
Modification de la ligne 32 :
	if ((isSupervisor || isController || isOperator) && !isReadOnly) {

getTargetWOFromWO
- wonum = xl
- isReadOnly = false

getPairableWOForLine
- lineId = 42
- wonum = 6776861

Update :
Thing Shape:MES_TS_WorkOrder -> getPairableWOForLine
Complexification de la requête, ajout de nouvelles conditions dans le WHERE

#### Sauvegarde Thing Shape:MES_TS_WorkOrder -> getPairableWOForLine

```js

    let sql = "SELECT distinct wo.number, TRIM (LEADING '0' FROM CAST (wo.number AS TEXT)) as number_display, " + 
        "CASE WHEN (wo.datasap->>'OTP') is not null THEN coalesce(NULLIF(wo.datasap->>'OTP', ''), '-') " + 
        "ELSE '---' END as otp, " +        
        "CASE WHEN (wo.datasap->>'RANK') is not null THEN coalesce(NULLIF(wo.datasap->>'RANK', ''), '-') " + 
        "ELSE '---' END as rank_display, " +  
        "CASE WHEN (wo.datasap->>'MSN') is not null THEN coalesce(NULLIF(wo.datasap->>'MSN', ''), '-') " + 
        "ELSE '---' END as msn, " + 
        " wo.number_parent, w.line_id, wo.process_plan_id, " + 
        "COALESCE(pph.process_plan,'-') as process_plan, COALESCE(pph.process_plan_date1 ,'-') as date1, COALESCE(wo.datasap->>'FAI','-') as fai, " +
        "wo.datasap->>'FINISH_DATE' as finish_date, wo.datasap->>'MANAGER' as manager, wo.datasap->>'MATERIAL' as article, wo.datasap->>'MATERIAL_TEXT' as article_designation, " +
        "COALESCE(wo.datasap->>'DESTINATION','---') as destination, COALESCE(wo.datasap->>'AIRCRAFT_PROGRAM','---') as aircraft_program, " +
        "wo.datasap->>'TARGET_QUANTITY' as target_quantity, wo.datasap->>'UNITY' as unity, COALESCE(wo.datasap->>'TARGET_QUANTITY','---') || ' ' || COALESCE(wo.datasap->>'UNITY','---') as target_quantity_unit, " +
        "'---' as first_location, COALESCE(wo.dataplm->>'ARTICLE_CLASS','-') as article_class, COALESCE(wo.datacustom->>'COMPL_INFO','') as compl_info, " + 
        "wo.datasap->>'WO_VERSION' as wo_version, " +
        "wo.state, wo.priority, wo.creation_date, wo.modification_date, wo.end_date, wo.end_user " + 
        "FROM MES.WORK_ORDER wo " +
        "INNER JOIN MES.OPERATION op ON wo.number = op.work_order " +
        "LEFT OUTER JOIN MES.PROCESS_PLAN_HISTORY pph " +
        "ON wo.process_plan_id = pph.process_plan_id " +    
        "INNER JOIN MES.WORKSTATION_SAP ws ON op.datasap->>'WORK_CENTER'= ws.number " +
        "INNER JOIN MES.WORKSTATION w ON w.id= ws.workstation_id " +
        "INNER JOIN MES.WORK_CENTER_SAP wc ON wc.work_center = ws.number " +
        "INNER JOIN MES.FACTORY f ON f.division = ws.division " +
        "AND f.id = wo.factory_id " +
    	"WHERE w.line_id = " + lineId + " AND wo.state != '" + stateDeleted + "' AND wo.number NOT IN ('"+wonum+"');";

```


## SEMAINE 32  |  DU 10 AU 14/08/2026
### Vendredi 14 Août 2026

gris : #707070
bleu marine : #0c3691
bleu foncé : #0c294d


Petit point avec
remplie la convention de formation, on est sensé recevoir, 
- Maël rentre le 17

Novembre 2028
promesse d'embauche début de semaine prochaine

1. code review
2. next user story

ce que j'ai modifié :
3704
Updated :
- Mashup:MES_NewPairing_Popup

faire un service qui va check 


renard mange oiseau
oiseau mange insecte
insecte mange plante
plante mange bactéries
bacteries mange cadavre

### Jeudi 13 Août 2026

[[lat_wo_number]]

border-bottom
--black-color
### Mercredi 12 Août 2026


Le composant à une propriété qui fonctionne mal, qui a déjà une fonction de trie
- lineId = 2
- wonum = 3739850

### Mardi 11 Août 2026



htmlDisplay

Un filtre :
- Numéro d'OF ;
- MSN ;
- Lot.

1. filtre js
2. triage + filtre js
3. query SQL

query infotable
- filter()
- filter.array()

trouver les champs dans le service


msn
- Numéro d’OF (wonum)
- MSN
- Lot (wo_batch)

id STRING
wonum NUMBER
msn STRING
wo_batch STRING

Query() n’existe que sur les InfoTables générées par un DataShape + DataQuery dans un service SQL ou dans un service de type Query PAS sur les InfoTables JavaScript.


2 services :
- filterWorkItems()
- getWorkItemsMinimal()

filter(array)
est-ce que getWorkstationOF est utilisé ailleurs ? je ne sais pas comment faire
c'est utilisé dans 2 mashups

Dans le mashupb
- filterWorkItems()

je vais l'adapter pour les 3 champs


la seule chose qui compte ce n'est pas la revanche mais l'identité

Tiquet 4261 :

Création :
Thing Shape:MES_TS_WorkOrder -> **filterWorkItems**

Updated : 
Mashup:MES_Master :
- widget : **FCADCarbonSearch-256**
- Data : **filterWorkItems**

Next User Story : As an operator/controller, i need a searchbar to find the WO to be paired
### Lundi 10 Août 2026

On avait trouvé un bug

Tiquet 4226
Modifications :
Updated : Mashup:MES_Admin_UserSettings
- Création du container-76
- Création de la Fonction > Events Routers > spinVisibilityRouter
- Création de la Fonction > Expressions > showSpin
- Création de la Fonction > Expressions > hideSpin

Est-ce que je close le tiquet 4226, j'attends que quelqu'un le valide

J'observe pour le tiquet 4261


Qu'est-ce que je peux me poser comme questions ?


- Récupérer les données
- Trouver les widgets
- un champ pour tester les 3 colonnes

il ne faut pas qu'il y ai d'impact sur MESPE, faire attention, ce service peut être utilisé ailleurs

Modification du service d'affichage

- Je ping Ana pour commit

un service dans le helper principal, dans des helpers
3 services à modifier
le faire rapidement
faire les query
search
like


ExplodeInfotable
CarbonOperation


MES_Helper.getWorkstationOF()
Ajouter INPUT : searchFilter STRING
result = Things[helper].getWorkstationOF({
    wid: wid,
    machine: machine,
    allstate: allstate,
    searchFilter: searchFilter
});



MESAS_Helper.getWorkstationOF()
Ajouter INPUT : searchFilter STRING
AND (
    WO.number ILIKE '%' || ${searchFilter} || '%'
    OR WO.datasap->>'MSN' ILIKE '%' || ${searchFilter} || '%'
    OR WO.datasap->>'LOT' ILIKE '%' || ${searchFilter} || '%'
)

MESIS2_Helper.getWorkstationOF()
Ajouter INPUT : searchFilter STRING
AND (
    WO.number ILIKE '%' || ${searchFilter} || '%'
    OR WO.datasap->>'MSN' ILIKE '%' || ${searchFilter} || '%'
    OR WO.datasap->>'LOT' ILIKE '%' || ${searchFilter} || '%'
)

MESPE_Helper.getWorkstationOF()
Ajouter INPUT : searchFilter STRING
AND (
    WO.number ILIKE '%' || '${searchFilter}' || '%'
    OR WO.datasap->>'MSN' ILIKE '%' || '${searchFilter}' || '%'
    OR WO.datasap->>'LOT' ILIKE '%' || '${searchFilter}' || '%'
)


Parfait, maintenant, je veux tester dans un mashup isolé les bindings pour mettre en place la recherche, donc j'ai un champ, qu'est-ce que je dois faire

filtrer les infotables
.sort()
.filter()
array

Je mets en brute

Deux services :
1 qui va faire l'appel du début
1 qui va récupérer l'appel du début pour ne récupérer que les 3 informations nécessaires pour le filtre et navigation
1 qui va filtrer en fonction



overkill : trop de travail pour ce que ça rapporte


- allstate = true
- wid = 6
- machine = undefined

J'ai besoin d'un service qui va récupérer une infotable MES_DS_WorkItem avec les colonnes :


id, wid, msn, wo_batch, wonum, reference, designation, fai, machine, machine_duration, mill, prgm_number, tool_code, material_ref, machine_prgm, 



## SEMAINE 31  |  DU 03 AU 07/08/2026
### Vendredi 7 Août 2026

Dès que je reprends une User Story, petit point avec Ana

Rester cohérent
Poser les questions spécifiques : est-ce que ça existe déjà ?

Nous avons au moins deux exemples 
List of WorkOrders

Pour tester le User Story :
- je fais reload
- inspecter la page > ralentir le navigateur

- [x] supprimer : faire le ménage

A la place du code review on écrit dans la tâche, dans la discussion, on écrit ce qu'on a modifié
Test Squash

Ce que j'ai modifié

Regarder tous les services
pour chaque filtre je le fais passer par le spin

Updated : Mashup:MES_Admin_UserSettings
- Création du container-76
- Création de la Fonction > Events Routers > spinVisibilityRouter
- Création de la Fonction > Expressions > showSpin
- Création de la Fonction > Expressions > hideSpin



Mashup test : PTC_Default
Analyse c'est quoi les services, les widgets

### Jeudi 6 Août 2026

adapte cette requete :
"SELECT DI.id, DI.token_name, DI.dropdown_name, FD.state, DI.creation_date, DI.creation_user, DI.modification_date, DI.modification_user, DI.position FROM MES.DROPDOWN_ITEM DI  " +
        "INNER JOIN MES.FACTORY_DROPDOWN_ITEM FD ON DI.token_name = FD.item_token_name "+
        "WHERE FD.factory_id = " + factoryId + " AND DI.dropdown_name = '"+dropdownName+"' "+
        "ORDER BY DI.id ASC;";

En t'inspirant de cette requête :



Quand j'affiche la page il faut que les numéros soient réorganisés donc réécris dans la base ?
mais si la condition WHERE change, l'ordre va changer
l'idée c'est de pouvoir sauvegarder l'ordre que l'utilisateur configurera


Il fallait type différents
Corriger les numéros maintenant

J'ai le tableau dropdown_item, à condition que le champ dropdown_name ="pause_cause", je veux que chaque enregistrement ai sont champ "position INTEGER" réécris avec les numéros de 1 à x-éléments, crée-moi un code qui puisse me réécrire les valeurs du champ position



### Mercredi 5 Août 2026

Tiquet : 4240
- [ ] UPDATED Mashup:MES_Admin_Dropdown
- [ ] UPDATED Thing Shape:MES_TS_DropdownItem -> getDropdownItemsByDropdownNameAndFactory
- [ ] UPDATED Data Shape:MES_DS_DropdownItem

helper

deploy.createDropdownItemPositionColumn();


Ana ne nous demandera pas de faire des codes reviews

Edge, il faut tester avec Edge care c'est le navigateur que le client utilise
Pas de delete
Pas de Edit

nouveau service unitaire dans MES_TS_Deployment_Sprint20
noter ce qu'on a modifié
MESPE


initProd_v1-20-0_MESPE
initRelease_v1-20-0-rc1_MESPE
initProd_v2-20-0_MESPE
initRelease_v2-20-0-rc1_MESPE

mais on n'est pas en vacances, on n'a pas le temps, tu ne te fais pas de services qui te ferons
être plus méthodique, retirer edit / delete, 

event5 : UP
event6 : DOWN

Remplir les positions à chaque fois
créer les services superieur et inférieur
et ensuite la partie impacte, faudra que je demande où est-ce que c'est touché


Je dois réaliser un système dans lequel je dois afficher une liste de données en fonction des données factoryId INTEGER et dropdownName STRING, ci-joint le code du service en question :
let result = Resources["InfoTableFunctions"].CreateInfoTableFromDataShape({infoTableName: "InfoTable", dataShapeName: "MES_DS_DropdownItem"});
let items = Resources["InfoTableFunctions"].CreateInfoTableFromDataShape({infoTableName: "InfoTable", dataShapeName: "MES_DS_DropdownItem"});
if (factoryId > 0) {
    let sql = "SELECT DI.id, DI.token_name, DI.dropdown_name, FD.state, DI.creation_date, DI.creation_user, DI.modification_date, DI.modification_user, DI.position FROM MES.DROPDOWN_ITEM DI  " +
        "INNER JOIN MES.FACTORY_DROPDOWN_ITEM FD ON DI.token_name = FD.item_token_name "+
        "WHERE FD.factory_id = " + factoryId + " AND DI.dropdown_name = '"+dropdownName+"' "+
        "ORDER BY DI.id ASC;";
    let dropdownItems = Things["MES_DB"].runQuery({
        query: sql
    });
    for (i=0; i < dropdownItems.length; i++) {
        let row = dropdownItems[i];
        let displayName = Resources["RuntimeLocalizationFunctions"].GetEffectiveTokenForLanguage({language: 'Default', token: row.token_name});
        let newEntry = {
            id: row.id,
            tokenName: row.token_name,
            factoryId: factoryId,
            display_name: displayName,
            dropdownName: row.dropdown_name,
            state: row.state,
            position: row.position
        };
        items.AddRow(newEntry);        
    }
    // result: INFOTABLE dataShape: "MES_DS_DropdownItem"
    result = Things["MES_Helper"].formatDropdownAdmin({
        items: items /* INFOTABLE */
    });

}

la liste sera différente puisqu'il n'y aura pas forcément les mêmes éléments dans les différentes listes si les INPUTs changent, j'ai pour mission d'afficher une colonne indiquant la position de chaque élément grâce au champ "position", hors je veux que ça aille de 1 à x-élément pour chaque hors si l'input change, je vais avoir différent enregirstrements et peut-être un enregistrement dans un 

DBeaver


### Mardi 4 Août 2026

MES_DB_SCHEMA
MES_Deployment
faire un ALTER



### Lundi 3 Août 2026

**admin_dev@4cad_latecoere**
``` u*v3wPZjb&xNvT ```

https://10.2.2.6/Thingworx/Composer/#/modeler/details/Mashup~MES_Admin_Dropdown/design?mode=edit


Onboarding Sprint 20
Azure Devlops/Latecoere/MES PE/Overview/Wiki/Environnements
https://dev.azure.com/Latecoere/MES%20PE/_wiki/wikis/Montredon.wiki/26/Environnements
PRO_PE c'est le serveur master
Pour les DEV c'est plutôt PROD_AS et PROD_IS

Pour dev 1 serveur 
	- on mélange tout
Pour recette 1 serveur 3 instances
Pour test 1 serveur 3 instances

MESIS logbook

Ce projet à commencer voilà beaucoup d'années, les règles changent

**- C'est quoi un helper ? Helper = Controller**

PE : pièces élémentaires
IS : 
AS :
Clément va faire en sorte qu'on puisse suivre la licence (new type) combien on achetés, combien utilisées
par rapport à toutes les applications latecoère


11h30

Ecran qui sert 
4204 Gérer l'ordre des IMP (Drop Down)
Créer la colonne + bdd
je m'inspirerais de Structure / Workstation
MES_Admin_Dropdown
MES_Admin_Workstation


3704 : As an operator/controller, i need a searchbar to find the WO to be paired
WO : Work Order
OF : Ordre de Fabrication

4226 : Ajouter un indicateur de chargement sur la page User Settings


# LM - Sprint 5  |  DU 08 AU 19/06/2026

## SEMAINE 27  |  DU 08 AU 10/07/2026

### Vendredi 10 Juillet 2026


Exemple 1 :
Kai
Hot-headed, loyal, unstoppable. He doesn't follow orders, he follows instinct. Every flame he wields burns for family, for legacy, for something worth protecting.

He isn't the fire, he's the reason it spreads

Exemple 2 :
Kevin Levin
Hecan turn into anything, except who he used to be. Steel, stone, plasma, pain - he's worn them all. Every fight leaves him less human, more unstoppable.

He's the weapon that survived his own shrapnel.


je télécharge le fichier à la main


Pr Maro
Inégallable, bienveillante, insaisissable. Elle enseigne à tuer tout en apprenant à vivre. Derrière son sourire immuable se cache un compte à rebours, et derrière chacun de ses cours, une dernière leçon.  
Elle n'est pas le monstre que l'on doit abattre, elle est le professeur que personne n'oubliera.



### Jeudi 9 Juillet 2026

Un Milestone c'est comme un sprint
Backlog c'est comme "design"

récupérer l'arbre git

Rédige moi un service qui va prendre un fileName STRING en INPUT et qui va allé vérifier si ce fichier existe dans LM_RP/LM_BinaryRepository/

mahatma

license_923e4567-e89b-12d3-a456-426614174007.bin

### Mercredi 8 Juillet 2026

- [x] mail IT gitlab
- [x] Dokeos Kantata
- [ ] Code Review/Dev


Rédaction d'un mail à l'attention de l'IT de mon entreprise pour leur demander quelle est la démarche à suivre pour activer mon comte gitlab, car j'ai des dificultées à l'ouvrir


Et si c'était une professeur de géographie, et qu'elle demandait à chacun d'être un navigateur, "Je veux qu'à la fin de l'année vous soyez tous des navigateurs aguéris" dans la vie il faut pouvoir choisir un CAP, c'est mon idée la plus prométeuse, mais j'aimerais pouvoir construire autour du lycée particulier dans lequel l'histoire va se dérouler, je voudrais que ce soit les relié avec les classes Pro (souvent dégradés à côté de la voie générale), je voudrais me baser sur le lycée d'argelès sur mer, le lycée Christian Bourquin qui a une section pro basée sur la restauration, donne-moi d'autres formations professionnelles dans un lycée (je voudrais échanger la restauration contre autre chose)

Plus j'y pense et plus je me dis que je vais garder les métiers de la restauration car je m'en fais une image d'équipage pirate, chacun à son poste, la navigation, la prise de décision, chacun trouver sa place, ses affinités... j'aurai besoin du défis que Pr Maro met à toutes la classe sous peine de raser le monde tel qu'il est connu, je veux un vrai danger, si jamais ses règles ne sont pas respectées elle ouvrira le portail des enfers

Bon on va faire par analogie :
- elle a alzheimer
- elle perd la mémoire
- elle a peur
- elle regrette
- elle est en colère

Il faut réussir à la mettre à terre
Il faut réussir à la coincer à un seul endroit

Kentata :
1 - gestion des projets
2 - opportunity : piste commerciale qualifiée
3 - proposal : le temps
4 - engagement : rojet à livrer
5 - 
6 - assigment : allocation de ressources
7 - Milestone : jalon de facturation
8 - Task : un ou plusieurs assigments
9 - temps saisi : feuilles de temps
10 - lien projet/élément : un projet possède au moins un élément


Il y a un jeu vidéo sur PC qui consiste à créer de nouvelles sociétés extraterrestres, choisir l'espèce, le modèle économique, les affiliations politique, la technologie..., j'ai un ami qui m'a montré le menu et pour choisir l'espèce il y avait des onglets :
- humanoid
- plantoid
- ... (rochers)
- ... (mammifères)

est-ce que tu vois de quel jeu vidéo je parle ?


1 - connexion : SSO
2 - tableau de bord
3 - barre de recherche / icone gaufre
4 - naviguer entre les modules
5 - barre de recherche
6 - filtrer et orga données selon les besoins
7 - étoile en haut droite


1 - my calendar
2 - my tasks
3 - 3/3
4 - jour/semaine
5 - feuilles de temps
6 - 3/3
7 - crayon
8 - plusieurs temps sur une ligne
9 - sur site ou pas
10 - chef de projet/manager

## SEMAINE 24  |  DU 15 AU 17/06/2026

### Mercredi 17 Juin 2026


Le weekend a Sa Riera dépendra de la semaine où papa sera là
Le weekend à Clairemond dépendra de l'heure à laquelle je rentre du brésil

- [ ] Weekend Sa Riera
- [ ] Weekend Clairmond Ferrand

Cas 1 : Settings > ajout > annuler
Cas 2 : Settings > suppr > annuler
Cas 3 : Settings > suppr > ajout > sauvegarder



Est-ce que ce serait faisable :
- 


Validator qui sert à savoir si jamais on a un nouveau fichier binaire ou pas

### Mardi 16 Juin 2026
Boolean, il est en entrée dans le service de sauvegarde

Christopher

Licence Keepware (connectivité entre machines, connexion automate)
Licence Phoenix (plateforme utilisée)


### Lundi 15 Juin 2026

Mémoire de fin d'étude
- 
Validation de Compétence
- 


## SEMAINE 23  |  DU 08 AU --/06/2026

### Vendredi 12 Juin 2026

stand-up :
- on réécrit les adresses mail en bdd, les email existent déjà
on associe un groupe à une licence, on modifie le groupe ensuite, ça change pas pour les 
checkbox FCAD


ça dépend des projets
passage de Azure DevOps

script de migration

De la prod client en dents de scie, peu d'activité
pour être 

Kandata le 1er

la minute de silence


### Jeudi 11 Juin 2026

Modifier la configuration du tableau

getfilter

Je vais 

Question design :
- Les boutons importer et Exporter sont situé au niveau du toggle-button Filtre

result = "data:text/csv;charset=utf-8," + encodeURIComponent(input);


Rédige-moi mon service clerExportDownload, qui va prendre comme input file_name, à partir de ce file_name il faudra aller chercher le fichier dans LM_RP/LM_CacheRepository et le supprimer, output INFOTABLE ErrorMessage (success BOOLEAN, message STRING, data STRING)

Analyse moi ce service :

Je veux que tu m'adaptes ce service :

car je veux ajouter une configuration de dashboard en json, voici la configuration de base :

Pour chaque licence, si uri_binary_file est différent de null alors on met la ligne pour pouvoir télécharger, si c'est égal à null, alors je ne veux pas "télécharger" dans la config

Gan'Roh

[
    {
        "icon": "fas fa-cog",
        "label": "Menu",
        "param": "Param1",
        "event": "Event1",
        "style": ""
    }
]

/Thingworx/FileRepositories/LM_RP/LM_CacheRepository/
LM_CacheRepository/without-profile-picture.png

Bon, j'ai besoin d'aide pou mettre en place une logique de mashup, quand j'accède à la page LicenseSettings j'ai un bouton "Poubelle" qui me permet de supprimer le fichier binaire de la licence, ce bouton "Poubelle" fait appel au service removeBinaryFile, sauf que j'ai oublié un petit détail dans la logique UI/UX, je suis dans les réglages donc les changements ne sont pas sensés s'effectuer tant que je n'ai pas appuyé sur le bouton "Sauvegarder", comment faire pour que 


uri_binary_file




### Mercredi 10 Juin 2026

Message du commit :
add/update license binary file import, bugs resolved
#4123 #4587 #4583 #4584

Les statuts étaient calculés mais pas bien mis à jours dans la base
**Modifié :**
J'ai mis à jour le service 
Thing Shape:LM_TS_Logic -> UpdateAllLicensesStatus
j'ai modifié l'appel du service qui met à jours les statuts
- let updateResult = Things[me.model].LM_DB_UpdateStatus({

- [x] Commit

result = (input !== null && input !== undefined && input.trim() !== "");

J'ai un problème sur mon mashup thingworx et j'ai beaucoup de mal à le décrire
j'ai un event7 qui fait appel à une expression fullPathFile, voici son contenu :
if (input !== null && input !== undefined && input.trim() !== "") {
  result = '/Thingworx/FileRepositories/LM_RP/LM_BinaryRepository/' + input;  
} else {
  result = "";
}
qui va vérifier si quand on lance event7, input est vide ou pas (donc est-ce que le nom du fichier sur lequel on clique est définit ou pas)

Cette expression a un trigger event définit comme "Changed" que j'ai lié à un validator qui va juste servir à renvoyer un True ou False pour faire appel à une notification

Comment est-ce que je peux faire pour que mon expression fullPathFile appelle mon validator à chaque fois que event7 est trigger, je ne veux pas attendre que result change



### Mardi 9 Juin 2026


Rédiger le code review
Effectuer le code review

- [ ] RDV médecin
- [x] Mail à ma mutuelle
- [ ] kdo marino
- [ ] kdo papa
- [ ] 

montée en compétence en Docker Desktop
s'auto-former
manipuler sans l'IA

je veux rédiger un mail pour demander à ma mutuelle si jamais elle couvre les rdv chez l'ostéopathe, est-ce que je serait remboursé ? à quel pourcentage ?



#### 4209 - En tant qu'utilisateur, je peux télécharger le fichier d'une licence
**Ajouté :** 
Mashup: LM_Tile_LicenseList > Carbon Table > properties > menu - config
ajout de l'event 7 permettant de télécharger le fichier binaire de la licence
**Event7** appel **fullPathFile** qui va vérifier si pour la licence sélectionner, un fichier bianire existe ou non dans le dossier '/Thingworx/FileRepositories/LM_RP/LM_BinaryRepository/' ; après confirmation, on télécharge le fichier et on envoie la notification

**Modifié :**

**Supprimé :**

#### 4123 - En tant qu'utilisateur, je peux associer un fichier binaire lors de l'ajout d'une licence
**Ajouté :**
Mashup: LM_LicenseAdd
Tout fichier sélectionné est uploadé dans '/Thingworx/FileRepositories/LM_RP/LM_CacheRepository'
Si et seulement si l'utilisateur appuie sur 'Ajouter' en faisant appel au service addLicense, le fichier est déplacé de LM_CacheRepository à LM_BinaryRepository afin de bien le ranger

**Modifié :**

**Supprimé :**



#### 4587 - Bug des statuts des licences qui ne se mettent pas à jour
**Ajouté :**

**Modifié :**

**Supprimé :**

#### 4583 - Les licences archivées apparaissent dans les graphiques
**Ajouté :**

**Modifié :**

**Supprimé :**

#### 4584 - Lorsqu'on prolonge une licence, il est possible de mettre une date inférieur à la date d'expiration actuelle
**Ajouté :**

**Modifié :**

**Supprimé :**



liatech

La dette cognitive
La dette technique




Le but c'est de valider des compétences
je veux apprendre 

Je veux rédiger un dossier de validation, 
comment est-ce que je peux faire ?

J'ai 

PS2PAL


Message du commit :
add/update license binary file import, bugs resolved
4123, 4583, 4584



### Lundi 8 Juin 2026

Stand-up :
- sprint 5 ?
- la semaine précédente en déplacement

Finir l'installation en local du License Manager
Zak à pris 2 jours pour l'installer
Quand je finis 


Allé dans le dossier [installation_locale]

Installation de Thingworx en Local :
1. aller sur :
	Azure Dévops > FCAD-IoT > Tech > Repos > Files > Docker_TWX
2. Sélectionner la dernière version de TWX (ici TWX 10.1)
3. Récupérer le contenu du fichier docker-compose.yml et copier dans mon fichier local
4. dans un terminal : docker compose up -d 
5. Dans un navigateur allé sur :
	localhost:8080/Thingworx/Composer > Subsystems > LicensingSubsystem > Services > GetInstanceId
6. Créer une licence sur PTC : https://my.ptc.com/licensing/manage-host/host-details/294100
	Suivre la documentation : https://dev.azure.com/FCAD-IoT/Tech/_wiki/wikis/Tech.wiki/235/G%C3%A9n%C3%A9rer-d%C3%A9ployer-une-licence-FR-
	Modifier les informations et insérer l'id récupéré à l'étape précédente (ex: 7fed1875-887a-4cb7-84aa-12c6bd9feabf)
7. Dans un navigateur allé sur localhost:8080/Thingworx/Composer > Subsystems > LicensingSubsystem > Services > AcquireLicense


Successfully acquired all 10 features.

Mise en place de l’application
1. Connectez-vous au Composer Thingworx
2. Importez toutes les extensions présentes dans le dossier 04-Extensions de ce dépôt Git
3. Importer également les deux fichiers Authenticators_FCADAdvancedAuthenticator.xml et ThingShapes_UserExtensions.xml du dossier 03-Server files de ce dépôt Git
4. Initialiser les variables de session en exécutant le service AddSessionShape du Subsystem UserManagementSubsystem avec la DataShape PRISM_TS_UserSession en entrée de ce service
5. Initialiser la base de données en executant le service InitAll de la Thing PRISM_DB
6. Créer vos utilisateurs, puis ajoutez-les dans le groupes d'utilisateurs Administrators
7. Une fois toutes les étapes précédentes terminées, accédez à l’application via l’URL suivante :
[votre_chemin]/Thingworx/Runtime/#mashup=PRISM_Home


j'ai l'appui de 4CAD
j'aurais peut-être un nouveau tuteur


Bonjour Louise,

En consultant le planning ce matin, j’ai vu que nous avions un cours intitulé « Suivi Fil Rouge » le lundi 15 juin, de 10h45 à 14h45, pour la classe B3 Dev.
Peux‑tu me confirmer s’il s’agit bien d’un cours prévu ou d’un éventuel bug de l’application ?

Si le cours est maintenu, devons‑nous retourner en entreprise pour le reste de la journée ?
Et concernant les journées du mardi 16 et du mercredi 17 juin : si nous sommes en semaine d’école, cela signifie‑t‑il que nous ne devons pas aller en entreprise ?

Merci d’avance pour ton retour.

avec un cadrillage de 9 cases qui peuvent

un chemin pur que chaque user utilise

repos avec les images 
et faire l'authentificator
installer les images

et je t'envoie 



# TWX Install  |  DU 26 AU 29/05/2026
## SEMAINE 21  |  DU 26 AU 29/05/2026

### Vendredi 29 Mai 2026

comment organiser mon univers créatif sur Obsidian, parce que je suis entrain de me perdre, voici les sujets que j'explore dans mon univers :

- atlas : les lieux
- almanach : les personnages
- continuum : la continuité des événements
- chroniques : les histoires fils rouge de mon univers (157 arcs)
- codex : espèces intélligentes
- biodiversarium : bibliothèque fourre-tout, les animaux, les plantes, les manuels...

j'ai pleins d'idées mais je ne sais pas comment structurer le tout, je voudrais que tu me donnes des idées pour structurer les fichiers dans mon répertoire obsidian mais aussi pour structure le contenu de mes notes, les idées, les inspirations, ce que je garde comme élément concret, comment est-ce que je peux faire pour exploiter obsidian à son maximum dans mon world-building ?

je veux des idées qui soient simples à mettre en place, qui ne me demande pas de tout remplir et surtout qui permettent une croissance exponentielle (pour le moment j'ai plus de 300 idées de personnages, 40 espèces, 98 lieux... et tout augmente), suaf que pour certaines idées je n'ai qu'un nom et pour d'uatres j'ai tout un lore


### Jeudi 28 Mai 2026

- Renouvéllement de contrat RH

- un mail "comme vu ensemble, mon choix se porte sur l'école CESI, j'ai été accepté, quelles sont les démarches à suivre maintenant ?"


Je dois rédiger un mail à l'attention de Christopher POULARD, mon patron, je suis alternant :
comme vu ensemble, mon choix pour réaliser mon Master se porte sur l'école CESI, j'ai été accepté, quelles sont les démarches à suivre maintenant ?"

docker compose exec -it platform bash

twx-platform-1
PS C:\Users\nchereaudemedina\git\TWX> docker network create nginx_manager_default
2d8e71d175ff60777ca6dd719c330f67c025c22d4e42d78c366fe0831550c2f4


### Mercredi 27 Mai 2026

3.1.
page d'accueil **du Projet PRISM**

Paramétrage de l’interface :
Ajout / suppression de tuiles **du Dashboard**

apprendre à faire une installation sur Exanet,
faire une installation en local


Azure Devops > FCAD-IoT > PRISM > Repos > Files > PRISM
Composer


1. Monter un TWX -> docker compose
2. Set up logo.png, login.jsp & licence !
3. Import widget & extension
4. Importer trucs complémentaires Authenticator et le user
5. Importer PRISM PRISM.xml
6. Importer le RP_PRISM
7. Créer le schéma + populate si vous êtes des fou
8. Importer LM


on cré un dossier et on y fou le docker.yml, c'est ça qui va créer le docker compose




Merci pour ta question. Mon message avait pour but de retirer le doute. J'ai bien reçu ton mail avec les pièces jointes suivantes :
- Charte de Certification Professionnelle
- CDAN Référentiel Activité Compétences Evaluation
- Fiche Entretien CDAN
- Modalités d'évaluation Titre CDAN - IA & Data
- Modalités d'évaluation Titre CDAN - Dev

Tu as parlé d'une convocation, hors je n'ai pas trouvé de convocation dans les pièces jointes, je ne l'ai peut être pas reçu. En relisant les documents j'ai revu la date du 17-21 août pour le dépôt du dossier de validation de compétences. Je sais lire, ce mail n'a pour but que de confirmer la date que j'ai trouvé. Je sais qu'il peut arriver

te repose donc la question



Llivia
Puig del Llivia


### Mardi 26 Mai 2026

(Clémence PARE ou Françoise PEREIRA)


stand-up :
tabi terminal : permet un accès facile au extranet thingworx, serveur
docker compose ps -a
permet de voir 

faire un pont entre la machine et 


Question de la documentation

README

qu'on fasse tous les deux un guide d'utilisation
USER FRIENDLY

- [x] Beotic
- [ ] Documentation


OROWONE
Mélange de Orochi + Taiwan + One
ORO + W + ONE


Orochima
Yamaha
cuarenta
cinquenta
sesenta
setenta
ochenta
noventa
cien



ETRE : SER
AVOIR : TENER
ALLER : IR
COMPRENDRE : ENTENDER



# LM - Documentation  |  DU 05 AU 07/05/2026

## SEMAINE 19  |  DU 04 AU 07/05/2026

### Jeudi 7 Mai 2026


elmundodesuperbien@gmail.com


un petit service de déploiement
un service qui s'execute avec le nom du zip
ça va chercher le zip dans le repo, ça de-zip









### Mercredi 6 Mai 2026

Documentation :
- [ ] doc d'utilisation, qu'est-ce que je peux faire, pourquoi je peux le faire
- [ ] doc installation (TWX)
- [ ] doc technique qu'est-ce qu'on a fait (mais pas à faire)



### Mardi 5 Mai 2026


AddLicense :

- [ ] 1. déplacer le fichier binaire de cache à binary, renommage du fichier **safeguardBinaryFile** *license_<license_key>.bin*
- [x] 2. insérer les données dans le tableau grâce à **LM_DB_AddLicense** (Model)
- [x] 3. faire les calculs de la licence **CheckLicense** (pour voir le statut)




Ok nouvelle version du service, mon service addLicense va devoir effectué les missions suivantes :
- [x] 1. insérer les données dans le tableau grâce à **LM_DB_AddLicense** (Model)
- [ ] 2. déplacer le fichier binaire de cache à binary, renommage du fichier **safeguardBinaryFile** *license_<license_key>.bin*
- [x] 3. faire les calculs de la licence **CheckLicense** (pour voir le statut)

il me manque le point 2. en fait pour faire appel aux service safeguardBinaryFile et CheckLicense j'ai besoin de récupérer l'id_license que je reçois après l'appel de LM_DB_AddLicense, mais il faudrait que lorsque je fais appel à safeguardBinaryFile, ce service appelle un service côté model du nom de LM_DB_UpdateBinaryFile qui ne récupérera que id_license et uri_binary_file,

voici le contenu de safeguardBinaryFile :

je veux que tu me l'adaptes et que tu me rédiges le contenu total de LM_DB_UpdateBinaryFile :

test-data.csv


ARROYO immobilier
route de narbonne
490€
chauffage éléctrique
déjà disponible
mais quelqu'un l'aura déjà pris avant le premier juin





je suis entrain d'effectuer le service removeBinaryFile(fileName STRING) :

je veux que tu le mettes à jour car une fois que le fichier est suppr

# LM - Sprint 4  |  DU 13/04 AU 04/05/2026

### Lundi 4 Mai 2026

LM_RP/LM_BinaryRepository
LM_RP/LM_ImportRepository
LM_RP/LM_CacheRepository


Français
Anglais
Physique / Chimie

En Suisse
les 25 ans de ma tante
Bénédiction 1h
Messe de 2h
Cousin Yoann Airsoft

Le soir

Regarder les 10min du grand prix hitorique de monaco, série G


"  l.uri_binary_file, " +



Je dois faire un calcul de cellule pour un tableau excel,

on souhaite prendre un emplacement dans un camping (le total se trouve dans B2), nous sommes 5 à partir pendant 6 nuits, et une 6e personne viendra dormir 3 nuits, je veux avoir le prix individuel que je vais payer en dormant 6 nuits, et la 6e personne qui viendra dormir 3 nuits
je veux que ce soit équitable


J'ai un INPUT, j'ai un validator qui va vérifier si il est égal à "null" (result=false) ou si il est différent de "null" (result=true), je veux que si mon validator donne false container-1 soit visible et container-2 soit invisible, si validator donne true alors container-1 est invisible et container-2 est visible, qu'est-ce que je peux mettre en place ?

Comment je fais ?



Service : **safeguardBinaryFile** (INPUTS: id_license STRING, fileName STRING)
J'ai besoin d'un service qui va sauvegarder le fichier binaire au bon endroit, qui va déplacer le fichier de LM_RP/LM_CacheRepository/**fileName** à LM_RP/LM_BinaryRepository/**fileName** en le renommant selon la convention choisi : license_<license_key>.bin, 
il faut déplacer le fichier de LM_RP/LM_CacheRepository/<binary_file> à LM_RP/LM_BinaryRepository/<binary_file> le répository c'est LM_RP
Pas de return
ce service ne fait pas appel à la BDD, on passe par un appel au service Things[me.model].LM_DB_GetLicenseByID(id_license), puis récupérer uniquement license_key pour créer le nom selon la convention

Service : **removeBinaryFile** (INPUTS: fileName STRING)
J'ai besoin d'un service qui va supprimer le fichier LM_RP/LM_BinaryRepository/fileName, le répository c'est LM_RP

Service : **downloadBinaryFile** (fileName STRING)
J'ai besoin d'un service qui va télécharger le fichier en allant chercher dans LM_RP/LM_CacheRepository/**fileName**



Quittance_septembre-2025_Natanael Chéreau de Medina.pdf
Centrer le fichier


## SEMAINE 18  |  DU 27 AU 30/04/2026

### Jeudi 30 Avril 2026

license_archived
license_file
license_user


1. le fichier est téléchargé correctement et l'ajout se passe bien
2. le fichier est téléchargé correctement mais l'ajout ne se passe pas bien
3. le fichier n'est pas téléchargé correctement



Code Review : (fil d'arianne)

Add : 


Update :
- PRISM_Controller:updateBreadcrumb *traitement de lm_actionID*
- PRSIM_DS_BreadcrumbParams : ajout du champ **lm_actionID**

0

Code review :

Add : dans la carbon table j'ai ajouté le **bouton IMPORTER** dans la configuration du headerButton, lié à l'event5, qui appelle le widget file Upload ainsi qu'aux services de LM_Controller:**LM_TS_Import** :

- LM_TS_Import:**processImport**
- LM_TS_Import:**validateLicenseCSVRow**
- LM_TS_Import:**isValidBoolean**
- LM_TS_Import:**isValidNumber**
- LM_TS_Import:**parseDate**
- LM_TS_Import:**parseGroupList**
- LM_TS_Import:**parseUserList**




Code review :
Description :
- pour connaitre le nombre de licences archivées, il faudra regarder la colonne "*archived_at*" et voir combien de licences ont cet attribut qui est différent de NULL
- pour connaitre le nombre de licences sans fichiers, il faudra regarder la colonne "*uri_binary_file*" et voir combien de licences ont cet attribut qui est différent de NULL
- nombre de licences sans users définis, il faudra regarder la colonne "*detail_users*" et voir combien de licences ont cet attribut qui est différent de NULL

Add : 
- **LM_Tile_Stats**
- LM_Dashboard:**getLicenseStatistiques**

Update :
- Base de données : *prism.lm_license* - j'ai ajouté le champ **uri_binary_file**



/LM/FilesLicenses/LM_ImportRepository
test-data.csv


- Différence entre Projet et produit ?
- Est-ce que LM ne traite que des licences PTC ?



LM_RP

Stand-up :
- Semaine pro en autonomie :
	on veut du concret, fonctionnalité finie sans bug, on dev encore mais surtout pour terminer

préparer la campagne de test : il va falloir presque tout mettre, lien entre les users stories et les cas de test
préparer la présentation


Documentation :
doc d'utilisation, qu'est-ce que je peux faire, pourquoi je peux le faire
doc installation (TWX)
doc technique qu'est-ce qu'on a fait mais pas à faire

Environnement de prod mais on peut pas

Préparer un scénario à 



Globalement :
- Lundi : Dev
- Mardi : campagne Test à faire et à réaliser
- Mercredi : Documentation
- Jeudi : Présentation




### Mercredi 29 Avril 2026


Réadaptation de :
- LM_DB_AddLicense


User story : En tant qu'utilisateur, je peux associer un fichier binaire lors de l'ajout d'une licence
il faut que je saches :
- [x] à quoi ressemble le contenu d'un fichier binaire d'une licence, 
- [x] où est-ce que je le stocke tous les fichiers binaires dans l'application : 
- [x] je dois choisir la convention de nommage du fichier binaire: license_<license_key>.bin
- [x] comment je fais pour lier le fichier binaire à la licence (dans la BDD), est-ce qu'il suffirait de mettre un nouvel attribut dans la table prism.lm_license ?   uri_binary_file VARCHAR(255),
- [x] et j'aimerais aussi savoir à quoi ça sert d'un fichier binaire ?


LM/FilesLicenses/LM_ImportRepository
test-data.csv

fcad-daterangepicker
Spec-kit


j'ai besoin d'un service getLicenseStatistics, qui va me faire des statistiques suivantes :
- nombre de licences archivées
- nombre de licences sans fichiers
- nombre de licences sans users définis
aucun INPUT, comme OUTPUT je vais avoir une INFOTABLE de type LM_DS_LicenseStat (3 NUMBER), 

je veux que ce service face à appel au service Things[me.DB].LM_DB_GetAllLicenses() qui renverra une infotable
- pour connaitre le nombre de licences archivées, il faudra regarder la colonne "archived_at" et voir combien de licences ont cet attribut qui est différent de NULL
- pour connaitre le nombre de licences sans fichiers, il faudra regarder la colonne "uri_binary_file" et voir combien de licences ont cet attribut qui est différent de NULL
- nombre de licences sans users définis, il faudra regarder la colonne "detail_users" et voir combien de licences ont cet attribut qui est différent de NULL





### Mardi 28 Avril 2026




Service : ProcessImport
INPUTS :
- fileName STRING
- filePath STRING

le fichier sera situé dans "SystemRepository/" + filePath + "/" + fileName, il faudra que le service aille le récupérer, voici un exemple du contenu d'un fichier type :

license_title,license_key,date_expiration,client_name,product_name,group_name,users_details,alert_threshold,critical_threshold,last_update,is_archive
license_10,dd22cc11-1b44-4a77-8baa-ffee44dd3310,Wed Jan 14 2026 00:00:00 GMT-0000 (GMT),,License API,,,30,10,,
[ZB]_emailTest_expiré,123e4567-e89b-12d3-a456-426614174022,Sun Mar 15 2026 23:00:00 GMT-0000 (GMT),,,,,30,10,,

Je veux que le service aille récupérer le fichier dans "SystemRepository/" + filePath + "/" + fileName, fichier qui sera sous format csv, que le contenu soit traiter de façon à récupérer les données et à les injecter directement dans la base de données en faisant appel (aux besoins) aux services :
- addLicense()
- addClient()
- addGroup()

OUTPUT :
- result INFOTABLE:ErrorMessage (success BOOLEAN, message STRING, data STRING)


Première version de ce service : pour le moment le OUTPUT va être in STRING, je veux un service qui va récupérer "SystemRepository/" + filePath + "/" + fileName et renvoyer le contenu dans result



Je veux ajouter des vérifications mais je ne sais pas lesquelles sont vraiment nécessaires :
- je voudrais vérifier si le fichier à pu être récupérer et ouvert correctement, 
- je veux vérifier que le contenu soit lisible, 
- je veux vérifier que le contenu corresponde au format et aux données que je recherche :
Première ligne correspondant à ce string : "license_title,license_key,date_expiration,client_name,product_name,group_name,users_details,alert_threshold,critical_threshold,last_update,is_archive"
ensuite chaque ligne sera considéré comme une nouvelle licence, il faudra pouvoir récupérer les informations correctement
- license_title STRING NOT NULL
- license_key STRING NOT NULL
- date_expiration DATETIME NOT NULL
- client_name STRING
- product_name STRING
- group_name STRING (il va falloir le transformer en INFOTABLE, les séparateurs sont ",") 
- users_details STRING (il va falloir le transformer en INFOTABLE, les séparateurs sont ",")
- alert_threshold NUMBER
- critical_threshold NUMBER
- last_update DATETIME
- is_archive BOOLEAN
Seul les trois premiers champs doivent obligatoirement être remplis et différentes de "" pour faire appel à addLicense, mais on tentera d'envoyer toutes les variables, je veux ajouter des lignes au message qu'on obtiendra à la fin dan l'OUTPUT pour savoir combien de licences ont étés ajoutées correctement, combien de licences ont posé problème...

dit-moi si tu penses qu'il serait nécessaire d'ajouter plus de vérifications, et ensuite pour chaque  vérification dit-moi si c'est plus intelligent de la faire dans le même service ou si c'est mieux de le faire dans un service à part afin de simplifier le service processImport



- [ ] validateLicenseCSVRow(row)
- [ ] parseGroupList(string)
- [ ] parseUserList(string)
- [ ] parseDate(string)
- [ ] isValidBoolean(string)
- [ ] isValidNumber(string)
- [ ] processImport



LM/FilesLicenses
téléchargement (2).csv



### Lundi 27 Avril 2026

Stand-up :

déplacement dans la semaine, 

importer les CSV

Les tiquets sont déjà rédigé, mais si jamais il n'a pas le temps ce sera à nous de rédiger la campagne de tests

Rocktagne

Fin du Sprint, c'est jeudi


NB archivées
NB sans fichiers
NB sans destinaire

rédige moi un service Thingworx downloadFilteredLicenses, INPUT : infotable:LM_DS_License, je veux qu'il récupère le tableau qu'il le transforme en tableau de type csv (donc en string) puis qu'il l'insère dans un fichier.csv et pour finir je veux que le service s'occupe de télécharger le fichier sur la machine, est-ce que tu peux me faire ça ?


De quoi j'ai besoin comme informations pour le fichier que l'on exporte ? La question sert à déterminé de quoi avons nous besoin comme informations pour réinjecter ces licenses dans l'application lors de l'importation

Nouvelle idée de service : downloadFormat, qui prend une infotable "license" de type LM_DS_License, en input, on ne voudra récupérer que les la colonne id_license, et avec chaque id_license (string) on fera appel au service getLicenseByID(id_license) (qui se trouve dans la même Thing), le service getLicenseByID() va renvoyer une infotable avec uniquement une seule ligne, je veux transformer le résultat en STRING, chaque ligne sera ajoutée les unes après les autres, vérifie mais je veux surtout récupérer les colonnes suivantes, les autres colonnes ne m'intéressent pas :
- license_title STRING
- license_key STRING
- date_expiration DATETIME
- client_name STRING
- product_name STRING
- group_name INFOTABLE
- users_details INFOTABLE
- alert_threshold NUMBER
- critical_threshold NUMBER
- last_update DATETIME
- is_archive BOOLEAN
L'objectif de ce service downloadFormat c'est de renvoyer en string les tables pour pouvoir intégrer dans le fichier CSV

license_title, license_key, date_expiration, client_name, product_name, group_name, users_details, alert_threshold, critical_threshold, last_update, is_archive n\



- binary_file JSON (jsp pour l'instant)








j'ai réussi à mettre en place les bons bindings afin de télécharger le bon fichier, maintenant j'ai besoin que tu m'adaptes le service pour qu'il puisse prendre une infotable de type LM_DS_Licenses et renvoi l'ensemble de l'INFOTABLE sous forme de string :

var licenses = "Hello World!";

// Sécurisation
var text = licenses;
if (text === undefined || text === null) {
    text = "";
}

// On renvoie simplement le texte
result = text;

les colonnes vont être les suivantes :
id_license / license_title / license_key / license_status / date_expiration / days_remaining / client_name / product_name / group_name


CARBON TABLE
1. Event : ARCHIVE
2. Event : SETTINGS
3. Event : AJOUTER
4. Event : NEW DATE
5. Event : IMPORTER
6. Event : EXPORTER



## SEMAINE 16  |  DU 13 AU 17/04/2026

### Vendredi 17 Avril 2026


fa-solid fa-filter

### Jeudi 16 Avril 2026


Meet Med
Osmose


Voici mon service getBreadcrumParams :

avec les inputs suivants :
- id STRING
- breadcrum INFOTABLE :
	- id STRING
	- name STRING
	- mashup MASHUP
	- parent_id STRING
	- icon STRING
	- color STRING
	- mashupParams INFOTABLE :
		- prism_functionName STRING
		- lm_actionID STRING
		- prism_dashboardConfig INFOTABLE :
			- dashboard_id STRING
			- dashbard_name STRING
			- dashboard_config JSON
			- dashboard_owner STRING
			- dashboard_selected BOOLEAN
			- dashboard_description STRING
			- dashboard_icon STRING
			- dashboard_section STRING
			- dashboard_order STRING

et l'OUTPUT :
- INFOTABLE de type PRISM_DS_BreadcrumParams
	- prism_functionName
	- prism_dashboardConfig
	- lm_actionID STRING


récemment j'ai mis à jour la datashape PRISM_DS_BreadcrumParams en ajoutant le champ lm_actionID STRING, j'aimerai que lorsque je récupérer des mashupParams comme prism_functionName ou lm_actionID ou prism_dahsboardConfig, et bien qu'ils soient renvoyés dans le résultat (je veux pas changer le service déjà existant, je veux ajouter des fonctionnalitées, on ne touche pas à ce qui fonctionne déjà)

### Mercredi 15 Avril 2026


- [ ] tiquet IT : casque

weekly : globalement content
il va planifier une présentation juste après le sprint 4, réunion

LM_TS_Licence
### Mardi 14 Avril 2026


Je te décris mon problème : je suis sur mon mashup LicenseSettings, j'ai un dropdown

- [x] Il faut que ça reste ouvert
- [ ] graphique : remonter la légende
- [x] design container gris add license
- [x] désélectionner un client
- [x] calcul de status
- [x] groupe : cacher colonne 
- [x] licence déjà existante


Spiderman Brand New Day 29 juillet 2026
Spiderman Beyond the Spiderverse 23 juin 2027

je veux mettre en place une expression ou un validator qui ne s'executera qu'une seule fois, mon dropdown à déjà une valeur par défaut, ce qui fait que lorsque je sélectionne l'option ClearSelection, le champ n'est pas vide il est rempli avec cette valeur par défaut que j'ai mis initialement, 

### Lundi 13 Avril 2026

Campagne de tests

Tableau :
1. Titre
2. Statut
3. Jours restants
4. Date d'expiration
5. Groupe
6. Client
7. Projet
8. Id






# LM - Sprint 3  |  DU 23/03 AU 10/04/2026

## SEMAINE 15  |  DU 07 AU 10/04/2026

### Vendredi 10 Avril 2026
### Jeudi 9 Avril 2026

les VAR sont dépréciés
on préfères les LET, plus secur

une INFOTABLE de type LM_DS_GroupUsers (group_name STRING, number_users NUMBER, detail_users STRING)

### Mercredi 8 Avril 2026



Je veux un composant qui peut prendre 
J'ai event1 et event2

Si c'est event1, les deux inputs doivent être rempli avec string1 et string2
Si c'est event2, les deux inputs doivent être rempli avec string3 et string4


Je dois remplir deux INPUTS STRING

### Mardi 7 Avril 2026

Graphique d'avancement
difficultés sur comment intégrer le fichier JSON
Une erreur dans le JSON
dans les Show/hide en entrée
dans les bidings
loggers
directement dans e-charts





## SEMAINE 13  |  DU 23 AU 27/03/2026

### Vendredi 27 Mars 2026


les variables initialiser les variables avec **let** plutôt que **var**
Pour une durée de 2 semaines, Alexia est en arrêt



Code Review

4170 : En tant qu'utilisateur, je peux accéder à la popup de gestion des groupes
4171 : En tant qu'utilisateur, je peux créer un nouveau groupe
4172 : En tant qu'utilisateur, je peux modifier un groupe
4173 : En tant qu'utilisateur, je peux supprimer un groupe
4161 : En tant qu'utilisateur, je peux choisir les destinataires des alertes lors de l'ajout d'une licence
4163 : En tant qu'utilisateur, je peux choisir le nombre de jour pour basculer au niveau d'alerte lors de l'ajout d'une licence
4164 : En tant qu'utilisateur, je peux choisir le nombre de jour pour basculer au niveau critique lors de l'ajout d'une licence
4166 : En tant qu'utilisateur, je peux modifier les destinataires des alertes d'une licence
4167 : En tant qu'utilisateur, je peux modifier les niveaux d'alertes d'une licence
4140 : En tant qu'utilisateur, je peux accéder à l'écran d'ajout de licence depuis la tuile raccourci


4139 : Revoir le système de notification

### Jeudi 26 Mars 2026


- id_license STRING
- license_title STRING
- license_status STRING
- days_remaining NUMBER (calcul des jours qui restent avant que la license ne soit expirée)
- date_expiration DATETIME
- group_name STRING (concaténation des group_name qui sont associés à cette license)
- client_name STRING
- product_name STRING
- license_key STRING
- number_user NUMBER
- date_creation DATETIME
- date_last_update DATETIME
- alert_threshold NUMBER
- critical_threshold NUMBER
- alert_email NUMBER
- archived_at DATETIME
- archived_value DATETIME
- user_email STRING (concaténation des user_email qui sont associés à cette license)



Nickel, maintenant on va mettre à jour ce service, actuellement il traite les champs suivants :
- license_key (déjà traité tu ne touche à rien)
- date_expiration (déjà traité tu ne touche à rien)
- license_title (déjà traité tu ne touche à rien)
- client_name (déjà traité tu ne touche à rien)
- product_name (déjà traité tu ne touche à rien)
- alert_threshold (déjà traité tu ne touche à rien)
- critical_threshold (déjà traité tu ne touche à rien)

Je veux que tu ajoutes le traitement des INPUTs suivants :
- group_name INFOTABLE: LM_DS_GroupUsers (group_name STRING, nuber_users NUMBER, detail_users STRING)
nous ne regarderons que le contenu de la colonne group_name, à partir des différents group_name, il faudra créer de nouvelles lignes pour associé à la license en question
- detail_users INFOTABLE: LM_DS_GroupUsers (group_name STRING, nuber_users NUMBER, detail_users STRING)
nous ne regarderons que le contenu de la colonne detail_users, à partir des différents detail_users, il faudra créer de nouvelles lignes pour associé à la license en question

voici un rappel de la structure complète de la bdd :


id_group dans la license



prism.lm_license
prism.lm_group
prism.lm_users
prism.lm_license_group
prism.lm_users_group
prism.lm_license_users





- description précise à chaque tiquet
- bonnes pratiques (camelCase et snake_case)


chauve souris

Nickel, maintenant rédige moi le contenu des services côté controller :
- getUsersByID (id_license) : OUTPUT:INFOTABLE: LM_DS_GroupUsers (group_name STRING, nuber_users NUMBER, detail_users STRING)
- getGroupByID (id_license) : OUTPUT:INFOTABLE: LM_DS_GroupUsers (group_name STRING, nuber_users NUMBER, detail_users STRING)




En te basant sur le service LM_DB_AddLicense, adapte-moi le service LM_DB_UpdateLicenseSettings, voici le contenu de LM_DB_AddLicense :

je rappelle les INPUTs :


### Mercredi 25 Mars 2026


Il faut adapter ces deux services : addLicense car maintenant il y a les INPUTS suivants
- group_name INFOTABLE 
- detail_users INFOTABLE
- alert_threshold NUMBER
- critical_threshold NUMBER
ces 4 nouveaux INPUTS il faut juste les envoyer lors de l'appel du service côté model LM_DB_AddLicense

Ensuite le contenu de LM_DB_AddLicense, pareil que l'autre service, il faut ajouter le traitement de ces 4 INPUTS, ils sont tous les 4 optionnels, du coup il faut ajouter une vérification pour savoir s'ils sont vides ou non :
- group_name INFOTABLE 
- detail_users INFOTABLE
- alert_threshold NUMBER
- critical_threshold NUMBER
pour les threshold en INPUT il faut insérer les valeurs dans lm_license, à traiter comme client_name et product_name :
- prism.lm_license.alert_threshold
- prism.lm_license.critical_threshold
En revanche pour group_nam et detail_users, il faut que tu arrives à les associer et a créer les bons enregistrements, est-ce que tu veux que je te renvoie la structure de la bdd ?

sinon voici le contenu que tu dois adapter pour le second service LM_DB_AddLicense :


expression je mets les deux configurations => binder avec la config

pas de dropdown


mettre les informations, par tiquet





### Mardi 24 Mars 2026

J'ai besoin d'un service côté model : LM_DB_DeleteGroupUsers, afin de pouvoir supprimer un groupe, il prend un INPUT :
- group_name STRING
le service supprimera tous les enregistrements de la table prism.lm_user_group dont group_name correspondra à l'INPUT
OUTPUT :
- INFOTABLE ErrorMessage (success BOOLEAN, message STRING)

j'ai besoin de 2 services (côté model et côté controller) afin de pouvoir récupérer tous les users_mail qui sont associé à group_name qui correspondra à l'INPUT


je veux pouvoir modifier un group, du coup sur mon mashup j'ai un dropdown avec

### Lundi 23 Mars 2026

rappel de ce que tu dois faire :
- fil d'ariane quand tu fais modification d'une licence, il doit avoir "Modification de licence"
Faire les notifications suivantes :
- [x] DASHBOARD : licence ajoutée
- [x] ADD : client ajouté
- [x] ADD : licence déjà existante
- [x] UPDATE : licence déjà existante
- [x] UPDATE : client ajouté
- [x] UPDATE : modification effectuée
- [x] UPDATE : archivage effectué

Client déjà existant
Licence déjà existante


Approfondir les Code Review : 
- TS_Dashboard
- TS_ManagerLicense
- TS_Graphic

 ('Group Manager','{"array": [{"x": 0, "y": 0, "width": 3, "height": 1, "locked": false, "mashup": "LM_Tile_GroupManager", "moveable": true, "resizable": false}]}','License Manager', true, 'Dashboard par défaut du License Manager','fas fa-layer-group', 'License Manager', 1),
 ('Ajout de License','{"array": [{"x": 0, "y": 0, "width": 3, "height": 1, "locked": false, "mashup": "LM_Tile_LicenseAdd", "moveable": true, "resizable": false}]}','License Manager', true, 'Dashboard par défaut du License Manager','fas fa-layer-group', 'License Manager', 1);



Je veux deux services (côté controller, côté model) qui m'affiche les groupes en fonction des colonnes suivantes :
- Nom du groupe : prism.lm_user_group.group_name
- Nombre d'utilisateurs : calculer ler nombre d'utilisatuers associers à ce groupe
- la liste des utilisateurs à la chaînes : le détail des utilisateurs

Service côté Model : LM_DB_GetGroupList() : OUTPUT:infotable LM_DS_GroupUsers (group_name STRING, number_users NUMBER, detail_users STRING)
Service côté Controller : getGroupsList() : OUTPUT:infotable LM_DS_GroupUsers (group_name STRING, number_users NUMBER, detail_users STRING)

event

je veux que tu me rédiges 4 services (côté controller, côté model) qui permettent de créer un nouveau groupe d'utilisateurs, donc nouvelle ligne dans les tables, qui prendra en INPUTs :
- group_name STRING (obligatoirement rempli)
- selected_users INFOTABLE (optionnel, peut être vide)

Controller :
- addGroupUsers : à partir d'un STRING il va appeler lm_DB_AddGroupUsers, renvoie l'infotable ErrorMessage
- updateGroupUsers : prends une INFOTABLE en INPUT puis d'appeler LM_DB_UpdateGroupUsers
Model :
- LM_DB_AddGroupUsers : créer un nouveau groupe dans prism.lm_user_group à partir du STRING, renvoie l'infotable ErrorMessage
- LM_DB_UpdateGroupUsers : l'idée c'est de prendre une liste avec des users pour les associés à un group ou un autre


Je veux pouvoir faire ces deux choses :
créer un groupe avec aucun user : user fictif est acceptable comme solution

Adapte moi ce service pour


pas d'input pour le moment uniquement une variable STRING et une infotable pour tester le fait que le service fonctionne correctement, je veux une infotable test qui contient des utilisateurs, je veux que ce service ne renvoie qu'une seule ligne comme résultat



# LM - Sprint 2  |  DU 16 AU 19/03/2026

## SEMAINE 12  |  DU 16 AU 20/03/2026

### Vendredi 20 Mars 2026


Commit des derniers tiquets Resolved

En tant que système, je veux initialiser des données relatives aux utilisateurs et aux groupes d'alertes


#4198 #4204 #4117



politique de 4CAD on est obligé de prednre 15 jours






### Jeudi 19 Mars 2026

pour la gestion des groupes et utilisateurs, j'aurais besoin de précisions
c'est quoi le but des deux champs dans Groupe d'alerte :
- idée 1 : Groupes, c'est pour sélectionner tous les gens qui sont manager et les prévenir directement, ça voudrait dire que le champ utilisateur servirai à a jouter potentiellement des gens qui ne font pas parti du ou des groupes sélectionnés (au cas par cas)
- idée 2 : le champ groupe une fois selectionné affichera les utilisateurs qui correspondent à la liste en question afin de pouvoir choisir dans chaque onglet


^(?:[5-9]|[1-9][0-9]|100)$
^(?:|[5-9]|[1-9][0-9]|100)$


on va vérifier que ce service fasse bien ce que je veux



Fait en sorte de mieux rediviser et répartir ces deux services, updateLicenseSettings d'envoyer les services 

LM_DB_UpdateLicenseSettings n'aura que la partie SQL en renvoyant un string, soit le message d'erreur, soit un message en disant tout va bien, quant au service 

Côté Controller, voici le service updateLicenseSettings

Côté Model, Voici le service LM_DB_UpdateLicenseSettings



Tranforme juste ce service Côté Model, Voici le service LM_DB_UpdateLicenseSettings, pour le simplifier, il prends ces 6 INPUTS
- id_license NUMBER
- license_key STRING
- date_expiration DATETIME
- license_title STRING
- client_name STRING
- product_name STRING
Et ca crée les requêtes nécessaires pour mettre à jour les tables suivantes 
- prism.lm_license -> license_title STRING
- prism.lm_license -> license_key STRING UUID
- prism.lm_license -> date_expiration DATETIME
- prism.lm_client -> client_name STRING
- prism.lm_product -> product_name STRING
en fonction de id_license



Adapte moi ces deux services
- Côté Controller, voici le service updateLicenseSettings
- Côté Model, Voici le service LM_DB_UpdateLicenseSettings
Pour que le service LM_CalcLicenseStatus (que l'on trouve dans LM_Logic) soit appelé dans updateLicenseSettings, tout ce truc tu me le mets côté controller :

if (shouldUpdate(date_expiration)) {
    let d = new Date(date_expiration);
    let sqlDate = d.toISOString().slice(0, 19).replace("T", " ");

    licenseUpdates.push("date_expiration = '" + sqlDate + "'");

    let computedStatus = me.LM_CalcLicenseStatus({ date_expiration: d });
    licenseUpdates.push("license_status = '" + escapeSql(computedStatus) + "'");
}

on s'en fou de mettre à jour des champs qui n'ont pas changé, la date d'expiration est obligatoire donc elle doit toujours être donnée, s'il n'y a pas de date d'expiration, alors ça bloque au niveau du controller donc de updateLicenseSettings

### Mercredi 18 Mars 2026


Design: schéma Excalidraw

primary
secondary
outline

1. Commit
2. Reprise graphique


add/update license
#4144 #4108 #4162 #4089 #4165 #4168 #4169 #4137 #4115 #4202



"icon": "fa-solid fa-question",
 "headerStyle" : "undefined",



je suis sur le mashup LM_Tile_LicenseList, je suis entrain de configurer la carbon table, dans les properties il y a headerButton, rappel du code :

[
    {
        "label": "IMPORTER",
        "param": "Param1",
        "event": "Event3"
    },
    {
        "label": "EXPORTER",
        "param": "Param1",
        "event": "Event3"
    },
    {
        "label": "+ AJOUTER UNE LICENCE",
        "param": "Param1",
        "event": "Event3"
    }
]

je veux faire en sorte que le troisième bouton "+ AJOUTER UNE LICENCE" soit sur un fond bleu mais uniquement lui, j'imagine qu'il y un mot à définir après "event", mais je n'arrive pas à le trouver

"headerStyle" : "color:var(--primary-color);",
"style" : "color:var(--secondary-color);",
"icon" : "fas fa-pen"


[[LM_populate]]



Donc qu'on soit d'accord, quand on crée une nouvelle licence, par défaut nous avons ces deux informations qui sont remplies :
- Niveau "Alerte" = 30 jours
- Niveau "Critique" = 10 jours


Pour créer une nouvelle licence, pour pouvoir appuyer sur le bouton "AJOUTER" il faut que ces trois champs soient remplis obligatoirement :
- license_title STRING
- license_key STRING UUID
- date_expiration DATETIME
Les champs optionnels sont :
- client_name STRING
- product_name STRING

J'ai un service qui traite ces 5 champs :
- prism.lm_license -> license_title STRING
- prism.lm_license -> license_key STRING UUID
- prism.lm_license -> date_expiration DATETIME
- prism.lm_client -> client_name STRING
- prism.lm_product -> product_name STRING
Voici le code du service updateLicenseSettings() :



J'ai besoin que tu m'adaptes ce code pour mettre en place le service updateManagerSettings qui me permettra de mettre à jour les champs suivants évidemment en créant les liens nécessaires entre les tables :
- prism.lm_user_group -> group_name INFOTABLE
- prism.lm_user_account -> user_email INFOTABLE
- prism.lm_license -> alert_threshold NUMBER DEFAULT=30
- prism.lm_license -> critical_threshold NUMBER DEFAULT=10

Voici un rappel du comment sont construites les tables :


### Mardi 17 Mars 2026

nouveau service validateLicenseKey
INPUT : license_key STRING
OUTPUT : BOOLEAN

je veux qu'il vérifie ces éléments puis renvoyer True si ça correspond et False sinon
Vérifier que l'ID de la licence soit bien au format UUID (Pour cela il existe normalement une fonction JS, si ce n'est pas le cas, alors on pourra utiliser un Regex)

Si le format n'est pas valide, alors le bouton de validation est désactivé et on indique sous le champs associé qu'il faut utiliser une UUID.  
  

UUID (Universally unique identifier) est composé de 16 octets séparés par 4 tirets, décomposés comme ceci :   

- 4 octets (8 caractères)
- trois groupes de 2 octets  (4 caractères)
- 6 octets (12 caractères)

Exemple : 123e4567-e89b-12d3-a456-426614174000



si tu as une erreur, recevoir une notification d'erreur, 

^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[1-5][0-9a-fA-F]{3}-[89abAB][0-9a-fA-F]{3}-[0-9a-fA-F]{12}$

Walkmos


INPUTS :
- license_key STRING
- license_title STRING
- client_name STRING
- license_status INFOTABLE
- start_date_expiration DATETIME
- end_date_expiration DATETIME
OUTPUT :
- result INFOTABLE

Le problème c'est que le filtre pour les dates d'encadrement ne correspondent pas aux licences que je reçois en réponse, est-ce que tu peux analyser et regarder d'où peut venir le problème ?


### Lundi 16 Mars 2026

Breadcrum, il va falloir que j'utilise une expression pas une navigation
goToDashboardConfig
passer par les mashups parameters

Dokeos, 3 modules, on pointe 


Corrige moi ce code : 

/// 

je veux des champs obligatoire uniquement sur les champs :
- license_title
- license_key
- date_expiration
pour les champs suivants, je veux que ce soit optionnels, si un champ est rempli il est envoyé pour e service suivant, sinon il est ignoré :
- client_name
- product_name
je rééxplique : soit un des deux champs est rempli, soit les deux soit aucun, chaque champ rempli est pris en compte, chaque champ vide est ignoré

Ensuite corrige moi ce code pour pouvoir ajouter une licence en n'ayant besoin que ces 3 champs et les deux autres champs comme optionnels :

/// 

je rééxplique : soit un des deux champs est rempli, soit les deux soit aucun, chaque champ rempli est pris en compte, chaque champ vide est ignoré


123e4567-e89b-12d3-a458-426614174007



# LM - Sprint 1  |  DU 23/02 AU 04/03/2026

## SEMAINE 10  |  DU 02 AU 06/03/2026

### Vendredi 6 Mars 2026


1. Update BDD : ajouter une colonne id_client dans la table licence
2. Update LM_Dashboard : passer de ["LM_Model"] à [me.model]

retex

Bartholomew

Capitaine Bartholomew
Capitaine

### Jeudi 5 Mars 2026

Alors, je suis entrain de travailler sur une carbon table, qui est une grid custom, actuellement j'ai un problème de type de variable en fait, j'ai découvert l'option de pouvoir selectionner plusieurs lignes à la fois, j'aimerais pouvoir avoir l'option de les archiver, j'ai un bouton archiver intégrer à la carbon table, et j'ai trouvé ces trois variables dans les Properties :
- actionId STRING
- LineSelectedIndex STRING
- SelectedRows INFOTABLE

Moi j'ai besoin de pouvoir récupérer plusieurs id à la fois, mon service archiveLicense est construit de tel façon à pouvoir archiver une ou plusieurs licences, sauf que je n'arrive pas à le faire passer comme paramètre dans le service du coup je me demandais s'il ne serait pas plus simple de passer par une expression qui me donnera un résultat pour bien faire appel au service ?

sachant que lorsque l'on cré une nouvelle expression, rappel des champs à choisir :
- auto évaluate (boolean)
- fire on first value (boolean)
- disable initial output (boolean)
- data change type (always / never / value)
- output base type (boolean / datatime / json / location / number / string / tags / query) il n'y a pas d'infotable
- add parameters (name, default value, tooltip, base type)
- expression (code)


thing mise à jour

- 16h présentation fonctionnelle


problème : je veux un bouton qui peut me réinitialiser les filtres, mes 4 autres filtres ont une propertie resetInputToDefault, mais pas pour mon datepicker custom, dans ses properties il n'y a pas de date par défaut, du coup je me demandais si je pourrais faire en sorte que mon bouton reset filters appelle une expression qui allait renvoyer start_date_expiration et end_date_expiration pour insérer dans mon date picker (une date voilà 10 ans et une date dans 10 ans pour pouvoir prendre toutes les plages), mais est-ce qu'il y aurait d'autres moyens plus simples ?


si jamais c'est une bonne idée explique moi comment je peux faire, je rappelle je dois avoir 2 dates en sortie

finalement on va rester sur mon idée d'expression, par contre je rappelle, que mon expression doit renvoyer deux variables de type datetime pour mon date picker



now = new Date();
end = new Date();
end.setFullYear(now.getFullYear() + 10);
result = end;


now = new Date();
start = new Date();
start.setFullYear(now.getFullYear() - 10);
result = start;

FAVORISER LE _let_



Pour faire un commit :
1. VS Code -> Fetch from remote
2. Supprimer les dépendances du projet
3. Thingworx -> Export
![[Pasted image 20260305115444.png]]

4. Allé dans SystemRepository pour télécharger le projet en Zip
5. Récupérer le contenu des dossiers dans le Zip
6. Coller les dossiers dans :
	C:\Users\nchereaudemedina\git-project\PRISM\LicenseManager\08-SourceControl\LM
7. Ouvrir sur VS Code -> Terminal -> Commit
8. Vérifier sur Git Graph




4210
4119
4176
4177
4067
4178
4179
4201
4496
4497

ouverture de VS Code
- git pull
- FCAD Télécharger 


commit :
#4138 #4095 #4134 #4070 #4071 #4072 #4073 #4135 #4139 #4141 #4145 #4146

git config --global user.email "nchereaudemedina@4cad.fr"
git config --global user.name "natanael"

git commit -m "#4138 #4095 #4134 #4070 #4071 #4072 #4073 #4135 #4139 #4141 #4145 #4146"

add License List filter, archive, add license



git add .
git commit -m ""
git push origin dev





### Mercredi 4 Mars 2026

aujourd'hui on finalise, on commit ce qui est vraiment terminé, on ne clase pad les tiquets, on les close uniquement quand 

demain matin on fait la campagne de test

le retex



/*var license_title = "hello" ;
var license_key = "hello" ;
var date_expiration = new Date();*/

function isValid(value) {
    return value !== undefined &&
           value !== null &&
           value !== "";
}

if (
    isValid(license_title) &&
    isValid(license_key) &&
    isValid(date_expiration)
) {
    result = false;
} else {
    result = true;
}



bon il va y avoir besoin d'une grande manipulation


adapte moi ce service :

parce que maintenant il a ça comme INPUT :
- license_key STRING
- license_title STRING
- client_name STRING
- license_status INFOTABLE
- start_date_expiration DATETIME
- end_date_expiration DATETIME


Le plus compliqué à gérer est évidemment la'infotable pour license_status, il sera basé sur LM_DS_License :
- id_license
- license_title
- license_status
- day_remaining
- date_expiration
- group_name
- client_name
- product_name
- license_key
- date_creation
- date_last_update
- alert_threshold
- alert_email
- archived_at
- archived_value

l'idée étant de remplir uniquement le champ license_status, puis dans ce service là DATABASE, pouvoir effectuer les vérifications nécessaires :


je rappelle le principe :
filtre par license_key : recherche par champ
filtre par license_title : recherche par champ
filtre par client_name : recherche par champ
filtre par license_status : plusieurs peuvent être selectionnés ou aucun (si ils sont tous selectionnés ou aucun on affiche tout)
filtre par encadrement de dates : il faut que date_expiration appartienne à l'encadrement


### Lundi 2 Mars 2026

- review du code
- dernière fonctionnalitée l'archivages de plusieurs licences

Nouveauté :
configuration du dashboard

si on veut 
convention de nommage, more > add configuration > +datashape
changer le titre et le sous-titre, l'icon
mashup : custonClass : selection
ajouter un tag Tiles|LM


Code review, finaliser les Users stories, l'archivage et l'identifications

multi 
date picker
expand

Banque d'icones :
[https://fontawesome.com/search?ic=free-collection](https://fontawesome.com/search?ic=free-collection "https://fontawesome.com/search?ic=free-collection")

source : figma LM2 :
https://www.figma.com/design/HDjRu2hAiM64pML8j1iSTL/PRISM_Inwork_V2.0.0?node-id=8704-30365&p=f&t=f2G2YrmXRnzAjVq4-0


## SEMAINE 09  |  DU 23 AU 27/02/2026

### Vendredi 27 Février 2026

- [ ] popup import_csv
- [ ] popup new_date_expiration
- [x] popup archive
- [ ] popup gestion_groupes
- [ ] popup suppr_bin
- [x] popup new_client
- [ ] popup historique_alertes


Je vais revoir le service qui archive les licences,
en soit j'ai besoin de pouvoir archiver une seule licence ou plusieurs en envoyent un id ou plusieurs du coup, et j'ai besoin que mon service puisse traiter l'information, je rappelle la construction de a table : 
CREATE TABLE prism.lm_license (
  id_license BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  license_title VARCHAR(255) NOT NULL,
  license_key VARCHAR(255) NOT NULL UNIQUE,
  number_user INTEGER,
  date_creation TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  date_last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  date_expiration TIMESTAMP,
  alert_threshold INTEGER DEFAULT 30,
  license_status VARCHAR(50),
  alert_email BOOLEAN DEFAULT FALSE,
  archived_at TIMESTAMP,
  archived_value VARCHAR(255)
);

pour archiver une licence il suffit que les champs archived_at et achived_value soient rempli, le service chargé d'afficher toutes les licences n'affiche que les licences dont ces deux champs sont vides, est-ce que tu peux me rédiger les deux services nécessaires pour le traitement d'une ou plusieurs licences :
LM_Controller:LM_TS_Dashboard > archiveLicenseList
LM_Model:LM_TS_Database > LM_DB_ArchiveLicenseList

C'est surtout que je ne sais pas quoi prendre comme INPUT pour pouvoir traiter 1 ou plusieurs ID


bon, problème auquel je n'arrive pas à comprendre la logique, sur mon mashup je veux faire appel à mon service qui archive la licence, j'ai déjà récupéré l'ID de la licence, maintenant j'ai un problème au niveau du déclencheur, j'ai un bouton qui m'ouvre une popup (mashup) avec un bouton confirmer, sur la popup, le bouton est binder avec la notion confirmed du mashup-popup, du coup de retour dans mon mashup d'origine dans la navigation > popup_archive_licence j'ai plusieurs paramètres (Navigate binder, TargetMashup, TargetWindowType ...) et puis j'ai Mashup Parameters contenant :
- confirmed (boolean)
- text (string)
- title (string)

l'idée c'est qu'à partir du confirmed validé par l'appui du bouton, à partir de ce boolean je puisse déclencher un événement qui va lancer mon service archiveLicenseList, comment je peux faire ?

680
300

### Jeudi 26 Février 2026

J'ai un problème avec le filtre Status, je ne comprends pas d'où ça peut venir, sur le mashup je fais appel au service GetStatusList qui me renvoie une INFOTABLE avec une ligne unique : status, lorsque je teste le service seul il fonctionne mais pas quand je le binde 


Conventions de nommages

Data Shape Table -> License


Dashboard
- [ ] AddClient
- [ ] AddLicense
- [ ] ClearForm
- [ ] ConvertIdsToInfoTable
- [ ] GetFilter
- [ ] GetLicenseListFilter
- [ ] GetStatusList
- [ ] ValidateForm
- [ ] 

Database


adapte moi ce code, actuellement, ce service me renvoie un tableau mais sans infotable, moi je veux utiliser une infotable nommée LM_DS_License, et remplir la colonne client_name avec ce que le service actuel te renvoie




Pour une popup qui fait quelque chose
1. Popup : Bouton qui appelle ton service
2. Popup : Dans Data properties : ServiceInvokeCompleted -> CloseIfPopup
3. Mashup : Fonctions > Navigation > popup > WindowClosed -> service



J'utilise getLicenseListFiltered, donc 
- getAllLicenses
- getDashboardByFunction
- getFilter
- 



    license_title: "",
    license_status: "",
    date_expiration: null,
    client_name: "",
    license_key: "",

actuellement je travaille sur une carbon table sur mon mashup, mon client me demande que sur chaque colonne de la table il y ai un bouton qui permette de ranger tout le tableau en fonction de la colonne choisie par ordre croissant, dis moi si tu as besoin de plus de précisions (j'ai l'impression que je manque de clarté), mon hypothèse c'est que je dois aller dans Properties > configuration, voici le code contenu :

Est-ce que c'est ce code que je dois adapter ?







### Mercredi 25 Février 2026


Dimensions de la pop-up
680 x 270


Archivage de la licence
Êtes-vous certain de vouloir archiver cette licence ?


Je veux rédiger un service qui me créera un nouvel enregistrement dans la table client, je veux que tu me rédiges le contenu des services :
Thing:LM_Controller:LM_TS_Dashboard -> AddClient (newClient STRING)
Thing:LM_Model:LM_TS_Database -> LM_DB_AddClient (newClient STRING)

Voici le model des tables :

Mais je suis entrain de me demander, actuellement la table client est dépendante de la table licence, est-ce que je peux créer un enregistrement de client sans la relier à une quelconque licence dans un premier temps ? par la suite le client sera associé à une licence mais pas forcement au départ


Comment faire pour mettre en place des filtres sur mon mashup, j'ai une Carbon Table, qui est un grid customisé, je veux faire les filtres suivants :
- license_key (textfield)
- license_title (textfield)
- client_name (textfield)
- license_status (dropdown)
- date_expiration (datepicker)
je veux que lorsque le contenu change, le filtre s'effectue, comment faire, est-ce que je dois faire un service par filtre ou un seul filtre, est-ce que tout est faisable directement avec les bindings sur le mashup ?
je veux aussi mettre un bouton qui reinitialise les filtres et montrera le tableau complet du coup :
- bouton "Effacer les filtres"

Bon, pour le license_status, il c'est juste une liste entre les éléments suivants :


1. Comment fonctionne le fil d'arianne
2. 


stray kids "do it" dancetutorial step by step

c'est tellement beau de croire qu'on est entrain de lutter
on a tellement peur de mourir qu'on préfère ne pas commencer à exister
Le monde est irrécupérable, raison de plus pour essayer




Contenu de Thing:LM_Controller:LM_TS_Dashboard -> getClientList :


Contenu de Thing:LM_Model:LM_TS_Database -> LM_DB_GetLicensesFiltered


Rédige moi le contenu de mon service Thing:LM_Controller:LM_TS_Dashboard -> getStatusList, sachant que le concept est plus simple parce qu'il ne nécessite pas d'appel à la BDD, il faut seulement renvoyer une infotable avec les options suivantes :
- OK
- ALERTE
- CRITIQUE
- DANGER
- EXPIRE




- Ok > 30j
- 30j > Alerte > 10j
- 10j > Critique > 0j
- 0j > Danger > -30j
- -30j > Expiré

### Mardi 24 Février 2026

Adapte moi ce code, je veux pouvoir updater les 3 tables en gardant la même logique, 



1-1
Les garçon ont un besoin de contrôle

mankeeping
compense le besoin social des hommes
74%


sur mon mashup j'ai mis un boutton en mode Disabled, et tant que 3 champs ne sont pas remplient, je veux que le bouton reste toujours en mode Disabled, une fois rempli, le bouton tourne, comment je peux faire ?


Parfait, mais il se trouve que j'ai un form pour créer une nouvelle licence (qui nécessite de vérifier 3 champs) et un form pour la modification des informations d'une licence (qui nécessite de vérifier 5 champs), est-ce qu'il y aurait un moyen de garder un seul service qui permettrai de s'adapter pour mes deux cas, ou est-ce qu'il est préférable de faire un second service ? parce que je pense que ce concept pourrait me servir sur d'autres boutons de l'application encore, donc est-ce que je fais un nouveau service à chaque fois ?


### Lundi 23 Février 2026

Noah et Christopher en congé cette semaine
mail pour le rdv mairie


id_license
license_key
date_expiration
license_title
client_name
product_name


Rédige moi le contenu des deux services suivants :

LM_TS_Dashboard > AddLicense

Adapte moi le contenu de ce service : LM_TS_Database > LM_DB_AddLicense, voici le contenu :

l'objectif ce n'est plus d'update les settings mais de créer un nouveau insert into the table pour créer un nouvel enregistrement à partir des champs suivants
- prism.lm_license -> license_key STRING
- prism.lm_license -> license_title STRING
- prism.lm_license -> date_expiration DATETIME
- prism.lm_client -> client_name STRING
- prism.lm_product -> product_name STRING

Voici un rappel du comment sont construit les tables :


Si je ne me trompe pas, pour pouvoir enregistrer correctement client_name et product_name et qu'ils soient liés à la license, il faut faire un appel pour récupérer l'id qui aura été généré automatiquement par le système, c'est ça ?

Question de style :
Comment est-ce qu'on fait pour modifier les l'épaisseur et la couleur des bordures, et pour la couleur de fond du widget FCAD TextBox, je n'ai rien trouvé dans le wikiwidget, est-ce que c'est avec Custom Class ?


INSERT INTO prism.lm_license (license_title, license_key, date_expiration) VALUES 
('Ceci est un Test', 'TEST-LIC', CURRENT_DATE - INTERVAL '20 days') RETURNING id_license;


INSERT INTO prism.lm_client (id_license, client_name) VALUES 
(generatedId, 'Client Test');

INSERT INTO prism.lm_product (id_license, product_name) VALUES 
(generatedId, 'Produit Test');

var license_key = "TEST-LIC";
var date_expiration = new Date("2026-12-31 23:59:59");
var license_title = "Ceci est un Titre";
var client_name = "Client Test";
var product_name = "Produit Test";


je ne sais pas comment faire, actuellement je travaille avec un dropdown custom par l'entreprise, sur thingworx, je veux que ce dropdown permette à l'utilisateur de choisir une valeur pour le client_name, du coup j'aimerai faire un service qui va d'abord chercher dans la base de données les différents types de client_name (select client_name from prism.lm_client;), qui en sort une liste dont je peux me servir, mais je ne sais pas comment faire, qu'est-ce que je cré comme service et comment je peux l'appeler sur mon mashup ? je rappelle Thing Controller (controller) et Thing Model (sql)

dans les properties du dropdown custom j'ai trouvé Options avec un bouton Edit qui m'ouvre une pop up avec du code Json (je pense), voici le contenu :
{
    "menu": [
        {
            "label": "Action",
            "icon": "",
            "prefix": "",
            "class": "",
            "event": "Event1"
        },
        {
            "isSeparator": true,
            "size": "3px",
            "color": "red"
        },
        {
            "label": "Autre",
            "icon": "",
            "prefix": "",
            "class": "",
            "event": "Event2"
        }
    ]
}
ce qui correspond aux options qui s'affichent sur le mashup par défaut, si c'est bien ici que je peux gérer les options, commet est-ce que je dois faire pour connecter l'appel à la bdd avec ce code ?



id_license
license_title
license_status
day_remaining
date_expiration
group_name
client_name
product_name
license_key
date_creation
date_last_update
alert_threshold
alert_email
archived_at
archived_value


# LM - Sprint 0  |  DU 03 AU 12/02/2026

## SEMAINE 07  |  DU 09 AU 13/02/2026

### Vendredi 13 Février 2026


Les paramètres d'alerte
le nombre d'utilisateurs

faire passer les textfield à carbon textfield


user_number = null
email_client = null

retour d'expérience
retex


### Jeudi 12 Février 2026


à 14h on se fait un point pour commit, puis on fait un test
demain après-midi on fait un petit point

l'alignement

adapte moi ce code :


pour qu'il prenne ces éléments à la place :
- prism.lm_license -> id_license STRING (pour sélectionner le bon enregistrement)0
- prism.lm_license -> license_title STRING
- prism.lm_license -> license_key STRING
- prism.lm_license -> date_expiration DATETIME
- prism.lm_client -> client_name STRING
- prism.lm_product -> product_name STRING   



Dans l'ordre :
1. Créer un dossier git-project/PRISM
2. Vérifier VS Code
3. aller sur Azur DevOps : https://dev.azure.com/FCAD-IoT/PRISM/_git/LicenseManager
4. sur le terminal faire git clone https://FCAD-IoT@dev.azure.com/FCAD-IoT/PRISM/_git/LicenseManager
5. fermer VS Code, rouvrir à l'originedu projet cloné
6. Ajout des fichiers et de leur contenus | .env | et | .gitignore |
7. Puis ctrl+shift+P > FCAD_Projet : Télécharger tous les éléments/fichiers du serveur Thingworx...

git push origine dev


### Mercredi 11 Février 2026

adapte-moi ce service :
let licenses = Things[me.model].LM_DB_GetAllLicenses();
result = licenses;

pour qu'il renvoie la table en fonction de la data shape : LM_DS_Table, qui a les champs suivants :
- id_license STRING
- license_title STRING
- license_status STRING
- day_remaining NUMBER
- date_expiration DATETIME
- group_name STRING
- client_name STRING
- product_name STRING
- license_key STRING
à partir d'ici ce sont des champs pas très utiles pour le moment mais je préfère les remplir et les avoir au cas où :
- number_user NUMBER
- date_creation DATETIME
- date_last_update DATETIME
- alert_threshold NUMBER
- alert_email BOOLEAN
- archived_at DATETIME
- archived_value STRING



Je dois rédiger un service qui me permette de créer une nouvelle licence, pour ce faire il faut remplir les champs suivants :
- Titre de la licence (prism.lm_license -> license_title)
- ID de la licence (prism.lm_license -> license_key)
- Date d'Expiration (prism.lm_license -> date_expiration)
- Nom du Client (prism.lm_client -> client_name)
- Nom du projet (prism.lm_product -> product_name)


Les tables :
prism.lm_license
- id_license : AUTO INCREMENT
- **license_key : champ à remplir**
- number_user : par défaut à null
- date_creation : rempli avec la date d'aujourd'hui
- date_last_update : rempli avec la date d'aujourd'hui
- **date_expiration : champ à remplir**
- alert_threshold : par défaut à 30
- license_status : par défaut à null (calcul à partir de la date_expiration)
- alert_email : par défaut à true
- archived_at : par défaut à null
- archived_value : par défaut à null

prism.lm_client
- id_client : AUTO INCREMENT
- id_license : FK
- **client_name : champ à remplir**
- **client_email : champ à remplir**
- date_creation : rempli avec la date d'aujourd'hui

prism.lm_product
- id_product : AUTO INCREMENT
- id_license : FK
- **product_name : champ à remplir**
- version : par défaut à null
- ref_entity : par défaut à null



- prism.lm_user_group -> groupe_name


la zone 

objectif du stand-up :
- j'ai fais ça
- voilà ce que je vais faire


Demain on finalise le sprint 1, on renverra les tests, qu'est-ce qu'on change, des évolves
pour faire un archivage pour une ou plusieurs licences


### Mardi 10 Février 2026

Ce que je dois faire c'est faire la modification des données d'une licence, je ne sais pas pourquoi, quand je lance le script il y a un problème au niveau de la requête




INSERT INTO prism.lm_license (license_key, number_user, date_expiration, license_status, alert_email) VALUES
('LIC-DDD-444', 10, CURRENT_DATE + INTERVAL '90 days', 'EXPIREE', true),
('LIC-EEE-555', 1, CURRENT_DATE + INTERVAL '20 days', 'EXPIREE', true),
('LIC-FFF-666', 100, CURRENT_DATE + INTERVAL '5 days', 'EXPIREE', true);

SELECT l.id_license, l.license_key, c.client_name, l.date_expiration, l.license_status
FROM prism.lm_license l 
left JOIN prism.lm_client c ON c.id_license = l.id_license 
ORDER BY l.date_expiration ASC;

select * FROM prism.lm_license;

UPDATE prism.lm_license
SET license_status = 'OK', date_last_update = CURRENT_TIMESTAMP
WHERE id_license = 5;

UPDATE prism.lm_license SET license_status = 'OK', date_last_update = CURRENT_TIMESTAMP WHERE id_license = 5;


Rédige moi un mail à l'attention de Christopher POULARD, je m'appelle marino chéreau de medina, je fais suite à mon précédent mail, je voulais le remercier d'avoir pris le temps d'étudier ma candidature. J'ai trouvé un stage du côté de strasbourg afin de valider ma deuxième année d'étude en informatique. Une fois mon diplôme validé, j'entamerais ma troisième année d'étude dans l'école Ynov, pour le cursus en alternance. Durant ce stage je vais travailler sur un projet enrichissant qui me permettra de monter en compétence sur divers aspects tel que la gestion de projet, le développement, la communication avec les équipe, la coordination, l'objectif du projet est e mettre en place 



- Stand-up
	- qu'un seul dev à la fois



Rédige moi un message pour valider le code review que mon collègue à effectuer avec mon code :
1. si c'est possible d'ajouter deux ou trois types de connections ( prod et test et dev)
2. Ajouter _auto increment_  pour les clés primaires ( ~> comme ça dans les insertions on gère pas les ids)
3. Changer les attributs des relations vers --> table (group, user)


1. Il n'y a pas besoin d'ajouter les connexions prod/tests/dev
2. Auto Increment ajouté lors de la création de chaque table
3. Changement des attributs effectué entre les tables prism.lm_user_account et prism.lm_user_group



Bon ce que je cherche à effectuer maintenant c'est à créer un service (LM_Controller -> updateLicenseSettings) de paramétrage pour mes licenses, donc je vais pouvoir récupérer l'id d'une licence (id_license), à partir de cet ID j'aimerais pouvoir modifier les champs suivants :
- license_key STRING
- date_expiration DATETIME
- alert_threshold NUMBER
- alert_email BOOLEAN
- number_user NUMBER
Donc mon service aura un total de 6 inputs, si jamais ils sont vide, rien n'est fait, mais si un des champs est rempli j'aimerais envoyer les champs remplis vers mon service (LM_Model -> LM_DB_UpdateLicenseSettings) qui rédigera la requête correspondante (un UPDATE SET avec les champs à modfier) pour être injectée dans la bdd

Voici une ancienne version d'un service qui effectuait un peu la mission similaire :

bon maintenant tu vas m'adapter ce code pour renvoyer un string expliquant les étapes effectuées (quels champs ont été modifiés) :


Voici le service qui m'affiche toutes les licences de mon tableau (MVC) :
getAllLicenses :
let licenses = Things[me.model].LM_DB_GetAllLicenses();
result = licenses;

LM_DT_GetAllLicenses :
let sql = "SELECT l.id_license, l.license_key, c.client_name, l.date_expiration, l.license_status, l.alert_threshold, EXTRACT(DAY FROM (l.date_expiration - CURRENT_DATE)) AS jours_restants FROM prism.lm_license l LEFT JOIN prism.lm_client c ON c.id_license = l.id_license WHERE l.archived_at IS NULL ORDER BY l.date_expiration ASC";
result = Things[me.DB].runQuery({sql: sql});

Je cherche à mettre un place 5 filtres qui peuvent fonctionner simultanément et/ou non, il peut n'y avoir aucun filtre et tout vas bien, ou alors un filtre rempli, ou deux...ou tous, voici les filtres que je veux mettre en place

- license_key STRING
- titre_license STRING
- client_name STRING
- license_status STRING
- date_expiration DATETIME


ETAT DE LA MATIERE

Project :
- [ ] LM

Things :
- [ ] LM_Controller
	- [ ] LM_TS_Dashboard
- [ ] LM_Model
	- [ ] LM_TS_Database

Thing Shapes :
- [ ] LM_TS_Dashboard
	- [ ] archiveLicense
	- [ ] checkLicense
	- [ ] getAllLicenses
	- [ ] updateLicenseSettings
- [ ] LM_TS_Database
	- [ ] LM_DB_GetAllLicenses
	- [ ] LM_DB_UpdateLicenseField
	- [ ] LM_DB_UpdateLicenseSettings
	- [ ] LM_DB_archiveLicense


Comment mettre en place l'architecture de mon application, ce que je veux :
1. appeler toutes les licences -> afficher toutes les licences sur le tableau
2. modifier une licence -> checker la licence et ses champs
3. ajouter une licence -> checker la licence et ses champs
4. ajouter des licences -> checker chaque licence et chacun des champs



je dois pouvoir retrouver les colonnes suivantes :
- prism.lm_license -> license_title
- prism.lm_license -> license_status
- calcul : jours_restants
- prism.lm_license -> date_expiration
- prism.lm_user_group -> groupe_name
- prism.lm_client -> client_name
- prism.lm_product -> product_name
- prism.lm_license -> license_key


D'ailleurs imaginons que dans le film Mortal Engine, la citée de Londres va me servir de base pour mettre en place une citée mouvante, la ville d'Eringham qui se place sur le dos d'un troll fait de pierre qui fait la taille d'une montagne (taillé dans la montagne), il marche à quatre pattes, il traine derrière lui le peuple de Safran, estime moi la vitesse à laquelle Eraflis (le nom de la montagne) peut avancer dans un couloir de couloir situé dans les plaques tectoniques, aride et plat, en te basant sur la vitesse de la citée roulante de Londres

Comment est-ce que je dois gérer cette situation, mon client demande à voir ces colonnes
- prism.lm_license -> license_title
- prism.lm_license -> license_status
- calcul : jours_restants
- prism.lm_license -> date_expiration
- prism.lm_user_group -> groupe_name
- prism.lm_client -> client_name
- prism.lm_product -> product_name
- prism.lm_license -> license_key

hors en faisant cette requete à la base de donnée je peux me retrouver deux fois avec la même license pour diverses causes :
- si plusieurs produits
- si plusieurs utilisateurs
- si plusieurs groupes

je veux exactement ça :
Option 1 — 1 ligne par licence
- `STRING_AGG(g.group_name, ', ') AS groupes` 
- `STRING_AGG(p.product_name, ', ') AS produits` 
- - `GROUP BY l.id_license, ...`


### Lundi 9 Février 2026

- get all licence
- archived
- 

INSERT INTO prism.lm_license (license_key, number_user, date_expiration, license_status, alert_email) VALUES

('LIC-DDD-444', 10, CURRENT_DATE + INTERVAL '90 days', 'EXPIREE', true);


ajouter un tiquet dev après le review, pour préciser ce qu'il modifie


INSERT INTO prism.lm_license (license_key, number_user, date_expiration, license_status, alert_email) VALUES

('LIC-DDD-444', 10, CURRENT_DATE + INTERVAL '90 days', 'EXPIREE', true);

  

SELECT l.id_license, l.license_key, c.client_name, l.date_expiration, l.license_status

FROM prism.lm_license l

left JOIN prism.lm_client c ON c.id_license = l.id_license

WHERE l.archived_at IS NULL ORDER BY l.date_expiration ASC;



mais c'est fou que ce soit aussi compliqué, je veux juste récupérer un enregistrement en fonction de l'input, je montre comment récupérer toutes les licences, à partir de ça tu peut me faire un filtre qui va parcourir toutes les licences de l'infotable que je récupère puis ne me renvoyer que l'infotable désirée ?

ok c'est presque parfait, je me suis trompé, si le statut de la icence correspond à la date d'expiration de la license alors result True (boolean), mais quand le calcul ne correspond pas et qu'il est question de l'infotable (id_license, field_name, new_value), je veux faire appel à un nouveau service et lui renvoyer toutes ces valeurs, j'aimerais que ce service renvoie un boolean, true si tout c'est bien passé, false si il y a eu un problème,, le boolean renvoyé par ce nouveau service servira de result à checkStatus, ta mission :
- adapte moi checkStatus
- trouve moi un nom pour ce nouveau service
- rédige moi ce nouveau service (pour rédiger une requete UPDATE avec les 3 infos : id_license, field_name et new_value)


Bon en fait, je ne sais pas trop comment faire, je dois mettre en place un service qui me permette modifier ce que je veux, donc qui me permette de modfier un champ, deux champs, trois champs... tous les champs... bref pour l'instant mon idée c'est de mettre ces 6 champs en INPUTs, de vérifié si ils sont rempli, et pour chaque input rempli faire appel à mon service LM_DB_UpdateLicenseField(id_license, name_field, new_value) :
les paramètres qui peuvent être mis à jour :
- prism.lm_license -> license_key STRING
- prism.lm_license -> date_expiration DATETIME
- prism.lm_license -> alert_email BOOLEAN
- prism.lm_license -> number_user NUMBER
- prism.lm_client -> client_name STRING
- prism.lm_client -> client_email STRING
(pour les deux derniers il faut faire une jointure, on peut s'en occuper dans un second temps)

- license_key STRING
- date_expiration DATETIME
- alert_threshold NUMBER
- alert_email BOOLEAN
- number_user NUMBER
- client_name STRING
- client_email STRING

## SEMAINE 06  |  DU 02 AU 06/02/2026

### Mardi 3 Février 2026

Nickel en attendant, il me faut le code pour les tables suivantes :
- License
	- ID_license STRING PK
	- licenseKey STRING
	- numberUser NUMBER
	- dateCreation DATETIME
	- dateLastUpdate DATETIME
	- dateExpiration DATETIME
	- alertThreshold NUMBER
	- licenseStatus STRING
	- alertEmail BOOLEAN
	- archivedAt DATETIME
	- archivedValue STRING
- Client
	- ID_client STRING PK
	- clientName STRING
	- clientEmail STRING
	- dateCreation DATETIME
- Group
	- ID_group STRING PK
	- ID_user STRING FK
- User
	- ID_user STRING PK
	- ID_license STRING FK
	- userEmail STRING
	- userName STRING
	- userFirstName STRING
- Notification
	- ID_notification STRING PK
	- ID_license STRING PK FK
	- dateSend DATETIME
	- statusSend STRING
	- typeNotification STRING
- Product
	- ID_product STRING PK
	- productName STRING FK
	- version STRING
	- ref_entity STRING



CREATE TABLE prism.lm_license (
  id_license VARCHAR(100) PRIMARY KEY,
  license_key VARCHAR(255) NOT NULL,
  number_user INTEGER,
  date_creation TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  date_last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  date_expiration TIMESTAMP,
  alert_threshold INTEGER,
  license_status VARCHAR(50),
  alert_email BOOLEAN DEFAULT FALSE,
  archived_at TIMESTAMP,
  archived_value VARCHAR(255)
);
CREATE TABLE prism.lm_client (
  id_client VARCHAR(100) PRIMARY KEY,
  client_name VARCHAR(255) NOT NULL,
  client_email VARCHAR(255),
  date_creation TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
  CONSTRAINT fk_notification_license
    FOREIGN KEY (id_license)
    REFERENCES prism.lm_license(id_license)
);
CREATE TABLE prism.lm_product (
  id_product VARCHAR(100) PRIMARY KEY,
  product_name VARCHAR(255) NOT NULL,
  version VARCHAR(100),
  ref_entity VARCHAR(255)
);
CREATE TABLE prism.lm_user_account (
  id_user VARCHAR(100) PRIMARY KEY,
  id_license VARCHAR(100),
  user_email VARCHAR(255) NOT NULL,
  user_name VARCHAR(100),
  user_first_name VARCHAR(100),
  CONSTRAINT fk_user_license
    FOREIGN KEY (id_license)
    REFERENCES prism.lm_license(id_license)
);
CREATE TABLE prism.lm_user_group (
  id_group VARCHAR(100) PRIMARY KEY,
  id_user VARCHAR(100) NOT NULL,
  CONSTRAINT fk_group_user
    FOREIGN KEY (id_user)
    REFERENCES prism.lm_user_account(id_user)
);
CREATE TABLE prism.lm_notification (
  id_notification VARCHAR(100) PRIMARY KEY,
  id_license VARCHAR(100) NOT NULL,
  date_send TIMESTAMP NOT NULL,
  status_send VARCHAR(50),
  type_notification VARCHAR(50),
  CONSTRAINT fk_notification_license
    FOREIGN KEY (id_license)
    REFERENCES prism.lm_license(id_license)
);


CREATE INDEX idx_license_status ON license(license_status);
CREATE INDEX idx_license_expiration ON license(date_expiration);
CREATE INDEX idx_user_license ON user_account(id_license);
CREATE INDEX idx_notification_license ON notification(id_license);


OK
Alerte
Critique
Danger
Expiré

- Ok > 30j
- 30j > Alerte > 10j
- 10j > Critique > 0j
- 0j > Danger > -30j
- -30j > Expiré



pas besoin d'autre schéma

table lm_client




Bastien n'est pas là pendant un mois

INSERT INTO prism.lm_license (id_license, license_key, number_user, date_expiration, alert_threshold, license_status, alert_email) VALUES
('LIC-001', 'LIC-KEY-001', 25, '2026-12-31', 5, 'ACTIVE', TRUE),
('LIC-002', 'LIC-KEY-002', 10, '2025-06-30', 3, 'EXPIRED', FALSE);

INSERT INTO prism.lm_client (id_client, id_license, client_name, client_email) VALUES
('CLI-001', 'LIC-001', 'Acme Corporation', 'contact@acme.com'),
('CLI-002', 'LIC-002', 'Globex', 'admin@globex.com');

INSERT INTO prism.lm_product (id_product, id_license, product_name, version, ref_entity) VALUES
('PROD-001', 'LIC-001', 'License Manager', '1.0.0', 'LMA'),
('PROD-002', 'LIC-002', 'License Manager', '2.0.0', 'LMA');

INSERT INTO prism.lm_user_account (id_user, id_license, user_email, user_name, user_first_name) VALUES
('USR-001', 'LIC-001', 'john.doe@acme.com', 'Doe', 'John'),
('USR-002', 'LIC-001', 'jane.smith@acme.com', 'Smith', 'Jane'),
('USR-003', 'LIC-002', 'admin@globex.com', 'Admin', 'Globex');

INSERT INTO prism.lm_user_group (id_group, id_user) VALUES
('GRP-ADMIN', 'USR-001'),
('GRP-USER', 'USR-002'),
('GRP-ADMIN-2', 'USR-003');

INSERT INTO prism.lm_notification (id_notification, id_license, date_send, status_send, type_notification) VALUES
('NOTIF-001', 'LIC-001', CURRENT_TIMESTAMP, 'SENT', 'EXPIRATION_WARNING'),
('NOTIF-002', 'LIC-002', CURRENT_TIMESTAMP, 'FAILED', 'EXPIRATION');




entité faible

LicenseID
Nom du Client
Date de fin de Validité
Statut
Jours Restants


xerox toulouse

|Champ|Type|Description|
|---|---|---|
|id_license|STRING|Identifiant licence|
|date_expiration|DATETIME|Date d’expiration|
|jours_restants|NUMBER|Différence en jours|
|statut_calculé|STRING|Statut attendu|
|statut_en_base|STRING|Statut actuel|
|cohérent|BOOLEAN|true = OK|
|action|STRING|`NONE` / `UPDATED`|



group_name
une table de liaison
une table de liaison


LM_Model
LM_Controller

javaScript
run command (pas de réponse) (délete / update)
run query (on me retourne une réponse) (select)

Mise en place de code review
c'est dans la discussion de la user story
dans un nouveau ticket

clique droit > tiquet de development > title code review





### Lundi 2 Février 2026

suivi cette après-midi
revoir backlog, 
on va faire faire la compléxité
15h00

- complexité
- sprints


Faire quelque chose pour revoir le stand-up


je relis les users stories, je selectionne ceux qui peuvent dégager au sprint 2



37450

188.94.206.200
22
fourcad

# ALM Démo  |  DU 12 AU 23/01/2026
## SEMAINE 05  |  DU 19 AU 23/01/2026

### Vendredi 23 Janvier 2026

- Quel est le degré de précision que je dois mettre dans les User Stories ?

diag - séquence
récupérer et valider les modifications

quand tu as posée la question 

20 clients, 2 licences par client


les backlogs, niveau précis c'est ok


dans un système tu n'as que des système
dans un ui, tu n'as que des utilisateurs

en tant que système je peux init la bdd

bdd
mail auto
mail alerte


un bon backlog
Complexité
Priorité

Des contrats d'interface



## SEMAINE 03  |  DU 12 AU 16/12/2026
### Vendredi 16 Janvier 2026



Stand-up :
- vérification sur le contenu du CSV
- on continue mais on le notifie

- Design : pour la licence, on se cré sa licence, au bout
- pour étendre la durée

- Rajouter en BDD avec un jsonbi, custom ou quoi que ce soit, pouvoir ajouter des informations
- vérifier retouches, très clair dans nos têtes à tous les deux

- réfléchir à la structure de TWX
- combien de Thing et thing_shape




Notes de cadrages :
- Description du fondement et explication du besoin
- Détermination des objectifs et des buts
- Liste des livrables majeurs
- Fixation des limites
- Explicitation des contraintes et des risques
- Identification et analyse des parties prenantes / modalités de communication
- Mise en œuvre du management de projet et gouvernance
	- La gouvernance
	- Les étapes du projet avec les responsabilités
	- Les méthodes et outils utilisés
- Construction de l’équipe projet
- Fixation des échéances
- Validation des ressources dédiées
- Rédaction de la note de cadrage
- Tenue de la réunion de lancement
### Mardi 13 Janvier 2026


Christopher, les questions à poser :
- Est-ce que vous prenez des stagiaires chez 4cad IoT ?
- Qui est le DPO (Data Protection Officer) dans l'équipe ?
	- regarder les schéma du powerpoint

Sofiane, 

Fin d'année scolaire

Refus
On peut prendre de stagiaires

- école
- voir durée
- période privilégié pour le stage

- CV
	- sujets et comptétences


Quelqu'un
Sujet à lui donner

Marathon / data


Le 22-23

Le 10/02



GED : Gestion Entreprise Documentaire


### Lundi 12 Janvier 2026


# ALM  |  DU 28/10 AU 23/12/2025

## SEMAINE 52  |  DU 22 AU 23/12/2025

### Mardi 23 Décembre 2025

- Restitution du projet
- Réorganisation des archives personnels : nch-GED-4cad
### Lundi 22 Décembre 2025

- Préparation de la réunion : démonstration et restitution

## SEMAINE 51 - DU 15 AU 19/12/2025

### Vendredi 19 Décembre 2025

- // ETAT DE LA MATIERE : je dois continuer de travailler l'oral, je dois faire le power point simple, c'est une carte pas un GPS, le GPS c'est moi

[[LMA1-oral_text.jb]]

### Jeudi 18 Décembre 2025
### Mercredi 17 Décembre 2025

- AddNewLicense
- CheckAllLicenses
- CheckStatus
- TriggerAlert

Point de passage, démonstration
à faire

Restitution
- ce qui est attendu
- les livrables
- fournir ce qui est nécessaire
- emmettre un jugement client

// <- licenseID STRING, 
// <- clientNom STRING, 
// <- clientEmail
// <- dateReelle DATETIME
// <- alertSeuil
// <- alertEmail
// <- alertActive

- // ETAT DE LA MATIERE : mon application est terminée et répond entièrement au cahier des charges, maintenant il est temps de préparer le point de passage/la démonstration pour le client avec lequel je travaille, la question c'est comment est-ce que je fais ?
  voici le cahier des charges du projet :
  
  donne moi la liste des livrables que tu considères nécessaire pour le projet de cette ampleur, il faut que ce soit professionnel
  ensuite le déroulé de la présentation, comme si je parlais à un véritable client et que j'étais le Lead Dev

[[LMA_demo.jb]]


### Mardi 16 Décembre 2025

[[2025-12-16 - Annuelle]]

Finalement j'ai retrouvé le service CheckStatus, je veux d'ailleurs que tu le réadapte, maintenant l'output sera une infotable basé sur la datashape LMA_ResultShape :
- process BOOLEAN (pour savoir si le service s'est bien déroulé ou non)
- message STRING (détail des actions réalisées)
- data STRING (licenseID)
essayer et renvoyer un message si licenseID est introuvable
pour le message je veux que tu indiques si tout s'est bien déroulé, si le licenseStatut est bien adapté, si à partir des informations alertSeuil et dateReelle le résultat est différent du licenseStatut actuel (s'il y a changement ou pas)

actuellement j'ai un problème quel que soient les valeur ça ne fait que me renvoyer Expirée, toujours Expirée, et je n'arrive pas à trouver d'où ça vient

- //ETAT DE LA MATIERE : plus rien ne va - tout à pété, le projet ne fonctionne plus et je ne sais pas pourquoi
	pour demain je dois rédiger un service qui va qui va m'appeler ces 4 services et me renvoyer l'état de l'enregstrement après chaque appel pour bien comprendre où ça pète
	arborescence : j'appelle AddNewLicense > CheckAllLicenses > CheckStatus > TriggerAlert
	et il y a quelque chose qui pète là dedans
	ensuite il faudra que je commence à me pencher sérieusement sur l'oral

### Lundi 15 Décembre 2025

Refonte des 3 designs

Review de l'utilité des services de LMA_LicenseManager
- [x] AddNewLicense : _USED_
- [ ] addTestLicense : _INUTIL_
- [ ] ApplyDateRangerFilter : _USED_
- [ ] aTest :
- [ ] CheckAllLicenses
- [ ] ExportLicensesCSV
- [ ] ExtractLicenseIDFromRow
- [ ] GetAllClients
- [ ] GetAllLicenses
- [ ] GetAllStatuts
- [ ] GetLicenseByFilter
- [ ] GetLicenseDetailsByID
- [ ] GetLicenseStats
- [ ] GetLicenseStats2
- [ ] GetNextLicense
- [ ] ProcessUploadedCSV
- [ ] ResetLicenseTable
- [ ] UpdateAlertSettings


Rédiger les services suivants :
- DeleteLicense
- UpdateLicense
- TriggerAlert

## SEMAINE 50 - DU 08 AU 12/12/2025

### Vendredi 12 Décembre 2025

- Stand-up
	Christopher, 2h de retard, livraison aujourd'hui
	demander leur disponibilités :
	- très faible communication avec le client
	- il fallait faire un suivi avec le client
	l'effet tunnel, que à la sortie qu'on verra ce qui se passe
	demander la charte graphique
	gestion de la communication avec le client

- tireuse à bière, 

- rdv tech

[[focus-docker.in]]


### Jeudi 11 Décembre 2025

est-ce que c'est utile de pouvoir modifier les paramètres de la licence ?

Si le contenu est "" alors il n'est pas pris en compte, mais les champs qui sont rempli doivent être pris en compte :

Nouvelle modification : 

tout est XML, tu peux tout importer comme ton projet

[[focus-postman.in]]

### Mercredi 10 Décembre 2025

- Stand-up
	- Tests unitaires : Squatch

Je rappelle l'objectif : j'ai un grid qui m'affiche la totalité des licences sur la plateforme, ce que je veux c'est que lorsque je clique sur une ligne (sur une licenseID), un paramètre nommé detailLicenseID est affecté avec la nouvelle valeur et ma page passe du mashup LMA_Dashboard_MU au mashup LMA_Detail_MU toujours avec ce paramètre detailLicenseID, donc je sais que c'est faisable maintenant il faut y arriver

Dans les paramètres de configuration du mashup j'ai : detailLicenseID / STRING / Biding direction: both / Tooltip: (empty) / Add to reminders: false 

Bon autre question, quand je clique sur le petit menu déroulant du grid du mashup LMA_Dashboard_MU il y a l'option RowClicked, qui je pense doit être intéressante, j'ai essayé de trainer cette option et de la relacher sur le mashup (à partir de l'onglet EXPLORER), est-ce que c'est le bon chemin ?



Comment doit-on faire pour passer 

Actuellement ce qui fonctionne c'est que lorsque je clique sur une ligne, l'écran passe au mashup detail de la license et transmet le paramètre detailLicenseID du mashup Dashboard au mashup Detail, le problème c'est que ça selectionne tout le tableau et non la seule ligne sélectionnée, du coup ça ne peut renvoyer que le détail de la première ligne




Si j'ai bien compris : dans les properties du grid, il y en a une qui se nomme LastClickedRow qui semble renvoyer une infotable rédige moi un service qui va récupérer e, INPUT une infotable de type LMA_LicenseDataShape et qui ne renverra en OUTPUT qu'un STRING, le résultat de la colonne licenseID


rédige moi un service

- Verrou : Transmission d'une constante
	le problème était que je n'arrivais pas à faire passer correctement une variable d'un mashup au second mashup
-> Solution : Dans le mashup LMA_Dashboard_MU, l'onglet Explorer > mashup > menu du coin > Configure Mashup Parameters > Add Parameters : detailLicenseID ; faire la même chose sur le deuxième mashup

- Verrou : Transmission d'une variable
	

je suis entrain de voir pourquoi quand j'importe un fichier CSV avec 4 licence il y a 8 alertes qui sont créés

J'ai dû appeler 2 fois dans un seul cycle le service TriggerAlert

Je cherche actuellement dans GetLicenseByFilter



### Mardi 9 Décembre 2025

- Stand-up

- Verrou : Detail de license
	Comment faire pour afficher un mashup en fonction du détail de la license, comment je fais pour selectionner une seule license et que tout le mashup soit adapté en fonction de licenseID ?

Corrige moi si je me trompe :
- pour commencer ce que je peux faire c'est mettre en place le mashup LMA_Detail_MU, sachant que l'objectif est de pouvoir récupérer clairement les informations de la license en question, les paramètres pour pouvoir mettre à jour les alertes et enfin le stream, la liste des alertes lié à la license en question, je vais rédiger tous les services nécessaires en entrant un nom de license comme variable pour commencer
- et dans un second temps je lierai la license sélectionnée par l'utilisateur à ce mashup LMA_Detail_MU (je n'ai pas encore très bien compris ton explication mais n verra ça plus tard)

J'ai besoin d'un service qui me donne l'infotable complète à partir de licenseID
J'ai besoin d'un service qui me permette de modifier les colonnes liées aux alerte, du DataTable
J'ai besoin d'un service qui me donne le stream correspondant à licenseID, uniquement ceux-là


Donne moi des noms pour chaque service ainsi que le contenu si jamais tu considère que c'est une bonne idée


Mashup : LMA_Detail_MU
- Détail de la license
- Paramètres de l'alerte
	- Switch Button
	- Text Area
	- Check Box
	- Text Area
	- Button
	- Check Box
- Stream des alertes
	- Stream


Les colonnes de mon stream sont les suivantes :
- id
- location
- source
- sourceType
- tags
- timestamp
- licenseID
- alertType
- message

Quelles colonnes seraient les plus pertinentes à montrer sur mon mashup ? et quelles colonnes n'ont pas d'utilité à être visibles par l'user ?

### Lundi 8 Décembre 2025

- Stand-up :

- Verrou : ResetLicenseTable - _NE FONCTIONNE PLUS_
	je n'arrive pas à supprimer les enregistrements : Holly, Nice, Greatest
-> Solution : LMA_LicenseDataTable > Services > DeleteDataTableEntriesWithQuery

- // ETAT DES LIEUX : j'ai enfin réussi à mettre en place le service LMA_LicenseManager > ProcessUploadedCSV
	maintenant il faut que je lis le service au mashup LMA_Import_MU
	Ensuite, j'attaquerai enfin le mashup détail de la license dans lequel nous pourrons retrouver l'historique des alertes en fonction de la licence choisie ainsi que les paramètres pour les alertes







[[BACKNOTES_SEMAINE_48]]


## SEMAINE 48 - DU 24 AU 28/11/2025

### Vendredi 28 Novembre 2025

sur mon mashup, je peux créer de nouveaux enregsitrements de licences, mais je veux aussi pouvoir rentrer les paramètres nécessair à la mise en place des alertes, les rubriques seront les suivantes :
- switch button : alertes activitées ou pas
- text boxe : seuil d'alerte, à partir de combien de jours est-ce que le statut passe de "OK" à "Alerte", sinon ce sera rempli avec le chiffre 30
- checkboxe : mail, est-ce que lorsque l'alerte s'active on préviens en envoyant un mail ou pas ? (dans tous les cas l'alerte sera notifiée sur la plateforme)
- text boxe : adresse mail, remplir le champ avec une adresse mail valide afin de pouvoir envoyer l'alerte au bon destinataire
- bouton : valider
Si je dois faire un nouveau service, en quoi est-ce qu'il doit consister ?


- RDV Data Tech
	- Formation chez ADC, présent pour la migration de leurs envirnnement, nouveau Data Center, la migration c'est très bien passé, le client bien passé,
	- c'est Noa qui a effectué 
	- il aura beaucoup de choses à nous apprendre
	- intense la fin de semaine avec LATECOERE


OUTPUT : INFOTABLE :
- process BOOLEAN
- message STRING
- data STRING

Voir les sujets


### Jeudi 27 Novembre 2025


Liste de services :
- [ ] ImportProcessManual
- [ ] Validation

Je dois rédiger un service ImportLicense (nom à améliorer), l'objectif de ce service c'est de prendre les INPUTS SUIVANTS :
- licenseID (STRING)
- dateExpiration (DATETIME)
- clientNom (STRING)
à partir de ces informations on va créer un enregistrement dans la table LMA_LicenseDataTable
je veux que le service me renvoie l'infotable complète de LMA_LicenseDataTable pour vérifier et être sûr


Il faut que je mette en place un service qui me permettra de 

### Mercredi 26 Novembre 2025


- Stand-up :

- Verrou : Mashup
	Pourquoi est-ce que dans mon mashup Data > Thing_LMA_LicenseManager > GetLicenseStats2 > Returned Data > All Data on me propose de sélectionner :
	- alerte
	- expirée
	- ok
	- total
	alors que mon service GetLicenseStats2 est lié à un datashape contenant les colonnes label (STRING) et value (NUMBER), et que ce même service renvoie une table vide, alors maintenant explique moi pourquoi j'ai ces 4 options ???
-> Solution : mon erreur était que dans GetLicenseStats2, je faisais appel à la mauvaise DataShape

- Verrou : Pie Chart
	Mon service renvoie le bon résultat mais le camembert ne s'affiche toujours pas, je n'arrive pas à lier les labels et les valeurs
-> Solution : Dans Properties, il a deux rubriques : ValueField et LabelField ;	Il ne reste plus qu'à sélectionner la bonne catégorie



Réponse courte et et directe, pour mon projet de license management est-ce qu'il n'y aurait pas un autre moyen d'identifier les licenses, par rapport à ma rubrique qui affiche les 3 prochaines licenses qui vont expirées, mais afficher l'id complet c'est pas intéressant, quelles autres informations pourraient plus intéressantes à afficher pour identifier la license ?


- Data sur le Pie Chart :
	- To display data on the chart, you must create an infotable with field definitions that represent the chart data structure. The infotable must include a field definition for the label and value of each slice on the chart. Each infotable row represents a slice on the chart and its corresponding values. The following table lists the data format for the infotable:
	Binding a Data Source
	To bind the chart to a data source, perform the following steps:
	1.On the Data panel, add a data service that returns an infotable with the correct data format for the widget.
	*  Make sure that the service is triggered by an event at run time.
	2.Bind the All Data property of the data service to the Data property of the chart.
	3.Select the chart, then on the Properties panel, use the DataField property to select the infotable column to use for slice labels.
	4.Click Save, then View Mashup.
	You can also configure the widget using additional properties. For example:
	•To apply state formatting to the chart, use the DataStyle property. For more information, see Example: Applying State Formatting to Charts.
	For more information about the available configuration options, refer to the widget properties section in this topic.

Défi suivant : Export CSV

Comment je fais pour qu'un bouton sur mon mashup me permette d'exporter en format csv le tableau grid contenant toutes les licences et , on écrira sur le nom du fichier csv la date à laquelle on effectue l'action, bref déjà comment on doit faire pour créer cette action qui va créer un fichier csv sur notre appareil ? un service ? effectue moi le code final à moins que tu aies besoin d'autres informations à confirmer

- Verrou : Export CSV
	je n'arrive pas à écrire de service qui me permette d'exporter en CSV, je récupère bien le string qui doit être contenu dans le fichier CSV mais je n'arrive pas à l'exporter
-> Solution : pour exporter en csv, j'ai fais appel au Widget DATA EXPORT, qui se présente sous la forme d'un bouton qui va exporter directement le tableau INFOTABLE avec lequel tu le mets en relation (ici je le lie au service GetLicenseByFilter)
-> Source : [support_ptc](https://support.ptc.com/help/thingworx/platform/r9.6/en/index.html#page/ThingWorx/Help/Mashup_Builder/Widgets/DataExportWidget.html)

- Verrou : Show/hide button
	Je ne sais pas comment faire pour faire un bouton qui cache un container

Sur mon mashup je dois mettre en place un bouton qui cache un container, j'ai le boutonn mais comment je fais pour la fonctionnalité ? je rappelle que je travaille sur ThingWorx version 9.7 

- Verrou : Reload de la page
	Quand je reload la page il y a un mauvais focus qui se produit, la page se focus sur le Data Export
-> Solution : c'est un bug UI de TWX, alors il faut mettre le Widget Data Export en invisible dans les properties, et créer un nouveau bouton pour lier l'action



Bon maintenant on va s'attaquer au mashup suivant, le mashup sensé servir à importer une


### Mardi 25 Novembre 2025

- Verrou : Mashup
	je travaille le filtre des statuts des alertes, il n'affiche que [object Object]
-> Solution : 

Parfait, du coup mon service me renvoi 3 enregistrements, je rappelle l'objectif c'est d'afficher chaque enregistrement dans un label différent, je pense que dans mon service je peux faire le traitement des diverses informations pour créer un seul string par enregistrement du genre :
1. "la licence "+licenseID+" expire dans "+joursRestants;
2. "la licence "+licenseID+" expire dans "+joursRestants;
3. "la licence "+licenseID+" expire dans "+joursRestants;

du coup je renverrai une infotable avec deux colonnes :
licenseID + message

et ce sera le message que je liera à son label en question
message1 -> label1
message2 -> label2
message3 -> label3


- // ETAT DE LA MATIERE : je n'ai pas réussi à afficher les valeurs dans le camembert, du coup je suis passé à laffichage des 3 prochaines licences qui expirent, mais je rencontre des difficultés avec le code de GetNextLicense


### Lundi 24 Novembre 2025

- [x] GetLicenseByClient : résolu

- Point RH :
	- Tuteur officiellement : -
	- Avril pour le deuxième point 
	- prime d'activité, au bout de 3 mois, à un salaire de 1100, au moins 100€ 
	- Le versement : admin.rh 6 décembre
	- Fin de la période d'essaie le 16 décembre
	- du 31 juillet au 31 aout : 3 semaines de congé, 2 semaines
	- La semaine de révision, 5 jours

- // ETAT DES LIEUX : je travaille le filtre des statuts des alertes, il n'affiche que [object Object]

## SEMAINE 47 - DU 17 AU 21/11/2025

### Vendredi 21 Novembre 2025

- Stand-up :
	- Qu'est-ce que j'ai produis : 
		- scheduler périodique
		- démarrage des mashups
	- Où est-ce que j'ai bloqué :
		- l'abonnement au scheduler
	- Qu'est-ce que je dois faire :
		- continuer d'avancer sur les mashups
			- filtres

- Rdv TECH
	Rédiger un mail à Christopher pour lui dire :
	- batterie 30min
	- clavier filaire

- ETAT DES LIEUX :
	GetLicenseByClient, problème de filtrage

### Jeudi 20 Novembre 2025

- Stand-up :
	- Qu'est-ce que j'ai produis : 
		- finalisation des services pour le moment
		- démarrage du scheduler
	- Où est-ce que j'ai bloqué :
		- scheduler
	- Qu'est-ce que je dois faire :
		- finir le scheduler
		- démarrage des mashups


### Mercredi 19 Novembre 2025

- Stand-up :
	- Qu'est-ce que j'ai produis
	- Où est-ce que j'ai bloqué
	- Qu'est-ce que je dois faire


Je suis actuellement entrain de remplir les services de LMA_UserManager
- [ ] AddUser
- [ ] DeletUser
- [ ] GetUsers
- [ ] SeedUsers

- Verrou : User vs Client
	Clarté du projet, remise en question, différentes tables ou pas, finalement non, une seule table suffit
-> Solution : 1 table 

- Verrou : Scheduler
	Mettre en place un service CheckAllLicenses, appel de CheckStatus
	```js
	var statusResult = Things["LMA_LicenseManager"].CheckStatus({
	    licenseID: licenseID
	});	
	```
	parfait maintenant que ce appel fonctionne :
	// Appel simple du service CheckStatus sur une licence
	var licenseID = "c41dfc30-e9854ff1-a83a-abce5607d0db";
	// Appelle le service et stocke le résultat
	var statusResult = Things["LMA_LicenseManager"].CheckStatus({
	licenseID: licenseID
	});
	result = statusResult ;
	rédige moi le contenu de CheckAllLicenses, et dit moi quels services tu appelles et surtout qu'est-ce que tu attends comme type INPUT et aussi quel type d'OUTPUT pour chaque fonction

### Mardi 18 Novembre 2025 - [Projet LMA]

- Stand-up :
	- Zakaria : services
		- datatable
		- datatable de lien
	- Natanael : scheduler + mashups
	- Carte swile à voir avec Florian QUEIROS
	- PTC Community

- Verrou : ThingWorx
	
-> Solution : 

- // ETAT DE LA MATIERE : 
	je suis actuellement entrain de remplir les services de LMA_UserManager
	- [ ] AddUser
	- [ ] DeletUser
	- [ ] GetUsers
	- [ ] SeedUsers	
	-  A suivre

### Lundi 17 Novembre 2025 - [Projet LMA]

- Verrou : My brain
	J'ai du mal à reprendre le projet, je n'ai pas rédigé un bon suivi
-> Solution : surtout avant la semaine école, rédiger le protocole sur lequel je travaille

Bon rapide review de ce qui fonctionne :
Dans **LMA_LicenseManager > services** :
- [x] addTestLicense
- [x] ResetLicenseTable

Pour vérifier aller sur **LMA_LicenseDataTable > services > GetDataTableEntries**


Objectif tester **LMA_LicenseTemplate > services** :
- [x] CheckStatus
- [x] GetDaysRemaining
- [x] GetExpiringLicenses
- [x] GetLicenseInfo
- [x] IsExpired

Review sur les streams, l'objectif est de pouvoir avoir un suivi cohérent et uniforme des alertes, une fois les fonctions sur les streams opérationnelles, je commencerais à travailler sur les mashups

Pour travailler sur les streams, je me rends sur **Thing Shape > LMA_AlertableShape > Services** :
- [ ] addValues
- [ ] Marre (service test)
- [ ] SendAlertEmail
- [x] TriggerAlert

- Stand-up :
	- Natanael : 
		- DAY : review et checkup des services pour la datable licences et pour le streams Alerts
		- DAY+1 : scheduler ou timer, une fois par jour
		- DAY+2 : mashups
	- Zakaria : start dev, services, modèles de données
	- pas de Alexia et Christopher cette semaine, ils font passer les entretiens, cette semaine on sera seul côté data à l'agence
	- toujours pas de carte SWILE
	- demain dentiste à 17h30


## SEMAINE 45 - DU 03 AU 07/11/2025

### Vendredi 07 Novembre 2025 - [Projet LMA]

Rapport Journalier :

**Travail effectué aujourd’hui :**
- J’ai travaillé sur la gestion des streams dans ThingWorx.
- J’ai réussi à résoudre le problème empêchant l’ajout et la récupération des entrées dans le stream, ce qui permet désormais d’enregistrer et de lire correctement les alertes.
- J’ai mis en place des fonctions de test (`addValues`, `resetValues`) pour valider le fonctionnement des streams et préparer les services `TriggerAlert` et `SendAlertEmail`.
**Blocages rencontrés :**
- Aucun blocage technique majeur.
- La phase de tests et de validation a été longue, notamment pour s’assurer que les entrées étaient bien enregistrées et récupérables depuis le stream.
**Programme pour la semaine suivante :**
- Mettre en place les services `TriggerAlert` et `SendAlertEmail`.
- Intégrer la logique d’alerte automatique en fonction de la date d’expiration et du seuil défini pour chaque licence.
- Continuer à tester et valider l’ensemble du mécanisme d’alerte pour garantir son fonctionnement complet.

### Jeudi 06 Novembre 2025 - [Projet LMA]

Rapport Journalier :

Aujourd’hui, j’ai travaillé sur les **streams dans ThingWorx**, en particulier sur la création et l’écriture dans le `LMA_AlertStream`.

**Ce que j’ai produit :**
- Tentatives de mise en place du stream et d’ajout d’entrées via différents services et scripts.
**Blocages rencontrés :**
- Je n’ai pas encore réussi à faire fonctionner correctement le stream : les entrées n’apparaissent pas malgré mes tests, et je continue à recevoir des erreurs lors de l’exécution des services.
**Programme pour demain :**
- Résoudre le problème de fonctionnement du stream (snippets)
- Une fois le stream opérationnel, passer à l’étape suivante du projet, à savoir la gestion des alertes et vérification des licences.


- Verrou : LMA Donnée dans les Streams
	Je cherche à faire fonctionner les streams
	
	persistance des données, quand je fais un enregistrement avec comme statut Expirée, je n'arrive plus à le supprimer après
-> Solution : Dans LMA_LicenseDataShape j'ai mis Statut avec un valeure par défaut, je n'ai pas compris le problème, mais en retirant la valeur par défaut, je pouvais enfin supprimer la donnée


### Mercredi 05 novembre 2025 - [Projet LMA]


Dans LMA_LicenseTemplate
Les Alertes :

- Stand-up
	Mettre les documents sur le sharepoint, stocker toute la doc pour qu'ils puissent être consultés

- Réunion pédagogique
	4 sous équipes
	- Data-Tech
		- Indus
			- Back
			- Front
		- Opérationnel
			- Back
			- Front
	Teams : 19+Christ
	réalité gère une dizaine de personnes
	brochure
	il m'a choisi aussi pour mon programme
	idée : communiquer sur mes exams
	lundiscute
	comment on me voit dans 6 mois ?
		opérationnel, être quelqu'un sur qui on peut compter
		qu'il soit satisfait de ce qu'il fait
	pour l'entreprise l'objectif de l'alternance st de voir les soft-skills 
	un deuxième point peut être fait en mai-juin, en personne à l'agence

### Mardi 04 novembre 2025 - [Projet LMA]

- Verrou : LMA Donnée
	Persistance des données, quand je fais un enregistrement avec comme statut Expirée, je n'arrive plus à le supprimer après
-> Solution : Dans LMA_LicenseDataShape j'ai mis Statut avec un valeure par défaut, je n'ai pas compris le problème, mais en retirant la valeur par défaut, je pouvais enfin supprimer la donnée


- Stand-up
	Zakaria : montée en compétence
		les autorisations sur ThingWorx
		Getteur et setteur
		la température, 
		la base de données c'est Postgre
		la base de données tourne dans un conteneur différent
		Lister tous les tutos
	Natanael : après la conception, environnement
	- composants
	- fonctionnalités
	- mashups
	- Base de données
	Point à faire l'après-midi pour le rdv pédagogique
	Télétravail jeudi-vendredi 06-07
	En fin de journée compte rendu
	- produit
	- blocages
	- programme

// ETAT DE LA MATIERE
Bon théorie : je viens de créer un nouvel enregistrement, en ayant le statut : Expirée, et maintenant ce troisième enregistrement ne se supprime plus non-plus, ce que je sais de cet attribut : - property de type STRING instanciée dans LMA_LicenseTemplate (configuration de la property : coché : index+Persist+Log) - il y a 2 alertes qui sont lié à Statut, mais j'ai décoché ENABLED - dans LMA_LicenseTemplate, j'ai le service IsExpired qui est sensé vérifier si le statut correspond aux directives du projet

### Lundi 03 novembre 2025 - [Projet LMA]

- Verrou : LMA/mashups/mainmenu
	J'ai créé 3 mashups, 1 mashup Master, 1 main menu, mais à chaque fois les boutons du menu sont alignés de gauche à droite alors que je veux les avoir de haut en bas
-> Solution : dans Properties : View : Vertical

- Stand-up :
	Lire le règlement intérieur de 4CAD Group, voir tout ce qui est attendu de la part d'un salarié, pour les horaires

// ETAT DE LA MATIERE
Démoralisé, j'avance plus lentement que prévu, j'ai voulu commencer par les mashups, pas une bonne idée, je me reconcentre sur la méthodologie : finir les properties et services

## SEMAINE 44 - DU 27 AU 31/10/25

### Vendredi 31 octobre 2025 - [Projet LMA]

- Stand-up
- RDV Tech

### Jeudi 30 octobre 2025 - [Projet LMA]

- Schémas validés
	- Diagramme de contexte
	- Diagramme de séquence
	- Modèle de données
	- Diagramme de l'arborescence
	- Wireframes UI monochrome

- Stand-up
	Présentation de mon avancement

### Mercredi 29 octobre 2025 - [Projet_LMA]

- Stand-up
	Présentation de mon avancement

// ETAT DE SITUATION

### Mardi 28 octobre 2025 - [Projet_LMA]


- Stand-up
	saisi mes temps sur beotic : montée en compétence
	dans le cas de mon alternance absence absence
	mini-projet : 
		License Management
		local
		parc de license : l'id et la date de validité
			avoir des alertes de manière pro-active
			si il y a moyen de re
			interface utilisateur : 3 infos
			dashboard complet 
			fonctionnel, il faut pouvoir importante
			vérification que le format est cohérent
			pouvoir les vérifier via des petits écrans
			mise en place du MVC modèle vue Controller (3 controleurs, un tableau de bord, consulter le détaille de la licence, 1 écran pour import (ajout manuel, fichier CSV))
			projet en version alpha
			
			un reporting quotidienne
			un envoi tous les jours
			par mail : 
			
			livrable modélisation
			dossier
			les écran correspondant aux mashup
			algorithmie
			les entités thingworx
			documentation utilisateur et technique
			
			vendredi - jeudi

// ETAT DE SITUATION
Je suis sur le nouveau projet
Production :
- Liste des livrables
- Notes de cadrages
- Benchmark
- Diagramme de Contexte
- Visualisation
Pour demain : continuer LMA_laboratoire

### Lundi 27 octobre 2025 - [ThingWorx]

- Verrou : ThingWorx - training project
	essayer de lier une data de property à un label pour l'afficher sur le view
-> au moment où on cré la function (ici GetImplementingThingWithData), cocher Execute on Load

- Stand-up
	Widget seulement si tu est prêt
	sur le site PTC tu peux trouver des tutos et des petits exercices de mise en pratiques
	des questions sur les mashups
	support PTC -> apprendre -> university / help center / guide produit / fundamental
		regarder security
		regarder composer
		essayer de télécharger une widget, voir comment la compiler, voir comment elle fonctionne
	azure devops
		repos
		widget_FcadComponents
	Pour build une widget
		-> tu télécharge -> tu l'ouvre -> terminal -> package json : 
			npm install
			npm run buildDev (pour travailler dessus)
			npm run build (tune peux pas débug)
		FCADCAMERA-min-1.0.3
	nom du widget : FCADCAMERA
	
	Vérification sur foederis


! - New item : à la fin de la journée : 
	// ETAT DE SITUATION

//ETAT DE SITUATION :
- Je viens de réussir à afficher mapName sur le mashup, demain il faut réussir à afficher playerLocalisation, objectif : boutons augmentent ou dimininuent la playerLocalisation
- reproduire sur les 3 mashups
- importer un widget pour l'accueil




# TWX Install  |  DU 13/10 AU 27/10/2025

## SEMAINE 42 - DU 13 AU 17/10/25

### Vendredi 17 octobre 2025 - [ThingWorx]

- Réunions :
	- RDV Tech
		Parcourir des sujets indus et ops
		
		17/10/2025
		Bruno Provenier
		Sujet Indus : Comment on installe une licence ThingWorx
		...
		
		5 Produit
		
		mettre en place une solution qui permet de suivre un parc de licence
		MCO
		où est-ce qu'on en est dans notre parc de licences
	- Dev Tech : Suivi d'équipe
		4Boxes
	- Stand-up
		Build une application qui existe déjà
		Git Extension
		ça permet de
		Dans azure Devops
		par exemple la widget caméra, que je veux cloner
		
		Widget en code
		npm install pour update
		construction de la widget
		npm run buildDev
		widgetEdchart
		importer une widget et build
		commencer avec une widget existante
		quelle option tu peux ajouter
		
		Ici on peut paramétrer la version, 
		si jamais on importe une widget qui existe déjà
		le package version
		quand on build on ne doit pas changer 
		il faut supprimer la widget existante avant d'importer à cause des versions
		Si jamais on fait juste build, il va nous créer la version mimifié
		ces deux versions peuvent être importer automatiquement
		
		On n'importe rien sur le Wiki Widget
		on verra lundi pour la suite et un projet


tu prouver tu que sais pas mais pov ton le peux...
### Jeudi 16 octobre 2025 - [ThingWorx]

- Alors alors alors, dans l'interface de Thingworx j'ai vérifier le code que tu m'a donné, et ça m'a encore donné undefined, et c'est en regardant la fenetre inputs dans les détails que j'ai vu qu'il y avait une texte boxe avec l'intitulé playerName, et peu importe le texte que j'y écrivais, c'était défini comme nom de player

- Réunion : Stand-Up
	hexanet comme serveur pour 4CAD Group
	Wiki Widget, source de widgets pour apprendre : [wikiwidget_website](https://systemdesign02.4cadiot.com/Thingworx/Runtime/ "https://systemdesign02.4cadiot.com/thingworx/runtime/")
	- Paramètres du mashup : ctrl + ALT + F9
	- Pour acceder aux entrailles du projet : .../ThingWorx/Composer
	"Actuellement on a accès à toutes les widgets PTC, mais on verra demain pour importer NOS widgets en local sur vos ordinateurs"
	On n'a même plus de besoin d'utiliser PTC

### Mercredi 15 octobre 2025 - [ThingWorx]

- Verrou : ThingWorx
	MODULE 47 : TABLEAU DE BORD (DASHBARDS)
	Je n'arrive pas à configurer les gadgets
	Je n'arrive pas à spécifier quelle application composite de bibliothèque de gadgets le widget de tableau de bord utilise.
-> Solution

- Verrou : ThingWorx
	MODULE 45 : CONFIGURER LA SECURITE
	On me demande d'aller voir les permissions, je modifie les paramètres, j'enregistre et quand je refresh, mon enregistrement disparait
-> Solution



- MODULE 47 : Tableaux de Bord (Dashboards)
	output id : 3a628c9d-bb27-405e-aaf3-d011b98bbb45

- MODULE 42 : Clés d'Application
	Key ID : 44f15b40-4ea2-438f-bc04-9290e7fa9c98

- Réunion : Stand Up
	GSO
	Data Projet, chéfferie de projet
	
	La partie mashup
	Thingshape
	Faire un peu de JavaScript, récupérer les infos
	Exercices sur les services


### Mardi 14 octobre 2025 - [ThingWorx]



- Stand-up

- Tu fais quoi au travail ?
	![[Pasted image 20251014155333.png|300]]


- MODULE 38 :SURVEILLANCE (MONITORING)
	_diapo 172_


### Lundi 13 octobre 2025 - [ThingWorx]

- Verrou : ThingWorx
	MODULE 19 : LIAISONS DE PROPRIETE ET VALEURS DE PROPRIETE
	![[Pasted image 20251013114903.png|300]]
-> Solution :

- Verrou : ThingWorx
	MODULE 20 : ALERTES
	![[Pasted image 20251013120126.png|300]]
	Comment créer une alerte sur Thingworx ? Je suis allé sur mon Thing Truck1 > Properties and Alerts > Alerts, j'ai créé une nouvelle alerte nommée speedAlert l'objectif est qu'elle s'active si la vitesse dépasse la valeur de 60 (configuration : value is >= 60), du coup je suis allé sur Monitoring > Alert Summary, mais le tableau est vierge, mon hypothèse est que l'alerte n'est pas affichée parce qu'à aucun moment je n'ai indiqué que speed dépassait 60, donc l'alerte est endormie
**-> Solution : faire que speed = 70**

- Verrou : ThingWorx
	MODULE 21 : MODELES D'OBJETS PREDEFINIS
	Je lis que je peux configurer des entités, je ne comprends pas à quoi ça fait référence
-> Solution : ça va permetre de configuerer un timer

- Atteint : MODULE 33 (diapo 155)

- Code à retravailler : 
	![[Pasted image 20251013101339.png|100]]





# Onboarding  |  DU 22/09 AU 10/10/2025

## SEMAINE 41 - DU 06 AU 10/10/25

### Vendredi 10 octobre 2025 - [Thingworx]

- Verrou : ThingWorx
	MODULE 12 : APPLICATIONS COMPOSITES (MASHUPS)
	je ne comprends pas où est-ce qu'il faut appuyer pur obtenir le menu afficher
	![[Pasted image 20251010162347.png]]
**-> Solution : cliquer sur GetImp...**

- Verrou : ThingWorx
	MODULE 13 : COLLABORER AVEC DES BLOGS ET DES WIKIS
	C'est quoi la différence entre une application composite et une application MASHUP
-> Solution

- Dans l'ensemble :
	1. Réunion Stant-up
		- A évoquer : 
		- Mal de gorge
		- Mutuelle
		- Lucca
		- les permissions sur TWX : c'est à la fin
		- les extensions
		- 
		
		Review questions sur TWX
		
		C'est du output, si c'est du GET 
		si c'est du POST ça te retournera un tableau
		
		
		
		- Construisez les questions
		- Un One Note
		- Documenter au maximum
		- Soyez efficaces
		
		
		Things > testRestApi
	1. Réunion Suivi d'équipe
	2. Réunion CSE
	3. Réunion Rdv Technique

### Jeudi 09 octobre 2025 - [ThingWorx]
Projet ThingWorx

-  [[axis-thingworx_ex1]]

- Stand-up
	Mail Azur DevOps
	Check-up Lucca

### Mercredi 08 octobre 2025 - [ThingWorx] 
Démarrage de ThingWorx

- AZURE DEVOPS : MAJ du **Parcours dintégration développeur**
	Modifications :

	...
	Configurer VS Code
	1. Créer un token API dans Devops  
	Dans le menu juste au dessus de SSH public keys, cliquez sur Personnal access tokens  
	Créer un nouveau token avec un niveau _full access_
	**Le token est une clé unique, visible une seule fois : sauvegarde-le, sinon il sera perdu.**

	...	
	Démarrer un thingworx localement
	...
	Lire et renseigner les éléments demandés, nom de projet : app_twx, version TWX 9.1, lors de la sélection des docker-compose n'oublier pas de cocher la case.

	...	
	Si cette commande ne fonctionne pas, alors créez un sous dossier de '01-Base install' nommé "TWX".  
	Dans ce répertoire, copier le yml 'docker-compose-postgres.yml' (situé dans le dossier "01-Base install") et renommé le en "docker-compose.yml"  
	Aller dans le répertoire TWX et réaliser la commande suivante :

	...
	2. Dans votre répertoire d'installation de Thingworx (01-Base Install ou 01 - Base Install/TWX7), exécuter docker-compose:  
    `$docker-compose up -d`
	Puis démarrez ThingWorx grâce à l'URL locale http://localhost:8080/Thingworx/Composer/index.html#/modeler
	Retrouvez les identifiants et pwd dans /app_twx/.env

	...
	Rafraîchissez la page jusqu'à ce que la ligne correspondant à votre licence apparaisse, vous pouvez ensuite télécharger le fichier.
	Si jamais vous n'arrivez pas à vous connecter à PTC, demander à un collègue qu'il vous génère une licence PTC et vous la partage.
	
	Placez le fichier .BIN à l'emplacement suivant :


- Suite à $ docker-compose up -d : Container Error

- Démarrage de ThingWorx terminé, maintenant suivre Projet_ThingWorx_Gestion_Parc_Machines_Industrielles

### Lundi 06 octobre 2025 - [ThingWorx] 
Démarrage de ThingWorx

- J'essaie de reprendre le démarrage de Thingworx :
	Connexion à Harbor
	Démarrage VS Code + connexion au serveur Harbor
		docker login iot.4cad.fr
		> on me renvoie une erreur 500
		> Docker Desktop ne s'ouvre pas
**-> Solution : redémarrer l'ordinateur**

- Docker container is unhealthy
**-> Solution : $ docker-compose down -v**
	**$ docker-compose up -d**

- Démarrage de ThingWorx
	Je n'arrive pas à récupérer et installer la license Thingworx, l'instanceId est introuvable dans le fichier ApplicationLog.log et le composer reste innaccessible, le contenainer twx91-platform-1 a le status "Up 4 secondes (health: starting) depuis bientôt 2h
-> On reprend depuis le début
<- ça n'a pas fonctionné, je me retrouve avec la même erreur

#### beug à résoudre
![[Pasted image 20251006162745.png]]

Token Takken : sur ordinateur

#### Stand-up : 06/10/25 : 10h30
- démarrage de ThingWorx
- BeOtic : on en reparlera en fin de semaine
	- tâches à créer (nouveau projet alternant ou alors il nous intègre au projet CPO)
- Lucca



## SEMAINE 40 - DU 29 AU 01/10/25
### Mercredi 01 octobre 2025 - [Azure DevOps] 
trouver l'appKey pour azure

* A retenir : 
	le token est une clé d'accès, quand on te parle de token il faut faire attention, il n'est visible qu'une fois, si toi tu ne le sauvegarde pas tu le perds

* Problème pour ouvrir Docker
	hier je pouvais parfaitement ouvrir dDocker Desktop et là ça ne fonctionne plus, je suis entrain de revoir l'installation que j'ai fait hier pour savoir que j'ai raté

- Docker Engine : texte d'origine :
	{
	"builder": {
	"gc": {
	"defaultKeepStorage": "20GB",
	 "enabled": true
	}
	},
	"experimental": false,
	}

- VS Code -> Docker -> Harbor
	Je n'arrivais pas à télécharger une image sur Harbor
**-> Solution : Aide, merci Rafik et Olivier, Il me manquait des accès**






### Mardi 30 septembre 2025 - [Azure DevOps]
start Parcours d'Intégration du Développeur 

- Bon on va revoir la situation :
	j'ai besoin d'une réponse plus courte et synthétique pour me présenter juste les options, pas d'explication pour l'instant, du coup j'ai bien ouvert le fichier project-helper-1.0.13.vsix qui est bel et bien un fichier, dans le même dossier il y a différents fichiers .json, en exécutant le fichier .vsix il m'est apparu une extension sur VSCode, je l'ai installé (appuyé sur Uninstall) suite à quoi j'ai eu la pop-up avec le message d'erreur suivant :
	
	Cannot read the extension from /c:/Users/nchereaudemedina/.vscode/extensions/fcad-iot.project-helper-1.0.13
	
	actuellement je ne peux pas désinstallé l'extension Fcad IoT - Project Helper
	
	nouvelle pop-up :
	
	Aucune appkey pour azure n'est configuré. Vous devez la renseigner dans vos préférences.
