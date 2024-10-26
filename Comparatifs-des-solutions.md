Cette page liste les solutions de connexion à une chaudière Frisquet Eco Radio System en vue de sa domotisation.
# Connexion Contact Sec
Utiliser un module contact sec branché sur la sortir RIF5000 de la chaudière pour lui dire quand démarrer et s'arrêter.

Avantages :
* Simple à mettre en place
* Peu coûteux

Inconvénients :
* Pas de régulation de la température (sauf si autres détecteurs température externe et interne et programme par exemple LUA - simple à mettre en place)
# Connexion par remplacement d'Eco Radio System
Un module ESP32 ou Arduino est branché directement à la place de l'antenne de la chaudière afin de simuler les trames reçues du thermostat.

Avantages : 
* Régulation complète de la température

Inconvénients : 
* Compliqué à mettre en place
* Nécessite une alimentation pour le module choisi
* Nécessite la mise en place d'un protocole de communication avec le module ESP32 ou Arduino
# Connexion par simulation d'Eco Radio System
Un module RFLink simule les trames émises par le thermostat. L'implémentation de cette solution est décrite dans ce dépôt.

Avantages : 
* Régulation complète de la température
* Connexion sans-fil

Inconvénients : 
* Compliqué à mettre en place
* Nécessite un RFLink dédié