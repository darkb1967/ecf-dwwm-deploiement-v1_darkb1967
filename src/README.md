# [MICRO API]

- Version : **1.3.17**
- Auteur: **Marcel Dubizou**
- Auteur: **Katniss Everdeen**
- Auteur: **Olivier Banor**
- License: **GNU Public License**

## Description des fonctionnalités

MICRO API est une application web qui nous aide dans le suivi des choses à faire

### Fonctionnalités principales

- Accéder à l'application via votre navigateur. L'adresse dépendra de votre configuration locale.
- Vous pouvez voir les choses "en cours" "à faire" et "terminé" 
- [http://localhost](http://localhost) Pour afficher tous les éléments
- [http://localhost/?id=1](http://localhost/?id=1) Pour afficher 1 seul élément (id valides = 1 ou 2 ou 3)

## Stack Technique

* **Frontend :** HTML 5
* **Backend :** PHP 8.4, Apache HTTP Server 2.4
* **Base de données :** fichier data.json

## Environnement d'exécution

Ce projet nécessite un environnement compatible avec les spécifications suivantes :

* **Serveur :** Apache 2.4
* **PHP :** 8.4 avec le module PDO_mysql activé
* **Base de données :** MariaDB 11.8.5

<div style="page-break-after:always;"></div>

## Installation & Démarrage

### Option 1 : Via Docker (Recommandé)

Ce projet est entièrement conteneurisé. Assurez-vous d'avoir Docker installé sur votre machine.

1. Clonez ce dépôt : ` git clone https://github.com/darkb1967/ecf-dwwm-deploiement-v1_darkb1967.git
`
2. Accédez au dossier : `cd ecf-dwwm-deploiement-v1_darkb1967`
3. Lancez l'environnement :
```bash
        docker build -t mon-app-php .
        docker run -d --name mon-php -p 80:80 mon-app-php
```

4. L'application sera accessible à l'adresse suivante : `http://localhost`

### Option 2 : Installation manuelle (Alternative)

*Si vous n'utilisez pas Docker, assurez-vous d'avoir un serveur local (type LAMP, WAMP ou MAMP) configuré avec les versions PHP.

**Lancement rapide de l'API pour la tester :** 

1. Clonez ce dépôt : ` git clone https://github.com/darkb1967/ecf-dwwm-deploiement-v1_darkb1967.git
`
2. Accédez au dossier : `cd ecf-dwwm-deploiement-v1_darkb1967`
3. Lancez l'environnement :
```bash
        cd ./src`
        php -S localhost:80
```
4. L'application sera accessible à l'adresse suivante : `http://localhost`

 

