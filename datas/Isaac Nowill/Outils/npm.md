---
Sujet: NPM
Type: notes
Date:
Source: Internet
Context: Ynov Toulouse Campus
Persona:
tags:
---



# 🧩 **NPM — Node Package Manager**

## 🔹 Définition
**NPM** (pour _Node Package Manager_) est le **gestionnaire de paquets officiel de Node.js**.  
Il permet d’**installer, partager et gérer** des bibliothèques et modules JavaScript.  
C’est un **outil en ligne de commande** qui simplifie la gestion des dépendances d’un projet.

---

## 🔹 Origine
- Créé en **2010** par **Isaac Z. Schlueter**,    
- Développé pour accompagner **Node.js**, une plateforme d’exécution JavaScript côté serveur,
- Aujourd’hui, NPM est **géré par GitHub (Microsoft)** et fait partie intégrante de l’écosystème Node.js.

---

## 🔹 Rôle et utilité
NPM sert principalement à :
- **Installer** des bibliothèques JavaScript (par ex. Express, React, Axios…) ;
- **Mettre à jour** ou **désinstaller** ces paquets ;
- **Partager** son propre code sous forme de module public ou privé ;
- **Gérer automatiquement les dépendances** d’un projet via le fichier `package.json`.

---

## 🔹 Où le trouver
- **Inclus automatiquement avec Node.js**  
    👉 Quand tu installes Node.js depuis le site officiel [https://nodejs.org](https://nodejs.org/),  
    NPM est installé en même temps.
- **Vérifier l’installation :**
    ```bash
    node -v   # Vérifie la version de Node.js
    npm -v    # Vérifie la version de NPM
    ```    

---

## 🔹 Commandes principales

| Commande                  | Description                                                 |
| ------------------------- | ----------------------------------------------------------- |
| `npm init`                | Crée un fichier `package.json` pour ton projet              |
| `npm install`             | Installe toutes les dépendances listées dans `package.json` |
| `npm install <package>`   | Installe un paquet spécifique                               |
| `npm uninstall <package>` | Supprime un paquet                                          |
| `npm update`              | Met à jour les dépendances                                  |
| `npm run <script>`        | Exécute un script défini dans `package.json`                |

---

## 🔹 Fichiers associés
- **`package.json`** → cœur du projet : liste les dépendances, les scripts, la version, etc. 
- **`package-lock.json`** → assure la cohérence exacte des versions installées.
- **`node_modules/`** → dossier contenant tous les paquets installés localement.

---
## 🔹 Exemple concret

```bash
npm init -y
npm install express
```

➡️ Cela crée un fichier `package.json`, télécharge la bibliothèque **Express**,  
et ajoute une entrée `"express"` dans la liste des dépendances.

---

## 🔹 En résumé

| Élément           | Description                                     |
| ----------------- | ----------------------------------------------- |
| **Nom complet**   | Node Package Manager                            |
| **Créateur**      | Isaac Z. Schlueter                              |
| **Année**         | 2010                                            |
| **Langage**       | JavaScript                                      |
| **Utilité**       | Gestion de dépendances et de modules Node.js    |
| **Site officiel** | [https://www.npmjs.com](https://www.npmjs.com/) |

---
## 🪟 **Sur Windows — Utiliser NPM**

### ⚙️ Problème fréquent

Lors de la première utilisation de **NPM** sur Windows, il est possible d’obtenir une erreur du type :

```
npm : Impossible de charger le fichier C:\Program Files\nodejs\npm.ps1,
car l’exécution de scripts est désactivée sur ce système.
```

➡️ Cela vient du fait que **PowerShell bloque par défaut l’exécution de scripts**, pour des raisons de sécurité.  
Il faut donc autoriser les scripts locaux à s’exécuter.

---

### 🧰 Solution

1. **Ouvre PowerShell en mode administrateur**  
    (clic droit sur le menu démarrer → “Windows PowerShell (Admin)”)
    
2. **Entre la commande suivante :**
    
    ```powershell
    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
    ```
    
    🔸 Cette commande autorise uniquement :
    
    - les **scripts locaux** (créés sur ton PC),
        
    - et les **scripts téléchargés** _s’ils sont signés par une source fiable._
        
3. **Confirme la modification**  
    Quand PowerShell demande confirmation, tape :
    
    ```
    O
    ```
    
    (pour “Oui”)
    
4. **Vérifie ensuite que NPM fonctionne :**
    
    ```bash
    npm -v
    ```
    
    → Si tout est bien configuré, tu verras s’afficher la version de NPM installée (ex. `10.8.2`).
    

---

### 🧩 Astuce

Si tu veux **revenir à la sécurité par défaut**, tu peux exécuter :

```powershell
Set-ExecutionPolicy Restricted -Scope CurrentUser
```

---

### ✅ En résumé

|Étape|Commande|But|
|---|---|---|
|1|`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`|Autorise l’exécution de NPM|
|2|`npm -v`|Vérifie que NPM fonctionne correctement|

---

Souhaites-tu que je t’ajoute une **mini infobox visuelle** (style “⚠️ Attention à ne pas exécuter n’importe quel script téléchargé”) pour la version PDF de ta fiche ?
