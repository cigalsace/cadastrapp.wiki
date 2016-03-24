Ce document décrit les fonctions accessibles à un administrateur.

## Installation

Ce module est composé de deux parties, un partie cliente dont le guide d'installation est disponible ici 

https://github.com/GFI-Informatique/addons/blob/dev/cadastrapp/README.md

Et une partie serveur dont le guide d'installation est diponible ici.

https://github.com/GFI-Informatique/cadastrapp/blob/master/cadastrapp/README.md

Cette application a été développé sous la forme d'un addon + une webapp pour la version 15.06 de Georchestra.

L'installation de la base de données est expliqué ici 
https://github.com/GFI-Informatique/cadastrapp/blob/master/script/README.md


## Configuration

L'addon va chercher sa configuration dans deux endroits distincts, le GEOR_custom.js et une service de configuration venant de la web application.

Le GEOR_custom.js est détaillé dans le readme.md de l'addon.


#### webapp

L'application permet de filter les profils sur deux types de filtre.
Un filtre sur les droits CNIL avec deux niveaux et un filtre géographique

##### Niveaux de droits

Anonyme : Accès aux infos publiques sur les parcelles

CNIL1 : Anonyme + Visibilité des noms de propriétaires

CNIL2 : CNIL1 + Visibilité des données de taxation

##### Gestion des droits géographiques

La mise en place du filtre géographique est disponible ici 

https://github.com/GFI-Informatique/cadastrapp/blob/master/script/commun/user/README.md

## Purge

Les fichiers générés par l'application sont déposé dans le répertoire 'tempFolder' paramétré dans le fichier cadastrapp.properties.
Ces fichiers sont supprimés à chaque redémarrage de le JVM. 
Ces fichiers peuvent aussi être purgé à la main, ou par un script que vous pouvez créer.
