---
Sujet: Git
Type: Notes
Date:
Source: Internet
Context:
Persona:
tags:
---

**Pour récupérer un projet git**
git clone _projet-name_

# **Pour initialiser un nouveau projet**

## Sur github
1. créer un nouveau répository
## Sur ton projet local 
2. git init
3. git config --global user.email "natanael.chdm@gmail.com
4. git config --global user.name "Natanael"
5. git remote add origin https://github.com/TON_USER/mon-projet.git

## Ton premier commit
git add .
git status
git commit -m "first commit"
git push 




**Pour mettre de côté toutes les modifications de** 
git stash

**Pour ajouter ses documents dans le git**
git add .
git status
git commit -m "wip"
git push 

**Pour récupérer la version**
git merge
git pull

git remote -v
git push origine main

git reset --hard HEAD
git clean --fd

netstat -ano | findstr :3000