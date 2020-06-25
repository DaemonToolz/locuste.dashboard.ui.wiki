# Wiki du Projet Locuste 

<img width="2629" alt="locuste-web-banner" src="https://user-images.githubusercontent.com/6602774/84285956-5b853500-ab3e-11ea-807d-862e7e9ee1b7.png">

## Utilisation
Initialement, ce projet a été développé et a été intégré sur une carte Raspberry Pi 4B+ avec Raspbian dans le cadre d'un prototypage. L'objectif est de pouvoir surveiller, contrôler et, éventuellement, faire fonctionner un ou plusieurs drones par le biais d'un navigateur web / PC externe (sans avoir besoin d'utiliser une manette avec une tablette bien spécifique). 

La centralisation permet de contrôler 1 à 4 drones de type PARROT / ANAFI (lien du SDK dans le readme.md) à partir d'une carte Raspberry Pi, voire d'un PC.

Les technologies associées sont : 
* RPC (migration vers gRPC prévue) et SocketIO
* Cartographie OSM (cartes locales)
* FFMPEG (devait être remplacé par gStreamer, mais cela aurait nécessité une recompilation d'OpenCV et de OLYMPE)

Etapes à venir : 
* Consolidation du code - passer les chemins d'accès en variables du appConfig.json
* Consolidation de la partie Automate après tests en conditions réelles (hors partie Gestionnaire de vol pour des raisons légales et pratiques)
* Correction de la partie Automate pour automatiser l'intégration de multiples drones (l'adresse 192.168.42.1 est commune à tous les drones ANAFI)

Technologies à venir : 
* NGINX Reverse Proxy
* Si export vers des ordinateurs plus puissants, création d'une version ZMQ de l'unité de contrôle et du gestionnaire de carte, associée des bases de type ArangoDB - pour la scalabiltié et une volonté de dockerisation
* Si dockerisation ou passage en cloud, RedHat OpenShift et Docker
* Si matériel plus puissant, bascule vers gStreamer avec une recompilation d'Olympe (et passage du format WebSocket à un format WebRTC + Protocle ICE, Dash-MPEG ou RTP avec du transcoding, voir Live555 ou NGINX Media-Based)

## Mode d'emploi 

### Installation et mise à jour
Voir [Outil de déploiement](https://github.com/DaemonToolz/locuste.dashboard.deploy/wiki)

### Diagnostiques
Voir [Outil de diagnostique](https://github.com/DaemonToolz/locuste.diagnostic.console/wiki)

### Indicateurs et icônes
TBD

### Lancement du projet intégral
TBD

### Application mobile / tablette 
Voir [Application mobile](https://github.com/DaemonToolz/locuste.dashboard.mobile/wiki)

### Benchmarks
Voir [Benchmarks](https://github.com/DaemonToolz/locuste.dashboard.ui/wiki/Benchmarks)

***

## Captures d'écran

![welcome](https://user-images.githubusercontent.com/6602774/82319729-667ef680-99d2-11ea-9565-fa509c285cb5.PNG)
![welcome-preview-details](https://user-images.githubusercontent.com/6602774/82319732-67178d00-99d2-11ea-95cb-5a702b9e8bde.PNG)
![SimulationMode](https://user-images.githubusercontent.com/6602774/82910530-060c2e00-9f6b-11ea-9747-e4247d55c7dd.PNG)
![welcome-preview-map](https://user-images.githubusercontent.com/6602774/82319733-67b02380-99d2-11ea-87dd-6e9a2c30e481.PNG)
![welcome-monitor-path](https://user-images.githubusercontent.com/6602774/82319731-67178d00-99d2-11ea-8b00-16ec6fb378e4.PNG)
![welcome-monitor-automata](https://user-images.githubusercontent.com/6602774/82323460-5ec25080-99d8-11ea-9c55-ff1d85aeac3c.PNG)
![city-map](https://user-images.githubusercontent.com/6602774/82319734-67b02380-99d2-11ea-9fad-856dc950efdf.PNG)
![drone-ctrl](https://user-images.githubusercontent.com/6602774/82319737-6848ba00-99d2-11ea-83a8-5776d83fe5fd.PNG)
![Params](https://user-images.githubusercontent.com/6602774/82910537-073d5b00-9f6b-11ea-8011-575824ac3567.PNG)
![ParamsAdv](https://user-images.githubusercontent.com/6602774/82910527-05739780-9f6b-11ea-829e-217bf854f4dd.PNG)
![tutorial](https://user-images.githubusercontent.com/6602774/82319727-65e66000-99d2-11ea-8f60-fd75fd65c773.PNG)
![identify](https://user-images.githubusercontent.com/6602774/82319738-6848ba00-99d2-11ea-8e1a-cef905973fec.PNG)
![HelpMe_1](https://user-images.githubusercontent.com/6602774/82910532-06a4c480-9f6b-11ea-9006-ee3682734b9f.PNG)
![HelpMe_2](https://user-images.githubusercontent.com/6602774/82910533-06a4c480-9f6b-11ea-94be-c5df2b618a60.PNG)
![HelpMe_3](https://user-images.githubusercontent.com/6602774/82910534-06a4c480-9f6b-11ea-8cc7-520a0a315820.PNG)
![HelpMe_4](https://user-images.githubusercontent.com/6602774/82910535-073d5b00-9f6b-11ea-9700-bd171d14c148.PNG)