# Bienvenue sur le wiki xPLChrono

xPLChrono est un daemon/service xPL, fonctionnant sous Windows ou Linux, et qui compte le temps pendant lequel un élément du réseau xPL est actif. 
Les temps fournis par le daemon peuvent être en heures ou minutes ou secondes. Le comptage peut être remis à zéro à intervalle régulier.

Pour plus d'information sur le protocole xPL, consulter [Wikipédia](http://fr.wikipedia.org/wiki/XPL_(protocole)) ou le site du [projet xPL](http://xplproject.org.uk/).

## Exemples d'utilisation
* Si le réseau xPL est capable d'envoyer des évènements "chaudière allumée" et "chaudière éteinte", ce daemon enverra sur le réseau xPL des messages indiquant combien de temps la chaudière a été allumée.
* Si la filtration de la piscine n'est pas déclenchée sur des horaires fixes, il sera possible de couper la filtration au bout de 3 heures (par exemple) en s'appuyant sur les informations fournis par ce daemon.

## Installation
>Si la machine héberge plusieurs services xPL, il faut installer un HubxPL et s'assurer qu'il démarre en premier.

>### Sous Windows
>Le service Windows embarque son système d'installation en tant que service. Une fois copié dans le dossier C:\Program Files\Fragxpl, il faut taper dans une invite de commande en mode administrateur :

    c:
    cd "Program Files\Fragxpl"
    xPLChrono /install
    exit

>Le service est alors inscrit dans le gestionnaire de service de Windows. Il faut maintenant le démarrer. Pour cela cliquer sur `Démarrer -> Panneau de configuration -> Outils d'administration -> Services`, le sélectionner dans la liste, puis cliquer sur Démarrer. Eventuellement fixer le type de démarrage sur automatique pour que le service se lance au démarrage de la machine.

>Il est aussi possible de tester le service sans l'installer avec la ligne de commande `xPLChrono -Console`

>Pour désinstaller le service taper la ligne de commande `xPLChrono -Remove`

>### Sous Linux
>Une fois copié dans le dossier /home/fragxpl, le daemon peut être lancé avec la commande `./xPLChrono -console`.

>Il gère aussi les paramètres -start, -stop et -restart ce qui lui permet de s'intégrer facilement dans les divers systèmes de démarrage de daemon sous Linux.

## Utilisation

## Paramétrage
BlaBlaBla
**Exemple de fichier**

## Messages xPL supportés
>BlaBlaBla
>### Messages standards
>### Configuration
>### Configuration avancée