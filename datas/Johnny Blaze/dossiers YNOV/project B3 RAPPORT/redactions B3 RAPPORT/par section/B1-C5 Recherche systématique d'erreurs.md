
 **----- J'AI PAS FAIS - VA FALLOIR ETRE CREATIF -----  
Debugging systématique, tests edge cases, gestion des exceptions. Montrez  
votre rigueur.  
Exemples : Tests unitaires avec pytest, gestion try/except, validation des  
entrées, logging  
Preuves : Code de tests, rapport de coverage, logs de debug

Les tests unitaires vérifient le fonctionnement de chaque composant afin de garantir le bon fonctionnement de chaque unité de code. Automatisez les tests unitaires pour garantir la fiabilité, la sécurité et l'efficacité du flux de travail du code. Exécutez des tests unitaires en continu à chaque build pour un retour rapide sur les modifications du code.

  

Qu'est-ce que le test unitaire?

Tests unitaires Il s'agit de la pratique consistant à créer des tests courts et rapides pour des méthodes logicielles individuelles afin de vérifier la fonctionnalité du code et sa conformité aux normes de sécurité. Il s'agit d'une forme de test en boîte blanche dans laquelle les cas de test reposent sur la connaissance de la structure interne. Les testeurs choisissent des entrées pour explorer des chemins particuliers et déterminer la sortie appropriée.

  

L'objectif des tests unitaires est d'examiner les fonctions ou méthodes individuelles et de vérifier leur fonctionnalité, garantissant ainsi le comportement attendu. La portée exacte d'une unité peut être sujette à controverse, mais en règle générale, une unité doit contenir le moins de code possible pour effectuer une tâche autonome, par exemple une méthode ou une opération unique.

  

Il existe de bonnes raisons de limiter la portée des tests unitaires. Si un test construit intègre plusieurs aspects d'un projet, l'accent est mis non plus sur la fonctionnalité d'une seule méthode, mais sur l'interaction entre les différentes parties du code. Si ce test de portée plus large échoue, la cause de l'échec est beaucoup plus difficile à déterminer. L'échec se situe-t-il dans l'unité testée ou dans les dépendances associées à cette méthode ?

  

Comment fonctionnent les tests unitaires ?

Les tests unitaires consistent à isoler des fonctions et/ou des procédures de code dans un fichier source afin de tester individuellement la sécurité et la robustesse de ces petites unités de code. Pour isoler des fonctions ou des unités de code, les développeurs et les testeurs effectuent des simulations (stubbing et mocking).

Planifier et maintenir les tests

Réfléchissez à la manière de structurer les tests unitaires afin de pouvoir les maintenir et suivre l’évolution du code.

  

L'une des principales raisons de l'échec de l'exécution régulière des tests unitaires est leur déconnexion à mesure que le code évolue. C'est généralement le signe d'un manque de maintenance des tests. Négliger ou maintenir de manière irrégulière les suites de tests unitaires est souvent justifié par l'argument selon lequel la mise à jour des tests retarderait la progression de l'équipe. Cependant, un workflow qui maintient les tests en continu facilite la détection des problèmes réels à mesure que le code progresse.

Les tests sont un sujet très important dans le développement de logiciels. Avant qu'un produit logiciel n'arrive entre les mains d'un utilisateur final, il est probable qu'il ait subi plusieurs tests, tels que des tests d'intégration, des tests de systèmes et des tests d'acceptation. L'idée derrière ces tests vigoureux est de s'assurer que le comportement de l'application fonctionne comme prévu du point de vue de l'utilisateur final. Cette approche des tests est connue sous le nom de développement guidé par le comportement (BDD).   

  

Plus récemment, l'intérêt pour le développement piloté par les tests (TDD) s'est considérablement accru parmi les développeurs. L'idée générale est que le processus traditionnel de développement et de test est inversé : vous écrivez d'abord vos tests unitaires, puis vous modifiez le code jusqu'à ce que les tests soient réussis. 

  

Dans cet article, nous nous concentrerons sur les tests unitaires et, plus précisément, sur la manière de les réaliser à l'aide d'un framework de test Python populaire appelé Pytest. 

  

Que sont les tests unitaires ?

Les tests unitaires sont une forme de tests automatisés - cela signifie simplement que le plan de test est exécuté par un script plutôt que manuellement par un humain. Ils constituent le premier niveau de test des logiciels et sont généralement écrits sous la forme de fonctions qui valident le comportement de diverses fonctionnalités au sein d'un programme logiciel. 

Confiance en soi

Il est extrêmement simple de commettre des erreurs subtiles dans votre code lorsque vous écrivez une fonctionnalité. Cependant, la plupart des développeurs s'accordent à dire qu'il est préférable d'identifier les points de rupture d'un code avant de le mettre en production : les tests unitaires offrent cette possibilité aux développeurs. 

  

Il est juste de dire que "le code couvert par des tests unitaires peut être considéré comme plus fiable que le code qui ne l'est pas". Les ruptures futures dans le code peuvent être découvertes beaucoup plus rapidement qu'un code sans couverture de test, ce qui permet d'économiser du temps et de l'argent. Les développeurs bénéficient également d'une documentation supplémentaire qui leur permet de comprendre plus rapidement la base de code, et ils ont la certitude que s'ils font une erreur dans leur code, celle-ci sera détectée par les tests unitaires plutôt que par l'utilisateur final. 

Pytest

Python est probablement le framework de test Python le plus utilisé, ce qui signifie qu'il dispose d'une large communauté pour vous aider lorsque vous êtes bloqué. Il s'agit d'un framework open-source qui permet aux développeurs d'écrire des suites de tests simples et compactes tout en prenant en charge les tests unitaires, les tests fonctionnels et les tests d'API.**