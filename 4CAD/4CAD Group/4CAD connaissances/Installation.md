

Sur Azure Devops
Clone


Une fois que la widget est ouverte sur VS Code, on ouvre un terminal BASH

# Installation de Node

On effectue les commandes suivantes : 
```Bash
winget install OpenJS.NodeJS.LTS
```
---
```Bash
where.exe node
where.exe npm
```
---
Je dois obtenir quelque chose comme ça :
```Bash
C:\Program Files\nodejs\node.exe
C:\Program Files\nodejs\npm
```
---
Alors ajoute temporairement Node au PATH de Git Bash :
```Bash
export PATH="/c/Program Files/nodejs:$PATH"
```
---
Vérification :
```Bash
node -v
npm -v
```
---
On pourra rendre le changement permanent avec :
```
echo 'export PATH="/c/Program Files/nodejs:$PATH"' >> ~/.bashrc
source ~/.bashrc
```
Ensuite :
```
cd ~/git/widget/Widget_FCADDataGrid
npm install
```
---


je ne sais pas mais dans package.json j'ai remplacé cette ligne :
	"xlsx": "https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz"
	"xlsx": "https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz"
par cette ligne :
	"xlsx": "0.20.3"

Il avait un autre sujet : Pierre-François
Intégration d'Alexandre