
**  
  

  
----- J’AI FAIS – JE PEUX DECRIRE -----  
Projet UF : Neural ES

Code lisible = noms explicites, fonctions courtes, commentaires utiles,  
réutilisation > 80%.  
Métriques : Taux de réutilisation > 80%, documentation 8-15%, convention de  
nommage, pas de code dupliqué  
Preuves : Code commenté, charte de nommage, metrics de qualité (SonarQube)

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
    

  
  

La compétence “Code propre (Clean Code)” signifie que ton code doit être lisible, compréhensible et facile à maintenir par n’importe quel développeur qui passerait derrière toi. L’idée centrale est que le code n’est pas seulement destiné à être exécuté par une machine, mais aussi à être relu, corrigé et amélioré par des humains. Un code propre repose donc sur des noms explicites, des fonctions courtes, des commentaires réellement utiles et une forte réutilisation des composants, idéalement supérieure à 80 %. Cela permet d’éviter la duplication, de réduire les bugs et de rendre l’évolution du projet beaucoup plus simple.

  

Cette compétence implique de faire des choix clairs dans la manière de structurer ton code. Les variables, fonctions et classes doivent porter des noms qui décrivent précisément leur rôle, sans abréviations obscures. Les fonctions doivent être courtes et ne faire qu’une seule chose, ce qui facilite leur test et leur réutilisation. Les commentaires doivent expliquer l’intention ou les cas particuliers, jamais décrire ce que le code fait déjà de manière évidente. La réutilisation du code est également essentielle : plutôt que de copier‑coller des blocs similaires, il faut créer des fonctions ou des modules réutilisables, ce qui réduit les erreurs et améliore la cohérence globale du projet.

  

Pour montrer que tu maîtrises cette compétence, tu peux prendre un exemple concret tiré d’un de tes projets. Par exemple, tu peux expliquer que tu as refactorisé une partie du code en extrayant des fonctions trop longues pour les transformer en petites fonctions spécialisées. Tu peux montrer que tu as renommé des variables ou des services pour qu’ils soient plus explicites, ou que tu as créé un module réutilisable pour éviter la duplication dans plusieurs pages. Tu peux également mentionner que tu as documenté les parties complexes du code avec des commentaires qui expliquent l’intention, et que tu as appliqué une logique de réutilisation systématique pour dépasser les 80 % de code partagé. Ce type d’exemple prouve que tu ne te contentes pas d’écrire du code qui fonctionne, mais que tu écris du code propre, durable et professionnel.

**