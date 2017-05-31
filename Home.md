### Documentation de Hot-Spotnik V1.0!

Le Hot-Spotnik est un hot-spot radio amateur qui permets d'interconnecter différents systèmes radio entre eux.
En analogique. 3 protocoles sont supporté EchoLink , Free Radio Network et SvxReflector.
EchoLink est le plus ancien, il utilise le codec GSM , Free Radio Network utilise du Speex , et enfin SvxReflector utilise de l'opus.

le coeur du Système est SvxLink qui permets une multitudes de modules et de fonctionnalité , cela va du point d'accès "radio" au relais offrant une foule possibilités.

pourquoi le nom Hot-Spotnik ? c'est venu d'un délire entre mon fils Sonny , développeur de l'application GUI , et moi spot - spoutnik = spotnik ;)

Le hot-Spotnik version 1.0 est constitué d'un OrangePi 0 , d'une interface de ma conception et a été simplifié a l'extrème dans sa configuration , quelques paramètres a rentrer comme l'indicatif , le type de détection pour la réception , le mot de passe EchoLink , une adresse mail et son mot de passe pour le moniteur de propagation et c'est a peu près tout.

Chapitre 1/ configuration de base

3 options:
1/ se connecter sur la box a l'aide d'un cordon Ethernet
l'avantage de cette solution c'est que l'adresse IP est connue puisque qu'elle est statique 
il faut installer un client SSH sur le pc du bureau pour pouvoir se "connecter" à Hot-Spotnik sur l'adresse 192.168.0.6 (freebox) ou 192.168.16 (orange , bouygues , sfr) 
une fois connecté en root un écran noir apparaît et vous demande le "password" c'est le mot de passe : opi0

la première chose à faire est de lancer le menu qui permets de configurer tout le hot-spotnik la commande est "svx" sans les guillemets 

un écran bleu permets de sélectionner a l'aide des flèches du clavier l'opération que vous souhaiter réaliser .
  

 

