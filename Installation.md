Les pages suivantes expliquent comment utiliser les différents codes qui se trouvent dans ce github afin de piloter sa chaudière Frisquet compatible Eco Radio System avec un système domotique.

Voici les grandes étapes à réaliser : 
1. Construire ou récupérer un RFLink
2. Récupérer l'identifiant du thermostat d'origine
3. Configurer le RFLink
4. Configurer la box domotique
# Construire ou récupérer un RFLink
Pour obtenir un RFlink 433.42 Mhz, vous pouvez : 
* en acheter un en kit : [NODO Shop](https://www.nodo-shop.nl/en/rflink-/195-rflink-43342-somfy-rts-arduino-antenne-usb-cable.html)
* en acheter un déjà fait sur le bon coin
* en construire un vous-même ([tutoriel en français](https://easydomoticz.com/rflink-un-module-433mhz-arduino-mega-partie-1-le-materiel/))

Attention, le module RFLink doit être en 433.42 MHz (433.425 MHz) précisément, ce qui n'est pas la fréquence la plus courante dans cette bande. En particulier, un module en 433.92 MHz ne conviendra pas !
# Récupérer l'identifiant du thermostat d'origine
Brancher le RFLink à un ordinateur.
Installer le logiciel Arduino IDE sur l'ordinateur et le lancer. Les actions suivantes doivent être réalisées au travers de ce logiciel
* Ouvrir le fichier [frisquet-ERS-decode](https://github.com/ChristopheHD/frisquet-arduino/blob/main/frisquet-ERS-decode/frisquet-ERS-decode.ino) (ou [frisquet-ERS-decode-transceiver](https://github.com/ChristopheHD/frisquet-arduino/blob/main/frisquet-ERS-decode/frisquet-ERS-decode-transceiver.ino) si vous avez achetez le kit Nodo).
* Compiler et charger le fichier dans l'Arduino (CTRL+U).
* Ouvrir le moniteur série et régler la vitesse sur 57600.
* Changer la consigne sur le thermostat d'origine pour provoquer l'émission d'une trame.
Les trames du thermostat d'origine s'affichage sur le moniteur série et permettent de récupérer l'identifiant du thermostat. Bien noter l'identifiant pour la partie suivante du tutoriel.
# Configurer le RFLink
Les actions suivantes doivent être réalisées dans le logiciel Arduino IDE.
* Installer la bibliothèque SerialTerminal
* Ouvrir le fichier [frisquet-ERS-command](https://github.com/ChristopheHD/frisquet-arduino/blob/main/frisquet-ERS-command/frisquet-ERS-command.ino) (ou [frisquet-ERS-command-transceiver](https://github.com/ChristopheHD/frisquet-arduino/blob/main/frisquet-ERS-command/frisquet-ERS-command-transceiver.ino) si vous avez acheter le kit Nodo).
* A la 9ème ligne du fichier, remplacer la partie "0x7E, 0xFF, 0xFF" par l'identifiant de votre chaudière
* Compiler et charger le fichier dans l'Arduino (CTRL+U)

Tester en réalisant les opérations suivantes :
* Ouvrir le moniteur série et régler la vitesse sur 57600.
* Dans le moniteur série, taper la commande suivante : `ERS 3 30`
* La chaudière doit démarrer et réguler la température de l'eau à 30 degrés
# Configurer la box domotique
## Jeedom
La configuration de Jeedom nécessite 2 plugins : Thermostat et Script
La configuration de Jeedom se fait en 2 étapes : 
* Création du thermostat
* Création du script
* Configuration du thermostat
### Création du thermostat
Créer un objet thermostat. Cet objet thermostat doit avoir 3 modes : Confort, Eco et Hors gel. Vous pouvez définir les températures de consigne que vous souhaitez pour ces modes.
### Création du script
Créer un objet script. Dans cet objet script, créer une commande avec la configuration suivante : 
* Type script = Script
* Type = Action | Défaut
* Requête : Créer un nouveau script et y copier le fichier [ERS.py](https://github.com/ChristopheHD/frisquet-arduino/blob/main/ERS.py)
* Requête : Modifier l'appel du script en lui passant en paramètre la puissance du thermostat et le mode du thermostat (Exemple : `/var/www/html/plugins/script/data/ERS.py #[Maison][Thermostat][Puissance]# #[Maison][Thermostat][Mode]#`)

Il faut ensuite modifier le script pour le connecter à votre RFLink. Pour cela : 
* Brancher le RFLink à la box Jeedom
* En ligne de commande sur la box, faire `lsusb -l`
* Récupérer l'identifiant du RFLink de type `/dev/ttyXXXX` en lançant une des commandes suivantes :
** `lsusb -l`
** `#!/bin/bash

for sysdevpath in $(find /sys/bus/usb/devices/usb*/ -name dev); do
    (
        syspath="${sysdevpath%/dev}"
        devname="$(udevadm info -q name -p $syspath)"
        [[ "$devname" == "bus/"* ]] && exit
        eval "$(udevadm info -q property --export -p $syspath)"
        [[ -z "$ID_SERIAL" ]] && exit
        echo "/dev/$devname - $ID_SERIAL"
    )
done`
* Retourner dans l'objet script et modifier la ligne 17 du script pour y mettre le bon identifiant du RFLink
### Configuration du Thermostat
Dans l'objet thermostat, il faut réaliser la configuration spécifique suivante : 
* Onglet Actions, rajouter les actions de chauffage et d'arrêt, ces actions doivent appeler la commande du script précédemment réalisé
* Onglet Avancée, rajouter un cron de répétition de commande toutes les 5 minutes
* Onglet Avancée, configurer le cycle sur 15 minutes
* Onglet Avancée, activer le PID et l'auto-apprentissage