Analyse complètement le projet 4RAG actuellement ouvert dans VS Code.

Je suis nouveau sur ce projet et je dois comprendre précisément comment sont gérés les documents PDF dans le pipeline RAG.

Ta mission est d'explorer l'ensemble du code et de me produire une synthèse structurée en répondant aux questions suivantes :

60 000 000
400 000
600
4

Syndrôme de la Loupe, plus grands que ce qui n'est vraiment

# 1. Architecture générale

Explique-moi le fonctionnement du projet de bout en bout :

- Chargement des documents PDF

- Extraction du texte

- Découpage (chunking)

- Génération des embeddings

- Stockage dans Qdrant

- Recherche vectorielle

- Construction du contexte

- Génération de la réponse par le LLM

Produis également un schéma simple du flux de données.

# 2. Ajout de nouveaux PDF

Je souhaite enrichir la base documentaire.

Identifie exactement :

- Dans quel dossier les PDF doivent être déposés

- Quels sont les fichiers ou scripts qui les détectent

- Comment le système sait qu'un nouveau PDF est présent

- S'il existe une convention de nommage à respecter

Pour chaque élément, indique le chemin complet du fichier concerné.

# 3. Processus d'ingestion

Explique-moi pas à pas ce que je dois faire pour ajouter un nouveau PDF.

Je veux connaître :

- Les commandes à exécuter

- Les scripts à lancer

- Les éventuelles variables d'environnement nécessaires

- Les prérequis à vérifier

Décris la procédure complète dans l'ordre exact.

# 4. Qdrant

Analyse la partie Qdrant du projet.

Indique :

- Où la connexion à Qdrant est configurée

- Le nom de la collection utilisée

- Où sont créés les embeddings

- Où les vecteurs sont envoyés dans Qdrant

Précise les fichiers et fonctions concernés.

# 5. Réindexation

Si j'ajoute un PDF, explique :

- Si une réindexation est nécessaire

- Comment la lancer

- Quels scripts ou commandes utiliser

- Comment vérifier que le document a bien été intégré

Explique également comment vérifier sa présence dans l'interface Qdrant.

# 6. Embeddings

Analyse la gestion des embeddings.

Je veux savoir :

- Quelle fonction crée le modèle d'embedding

- Où se trouve get_embedding_model()

- Quel modèle est actuellement utilisé

- Si le modèle est multilingue ou non

- Quels fichiers devraient être modifiés pour remplacer le modèle actuel par BAAI/bge-m3

# 7. Guide pratique

À la fin, rédige un guide opérationnel intitulé :

"Ajouter un nouveau document PDF dans 4RAG"

avec :

- Étape 1

- Étape 2

- Étape 3

- etc.

Je veux un guide qu'un développeur découvrant le projet puisse suivre sans lire le code.

# 8. Références

Pour chaque réponse :

- indique les chemins complets des fichiers concernés ;

- cite les classes et fonctions impliquées ;

- montre les extraits de code importants ;

- précise ton niveau de confiance lorsque tu déduis un comportement.

Ne modifie aucun fichier.

Ne propose aucun correctif.

Commence uniquement par analyser le projet et produire la documentation demandée.



---


Pour débloquer l'analyse (je n'ai rien modifié) :

1. Reconstruire l'image de l'API à partir du code actuel : docker build . -t iot.4cad.fr/4rag/4rag-api:latest -f approches/4rag-ingester/Dockerfile, puis docker compose up -d api. Ou docker compose up --build.
2. Vérifier ensuite que http://localhost:8000/openapi.json contient /4RAG/documents.
3. Relancer Rafraîchir, puis Analyser.