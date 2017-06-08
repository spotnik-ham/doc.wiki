### Documentation de Hot-Spotnik V1.0!

Le Hot-Spotnik est un hot-spot radio amateur qui permets d'interconnecter différents systèmes radio entre eux.
En analogique. 3 protocoles sont supporté EchoLink , Free Radio Network et SvxReflector.
EchoLink est le plus ancien, il utilise le codec GSM , Free Radio Network utilise du Speex , et enfin SvxReflector utilise de l'opus.

le coeur du Système est SvxLink qui permets une multitudes de modules et de fonctionnalité , cela va du point d'accès "radio" au relais offrant une foule possibilités.

pourquoi le nom Hot-Spotnik ? c'est venu d'un délire entre mon fils Sonny , développeur de l'application GUI , et moi spot - spoutnik = spotnik ;)

Le hot-Spotnik version 1.0 est constitué d'un OrangePi 0 , d'une interface de ma conception et a été simplifié a l’extrême dans sa configuration , quelques paramètres à rentrer comme l'indicatif , le type de détection pour la réception , le mot de passe EchoLink , une adresse mail et son mot de passe pour le moniteur de propagation et c'est a peu près tout.

## Chapitre 1/ configuration de base

3 options:
### 1/ Se connecter sur la box à l'aide d'un cordon Ethernet
l'avantage de cette solution c'est que l'adresse IP est connue puisque qu'elle est statique 
il faut installer un client SSH sur le pc du bureau pour pouvoir se "connecter" à Hot-Spotnik sur l'adresse 192.168.0.6 (freebox) ou 192.168.16 (orange , bouygues , sfr) 
une fois connecté en root un écran noir apparaît et vous demande le "password" c'est le mot de passe : spotnik

la première chose à faire est de lancer le menu qui permets de configurer tout le hot-spotnik la commande est "spotnik" sans les guillemets 

un écran bleu permets de sélectionner à l'aide des flèches du clavier l'opération que vous souhaiter réaliser.
les 4 premiers choix permettent de re démarrer le hot-spotnik sur un des 4 "réseau" disponibles
le 5 ème choix permets de voir le système tourner dans une console.
mais avant cela il faut le configurer !

les choix 6 et 7 permettent de configurer le réseau en Wifi soit via le Smartphone, j'y reviendrais soit en wifi.

le choix 8 permets de régler la sortie audio l'entrée venant du TX se règle avec le bouton "volume" du TX 

les choix de 9 à 13 permettent de configurer les différents mode de fonctionnement , rassurez vous tout est pré défini , il y a très peu de paramètres a rentrer dans les fichiers.
 
les fichiers svxlink.xxx un seul paramètre est a modifié pour un fonctionnement de base , il s'agit de VOTRE indicatif que vous allez trouver dans les 4 fichiers svxlink.echo, svxlink.rrf,svxlink.frn,svxlink.fon
il suffit de remplacer F5XYZ par votre indicatif. de faire F2 pour enregistrer et F10 pour revenir au menu .
c'est un éditeur tout simple comme n'importe lequel...

```
##### Mettez votre CALL ##

CALLSIGN=F5XYZ

##########################
```
une fois ces configurations de base faite votre système est opérationnel! sur le RRF & le FON. Pour Echolink il faut en plus configurer le ModuleEchoLink.conf, choix 13 avec votre "indicatif", mot de passe Echolink, le choix d'un proxy doit également être fait si vous utilisez un Smartphone ou n'ouvrez pas les ports 5200 en tcp et 5198-5199 en udp sur la box( a finir d'écrire )


### 2/ Configuration via le téléphone:
la même configuration peut être faite depuis un smartphone, il faut pour cela installer un client SSH comme "Juice SSH" et je vous conseille aussi un scanner de réseau comme "IP Tools" disponible sur le play store et que votre téléphone soit relié en wifi à la box.

### 3/ configuration du Wifi mobile sur le Smartphone, Partage de Connexion :
Sur le téléphone allez sur la configuration du partage de connexion, je vous conseille l'application "Portable Wifi Hotspot" disponible également sur le play store il FAUT configurer le SSID en "SPOTNIK" en MAJUSCULE et la clef wpa/psk en "0000000000"  c'est a dire 10 x 0. La connexion sera donc automatique si ce réseau est disponible et à portée. On peu l'activer également via le menu choix 6 ou encore en DTMF depuis un talkie , pour cela il faut envoyer la séquence "94#" depuis le talkie.

### 4/ configuration d'un autre wifi ou autre réseau Ethernet:
pour cela utilisé le choix 7 du menu , vous arriver dans "nmtui" qui est l'interface "dialog" en mode console du Network Manager , il faut choisir "Activate a connexion" la liste des connexion disponible s'affiche , il suffit de clicker sur le réseau wifi et de rentrer la clef, et de choisir "activate" dans le menu.

### 5/ Choisissez ensuite le "réseaux radio" à activer:
RRF(1), FON(2) FRN(3) ou EchoLink(4) dans le menu.
pour les réseaux, EchoLink ou Free Radio Network, (3 & 4) ils nécessitent une configuration un peu plus poussé qui sera abordé dans le chapitre "Configuration Avancé", rassurez vous ce n'est pas insurmontable. Elles seront automatisés dans la version 1.1 du Hot-Spotnik.

## Chaptire 2 / Utilisation courante:
3 cas de figure : par le menu en mode console, via la radio en DTMF, par l'application Web ou téléphone.

### 1/ via le menu
l'usage le plus fréquent est le changement de réseaux , cela se fait simplement dans le menu , choix 1,2,3 ou 4.
la visualisation du système en fonctionnement se fait par le choix 5 et permets également de passer un certain nombre de commandes au programme comme les "DTMF" expliqué plus bas.

### 2/ via la radio en DTMF: 
les choix principaux sont disponible via une séquence DTMF résumé ci-dessous:

* 93# : Annonce l'adresse IP du spotnik via la radio
* 94# : force la connexion au Wifi "SPOTNIK" du smartphone 
* 95# : re démarre le Network manager en cas de soucis
* 96# : relance Hot-Spotnik sur le Réseau des Répéteurs Francophones
* 97# : relance Hot-Spotnik sur le Réseau French Open Network
* 98# : relance Hot-Spotnik sur le Free Radio Network
* 99# : relance Hot-Spotnik sur le Réseau EchoLink
----------------
les autres commandes DTMF utiles :
* *51# : lit la météo aéronautique ,l'aéroport se configure dans /etc/spotnik/ModuleMetarInfo.conf
* 0#   : aide 

* ``` #    : quite le module actif , par defaut c'est le "moniteur de propagation"```
* 10#  : Active le "moniteur de propagation"
* 1#   : Active le "module perroquet"
* 2#   : Active le "module Echolink" ( seulement dans réseau EchoLink )

Pour les autres commandes reportez vous à la documentation de SvxLink.

### 3/ Via l'interface Web ou le Smartphone.
  

  

 

