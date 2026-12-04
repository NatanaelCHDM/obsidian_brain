
# Sources
Bloc Notes de Sources :
https://codeshare.io/alzO7y

Support de Cours :
https://excalidraw.com/

Contenu du Cours :
https://byte-layers.com/fr/bits/program-architectures/step-1?stack=intro-informatique
https://byte-layers.com/fr/labs/hopla-microservices/01-files-et-evenements-rabbitmq

http://127.0.0.1:28721/#/

[[cours_1-2026-11-26-0952.excalidraw]]
# Introduction

## Boris
Ancien CESI
Prestataire et Formateur

## Pierrick
SVN
Référentiel 27 001

## Noé
IBM

## Natanael
Twx, Js
Python


---

# Intervention

big data **hadoop**
Audit de l'architecture

Neither

---

![[Pasted image 20261126094946.png]]
![[Pasted image 20261126095011.png]]

Différence à faire entre Serveur et Cluster

Source :
Refactoring Guru

Monolithique : je déploie qu'une seule fois



---

Mots clés :
- Load balancing
- ISO flow
- Domain Riven Design





---

Exercice faire passer une application d'une structure monolithe à une structure micro-service

L'application doit pouvoir gérer :
- des passagers
- des factures
- des paiements
- des notifications
- des trajets et trafic
- des chauffeurs

Qu'est-ce qui doit devenir un micro-service à part entière ?

- TRAJETS, mis à jour en continu, flux perpetuel
- FACTURE et PAIEMENT


Quel chemin va faire chaque requête



---



mkdir -p ~/byte-layers/microservices
cd ~/byte-layers/microservices
npx -y @nestjs/cli@12 new gateway --directory hopla --package-manager npm --skip-git --no-observe --skip-skills --no-interactive

cd ~/byte-layers/microservices/hopla
npx nest g app rides
npx nest g app pricing
npx nest g lib contracts --prefix @hopla
npm install @nestjs/microservices


if (
D=~/byte-layers/microservices/hopla
[ -f "$D/nest-cli.json" ] && [ -f "$D/app/pricing/src/main.ts" ] || { echo "Le projet n'est pas dans $D : relancez la commande de la section 00.3."; exit 1; }
[ -d "$D/node_modules/@nestjs/core" ] || { echo "Les dépendances ne sont pas installées : relancez npm install dans $D."; exit 1; }
echo "Le projet Nest est créé dans $D."
); then echo "✓ ça passe"; else echo "✗ pas encore"; fi
node tools/tcp.mjs 28712 pricing-estimate '{"distanceKm": 8}'






---



Archi logicielle (4 à 5j)


---

20 sept