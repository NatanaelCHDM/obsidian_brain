

Bienvenu dans l'équipe IoT,

Ce wiki a pour objectif de passer en revue les différents outils et sites que nous utilisons pour travailler, nous allons vérifier si tout est en place pour commencer à développer avec Thingworx.

# 1 - Prérequis
## **Vérifier si les accès ont été créés :**

- Azure Devops  
    Si vous pouvez lire ce wiki avec votre compte microsoft, c'est que l'accès à Devops est OK.  
    Sinon demander à Julien l'ajout à l'organisation FCAD-IOT dans Devops

- Accès PTC
    Vérifier dans les mails reçus si un accès a déjà été créé, sinon demander à Julien  
    vérifier ensuite si l'accès est ok sur le site : [https://www.ptc.com/en/support/license-management](https://www.ptc.com/en/support/license-management) 

- Accès Harbor  
    Faire la demande de création de user à Cyril ou Quentin, l'utilisateur dois aussi être ajouté en tant que membre du projet twx. Vérifier si l'accès est opérationnel sur [https://iot.4cad.fr/harbor/](https://iot.4cad.fr/harbor/) 

- Accès au support, portail de gestion des tickets d'incidents de nos clients  
    [https://support.4cad.fr/scp/login.php](https://support.4cad.fr/scp/login.php) 

- Accès à beotic, portail de gestion des pointages  
    [https://beo2.beotic.net/beoportalserver/client/](https://beo2.beotic.net/beoportalserver/client/) 

## **Installer les outils :**

- git : gestion des codes sources  
    [https://git-scm.com/download/win](https://git-scm.com/download/win) 
- vscode : environnement de développement  
    [https://code.visualstudio.com/](https://code.visualstudio.com/) 
- wsl : windows subsystem linux, permet de faire fonctionner un environnement linux depuis Windows sans la lourdeur des VMs
	[https://docs.microsoft.com/fr-fr/windows/wsl/install](https://docs.microsoft.com/fr-fr/windows/wsl/install) 

Puis installer Ubuntu avec la commande: `wsl --install -d Ubuntu`

- docker desktop :  
    [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) 

Si ça marche pas et t'as cet écran :  
![[Pasted image 20250930153336.png]]  
Téléchargez le dernier package :

Package de mise à jour du noyau Linux WSL2 pour machines x64 (Etape 4) et installe le  
[https://docs.microsoft.com/fr-fr/windows/wsl/install-manual](https://docs.microsoft.com/fr-fr/windows/wsl/install-manual) 

Puis, sur Docker, cliquer sur "Restart" après l'installation du package.

- dbeaver  
    [https://dbeaver.io/download](https://dbeaver.io/download) 


# 2 - Configuration
## **Configurer VSCODE**

1. Créer un répertoire nommé "git" sur votre PC,  
    _par exemple : C:\Users\qlebot\git_
    
2. Créer une clé ssh et l'ajouter à devops :  
    ouvrez un git-bash et taper la commande  
    `$ ssh-keygen -t rsa-sha2-512`  
    Validez toutes les étapes en appuyant plusieurs fois sur entré.  
    Un fois la clé générée copier la dans le presse-papier avec la commande suivante  
    `$ clip < ~/.ssh/id_rsa.pub`  
    Coller la clé ssh dans la partie SSH publickey de devops  
 ![[Pasted image 20250930154911.png]]
3. Récupérer le plugin vscode FCAD-IOT-Plugin sur devops, pour cela via l'explorateur Windows allez dans le répertoire GIT précédemment créé, faites un clique droit et ouvrir git bash, tapez alors la commande suivante :  
    `$ git clone git@ssh.dev.azure.com:v3/FCAD-IoT/Tech/Tool_VsCode`
	
4. Créer un token API dans Devops  
    Dans le menu juste au dessus de SSH public keys, cliquez sur Personnal access tokens  
    Créer un nouveau token avec un niveau _full access_.
    
5. Installer l'extension  
    Ouvrez dans vscode le répertoire de l'extension  
    Faire un clique droit sur le build de l'extension : project-helper-1.X.X.vsix  
    et choisir installer l'extension  
![[Pasted image 20250930161328.png]]
![[Pasted image 20250930161343.png]]
6. Renseignez les options de l'extension  
    dans vscode ouvrez les paramètres en faisant `CTRL` `MAJ` `P` et filtrer en tapant Préférences, Ouvrir les paramètres utilisateur...
    

![[Pasted image 20250930162639.png]]

Renseignez les champs suivants avec les informations précédemment créé :

![[Pasted image 20250930163119.png]]

**Configurer Docker**  
Après avoir installé docker, nous avons besoin de spécifier notre registry privé d'images docker, nous utilisons pour cela harbor ([https://iot.4cad.fr/harbor/](https://iot.4cad.fr/harbor/) )

1. Allez dans les options de docker et dans la partie Docker Engine ajouter la partie "insecure-registries" avec l'adresse de notre registry.  
  ![[Pasted image 20251001112556.png]]
    
2. Créer la connexion entre harbor et docker  
    Ouvrez un terminal et taper la commande suivante :  
    `$ docker login iot.4cad.fr`  
    Utilisez le login password fourni pour cette partie
    
3. Pour que "insecure-registries" soit pris en compte, et pour éviter les erreurs de certificat:
![[Pasted image 20251001112610.png]]

Dans Docker Desktop -> Setting -> General: Décocher le checkbox "Use containered for pulling ansd storing images" ensuite "Apply", ensuite redémarrer votre PC.

![[Pasted image 20251001112625.png]]  
**Démarrer un thingworx localement**  
Vous allez créer une nouveau projet dans votre emplacement GIT directement depuis l'extension vscode  
Commencez par accéder au plugin 4cad dans vscode avec un `CTRL` `MAJ` `P`  
Commencez à taper FCAD et sélectionnez "Créer un nouveau projet localement" :  
![[Pasted image 20251001112653.png]]

Lire et renseigner les éléments demandés, vous pouvez commencer avec un TWX 9.1, lors de la sélection des docker-compose n'oublier pas de cocher la case.

![[Pasted image 20251001112702.png]]

A la fin de la procédure vscode va s'ouvrir à l'emplacement du projet.

Depuis le terminal de vscode lancer la création du container avec le commande suivante :  
`$ docker-compose -f 01-Base\ install/docker-compose-postgres.yml up -d`

Si cette commande ne fonctionne pas, alors créez un sous dossier de '01-Base install' nommé "TWX{version}".  
Dans ce répertoire, copier le yml 'docker-compose-postgres.yml' (situé dans le dossier "01-Base install") et renommé le en "docker-compose.yml"  
Aller dans le répertoire TWX{version} et réaliser la commande suivante :  
`$ docker-compose up -d`

Dans la version 9.3 de thingworx, en cas d'erreur dans la construction du container **twx93-security-cli-1** il faudra commenter cette ligne `LS_PASSWORD: ''` dans le docker-compose.yml et relancer la commande de docker compose up

**Mettre à jour Thingworx avec la version 9.7.1**  
Editer le fichier docker-compose.yml:

1. Changer la version de l'image au niveau "postgresql-int"  
    ![[Pasted image 20251001150943.png]]
    
2. Changer la version de l'image au niveau "platform"  
    ![[Pasted image 20251001150951.png]]
    
3. Pour éviter la notification sur le CSP:  
    ![[Pasted image 20251001150958.png]]
    
    Ajouter la requête suivante: "ENABLE_CONTENT_SECURITY_POLICY_FILTER=true", au niveau la variable "environment" sous la section "platform"
    
![[Pasted image 20251001151008.png]]

4. Dans votre répertoire d'installation de Thingworx (01-Base Install ou 01 - Base Install/TWX7), exécuter docker-compose:  
    `$docker-compose up -d`
    
5. Vérifier votre version de Thingworx
    **/!\ Démarrer ThingWorx**

![[Pasted image 20251001151032.png]]  
Récupérer et installer la license Thingworx  
Afin d'obtenir une licence depuis le site de PTC, il est nécessaire de récupérer l'instance Id du serveur Thingworx fraîchement créé. Il est possible de l'obtenir de deux manières, soit depuis le composer depuis le Subsystems et LicensingSubsystem en appelant le service **GetInstanceId()**, soit dans les ApplicationLogs au démarrage du serveur.  
`/01-Base install/TWX91 pgdb/Thingworx/ThingworxStorage/logs/ApplicationLog.log`

![[Pasted image 20251001163036.png]]

Une fois l'instance ID en votre possession rendez-vous sur le site PTC suivant :  
[https://support.ptc.com/apps/licensePortal/auth/ssl/index](https://support.ptc.com/apps/licensePortal/auth/ssl/index) 

Dans la partie Thingworx, renseigner la version du produit et l'instance ID. Patientez ensuite le temps que la licence soit généré, environ 2min.  
![[Pasted image 20251001163045.png]]

Allez ensuite sur la partie "license repository"  
![[Pasted image 20251001163054.png]]  
Rafraîchissez la page jusqu'à ce que la ligne correspondant à votre licence apparaisse, vous pouvez ensuite télécharger le fichier.

Placez le fichier à l'emplacement suivant :  
`/01-Base install/TWX91/Thingworx/ThingworxPlatform`  
et nommez le license_capability_response.bin, redémarrer le serveur ou appelez le service dans Subsystems et LicensingSubsystem **AcquireLicense()**

Depuis le navigateur chrome vous pouvez vous rendre sur le composer de Thingworx  
[http://localhost:8080/Thingworx](http://localhost:8080/Thingworx)   
Utilisez le login password :  
Administrator 4cadiotpassword

**Découvrir THINGWORX**  
Vous débutez avec Thingworx, découvrez comment démarrer avec les learning path PTC.  
[https://community.ptc.com/t5/IoT-Tips/ThingWorx-Learning-Paths/ta-p/841623](https://community.ptc.com/t5/IoT-Tips/ThingWorx-Learning-Paths/ta-p/841623) 

[https://community.ptc.com/t5/IoT-Tips/tkb-p/tkb_iottips](https://community.ptc.com/t5/IoT-Tips/tkb-p/tkb_iottips) 

[https://community.ptc.com/t5/IoT-Tips/Basic-Mashup-Widgets-Guide-Part-1/ta-p/808958](https://community.ptc.com/t5/IoT-Tips/Basic-Mashup-Widgets-Guide-Part-1/ta-p/808958) 

[https://community.ptc.com/t5/IoT-Tips/Create-A-Mashup-Widget-Extension-Part-1/ta-p/830911](https://community.ptc.com/t5/IoT-Tips/Create-A-Mashup-Widget-Extension-Part-1/ta-p/830911) 

[https://learningconnector.ptc.com/search/all?keyword=Security and Permissions&technology=IoT&product=ThingWorx](https://learningconnector.ptc.com/search/all?keyword=Security%20and%20Permissions&technology=IoT&product=ThingWorx) 

Liens recommandés (Liens morts, il faut retrouver les bons)  
[https://developer.thingworx.com/en/resources/learning-paths/getting-started-on-thingworx-platform](https://developer.thingworx.com/en/resources/learning-paths/getting-started-on-thingworx-platform)   
[https://developer.thingworx.com/en/resources/guides/video-guide-get-started-twx-iot](https://developer.thingworx.com/en/resources/guides/video-guide-get-started-twx-iot)   
[https://developer.thingworx.com/en/resources/guides/thingworx-foundation-quickstart](https://developer.thingworx.com/en/resources/guides/thingworx-foundation-quickstart)   
[https://developer.thingworx.com/en/resources/guides/basic-mashup-widgets](https://developer.thingworx.com/en/resources/guides/basic-mashup-widgets)   
[https://developer.thingworx.com/en/resources/guides/eclipse-plugin-thingworx-extension-development-tutorial](https://developer.thingworx.com/en/resources/guides/eclipse-plugin-thingworx-extension-development-tutorial)   
[https://developer.thingworx.com/en/resources/guides/create-mashup-widget-extension](https://developer.thingworx.com/en/resources/guides/create-mashup-widget-extension) 

**Découvrir le SystemDesign**  
[https://systemdesign01.4cadiot.com/Thingworx](https://systemdesign01.4cadiot.com/Thingworx)   
[https://systemdesign02.4cadiot.com/Thingworx](https://systemdesign02.4cadiot.com/Thingworx)   
Administrator 4cadiotpassword