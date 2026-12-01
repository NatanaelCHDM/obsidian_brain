---
Sujet: .env
Type: Cours
Date:
Contexte: Ynov Toulouse Campus
Persona:
tags:
---


- `.env` signifie **“environment”** (environnement).
- C’est un fichier texte **non versionné** qui contient **des variables d’environnement** utilisées par ton application.    
- Il permet de **mettre en dehors du code des secrets ou des paramètres configurables** : mots de passe, clés API, ports, salts, URLs de base de données, etc.

**Avantages :**
1. **Sécurité** : tu ne mets pas tes secrets dans le code (`git` ignore `.env`).
2. **Portabilité** : chaque développeur peut avoir ses propres valeurs sans toucher au code.
3. **Flexibilité** : tu peux changer le comportement de ton application juste en modifiant des variables.

