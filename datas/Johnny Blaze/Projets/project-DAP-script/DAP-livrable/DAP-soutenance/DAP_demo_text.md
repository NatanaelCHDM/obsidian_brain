
# 🎤 **Texte pour la présentation orale (5 minutes)**

### **Introduction**

Bonjour, aujourd’hui je vais vous présenter mon projet d’API fil rouge.  
L’objectif de ce projet était de concevoir et implémenter une API REST complète, sécurisée, documentée, testée, et connectée à un service tiers.  
Je vais vous montrer l’architecture, les fonctionnalités clés, puis une démonstration en live.

Avant d’entrer dans le détail technique, je vais commencer par rappeler les objectifs précis que devait atteindre l’API

---

### **Objectifs du projet**

Pour commencer, l’API devait respecter plusieurs exigences :  
– suivre les standards REST,  
– gérer l’authentification et l’autorisation,  
– fournir des messages d’erreurs clairs,  
– être documentée via Swagger,  
– inclure des tests unitaires avec au moins 80% de couverture,  
– consommer une API tierce,  
– et proposer un système d’optimisation, notamment le cache mémoire.  
Toutes ces missions sont présentes dans le tableau de bord et validées.

Maintenant que les objectifs sont posés, voyons comment l’API a été structurée pour répondre à l’ensemble de ces exigences.

---

### **Architecture**

L’API suit une organisation en **couches** :

- **Routes** pour exposer les endpoints,
    
- **Contrôleurs** pour gérer les requêtes,
    
- **Services** pour la logique métier et les données,
    
- **Middlewares** pour l’authentification, l’autorisation et le cache.
    

Le **flux** des requêtes va du **client** vers l’API, puis vers la **DB** ou l’**API tierce**.  
L’API est **modulaire**, extensible et utilise des services externes pour enrichir les données.

Une fois cette architecture en place, j’ai pu intégrer les fonctionnalités essentielles, en commençant par la partie authentification

---

### **Authentification**

Pour la partie authentification, j’ai mis en place un système basé sur des access tokens et refresh tokens.  
L’utilisateur peut se **register**, **login**, **logout**, et **renouveler son token** via `/auth/refresh`.  
Les mots de passe sont hashés et aucun secret n’est en clair dans le code grâce au fichier `.env`.  
Chaque requête privée vérifie la présence et la validité du token.

L’authentification seule ne suffit pas : il fallait également contrôler finement les permissions, ce qui m’a conduit à implémenter l’autorisation.

---

### **Autorisation**

Pour l’autorisation, j'ai mis en place un système RBAC.  
Deux rôles : _user_ et _admin_.  
Un utilisateur simple peut consulter et modifier uniquement ses propres données.  
Certaines actions sont réservées à l’admin, comme par exemple gérer les autres utilisateurs.  
C’est ce que je vous montrerai dans la démonstration, avec une requête qui échoue sans les permissions nécessaires.

En parallèle de la sécurité, j’ai veillé à respecter les bonnes pratiques REST, notamment au niveau des verbes et des codes HTTP.

---

### **Respect des verbes et codes HTTP**

Tous les verbes HTTP sont utilisés conformément aux standards REST :  
GET pour lire, POST pour créer, PUT pour modifier, DELETE pour supprimer.  
Chaque route renvoie un code HTTP adapté : 201 pour une création, 404 si la ressource n’existe pas, 401 ou 403 pour les problèmes d’accès.  
L’API fournit également des messages d’erreurs volontairement explicites pour aider le client à comprendre ce qu’il se passe.

Une API bien construite doit aussi être facile à comprendre et à tester : c’est là qu’intervient la documentation Swagger.

---

### **Documentation Swagger**

La totalité de l'API est documentée dans Swagger.  
Chaque endpoint est expliqué avec ses paramètres, son body, et les réponses possibles.  
Il est également possible de tester les routes directement depuis l’interface Swagger, y compris les routes protégées grâce à l’authentification intégrée.

Documenter, c’est bien, mais il faut également garantir la fiabilité du code. C’est pourquoi j’ai ajouté des tests unitaires.

---

### **Tests unitaires**

Pour garantir le bon fonctionnement du projet, j’ai mis en place des tests unitaires avec Jest.  
Ils couvrent plus de 80% du code contenant la logique métier, conformément aux exigences.  
Les tests valident la sécurité, les erreurs, et les comportements attendus sur les endpoints.

Enfin, pour compléter les fonctionnalités, l’API devait communiquer avec un service externe. C’est ce que j’ai fait avec l’intégration de l’API tierce.

---

### **API tierce**

L’API consomme également un service tiers : l’API gouvernementale BAN pour les adresses.  
L'utilisateur peut envoyer une recherche, l’API appelle la BAN, filtre les résultats utiles et renvoie une réponse propre.  
Cela montre que mon API peut communiquer avec d'autres services externes et transformer les données reçues.

Maintenant que toutes les fonctionnalités ont été présentées, je vais passer à la démonstration.

---

### **Démonstration**

Pour la démo, je vous montrerai :  
• le lancement de l’API,  
• la base JSON avec les données,  
• l’inscription d’un utilisateur,  
• la connexion et la récupération du token,  
• un CRUD refusé à cause du rôle utilisateur,  
• puis un CRUD réussi avec un compte admin,  
• et enfin l’exécution des tests avec la couverture.

Cela permettra de valider point par point les critères de l’évaluation.

---

### **Conclusion**

Pour conclure, cette API est entièrement fonctionnelle, sécurisée, testée, documentée et capable d’interagir avec un service tiers.  
Ce projet m’a permis de comprendre en profondeur la structure d’une API professionnelle, la gestion des permissions, et les bonnes pratiques de développement backend.

Merci pour votre attention.


{

  "users": [

    {

      "id": 1,

      "username": "natanael",

      "password": "$2b$10$KxdFjpK84.6Z/BWEak1zpeu.B.1WlBkHuGBBGf.D5Bx9ri6C256NG",

      "levelAccess": "user"

    },

    {

      "id": 2,

      "username": "rory",

      "password": "$2b$10$TOJ4bF0jSCRzMVLTeRrXXe1e5S62iJk7pzqrTfY4SJSsBFkHjyIda",

      "levelAccess": "user"

    }

  ]

}