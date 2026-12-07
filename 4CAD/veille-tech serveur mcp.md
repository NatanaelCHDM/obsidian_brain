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