
**

  
----- J’AI FAIS – JE PEUX DECRIRE -----  
Projet UF : Neural ES

Le projet Neural ES est un projet que j’ai réaliser dans le cadre de ma scolarité à Ynov Toulouse Campus, il constitue le sujet choisi pour le projet Fil Rouge. Neural ES est une application qui a pour but d’analyser et de traiter les ondes EEG, grâce à un casque avec des éléctrodes, capable de récupérer ces ondes EEG, le but étant de pouvoir prévoir la Dégradation des performances mentales due à une activité intellectuelle soutenue : baisse de concentration, augmentation du temps de réaction, mauvaise prise de décision.

Le but étant de concevoir une application desktop capable d'acquérir, visualiser et analyser des signaux EEG en temps réel, adaptée à un usage clinique 

Backend

- Python 3.11
    
- FastAPI + Uvicorn (async)
    
- SQLAlchemy 2.0 + Alembic
    
- PostgresSQL 15
    
- MNE (lecture EDF)
    
- WebSocket natif asyncio
    

Desktop

- PySide6 / Qt 6
    
- pyqtgraph (waveform)
    
- QWebChannel (Python-JS)
    
- NumPy (buffer circulaire)
    
- [Three.js](http://three.js) r168 (3D)
    

Infrastructure

- VPS OVH - Debian 12
    
- PostgresSQL 15 distant
    
- Tunnel SSH local :5433
    
- Serveur HTTP embarqué
    
- Sleep-EDF (PhysioNet)
    
- OS : Windows 11 Pro
    

  
  

Intégrité des données garantie par la BDD elle-même (clés étrangères,  
contraintes, triggers).  
Exemples : Foreign keys, CHECK constraints, triggers pour audit, gestion des  
transactions  
Preuves : Script SQL avec contraintes, schéma de BDD, code de trigger

  

La compétence “Sécurité BDD” consiste à garantir que l’intégrité des données est protégée directement au niveau de la base de données, indépendamment du code de l’application. Cela signifie que même si une erreur de développement survient, ou si une requête mal construite est envoyée, la base de données reste capable de refuser les données incohérentes ou dangereuses. Cette compétence repose sur l’utilisation de mécanismes internes comme les clés étrangères, les contraintes et les triggers, qui assurent que les données restent cohérentes, valides et conformes aux règles métier.

  

Cette compétence implique d’abord de comprendre le rôle des clés étrangères, qui garantissent que les relations entre les tables restent valides. Par exemple, on ne peut pas créer une commande associée à un utilisateur qui n’existe pas. Les contraintes permettent de définir des règles strictes, comme l’obligation qu’un champ ne soit jamais vide, qu’une valeur soit unique ou qu’un nombre respecte une plage donnée. Les triggers, quant à eux, permettent d’automatiser des actions au moment d’une insertion, d’une mise à jour ou d’une suppression. Ils servent par exemple à mettre à jour automatiquement une date de modification, à empêcher une suppression dangereuse ou à maintenir une logique métier directement dans la base.

  

Pour montrer que tu maîtrises cette compétence, tu peux prendre un exemple concret tiré d’un projet. Par exemple, tu peux expliquer que tu as mis en place des clés étrangères pour garantir la cohérence entre les notes et les utilisateurs dans ton application. Tu peux préciser que tu as ajouté des contraintes comme NOT NULL ou UNIQUE pour éviter les doublons ou les données incomplètes. Tu peux aussi mentionner que tu as créé un trigger qui met automatiquement à jour la colonne “updated_at” à chaque modification d’un enregistrement, ou un trigger qui empêche la suppression d’un utilisateur tant que des données liées existent. Ce type d’exemple montre que tu sais sécuriser les données à la source et que tu comprends l’importance de déléguer une partie de la logique métier à la base de données pour renforcer la fiabilité globale du système.

**