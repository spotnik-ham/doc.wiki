### Documentation de Hot-Spotnik V1.0!

Le Hot-Spotnik est un hot-spot radio amateur qui permets d'interconnecter différents systèmes radio entre eux.
En analogique. 3 protocoles sont supporté EchoLink , Free Radio Network et SvxReflector.
EchoLink est le plus ancien, il utilise le codec GSM , Free Radio Network utilise du Speex , et enfin SvxReflector utilise de l'opus.

le coeur du Système est SvxLink qui permets une multitudes de modules et de fonctionnalité , cela va du point d'accès "radio" au relais offrant une foule possibilités.

pourquoi le nom Hot-Spotnik ? c'est venu d'un délire entre mon fils Sonny , développeur de l'application GUI , et moi spot - spoutnik = spotnik ;)

Le spotnik version 1.0 est constitué d'un OrangePi 0 , d'une interface de ma conception et a été simplifié a l’extrême dans sa configuration , quelques paramètres à rentrer comme l'indicatif , le type de détection pour la réception , le mot de passe EchoLink , une adresse mail et son mot de passe pour le moniteur de propagation et c'est a peu près tout.

## Chapitre 1/ configuration de base
Connecter le spotnik sur la box à l'aide d'un cordon Ethernet et allumé le tx du spotnik ainsi qu'un talkie à coté. Envoyer 93# en DTMF pour connaitre l'adresse IP qui sera lue par la radio , par exemple 192.168.0.11

l'avantage de cette solution c'est que l'adresse IP est lue par la radio et donc immédiatement connue.
Il est possible d'utilisez un scanner de port et de "chercher le spotnik" ce choix avancé n'est pas documenté ici reporter vous a la documentation du scanner de port.

3 options pour la configuration de base:
### 1/ La solution la plus simple:
se connecter sur l'adresse IP https://192.168.x.x avec un navigateur web, il faut passer outre le certificat dans le navigateur, ( utilisez la valeur lue par la radio !! )

Allez sur l'onglet configuration et remplissez les champs Indicatifs , mot de passe etc ...

### 2/ Méthode "Old School": 
il faut installer un client SSH sur le pc du bureau pour pouvoir se "connecter" à spotnik sur l'adresse IP lue précédemment. Une fois connecté en root, mot de passe un écran noir apparaît et vous demande le "password" c'est le mot de passe :  rentrez simplement "spotnik" sans les guillemets

la première chose à faire est de lancer le menu qui permets de configurer tout le spotnik la commande est "spotnik" ou "spot" sans les guillemets 

un écran bleu permets de sélectionner à l'aide des flèches du clavier l'opération que vous souhaiter réaliser.
les 4 premiers choix permettent de re démarrer le hot-spotnik sur un des 4 "réseau" disponibles
le 5 ème choix permets de voir le système tourner dans une console.
mais avant cela il faut le configurer !

les choix 6 et 7 permettent de configurer le réseau en Wifi soit via le Smartphone, j'y reviendrais, soit en wifi.

le choix 8 permets de régler la sortie audio l'entrée venant du TX se règle avec le bouton "volume" du TX 

les choix de 9 à 13 permettent de configurer les différents mode de fonctionnement , rassurez vous tout est pré défini , il y a très peu de paramètres a rentrer dans les fichiers.
 
les fichiers svxlink.xxx un seul paramètre est a modifié pour un fonctionnement de base , il s'agit de VOTRE indicatif que vous allez trouver dans les 4 fichiers svxlink.echo, svxlink.rrf,svxlink.frn,svxlink.fon
il suffit de remplacer F5XYZ par votre indicatif. de faire F2 pour enregistrer et F10 pour revenir au menu .
c'est un éditeur tout simple comme n'importe lequel...

CALLSIGN=F5XYZ

une fois ces configurations de base faite votre système est opérationnel! sur le RRF & le FON. Pour Echolink il faut en plus configurer le ModuleEchoLink.conf, choix 13 avec votre "indicatif", mot de passe Echolink, le choix d'un proxy doit également être fait si vous utilisez un Smartphone ou n'ouvrez pas les ports 5200 en tcp et 5198-5199 en udp sur la box, le choix (18) du menu permets de configurer le proxy en automatique, attention c'est relativement long.


### 3/ Configuration via le Smartphone:

**2 possibilités :**

 
**via usb :** connectez un câble usb entre le spotnik et le téléphone, l'avantage c'est que le téléphone est aussi rechargé via le spotnik, sur le téléphone activer le partage de connexion via USB, la connexion est direct entre les 2.
tapez comme précédemment "93#" pour connaitre l'adresse IP

reprenez les options 1 et 2 pour voir comment faire pour configurer le spotnik.
pour le choix "old school" un client SSH comme "Juice SSH" est un bon choix sur le smartphone.


**en wifi :** Tout d'abord , il faut configurer le "hotspot wifi" sur le Smartphone, Partage de Connexion :
Sur le téléphone allez sur la configuration du partage de connexion, je vous conseille l'application "Portable Wifi Hotspot" disponible également sur le play store il FAUT configurer le SSID en "SPOTNIK" en MAJUSCULE et la clef wpa/psk en "0000000000"  c'est a dire 10 x 0. La connexion sera donc automatique si ce réseau est disponible et à portée.
On l'active en envoyant la séquence "94#" depuis le talkie.
tapez comme précédemment "93#" pour connaitre l'adresse IP

reprenez les options 1 et 2 pour voir comment faire pour configurer le spotnik.
pour le choix "old school" un client SSH comme "Juice SSH" est un bon choix sur le smartphone.

### Configuration d'un autre wifi ou autre réseau Ethernet en mode console:
pour cela utilisé le choix 7 du menu , vous arriver dans "nmtui" qui est l'interface "dialog" en mode console du Network Manager, il faut choisir "Activate a connexion" la liste des connexion disponible s'affiche , il suffit de clicker sur le réseau wifi et de rentrer la clef, et de choisir "activate" dans le menu.

### Choisissez ensuite le "réseau radio" à activer:
RRF(1), FON(2) FRN(3) ou EchoLink(4) dans le menu.
pour le réseaux, EchoLink il faut aussi lancer le script (18) de récupération du proxy. Pour le Free Radio Network, (4) il nécessite une configuration manuelle. Elle sera automatisé dans la version 1.1 du spotnik.

## Chapitre 2 / Utilisation courante:
3 cas de figure : par le menu en mode console, via la radio en DTMF, par l'application Web ou téléphone.

### 1/ via le menu en ssh
l'usage le plus fréquent est le changement de réseaux , cela se fait simplement dans le menu , choix 1,2,3 ou 4.
la visualisation du système en fonctionnement se fait par le choix 5 et permets également de passer un certain nombre de commandes au programme comme les "DTMF" expliqué plus bas.

### 2/ via la radio en DTMF: 
les choix principaux sont disponible via une séquence DTMF résumé ci-dessous:

* 93# : Annonce l'adresse IP du spotnik via la radio
* 94# : force la connexion au point d'accès Wifi "SPOTNIK" du smartphone 
* 95# : re démarre le Network manager en cas de soucis
* 96# : relance le spotnik sur le Réseau des Répéteurs Francophones
* 97# : relance le spotnik sur le Réseau French Open Network
* 98# : relance le spotnik sur le Réseau Free Radio Network
* 99# : relance le spotnik sur le Réseau EchoLink
----------------
les autres commandes DTMF utiles :
* *51# : lit la météo aéronautique ,l'aéroport se configure dans /etc/spotnik/ModuleMetarInfo.conf
* 0#   : aide 
* ``` *    : donne les informations sur le spotnik ```

* ``` #    : quitte le module actif , par défaut c'est le "moniteur de propagation"```
* 10#  : Active le "moniteur de propagation"
* 1#   : Active le "module perroquet"
* 2#   : Active le "module Echolink" ( seulement dans réseau EchoLink )
* 5#   : Active le "module Metar Information" Info météo.
* 7#   : Active le "module FRN" ( seulement dans réseau FRN )

un aide mémoire est présent dans le menu "keypad" de l'application web. 
Pour les autres commandes reportez vous à la documentation de SvxLink.

### 3/ Via l'interface Web ou le Smartphone.
dans l'application "web" spotnik accessible l'onglet "keypad" vous permets de passer des commande pseudo DTMF au spotnik.



## Chapitre 3:
Un serveur "Web" tourne sur le spotnik , l'application est accessible via le port https du spotnik, c'est a dire une fois son adresse IP connue grâce à la commande 93# en DTMF, il faut taper https://192.168.X.X dans un navigateur, et passé outre le certificat de sécurité.

Le 1er ecran "home" montre le réseau qu'on utilise et dans le cas du FON ou RRF les station connecté via le protocole SvxReflector, il permets aussi de changer de réseau entre les 4 choix proposé actuellement ( RRF FON Free Radio Network et EchoLink )

le 2eme ecran "Keypad" permets de passer des commandes utiles au spotnik , comme les changements de réseau , la météo , forcer la connexion wifi au hotspot du smartphone ...

le 3eme ecran "Configuration" permets comme son nom l'indique de configurer votre spotnik , le mode de détection , l'indicatif , les mots de passe éventuels.

le 4eme ecran "status" permets de voir les éléments principaux du spotnik, adresse IP , température, mémoire utilisé etc ...

le 5eme ecran "Admin" permets de rebooter le spotnik , l’arrêter proprement ou de relancer SvxLink sur le réseau précédemment choisi. 
    

  
Pour commander des CI ou des interfaces Spotnik , c'est ici reportez vous a la page https://f5nlg.wordpress.com/2016/01/06/svx-boutique/ pour les descriptions.

<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
<input type="hidden" name="cmd" value="_s-xclick">
<input type="hidden" name="hosted_button_id" value="CJUKQEWC4NS7E">
<table>
<tr><td><input type="hidden" name="on0" value="options Spotnik">options Spotnik</td></tr><tr><td><select name="os0">
	<option value="CI seul">CI seul €5,70 EUR</option>
	<option value="kit interface beta">kit interface beta €16,70 EUR</option>
	<option value="kit interface delta">kit interface delta €36,70 EUR</option>
	<option value="interface beta monté">interface beta monté €26,70 EUR</option>
	<option value="interface delta monté">interface delta monté €51,70 EUR</option>
	<option value="spotnik Beta monté">spotnik Beta monté €70,00 EUR</option>
	<option value="spotnik Delta monté">spotnik Delta monté €90,00 EUR</option>
</select> </td></tr>
</table>
<input type="hidden" name="currency_code" value="EUR">
<input type="image" src="https://www.paypalobjects.com/fr_FR/FR/i/btn/btn_buynowCC_LG.gif" border="0" name="submit" alt="PayPal, le réflexe sécurité pour payer en ligne">
<img alt="" border="0" src="https://www.paypalobjects.com/fr_FR/i/scr/pixel.gif" width="1" height="1">
</form>

 

