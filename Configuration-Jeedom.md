La configuration de Jeedom nécessite 2 plugins : Thermostat et Script
La configuration de Jeedom se fait en 2 étapes : 
* Création du thermostat
* Création du script
* Configuration du thermostat
# Création du thermostat
Créer un objet thermostat. Cet objet thermostat doit avoir 3 modes : Confort, Eco et Hors gel. Vous pouvez définir les températures de consigne que vous souhaitez pour ces modes.
# Création du script
Créer un objet script. Dans cet objet script, créer une commande avec la configuration suivante : 
* Type script = Script
* Type = Action | Défaut
* Requête : Créer un nouveau script et y copier le fichier [ERS_jeedom.py](https://github.com/ChristopheHD/frisquet-arduino/blob/main/ERS_jeedom.py)
* Requête : Modifier l'appel du script en lui passant en paramètre la puissance du thermostat et le mode du thermostat (Exemple : `/var/www/html/plugins/script/data/ERS.py #[Maison][Thermostat][Puissance]# #[Maison][Thermostat][Mode]#`)

# Configuration du Thermostat
Dans l'objet thermostat, il faut réaliser la configuration spécifique suivante : 
* Onglet Actions, rajouter les actions de chauffage et d'arrêt, ces actions doivent appeler la commande du script précédemment réalisé
* Onglet Avancée, rajouter un cron de répétition de commande toutes les 5 minutes
* Onglet Avancée, configurer le cycle sur 15 minutes
* Onglet Avancée, activer le PID et l'auto-apprentissage