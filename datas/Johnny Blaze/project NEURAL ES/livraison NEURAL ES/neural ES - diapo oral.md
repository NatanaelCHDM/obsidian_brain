

### 3️⃣ **Création et utilisation de composants réutilisables**

**Définition du composant** : [AppButton.vue:1-15](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Le composant `AppButton` est conçu pour être réutilisé partout dans l'application avec des props pour personnaliser son apparence (`variant`) et son comportement (`loading`, `disabled`). Il utilise des slots pour accepter n'importe quel contenu, ce qui le rend extrêmement flexible.

**Réutilisation multiple** : [PatientsPage.vue:5-51](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Le composant `AppButton` est réutilisé 4 fois dans cette seule page avec des variants différents (`primary`, `secondary`, `danger`), démontrant sa polyvalence. Cela évite la duplication de code et assure une cohérence visuelle dans toute l'application.

### 4️⃣ **Utilisation appropriée des directives Vue.js**

**Directives conditionnelles** : [PatientsPage.vue:18-28](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Les directives `v-if`, `v-else-if` et `v-else` gèrent l'affichage conditionnel selon l'état (chargement, liste vide, ou données). La directive `v-for` itère sur le tableau de patients avec [:key](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html) pour optimiser le rendu.

**Binding bidirectionnel** : [LoginPage.vue:14-22](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

La directive `v-model` crée un binding bidirectionnel entre les champs du formulaire et les variables réactives ([email](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html), [password](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)). Cela synchronise automatiquement les valeurs saisies par l'utilisateur avec l'état du composant.



### 5️⃣ **Utilisation d'au moins un formulaire fonctionnel**

**Formulaire complet avec validation** : [PatientCreatePage.vue:18-96](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Le formulaire de création de patient utilise `@submit.prevent` pour intercepter la soumission et comporte 8 champs avec validation en temps réel. Chaque champ utilise `v-model` pour le binding, des écouteurs `@blur` et `@input` pour la validation, et affiche les erreurs conditionnellement avec `v-if`.

**Soumission et gestion d'état** : [LoginPage.vue:54-66](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

La fonction `onSubmit` gère la soumission asynchrone avec gestion de l'état de chargement (`loading`) et navigation automatique après succès. En cas d'erreur, elle extrait le message depuis la réponse API et l'affiche à l'utilisateur.

### 6️⃣ **Communication entre composants (props, events)**

**Props typées** : [AppAlert.vue:23-31](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Le composant `AppAlert` reçoit des données via des props typées TypeScript (`variant`, `title`, `message`, `details`), garantissant la sécurité des types. Il émet un événement `update:modelValue` pour communiquer au parent quand l'alerte est fermée, implémentant le pattern v-model.

**Utilisation avec v-model** : [PatientCreatePage.vue:10-16](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Le composant parent passe des données via props (`:variant`, `:title`, `:message`) et écoute les changements via `v-model="showError"`. Cette communication bidirectionnelle permet au composant enfant de notifier le parent quand l'utilisateur ferme l'alerte.
### 7️⃣ **Gestion et affichage des erreurs**

**Intercepteur global** : [http.ts:22-41](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Un intercepteur Axios capture toutes les erreurs réseau et affiche des logs détaillés en mode développement. Les erreurs 401 (non autorisé) déclenchent automatiquement une redirection vers la page de login, évitant les appels API répétés avec un token invalide.

**Affichage utilisateur et données manquantes** : [PatientDetailPage.vue:8-44](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/c3a26841a8/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

Un composant `AppAlert` affiche les erreurs API de manière élégante et accessible à l'utilisateur. L'opérateur de coalescence nulle (`??`) et l'optional chaining (`?.`) gèrent gracieusement les données manquantes en affichant "-" au lieu de valeurs undefined.




NEURAL ES c'est une application qui vise à aider le monde médical et à analyser les micro variations de tensions sur des zones neuronales données*




1. Présentation du projet
2. Spécifications
3. Versionning
4. Gestion de projet
	1. Teams
	2. Trello
	3. Discord
	4. Obsidian


rediger les spécifications
- Besoin Technique :
    - Un frontend dans un framework web récent (moderniser le monde médical (Vue typeScript))     
        - Integrer les nouvelles technologies 3D (THREE.js)
            - Un backend distant pour le multi front
                - temps de réponse en dessous de 200ms
        - Besoin fonctionnels :

- Gerer des patiens    
    - Gerer des sessions
        - Prévoir une intégration IA