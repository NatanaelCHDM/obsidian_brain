
# COMMENT DEFINIR UNE CLE **SSH**

Pour remettre à jour ta clé SSH, cela dépend de ce que tu souhaites faire : renouveler une clé existante, créer une nouvelle clé ou mettre à jour une clé sur GitHub/GitLab ou un serveur distant.

### 1. Vérifier tes clés SSH existantes

Dans ton terminal :

bash

```
ls -la ~/.ssh
```

Tu peux notamment trouver :

- `id_ed25519` : clé privée
    
- `id_ed25519.pub` : clé publique

---


---

### 1. Créer une nouvelle clé SSH

Exécute cette commande :

bash

```
ssh-keygen -t ed25519 -C "ton_email@example.com"
```

Remplace `ton_email@example.com` par ton adresse e-mail professionnelle ou GitHub.

Lorsque le terminal demande :

text

```
Enter file in which to save the key (/home/nchereaudemedina/.ssh/id_ed25519):
```

Appuie sur Entrée.

Ensuite, définis une passphrase si tu le souhaites.

### 2. Démarrer l'agent SSH

bash

```
eval "$(ssh-agent -s)"
```

Puis :

bash

```
ssh-add ~/.ssh/id_ed25519
```

### 3. Afficher ta clé publique

bash

```
cat ~/.ssh/id_ed25519.pub
```

Copie toute la ligne affichée.

Important Ne partage jamais le fichier `id_ed25519` (sans `.pub`) : c'est ta clé privée.