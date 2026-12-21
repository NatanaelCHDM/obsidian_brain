


# Rappel GIT
```bash
git status
git push -u origin <branch>

git add .
git commit -m "Feat: description de la nouvelle fonctionnalité"
git fetch origin
git rebase origin/feat/benchmark

git branch
git checkout <branch>

# 1. Récupérer l'état réel du distant
git fetch origin

# 2. Vérifier les divergences
git rev-list --left-right --count main...origin/main

# 3. Sauvegarder l'ancien état distant
git push origin origin/main:refs/heads/backup/main-before-overwrite

# 4. Écraser le distant avec ton local
git push --force-with-lease origin main

# 5. Vérifier la synchronisation
git fetch origin
git status
```


# Récupérer les modifs

## **1. Vérifier ton état actuel**

```
git status
```

Vérifie que tu n'as pas de modifications locales non sauvegardées. Si tu en as, commit-les ou mets-les temporairement de côté avec `git stash`.

## **2. Récupérer les dernières modifications du serveur Git**

```
git pull
```

Tu récupères et intègres les dernières modifications de `feature/proto-rag-ingestion`.

## **3. Récupérer les branches du dépôt distant**

```
git fetch --all --prune
```

- `--all` : récupère les informations de tous les dépôts distants.
    
- `--prune` : supprime les références locales des branches distantes qui n'existent plus sur le serveur.
    

## **4. Basculer sur la branche souhaitée**

Si elle existe déjà localement :

```
git switch feature/proto-integration-llm
```

Si elle existe uniquement sur le dépôt distant :

```
git switch --track origin/feature/proto-integration-llm
```

## **5. Vérifier que tu es sur la bonne branche**

```
git branch --show-current
```

Le résultat attendu :

```
feature/proto-integration-llm
```

**Attention :** si tu veux simplement récupérer les modifications de ta branche actuelle sans risquer d'intégrer une mauvaise branche, vérifie bien le résultat de `git branch --show-current` avant le `git pull`.

# Synchronisation de la branche `feat/log` avec les dernières modifications du dépôt distant

### **1. Vérifier ton état actuel**

```
git branch --show-current
git status
```

Vérifie que tu es bien sur `feat/log`.

Si tu as des modifications non commitées, ne lance pas encore de merge : il faudra les commiter ou les mettre temporairement de côté.

### **2. Récupérer les dernières informations de GitLab**

```
git fetch origin
```

Cette commande télécharge les dernières références distantes, sans modifier tes fichiers locaux.

### **3. Vérifier les branches disponibles et leur état**

```
git branch -a
```

Puis, pour voir les dernières modifications de la branche principale :

```
git log --oneline HEAD..origin/main
```

Cela affiche les commits présents sur `origin/main` qui ne sont pas encore dans ta branche actuelle.

### **4. Intégrer les modifications dans** `feat/log`

Si votre branche de référence est `main` :

```
git merge origin/main
```

Si votre équipe travaille plutôt avec une branche `develop`, utilise :

```
git merge origin/develop
```

En cas de conflits, Git te signalera les fichiers à corriger.

### **5. Vérifier que tout est à jour**

```
git status
git log --oneline -5
```

**Important :** `git fetch` récupère les modifications de toutes les branches distantes, mais ne les intègre pas automatiquement dans `feat/log`. C'est le `git merge` qui réalise cette intégration.

Pour être certain de ne rien faire de travers, commence par m'envoyer le résultat de ces trois commandes :

```
git status
git branch -a
git remote -v
```

Je pourrai te dire exactement quelle branche fusionner dans `feat/log` selon l'organisation actuelle de votre dépôt.


# Ecraser le local avec le distant

Pour écraser complètement ton repo local avec la version distante de ta branche `feature/proto-rag-ingestion`, voici les commandes.

Attention : toutes tes modifications locales non commit seront supprimées, ainsi que tes commits locaux qui ne sont pas sur le distant.

bash

```
# 1. Récupérer les dernières infos du dépôt distant
git fetch origin

# 2. Se placer sur ta branche
git checkout feature/proto-rag-ingestion

# 3. Écraser ta branche locale avec la version distante
git reset --hard origin/feature/proto-rag-ingestion

# 4. Supprimer les fichiers non suivis par Git (optionnel)
git clean -fd
```

Résultat :

- Ton code local sera identique à `origin/feature/proto-rag-ingestion`.
    
- Tes modifications locales seront supprimées.
    
- Tes commits locaux absents du distant seront abandonnés.
    
- Tu resteras sur `feature/proto-rag-ingestion`.
    

Si tu veux aussi supprimer les fichiers ignorés par Git (`.env`, `node_modules`, etc.), tu peux utiliser :

bash

```
git clean -fdx
```

⚠️ Attention, cette dernière commande est particulièrement destructive.

Dans ton cas, les 3 premières commandes suffisent pour récupérer exactement la version distante sans toucher aux autres branches.

# Branches Repo Distant - Repo

La commande :

bash

```
git branch
```

affiche uniquement les branches locales de ton dépôt Git.

Si `feature/proto-rag-ingestion` existe sur GitLab mais n'est pas encore présente localement, il faut d'abord récupérer les informations du dépôt distant, puis créer une branche locale qui suit cette branche distante.

## 1. Récupérer les branches distantes

Depuis ton dossier `~/heritage/4rag`, exécute :

bash

```
git fetch origin
```

Cette commande récupère les dernières informations du dépôt distant sans modifier ta branche actuelle.

## 2. Vérifier que la branche existe sur GitLab

bash

```
git branch -r
```

Tu devrais voir quelque chose comme :

text

```
origin/main
origin/feature/proto-rag-ingestion
```

## 3. Basculer sur la branche feature

Si elle apparaît bien dans la liste, exécute :

bash

```
git switch --track origin/feature/proto-rag-ingestion
```

Cela va :

- Créer une branche locale `feature/proto-rag-ingestion`.
    
- La connecter à la branche distante GitLab.
    
- Te positionner automatiquement dessus.
    

## 4. Vérifier que tu es bien dessus

bash

```
git branch
```

Résultat attendu :

text

```
* feature/proto-rag-ingestion
  main
```

Tu peux aussi vérifier le suivi distant :

bash

```
git branch -vv
```

## Si tu ne vois toujours pas la branche

Vérifie que ton dépôt pointe bien vers le bon GitLab :

bash

```
git remote -v
```

Puis :

bash

```
git branch -a
```

Mon conseil : commence par `git fetch origin`, puis `git branch -r` et partage-moi le résultat si `feature/proto-rag-ingestion` n'apparaît pas. On pourra identifier précisément le problème.



# Hello

Étape B — Si `.venv` existe, active-le

bash

```
source .venv/bin/activate
```

Tu devrais voir apparaître quelque chose comme :

bash

```
(.venv) nchereaudemedina@NCHE-CLGK473:~/heritage/4rag$
```

C'est cela qu'on appelle être dans `.venv`.

Étape C — Vérifier Python et PyTorch

bash

```
python --version
```

Puis :

bash

```
python -m pip show torch
```

Et enfin :

bash

```
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA disponible:', torch.cuda.is_available()); print('CUDA PyTorch:', torch.version.cuda); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Aucun')"
```