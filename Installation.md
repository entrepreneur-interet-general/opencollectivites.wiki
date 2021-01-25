# Installation
Ce document décrit la procédure intégrale d'installation d'Open Collectivités sur un serveur Ubuntu 18.04 LTS

## Paramétrage initial du serveur
- Installer les paquets de base
    - `sudo apt install python3-dev postgresql libpq-dev`
    - `python3 -m pip install pipenv`
- [Installer Postgresql et Postgis](https://computingforgeeks.com/how-to-install-postgis-on-ubuntu-debian/)

## Installer la base Aspic
- Cf documentation dédiée

## Installer le backend
- Cf. [documentation d'installation du backend](https://github.com/entrepreneur-interet-general/opencollectivites/blob/main/README.md)

## Installer le frontend
- Cf. [documentation d'installtion du frontend](https://github.com/entrepreneur-interet-general/opencollectivites-front)