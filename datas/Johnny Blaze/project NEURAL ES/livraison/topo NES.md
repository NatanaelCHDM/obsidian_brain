---
Projet: Neural ES
Type: Notes
Date:
Contexte: Ynov Toulouse Campus
Status: to_clean
Persona: "[[Johnny Blaze]]"
tags:
---

Je réponds en mode pratique: où te placer dans l’arborescence, quelle commande lancer, et ce qui fonctionne réellement si tu démarres seulement le front ou aussi le backend en local.

Oui, tu peux lancer uniquement la version web en local.

Tu dois te placer dans le dossier [neurales-web](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html) puis lancer le front depuis ce dossier. La commande est:

npm install  
npm run dev

Ensuite tu ouvres [http://localhost:5173](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html) dans ton navigateur. C’est la version web Vue/Vite, pas la version desktop. Le repo le dit explicitement dans [README.md:1](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html) et le script `dev` est bien défini dans [package.json:1](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html).

Si tu veux que l’application web soit pleinement fonctionnelle, il faut aussi lancer le backend en local dans un autre terminal, depuis le dossier [backend](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html). Là, la commande est:

python -m venv venv  
venv\Scripts\Activate.ps1  
pip install -r [requirements.txt](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html)  
python -m uvicorn app.main:app --reload

Le front pointe par défaut vers [http://localhost:8000](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html) pour l’API et le WebSocket, donc sans backend local, l’interface peut s’ouvrir mais les fonctions métier dépendant de l’API ne marcheront pas correctement. Cette logique est visible dans [http.ts:1](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html) et [acquisition.store.ts:1](vscode-file://vscode-app/c:/Users/natan/AppData/Local/Programs/Microsoft%20VS%20Code/8761a5560c/resources/app/out/vs/code/electron-browser/workbench/workbench.html).