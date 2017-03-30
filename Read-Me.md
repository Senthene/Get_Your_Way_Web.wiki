# Read Me - Find Your Way (Interface Web)


## Table des Matières

- [Introduction](#introduction)
- [Installation et démarrage de l'interface Web](#installation)
- [Utilisation](#utilisation)
- [A venir](#avenir)
- [License](#license)

## Introduction

Get Your Way est une application de "navigation" piétonne au sein d'un bâtiment. Elle permet au sein de ce dit bâtiment de se rendre d'un point A à un point B grâce à un algorithme de calcul de plus court chemin. Celui ci pourra être calculé en fonction de plusieurs critères liés à une préférence de trajet, une nécessité "d'handi-accessibilité", etc...

Cette solution se décompose en deux outils:
- Permet de renseigner son établissement sur la plateforme Get Your Way (insertion des plans, paramétrage, impression des QR code et indication de placement, etc...
- Application Mobile: Permet de retrouver son chemin au sein de l’établissement grâce aux flashes codes QR disposés dans les points clés du bâtiment.

## Installation et démarrage de l'interface WEB

Actuellement une version est disponible en ligne à cette adresse : http://getyourway.fr
Cette première version comporte la lecture d'une carte au format (DXF) généré par Autocad.
Cette lecture consiste à convertir ce fichier DXF en SVG. La conversion s’appuie sur une librairie nommée "dxf2svg2kicad" que nous exploitée et réadaptée à nos besoins.

La source de l'application mobile est disponible sur cet espace GIT.
Pour pouvoir la lancer, un device android est nécessaire.
Il existe tout de même la possibilité d'avoir accès à un émulateur, la solution la plus simple et efficace étant l'installation à partir de l'IDE Android Studio.


## Utilisation

L'utilisation de l'application est assez intuitive étant donnée qu'elle a été développée en prenant en compte les spécificité de l'utilisateur qui n'est pas forcément digital native.
La prise en main est simple et permet d'accéder à plusieurs fonctionnalités:
- Insertion d'un plan à partir de l'interface web
- Restitution du plan

## A venir

Comme précisé dans la partie "ISSUE" de cette branche GITHUB, certaines fonctionnalités n'on' pu être développées dans cette première version de l'application et devront être prise en charge lors de prochain déploiement.
Nous souhaitons interagir les donnéees converties dans l'interface web avec l'application smartphone.

## License

[Find your Way © BDC Corp.](../LICENSE)