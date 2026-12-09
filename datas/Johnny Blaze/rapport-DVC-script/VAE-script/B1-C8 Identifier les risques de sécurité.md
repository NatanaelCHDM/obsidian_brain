
**

  
----- J’AI FAIS – JE PEUX PAS DECRIRE -----  
Sécurité = OWASP Top 10, injection SQL, XSS, gestion des secrets, RGPD.  
Exemples : Analyse de vulnérabilités, formulaire d'estimation des risques,  
requêtes paramétrées, hashage mots de passe  
Preuves : Formulaire de risques complété, code sécurisé, rapport scan de  
sécurité

  

La compétence “Identifier les risques de sécurité” consiste à comprendre les menaces qui pèsent sur une application web et à être capable de les anticiper avant qu’elles ne deviennent de vraies failles. Cela signifie connaître les attaques les plus courantes répertoriées dans le **OWASP Top 10**, comme les injections SQL, les failles XSS, les problèmes d’authentification ou la mauvaise gestion des secrets. Identifier les risques, ce n’est pas seulement savoir qu’ils existent, c’est être capable de repérer les endroits où ils pourraient apparaître dans ton propre code et d’adopter les bonnes pratiques pour les éviter.

  

Cette compétence implique d’abord de comprendre comment une injection SQL peut se produire lorsqu’une requête est construite à partir d’une entrée utilisateur non sécurisée. Elle implique aussi de reconnaître une faille XSS, qui survient lorsqu’un utilisateur peut injecter du JavaScript dans une page et exécuter du code à la place du site. La gestion des secrets fait également partie des risques à identifier : une clé API laissée dans un dépôt Git ou un mot de passe en clair dans le code représente une vulnérabilité immédiate. Enfin, le respect du **RGPD** fait partie de la sécurité, car il impose de protéger les données personnelles, de limiter leur exposition et de garantir leur confidentialité.

  

Pour montrer que tu maîtrises cette compétence, tu peux prendre un exemple concret tiré d’un projet. Par exemple, tu peux expliquer que tu as identifié un risque d’injection SQL dans une fonctionnalité de recherche et que tu l’as corrigé en utilisant des requêtes préparées ou un ORM. Tu peux aussi montrer que tu as repéré un risque de XSS dans un champ de commentaire et que tu as mis en place une validation stricte des entrées et un échappement systématique des données affichées. Tu peux également mentionner que tu as déplacé toutes les clés API dans un fichier d’environnement non versionné pour éviter les fuites, et que tu as vérifié la conformité RGPD en limitant la collecte de données et en anonymisant certaines informations. Ce type d’exemple prouve que tu es capable d’identifier les risques avant qu’ils ne deviennent des failles réelles et que tu sais appliquer les bonnes pratiques de sécurité dans un contexte professionnel.

  
  
**