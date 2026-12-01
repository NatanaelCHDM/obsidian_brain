---
Sujet: Serveur
Type: Notes
Date:
Contexte:
Persona:
tags:
---


netstat -ano | findstr :3000


tu reçois :
TCP    127.0.0.1:3000    0.0.0.0:0    LISTENING    12345


Tu envois :
taskkill /PID 12345 /F
