# Bienvenue sur le wiki xPLChrono

xPLChrono est un daemon/service xPL, fonctionnant sous Windows ou Linux, et qui compte le temps pendant lequel un élément du réseau xPL est actif. 
Les temps fournis par le daemon peuvent être en heures ou minutes ou secondes. Le comptage peut être remis à zéro à intervalle régulier.

Pour plus d'information sur le protocole xPL, consulter [Wikipédia](http://fr.wikipedia.org/wiki/XPL_(protocole)) ou le site du [projet xPL](http://xplproject.org.uk/).

## Exemples d'utilisation
* Si le réseau xPL est capable d'envoyer des évènements "chaudière allumée" et "chaudière éteinte", ce daemon enverra sur le réseau xPL des messages indiquant combien de temps la chaudière a été allumée.
* Si la filtration de la piscine n'est pas déclenchée sur des horaires fixes, il sera possible de couper la filtration au bout de 3 heures (par exemple) en s'appuyant sur les informations fournis par ce daemon.

## Installation
>Si la machine héberge plusieurs services xPL, il faut installer un HubxPL et s'assurer qu'il démarre en premier.

### Sous Windows
Le service Windows embarque son système d'installation en tant que service. Une fois copié dans le dossier C:\Program Files\Fragxpl, il faut taper dans une invite de commande en mode administrateur :

    c:
    cd "Program Files\Fragxpl"
    xPLChrono /install
    exit

Le service est alors inscrit dans le gestionnaire de service de Windows. Il faut maintenant le démarrer. Pour cela cliquer sur `Démarrer -> Panneau de configuration -> Outils d'administration -> Services`, le sélectionner dans la liste, puis cliquer sur Démarrer. Eventuellement fixer le type de démarrage sur automatique pour que le service se lance au démarrage de la machine.

Il est aussi possible de tester le service sans l'installer avec la ligne de commande `xPLChrono -Console`

Pour désinstaller le service taper la ligne de commande `xPLChrono -Remove`

### Sous Linux
Une fois copié dans le dossier /home/fragxpl, le daemon peut être lancé avec la commande `./xPLChrono -console`.

Il gère aussi les paramètres -start, -stop et -restart ce qui lui permet de s'intégrer facilement dans les divers systèmes de démarrage de daemon sous Linux.

## Utilisation
La première étape consiste à définir les compteurs. Ces derniers sont possèdent 6 propriétés :
 - configname : Le nom du compteur
 - source : Le nom du device à observer, sous la forme Vendor-Device.Instance:ID.
 - unit : L'unité du compteur (HOUR/MINUTE/SECONDE)
 - resetperiod : Au bout de combien de temps faut-il le remettre à zéro (facultatif)
 - resetunit : L'unité pour le temps de remise à zéro (MINUTE/HOUR/DAY/MONTH/YEAR).
 - savevalue : Mettre à 1 pour stocker la valeur du compteur sur le disque.

Exemple : 
 - configname = Sauna
 - source = fragxpl-onewire.sauna:chauffage.
 - unit = HOUR
 - resetperiod = 1
 - resetunit = MONTH
 - savevalue = 0

Ce compteur permet de savoir combien d'heure le sauna à chauffé sur le mois en cours.
Tant que le sauna est en chauffe, le deamon va envoyer des messages xPL sensor.basic de type count en précisant la valeur current (le temps de chauffe cumulé sur le mois) et la valeur units (l'unité).

## Paramétrage du daemon
Le paramétrage du daemon se fait : 
 - soit par message xPL de classe config
 - soit en utilisant le site de démonstration du [projet xPLWebApi] (https://github.com/FragJage/xPLWebApi)
 - soit en éditant le fichier de configuration. 

Pour plus de détails sur les différentes options consulter le chapitre Classe xPLDevCfg de [la page stockage des paramètres du wiki de la librairie C++ xPLLib](https://github.com/FragJage/xPLLib/wiki/Stockage-des-param%C3%A8tres).

## Paramétrage des compteurs
Le paramétrage des compteurs se fait : 
 - soit par message xPL de classe advanceconfig, plus de détails sur cette classe sur le [wiki de la librairie C++ xPLLib](https://github.com/FragJage/xPLLib/wiki).
 - soit en utilisant le site de démonstration du [projet xPLWebApi] (https://github.com/FragJage/xPLWebApi)
 - soit en éditant le fichier de configuration

Pour le fichier de configuration, il suffit de créer une nouvelle section par compteur, le nom de la section étant le nom du compteur et de renseigner les 5 propriétés :  source, unit, resetperiod, resetunit, savevalue.
Exemple :

    [Sauna]
    source = fragxpl-onewire.sauna:chauffage.
    unit = HOUR
    resetperiod = 1
    resetunit = MONTH
    savevalue = 0

Pour plus d'informations consulter [la page stockage des paramètres du wiki de la librairie C++ xPLLib](https://github.com/FragJage/xPLLib/wiki/Stockage-des-param%C3%A8tres).

## Messages xPL supportés
### Messages sortant
 - hbeat.app, hbeat.end
 - config.app, config.list, config.current
 - advanceconfig.list, advanceconfig.current (plus de détails sur cette classe sur le [wiki de la librairie C++ xPLLib](https://github.com/FragJage/xPLLib/wiki))
 - sensor.basic (device type : count) 

### Messages entrant
 - hbeat.request
 - config.list, config.response, config.current
 - advanceconfig.list, advanceconfig.current
 - sensor.request (device type : count)
