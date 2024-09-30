La configuration de Home Assistant se fait en 3 étapes : 
* Configuration d'un service de pilotage de la chaudière
* Configuration d'une entrée de pilotage de la puissance de la chaudière
* Configuration d'un thermostat
# Service de pilotage de la chaudière
Le pilotage de la chaudière se base sur un script Python démarré grâce à l'intégration pyscript. Voici les étapes : 
* Installer [pyscript](https://github.com/custom-components/pyscript)
* Mettre le fichier [ERS_homeassistant.py](https://github.com/ChristopheHD/frisquet-arduino/blob/main/ERS_homeassistant.py) dans le dossier pyscript du dossier de configuration de Home Assistant

A ce stade de la configuration, la chaudière est pilotable en appelant le service pyscript.ers_set_temp auquel on passe en paramètre la puissance et le mode.
# Entrée de pilotage de la puissance
* Créer une entrée de type de nombre
* Créer une automatisation qui, toutes les 5 minutes, va appeler le service ers_set_temp

```
data:
  puissance: "{{ states('input_number.hydromotrix') }}"
  mode: "{{ state_attr('climate.thermostat', 'preset_mode') }}"
action: pyscript.ers_set_temp
```

# Thermostat
Il est possible d'utiliser n'importe quel thermostat de type PID. Je vous conseille le complexe mais puissant [Versatile Thermostat](https://github.com/jmcollin78/versatile_thermostat)
