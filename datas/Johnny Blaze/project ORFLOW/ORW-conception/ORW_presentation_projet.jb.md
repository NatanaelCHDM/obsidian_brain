12/01/2026



Objectif : je veux faire un programme qui rangera mes chansons mp3 sur mon téléphone, j'en ai plus de 600 mais qui sont mal nommées, j'ai des doublons et tout est dans le même dossier c'est impossible de retrouver quoi que ce soit comme chanson


Explication du nom : Orphlow c'est le mélange de Orpheus, dieu de la musique et de Flow pour le flux de musique

Inspiration : Deezer, Spotify



Principe 1 - initilialiser : je donne un path, il a explorer chaque dossier et dès qu'il tombe sur un fichier MP3, le orphlow récupère les métadonnées (auteur et titre, album si il y a), et il renomme le fichier selon une convention que j'aurais pré-établie, si il tombe sur des fichiers dont l'extension n'est pas MP3, ce sera mit dans un dossier appart, si jamais il y a des doublons qui apparaissent ils seront supprimés, puis rangera les fichiers par auteur

Principe 2 - expension : je donne un path de répertoire et un path d'extension, le path répertoire sera un dossier qui aura déjà été initialisé par orphlow, le path d'extension indiquera un chemin pour un dossier avec de nouvelles chansons qu'il faudra renommer selon la convention, puis ranger dans le path de répertoire

Principe 3 - playlists : il y aura un fichier txt qui répertorira les playlists sous forme de liste, la liste pourra être modifiée, orphlow ajoutera ou supprimera les chansons de la liste txt, l'idée c'est de faire une fonctionnalitée "playlist" qui ira chercher les chansons indiquées sur la liste pour les déplacer dans les dossiers respetifs aux playlists du fichier txt


Version 1 :
je veux créer une application ouvrable sur téléphone et sur ordinateur qui va pouvoir lire et traiter mes musiques en MP3, je veux une interface




à chaque fois qu'il y a un champ path, je veux qu'il y ai un bouton pour parcourir la machine sur laquelle je lance l'application, pour pouvoir sélectionner le dossier de mon choix directement

on va se concentrer sur l'onglet initialiser le dossier qui va traiter tous les fichiers du dossier, et il va renommer chaque fichier selon le standard en récupérant les métadonnées de chaque fichier MP3



- [ ] Description du projet
- [ ] Cahier des charges
- [ ] Les près-installs
- [ ] Le projet