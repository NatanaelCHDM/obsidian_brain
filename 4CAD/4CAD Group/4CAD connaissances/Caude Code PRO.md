
Les Bonnes Pratiques :
- Une conversation par sujet
- Le Bon modèle pour la tâche
- Joindre l'utile
- Une demande précise
- Cadrer la réponse
- Agents : sur besoin 


Clé d'authentification : HvT68YqMi7uAjxJComVkA5TioCS1HKKkl86opvbZAWOuzBh1#W-7hmEkB8lnmQabOcfDUdRXMdAuV2u7DJcfHpqiXbao


## Commande de Claude Code :
Pour changer de Modèle :
/model

## Exemple de prompt 

Analyse complètement ce projet RAG. Je cherche à comprendre :

1. Où les embeddings sont générés.
2. Quel modèle d'embedding est utilisé.
3. Où est défini get_embedding_model().
4. Où les documents sont envoyés dans Qdrant.
5. Quel script permet de réingérer les embeddings.
6. Comment remplacer le modèle actuel par BAAI/bge-m3.
7. Quels fichiers doivent être modifiés.

Produis une synthèse avec les chemins complets des fichiers et les extraits de code concernés.


---

🎉 Excellent !

Le résultat :

Length

------

381035680

signifie que le vrai binaire Claude Code a bien été téléchargé. On est passé de **500 octets** à **381 Mo**, donc le problème du `postinstall` est résolu.

Maintenant, teste simplement :

claude --version

puis :

claude

### Si ça fonctionne

Tu devrais voir :

- soit une demande de connexion Anthropic ;
- soit une ouverture du navigateur pour t'authentifier ;
- soit un message de bienvenue Claude Code.

### Pour VS Code ensuite

Dans ton dépôt Git, par exemple :
cd "C:\Users\nchereaudemedina\c-repository\a - PROJETS"
claude
Claude aura accès aux fichiers du projet courant.
Mes commandes préférées quand j'arrive sur un nouveau projet :
Analyse ce projet et explique l'architecture.
Dresse une cartographie des fichiers importants.
Identifie les points de dette technique.
Explique le flux de données de bout en bout.
Vu ton métier de consultant Data, tu peux aussi lui demander :
Analyse ce dépôt et explique les pipelines ETL.
Liste toutes les dépendances Python utilisées.
Trouve les requêtes SQL coûteuses.
Génère un diagramme Mermaid de l'architecture.
Si `claude --version` ou `claude` affiche encore une erreur, colle-moi la sortie exacte et on finit e diagnostic. Mais honnêtement, avec un binaire de **381 Mo**, je dirais qu'on est à **95 % du succès**. 


