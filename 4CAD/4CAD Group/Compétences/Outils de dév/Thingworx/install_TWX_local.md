

C:\Users\nchereaudemedina\OneDrive - 4CAD SOLUTIONS OUEST\Documents\Docker\
C:\Documents\Docker\

# 1. Récupérer le repo
Azure DevOps / FCAD-IoT / Tech / Repos / Files / Docker_TWX

Je download télécharger le TWX.9.7 (la dernière version)
Je déZIP dans 
C:\Documents\Docker\

on ouvre sur VS Code, on fait docker ps -a (pour vérifier combien de dockers tournent)

si jamais il n'y a pas de docker, tu lances Docker Desktop

Tu ouvres docker-compose.yml
User: Administrator existe de base
Mdp: tu peux vérifier cette ligne :
            - "THINGWORX_INITIAL_ADMIN_PASSWORD=4cadiotpassword"
Puis tu lances en commande terminal : docker compose up

# 2. Ouvrir TWX
Une fois dans Thingworx :
- User: Administrator
- Mdp: 4cadiotpassword

Subsystem > LicensingSybsystem > Services > GetInstanceId
On récupère l'id : 98140a8b-7ac9-4d6d-9d29-d1b6d6cc7f3d (exemple)


# 3. Lancer une Licence PTC
On se connecte sur PTC
[https://my.ptc.com/licensing/dashboard](https://my.ptc.com/licensing/dashboard "https://my.ptc.com/licensing/dashboard")

Tableau de bord > 

---

Récupérer le fichier zip licence, je le récupère et je le copie dans le dossier :
C:\Documents\Docker\TWX 9.7.1\Licence

Tu renommes le fichier xxx.bin en license_capability_response.bin

C:\Documents\Docker\TWX 9.7.1\Thingworx\ThingworxPlatform
je copie le fichier license_capability_response.bin ici, au même endroit que le fichier licenseRequestFile.txt

---

Je retourne sur Thingworx 

Pour vérifier si j'ai une licence ou non :
- Licensing Subsystem Settings : message d'erreur si jamais 
- Point d'intérrogation en bas à gauche

Subsystem > LicensingSybsystem > Services > AcquireLicense
On execute et là 