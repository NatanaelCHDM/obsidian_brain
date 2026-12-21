## **1. Les outils nécessaires**

**1.** **FastMCP**
Recommandé pour le développement
Permet de transformer tes fonctions Python en outils MCP avec peu de code.
Exemple : transformer `search_documents()` en outil utilisable par Copilot.

**2.** **Python MCP SDK**
Le SDK officiel du protocole MCP. Il permet de développer les serveurs et clients MCP en Python.
Alternative à FastMCP si tu souhaites travailler directement avec le SDK officiel.

**3.** **Docker**
Pour isoler ton serveur MCP dans un conteneur et faciliter son lancement et son déploiement.
Tu pourras l'intégrer à ton Docker Compose existant.

**4.** **MCP Inspector**
Pour tester ton serveur MCP avant de le connecter à Copilot.
Tu peux visualiser les outils exposés, leurs paramètres et leurs réponses.

**5.** **Microsoft Azure**
Pour héberger ton serveur MCP et lui fournir une URL HTTPS accessible depuis Copilot Studio.
Azure Container Apps est une possibilité adaptée à un serveur Python conteneurisé.

# Veille technologique : mise en place d'un serveur MCP dans un projet RAG d'entreprise

Veille technologiqueOrientation PythonÉtat au 20 novembre 2026

## 1. Contexte et objectifs

L'objectif de cette veille est d'étudier la mise en place d'un serveur MCP (Model Context Protocol) au sein d'un projet de RAG (Retrieval-Augmented Generation) déjà démarré dans une entreprise et majoritairement développé en Python.

Le projet étant déjà en cours, l'enjeu n'est pas de reconstruire l'architecture existante, mais d'identifier comment intégrer MCP progressivement, sans remettre en cause les composants fonctionnels.

La veille porte sur cinq axes :

1. Comprendre MCP et son intérêt dans une architecture RAG.
    
2. Identifier les technologies et bibliothèques Python adaptées.
    
3. Étudier les architectures d'intégration possibles.
    
4. Identifier les enjeux de sécurité, de gouvernance et de déploiement en entreprise.
    
5. Proposer une démarche de mise en œuvre progressive.
    

Problématique centrale : comment exposer les capacités d'un RAG Python existant à des agents et à des applications compatibles MCP, tout en conservant la maîtrise des données, des accès et de la sécurité du système d'information ?

## 2. Comprendre le Model Context Protocol (MCP)

### 2.1. Qu'est-ce que MCP ?

Le Model Context Protocol, développé initialement par Anthropic et désormais porté par une communauté ouverte, est un protocole standardisé permettant de connecter des applications utilisant des modèles de langage (LLM) à des sources de données et à des outils externes.

Il répond à un problème fréquent : chaque application IA développe ses propres connecteurs vers les bases de données, API et services internes. MCP propose une interface commune pour éviter de multiplier les intégrations spécifiques.

On peut comparer MCP à une interface USB-C pour les applications d'intelligence artificielle.

[splunk.com](https://www.splunk.com/en_us/blog/security/securing-ai-agents-model-context-protocol.html?utm_source=chatgpt.com)

### 2.2. Les trois composants principaux

|Composant|Rôle|
|---|---|
|MCP Host|Application qui utilise le LLM et orchestre les interactions.|
|MCP Client|Composant qui communique avec le serveur MCP.|
|MCP Server|Service qui expose des fonctionnalités et des données au client.|

Le serveur MCP peut notamment proposer trois types de capacités :

- Tools (outils) : fonctions exécutables par le modèle. Exemple : effectuer une recherche sémantique dans une base documentaire.
    
- Resources (ressources) : données ou contenus consultables. Exemple : accéder à des documents, métadonnées ou référentiels.
    
- Prompts : modèles de prompts réutilisables. Exemple : un prompt standardisé pour synthétiser une documentation technique.
    

Ces fonctionnalités sont complémentaires et peuvent être exposées indépendamment.

GitHub

+1

### 2.3. Quel intérêt dans un projet RAG ?

Un projet RAG classique suit généralement cette architecture :

[psitrontech.com](https://psitrontech.com/blog/vector-store-for-generative-ai?utm_source=chatgpt.com)

L'intégration de MCP permet de rendre les fonctionnalités de ce RAG accessibles à d'autres applications compatibles avec le protocole.

Par exemple :

- Un assistant conversationnel peut interroger la base documentaire.
    
- Un agent IA peut effectuer plusieurs recherches successives.
    
- Un IDE compatible MCP peut interroger la documentation technique de l'entreprise.
    
- Une autre application interne peut réutiliser les capacités de recherche sans réimplémenter toute la logique RAG.
    

Point important : MCP ne remplace pas le RAG. Il constitue une couche d'interopérabilité située au-dessus des services existants.

## 3. État de l'écosystème MCP en novembre 2026

### 3.1. Évolution du protocole

La version de référence publiée le 28 juillet 2026 est la spécification MCP 2026-07-28.

Cette évolution est particulièrement intéressante pour les projets d'entreprise.

|Évolution|Apport|
|---|---|
|Architecture stateless|Facilite le déploiement horizontal et la répartition de charge.|
|Multi Round-Trip Requests|Permet des interactions nécessitant plusieurs échanges.|
|Routage HTTP par en-têtes|Facilite l'intégration avec les reverse proxies et les API gateways.|
|Cache des résultats|Réduit les appels répétitifs pour les listes d'outils, ressources et prompts.|
|Renforcement de l'authentification|Améliore la sécurité des communications entre clients et serveurs.|
|Extensions|Permet de faire évoluer les capacités du protocole.|

La suppression des sessions protocolaires traditionnelles dans le transport HTTP constitue notamment un changement architectural important : il devient plus simple de déployer des instances indépendantes derrière un load balancer.

Attention : il faut vérifier la compatibilité des SDK et clients avec cette version avant de l'adopter. Il ne faut pas supposer que toutes les implémentations MCP prennent immédiatement en charge toutes les nouveautés.

Model Context Protocol Blog

+2

### 3.2. Les transports disponibles

Deux transports sont particulièrement pertinents.

|Transport|Fonctionnement|Utilisation|
|---|---|---|
|STDIO|Communication par entrées/sorties standard entre processus.|Développement local, intégration dans un outil exécuté localement.|
|Streamable HTTP|Communication via HTTP, avec possibilité de streaming SSE.|Serveur distant, architecture distribuée et déploiement en entreprise.|

Recommandation Pour un serveur MCP partagé par plusieurs utilisateurs ou applications dans une entreprise, privilégier Streamable HTTP.

STDIO reste intéressant pour développer et tester rapidement le serveur en local.

GitHub

+1

## 4. Technologies et bibliothèques Python à étudier

Le projet étant déjà majoritairement développé en Python, il est pertinent de conserver ce langage pour la création du serveur MCP.

### 4.1. Le SDK officiel MCP Python

MCP Python SDK

Bibliothèque officielle · Python

[Dépôt GitHub officiel](https://github.com/modelcontextprotocol/python-sdk?utm_source=chatgpt.com) 

C'est la première bibliothèque à évaluer.

Elle permet de développer des serveurs et des clients MCP sans avoir à implémenter manuellement le protocole JSON-RPC.

Ses principales fonctionnalités :

- Création de serveurs MCP.
    
- Déclaration de Tools.
    
- Exposition de Resources.
    
- Création de Prompts.
    
- Gestion des transports.
    
- Validation des entrées et sorties.
    
- Intégration avec des applications Python existantes.
    

Une fonctionnalité particulièrement intéressante est FastMCP, qui simplifie la création des outils à l'aide de décorateurs Python.

Exemple simplifié :

python

```
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Entreprise-RAG")

@mcp.tool()
async def search_documents(query: str) -> str:
    """
    Recherche des documents dans la base RAG.
    """
    results = await rag_service.search(query)
    return format_results(results)

if __name__ == "__main__":
    mcp.run()
```

Ici, `rag_service` représente le service de recherche déjà présent dans le projet. Il n'est pas nécessaire de réécrire le moteur RAG.

L'intérêt est de transformer une fonction Python existante en outil accessible via MCP.

GitHub

### 4.2. Les autres technologies complémentaires

Voici les outils que je recommande d'étudier pour accompagner le SDK MCP.

|Technologie|Utilité dans le projet|
|---|---|
|FastAPI|Exposer les services Python et intégrer une API HTTP.|
|Pydantic|Valider et structurer les paramètres des outils MCP.|
|LangChain|Orchestration de chaînes RAG et agents si déjà utilisé.|
|LlamaIndex|Gestion de pipelines RAG et de connecteurs documentaires.|
|Qdrant|Stockage et recherche vectorielle.|
|PostgreSQL|Stockage des métadonnées et données relationnelles.|
|Redis|Cache et gestion de certaines données temporaires.|
|Docker|Conteneurisation du serveur MCP.|
|OpenTelemetry|Traces, métriques et observabilité.|

Liens utiles :

- [Documentation FastAPI](https://fastapi.tiangolo.com/?utm_source=chatgpt.com) 
    
- [Documentation Pydantic](https://docs.pydantic.dev/?utm_source=chatgpt.com) 
    
- [Documentation LangChain](https://python.langchain.com/docs/introduction/?utm_source=chatgpt.com) 
    
- [Documentation LlamaIndex](https://docs.llamaindex.ai/?utm_source=chatgpt.com) 
    
- [Documentation Qdrant](https://qdrant.tech/documentation/?utm_source=chatgpt.com) 
    
- [Documentation OpenTelemetry](https://opentelemetry.io/docs/?utm_source=chatgpt.com) 
    

Conseil : il ne faut pas introduire toutes ces technologies si elles ne sont pas déjà nécessaires. Le meilleur choix est de réutiliser les composants existants du projet.

## 5. Architecture recommandée pour le projet existant

### 5.1. Principe : ajouter une couche MCP sans reconstruire le RAG

C'est selon moi le point architectural le plus important de cette étude.

Je recommande de conserver le projet Python existant et d'ajouter un serveur MCP qui joue le rôle d'adaptateur entre les clients MCP et les services RAG.

[dev.to](https://dev.to/sten/building-an-mcp-server-with-rag-capabilities-for-developer-tools-17g8?utm_source=chatgpt.com)

L'architecture cible pourrait être organisée de cette manière :

text

```
           APPLICATIONS CLIENTS
       (Assistant IA, Agent, IDE...)
                   |
                   | MCP
                   |
          SERVEUR MCP (Python)
          ---------------------
          | Tools             |
          | Resources         |
          | Prompts           |
          ---------------------
                   |
             Couche Services
          ---------------------
          | Recherche RAG     |
          | Gestion documents |
          | Métadonnées       |
          | Authentification  |
          ---------------------
                   |
          INFRASTRUCTURE RAG
          ---------------------
          | Vector Database   |
          | Base documentaire |
          | Embeddings        |
          | LLM               |
          ---------------------
```

Le serveur MCP ne doit pas contenir toute la logique métier du RAG.

Il doit simplement :

- Recevoir les requêtes MCP.
    
- Vérifier les droits de l'utilisateur.
    
- Appeler les fonctions Python existantes.
    
- Formater les résultats.
    
- Renvoyer les réponses au client MCP.
    

### 5.2. Les outils MCP à développer pour un RAG

Je recommande de commencer avec un nombre limité d'outils.

|Nom de l'outil|Fonction|Priorité|
|---|---|---|
|`search_documents`|Recherche sémantique dans le RAG.|Haute|
|`ask_rag`|Question-réponse avec génération augmentée.|Haute|
|`get_document`|Récupération d'un document précis.|Moyenne|
|`list_collections`|Liste des collections documentaires accessibles.|Moyenne|
|`get_document_metadata`|Consultation des métadonnées.|Moyenne|
|`ingest_document`|Ajout d'un document dans le RAG.|Faible|

Pourquoi commencer par la recherche et la question-réponse ?

Parce que ce sont les fonctionnalités essentielles du RAG et qu'elles permettent de valider rapidement la communication MCP sans modifier les processus d'ingestion déjà existants.

Je déconseille d'exposer immédiatement des fonctions de suppression, modification ou ingestion documentaire. Ces opérations peuvent avoir des conséquences importantes sur le patrimoine documentaire de l'entreprise.

### 5.3. Exemple d'organisation du code Python

Pour éviter de mélanger la logique métier et le protocole MCP, je propose une organisation de ce type :

text

```
projet-rag/
│
├── app/
│   ├── rag/
│   │   ├── retrieval.py
│   │   ├── generation.py
│   │   ├── embeddings.py
│   │   └── document_manager.py
│   │
│   ├── services/
│   │   ├── search_service.py
│   │   └── document_service.py
│   │
│   ├── mcp/
│   │   ├── server.py
│   │   ├── tools.py
│   │   ├── resources.py
│   │   └── prompts.py
│   │
│   ├── security/
│   │   ├── authentication.py
│   │   └── authorization.py
│   │
│   └── config.py
│
├── tests/
│   ├── test_rag.py
│   ├── test_mcp_tools.py
│   └── test_security.py
│
├── Dockerfile
└── requirements.txt
```

Cette organisation permet de conserver une séparation claire :

- `rag/` : cœur du système RAG.
    
- `services/` : logique métier réutilisable.
    
- `mcp/` : exposition des fonctionnalités via MCP.
    
- `security/` : gestion des accès et des autorisations.
    
- `tests/` : validation des fonctionnalités.
    

Elle permet également de faire évoluer le serveur MCP indépendamment du moteur RAG.

## 6. Sécurité : un enjeu majeur en entreprise

C'est probablement le sujet qui mérite le plus d'attention dans ce projet.

Un serveur MCP qui donne accès à une base documentaire d'entreprise représente une nouvelle porte d'entrée vers les informations internes.

Il faut donc le considérer comme un service exposé, au même titre qu'une API métier.

### 6.1. Authentification et gestion des utilisateurs

Pour un déploiement distant, il est recommandé de s'appuyer sur OAuth 2.1 et sur le système d'identité déjà utilisé par l'entreprise.

Exemples de solutions :

- Microsoft Entra ID : si l'entreprise utilise Microsoft 365.
    
- Keycloak : pour une infrastructure maîtrisée en interne.
    
- Auth0 : pour une gestion externalisée des identités.
    

L'objectif est que chaque utilisateur soit authentifié avant de pouvoir accéder aux outils MCP.

La spécification MCP 2026-07-28 prévoit notamment :

- La validation des jetons d'accès.
    
- La découverte des serveurs d'autorisation.
    
- L'utilisation des mécanismes OAuth.
    
- La vérification de l'audience des jetons.
    

Il faut notamment éviter de transmettre aveuglément un token destiné à un autre service. Le serveur MCP doit vérifier que le jeton lui est bien destiné.

GitHub

+2

### 6.2. Gestion des droits d'accès aux documents

Un point particulièrement important pour un RAG d'entreprise : les droits d'accès doivent être conservés jusqu'à la recherche documentaire.

Exemple :

- Un employé du service RH peut consulter les documents RH.
    
- Un employé du service informatique peut consulter la documentation technique.
    
- Un responsable peut accéder à des documents supplémentaires selon ses habilitations.
    

Le serveur MCP ne doit jamais permettre à un utilisateur d'accéder à un document auquel il n'a pas droit simplement parce qu'un LLM a formulé une requête.

Il faut donc mettre en place :

1. Une identification de l'utilisateur.
    
2. Une récupération de ses rôles et permissions.
    
3. Un filtrage des documents avant ou pendant la recherche vectorielle.
    
4. Une vérification des autorisations avant de retourner les résultats.
    
5. Une traçabilité des consultations.
    

Point essentiel

Le filtrage des permissions doit être réalisé côté backend, et non confié au LLM.

### 6.3. Les principaux risques de sécurité

|Risque|Description|Mesure recommandée|
|---|---|---|
|Prompt injection|Un document contient des instructions malveillantes destinées au LLM.|Considérer les documents comme des données non fiables.|
|Accès non autorisé|Un utilisateur récupère des documents confidentiels.|Contrôle d'accès côté backend.|
|Tool poisoning|Un outil est décrit de manière trompeuse pour inciter le modèle à l'utiliser.|Audit des outils et de leurs descriptions.|
|Exfiltration de données|Des informations internes sont transmises à un système externe.|Contrôle des flux sortants et des données retournées.|
|Abus des outils|Un utilisateur déclenche trop de recherches ou des opérations non autorisées.|Rate limiting et quotas.|
|Vol de jetons|Des identifiants d'accès sont récupérés ou réutilisés.|Gestion sécurisée des tokens et validation de leur audience.|

La spécification officielle insiste notamment sur la validation des paramètres, les contrôles d'accès, la limitation des appels, la sanitisation des résultats et la journalisation.

GitHub

+2

### 6.4. Journalisation et supervision

Pour une utilisation professionnelle, il faut pouvoir répondre à ces questions :

- Qui a effectué une recherche ?
    
- À quelle heure ?
    
- Quel outil MCP a été utilisé ?
    
- Quels documents ont été consultés ?
    
- La recherche a-t-elle abouti ?
    
- Combien de temps a pris le traitement ?
    
- Une erreur est-elle survenue ?
    

Je recommande d'étudier OpenTelemetry pour la collecte des traces et métriques.

Attention à ne pas journaliser systématiquement le contenu intégral des questions, documents ou réponses : les logs peuvent eux-mêmes contenir des données confidentielles.

## 7. Déploiement et exploitation

### 7.1. Conteneurisation

Docker est une solution pertinente pour isoler le serveur MCP du moteur RAG.

Une première architecture de déploiement pourrait être :

[dev.to](https://dev.to/pascal_cescato_692b7a8a20/from-local-sqlite-scripts-to-a-cloud-platform-with-github-copilot-cli-5a5h?utm_source=chatgpt.com)

- Un conteneur pour le serveur MCP.
    
- Un conteneur ou service pour le backend RAG existant.
    
- Les bases de données et moteurs vectoriels existants.
    
- Un reverse proxy ou une API Gateway.
    
- Un système de supervision centralisé.
    

L'intérêt est de pouvoir déployer, mettre à jour ou redémarrer le serveur MCP sans interrompre les autres composants du projet.

### 7.2. Tests et validation

Le SDK Python officiel propose des outils de développement intéressants.

MCP Inspector

Outil permettant d'explorer les capacités d'un serveur MCP, de visualiser ses outils et de tester leur exécution.

[Dépôt GitHub](https://github.com/modelcontextprotocol/inspector?utm_source=chatgpt.com) 

Je recommande de l'utiliser pour :

- Vérifier que le serveur démarre correctement.
    
- Vérifier que les outils sont bien exposés.
    
- Tester les paramètres des fonctions.
    
- Vérifier les réponses renvoyées.
    
- Détecter les erreurs de communication.
    

Il faudra compléter ces tests par des tests automatisés Python et des tests de sécurité.

## 8. Comparaison des approches possibles

Trois stratégies peuvent être envisagées pour intégrer MCP au projet.

|Approche|Principe|Avantages|Inconvénients|
|---|---|---|---|
|Serveur MCP indépendant|Un service Python dédié communique avec le backend RAG.|Isolation, modularité, évolutivité.|Un service supplémentaire à maintenir.|
|MCP intégré au backend existant|Le serveur MCP est intégré directement à l'application Python.|Mise en œuvre rapide, peu de composants.|Couplage entre le RAG et MCP.|
|MCP via une API intermédiaire|MCP communique avec une API REST existante.|Réutilisation des API et séparation des responsabilités.|Une couche de communication supplémentaire.|

### Mon choix : un serveur MCP indépendant

Pour un projet d'entreprise déjà commencé, je privilégierais la première approche.

Elle permet de :

- Ne pas modifier le fonctionnement du RAG existant.
    
- Conserver une architecture modulaire.
    
- Exposer progressivement de nouvelles fonctionnalités.
    
- Réutiliser le serveur avec plusieurs applications.
    
- Faire évoluer indépendamment le serveur MCP et le backend RAG.
    

Si le projet possède déjà une API REST bien structurée, la troisième approche est également très intéressante.

## 9. Feuille de route de mise en œuvre

Voici une proposition de planning pour intégrer MCP progressivement.

## Plan de réalisation proposé

1. Phase 1 — Audit de l'existant
    
    Semaine 1
    
    - Étudier l'architecture Python existante.
        
    - Identifier les fonctions RAG réutilisables.
        
    - Identifier les bases de données et API.
        
    - Cartographier les mécanismes d'authentification.
        
    
2. Phase 2 — POC MCP
    
    Semaine 2
    
    - Installer le SDK MCP Python.
        
    - Créer un serveur MCP minimal.
        
    - Exposer `search_documents`.
        
    - Tester avec MCP Inspector.
        
    - Vérifier les résultats sur le RAG existant.
        
    
3. Phase 3 — Intégration métier
    
    Semaines 3 et 4
    
    - Ajouter `ask_rag`.
        
    - Ajouter les ressources documentaires nécessaires.
        
    - Structurer les réponses et les sources.
        
    - Gérer les erreurs et les timeouts.
        
    - Ajouter les tests automatisés.
        
    
4. Phase 4 — Sécurisation
    
    Semaines 5 et 6
    
    - Intégrer OAuth et le fournisseur d'identité.
        
    - Appliquer les droits documentaires.
        
    - Ajouter les contrôles d'accès.
        
    - Tester les risques de prompt injection.
        
    - Mettre en place les logs et la supervision.
        
    
5. Phase 5 — Déploiement
    
    Semaines 7 et 8
    
    - Conteneuriser le serveur.
        
    - Déployer dans un environnement de test.
        
    - Tester plusieurs clients MCP.
        
    - Réaliser les tests de charge.
        
    - Préparer le passage en production.
        
    

Estimation indicative pour un périmètre initial maîtrisé, hors contraintes particulières d'infrastructure et de validation de sécurité.

## 10. Synthèse des recommandations techniques

Voici les choix que je retiendrais pour lancer le projet.

|Domaine|Recommandation|
|---|---|
|Langage|Python, pour conserver la cohérence du projet.|
|SDK MCP|SDK Python officiel, version stable v2 à évaluer.|
|Serveur|FastMCP / API MCP du SDK officiel.|
|Transport|Streamable HTTP en production.|
|Validation|Pydantic et tests automatisés.|
|Authentification|OAuth 2.1 et SSO d'entreprise.|
|Autorisation|Contrôle des droits dans le backend RAG.|
|Déploiement|Docker et infrastructure existante.|
|Supervision|OpenTelemetry.|
|Tests MCP|MCP Inspector.|

Une précision concernant le SDK : la documentation officielle présente désormais une branche stable v2 et indique Python 3.11 minimum. Il faudra donc vérifier la version Python du projet et étudier le guide de migration avant d'ajouter la dépendance.

GitHub

+1

## 11. Sources documentaires et ressources à conserver

Voici les ressources les plus pertinentes pour poursuivre les travaux et justifier les choix techniques.

Documentation officielle MCP

Model Context Protocol

[Site officiel et spécifications](https://modelcontextprotocol.io/?utm_source=chatgpt.com) 

SDK Python officiel

[GitHub – modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk?utm_source=chatgpt.com) 

MCP Inspector

[Outil de test et de diagnostic](https://github.com/modelcontextprotocol/inspector?utm_source=chatgpt.com) 

Spécifications et sécurité

- [Spécification MCP 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28?utm_source=chatgpt.com) 
    
- [Authentification et autorisation](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization?utm_source=chatgpt.com) 
    
- [Documentation des Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools?utm_source=chatgpt.com) 
    
- [Tutoriel de sécurisation](https://modelcontextprotocol.io/docs/tutorials/security/authorization?utm_source=chatgpt.com) 
    
    Cas d'usage RAG
    

NVIDIA RAG Blueprint

[Exemple d'intégration d'un serveur MCP avec un RAG](https://github.com/NVIDIA-AI-Blueprints/rag/blob/main/docs/mcp.md?utm_source=chatgpt.com) 

Exemple concret de serveur MCP servant d'adaptateur aux API RAG.

Sécurité entreprise

- [Sécuriser un serveur MCP avec Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/agent-id/secure-mcp-server-with-entra-id?utm_source=chatgpt.com) 
    
- [Microsoft – MCP Security Best Practices](https://github.com/microsoft/mcp-for-beginners/blob/main/02-Security/mcp-security-best-practices.md?utm_source=chatgpt.com) 
    

## 12. Conclusion et avis technique

Le MCP représente une évolution intéressante pour un projet RAG d'entreprise, notamment lorsque l'objectif est de rendre les capacités du système documentaire accessibles à plusieurs applications et agents IA.

Dans le contexte étudié, le choix de Python est cohérent : le SDK officiel permet de développer un serveur MCP sans devoir réécrire le moteur RAG.

Je retiendrais trois décisions structurantes :

1. Ne pas reconstruire le RAG : conserver les fonctions Python existantes et les exposer progressivement.
    
2. Créer une couche MCP indépendante : faciliter la maintenance, l'évolution et l'interopérabilité.
    
3. Faire de la sécurité une exigence de conception : authentification, droits documentaires, traçabilité et protection contre les injections de prompt.
    

Le meilleur point de départ est un POC avec deux outils (`search_documents` et `ask_rag`), connecté au RAG actuel, puis une validation de la sécurité avant toute ouverture à l'ensemble des utilisateurs.

## 13. Pour approfondir la veille sur votre projet

Pour rendre cette étude réellement exploitable par votre équipe technique, il serait intéressant de préciser quelques éléments de l'architecture existante.

Quelle technologie utilisez-vous actuellement pour construire votre RAG ?

C'est notamment ce qui permettra de déterminer la meilleure manière de connecter MCP à votre projet :

- LangChain ;
    
- LlamaIndex ;
    
- Haystack ;
    
- Développement Python personnalisé ;
    
- Autre architecture.
    

Avec cette information, je pourrai proposer une architecture MCP adaptée à votre existant, un exemple de code Python directement intégrable et les choix techniques à privilégier pour le déploiement en entreprise.