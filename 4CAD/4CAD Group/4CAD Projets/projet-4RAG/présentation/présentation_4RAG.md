**Diapo 1 – Page de garde (≈ 30 s)**  
**Bonjour à toutes** et à tous, et merci d'être présents. Je vais vous présenter 4RAG, une solution d'intelligence artificielle qui permet de poser des questions en langage naturel sur notre documentation technique au format PDF, et d'obtenir des réponses précises, accompagnées de leurs sources. Pendant les prochaines minutes : pourquoi ce projet existe, comment il fonctionne, une démonstration, puis un regard honnête sur ses forces et ses limites.

**Diapo 2 – Pourquoi ce projet existe ? (≈ 1 min 15)**  
Commençons par le **besoin**. Dans nos métiers, l'information dont on a besoin se trouve très souvent dans des **PDF volumineux** : notices, spécifications, documentation technique. Retrouver une information précise dans ces documents est long. Exemple concret : un collaborateur cherche une spécification dans une notice technique de plusieurs centaines de pages. Il doit parcourir la table des matières, chercher des mots clés, parfois changer de document. C'est une recherche manuelle, longue, avec des informations dispersées. Le principe clé de 4RAG : on interroge les documents en langage naturel, comme on poserait une question à un collègue, et on obtient une réponse contextualisée.

**Diapo 3 – À quel besoin répond-il ? (≈ 1 min 15)**  
Quatre problématiques sont identifiées : des PDF volumineux, une recherche manuelle longue et fastidieuse, des informations dispersées sur plusieurs documents, et la difficulté de retrouver rapidement une réponse précise. À droite, la comparaison. Sans 4RAG : identifier les bons documents, les parcourir, puis chercher l'information. Avec 4RAG : on pose directement la question et on obtient une réponse sourcée. On passe de trois étapes manuelles à deux étapes simples.

**Diapo 4 – Comment fonctionne-t-il ? (≈ 1 min 15)**  
Le fonctionnement tient en quatre étapes. 
- Un : l'utilisateur pose sa question en langage naturel. 
- Deux : le système recherche les passages pertinents par recherche vectorielle et retient les dix meilleurs. 
- Trois : un modèle d'IA exploite ces passages. 
- Quatre : une réponse est générée, avec ses sources. 
Point important : contrairement à un chatbot classique, 4RAG s'appuie sur une documentation spécifique pour construire ses réponses. Il ne répond pas de mémoire, il répond à partir de nos documents. Pour les curieux : embeddings BGE-M3 et modèle de langage compatible OpenAI, sans s'y attarder.

**Diapo 5 – Ce qu'il permet de faire concrètement (≈ 1 min 30)**  
Premier volet, la préparation des documents : dépôt des PDF dans un dossier par dataset ; extraction et analyse de la structure avec Docling ; découpage avec HybridChunker en passages de 512 tokens, en supprimant la table des matières ; génération des embeddings avec BGE-M3, normalisés ; indexation dans la base vectorielle Qdrant. Second volet, le traitement d'une question : encodage de la question ; recherche des dix passages les plus pertinents ; transmission au modèle d'IA ; génération d'une réponse avec citation des sources. En résumé : on prépare la documentation une fois, puis on l'interroge autant de fois que nécessaire.

**Diapo 6 – Démonstration (≈ 2 min)**  
Passons à la démonstration sur l'interface Streamlit. (Basculer sur l'application.) Je pose une question en langage naturel. Le système affiche les passages pertinents retrouvés, puis génère la réponse à partir de ces passages. J'ouvre enfin l'expander « Sources » : pages, sections, fichier source. Chaque réponse peut ainsi être vérifiée dans le document d'origine.  
_Conseil : prépare une vraie question sur un dataset déjà indexé, et garde une capture d'écran en secours._

**Diapo 7 – Analyse SWOT (≈ 1 min 30)**  
Pour conclure, un regard honnête sous forme d'analyse SWOT.

- **Forces :** gain de temps, accès en langage naturel, centralisation dans une interface unique, réponses toujours sourcées.
- **Faiblesses :** pas d'ingestion incrémentale, donc réindexation complète du dataset ; pas de reranking ; gestion multilingue non validée.
- **Opportunités :** ingestion incrémentale, reranker multilingue, intégration MCP pour assistants externes, déploiement à plus grande échelle.
- **Menaces**, à présenter avec prudence car à valider : la qualité des réponses dépend de celle des PDF source ; le passage à l'échelle reste à éprouver ; dépendance à un modèle de langage compatible OpenAI.

Pour conclure, 4RAG est aujourd'hui une base solide pour retrouver et exploiter l'information de notre documentation, avec une feuille de route claire pour la rendre plus robuste. Merci de votre attention, je suis à votre disposition pour vos questions.

Tout est écrit à la première personne du singulier. Si tu préfères « nous », je le change partout, dans le texte et dans les notes.




---


Docling
HybridChunker
BGE-M3
Qdrant


