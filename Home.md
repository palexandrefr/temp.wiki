# Environnement de développement OMNES x BeAPI
Installation sous Windows 11 avec WSL2 (Ubuntu 24.04)

Pour fonctionner sous Windows, l'environnement de développement a besoin d'une distribution Linux installée dans un sous-système.

## WSL 2

Source : [Installer la commande WSL](https://learn.microsoft.com/fr-fr/windows/wsl/install#install-wsl-command)

Windows Subsystem for Linux (WSL) est une couche de compatibilité permettant d'exécuter un noyau Linux sous Windows. Il est possible d'installer WSL depuis le Microsoft Store ou en ligne de commande :
```sh
wsl --install
```

## Distribution Linux

Source : [Modifier la distribution Linux par défaut installée](https://learn.microsoft.com/fr-fr/windows/wsl/install#change-the-default-linux-distribution-installed)

Lister les distributions disponibles à l'installation :

```sh
wsl --list --online
```

Installer la distribution de son choix (par ex : Ubuntu 24.04) : 
```sh
wsl --install -d Ubuntu-24.04
```

Lancer WSL 
```sh
wsl
```

Une fois à l'intérieur du subsystème, on va installer les différents outils nécessaires à l'environnement de développment.

## Volta
Source : [Install Volta](https://docs.volta.sh/guide/getting-started)
Volta est un gestionnaire d'environnement JavaScript pour Node.js. Il permet de gérer plusieurs versions de Node et npm/yarn.
```sh
curl https://get.volta.sh | bash
```

## Node.js (avec Volta)
Node.js est un environnement d'exécution JavaScript côté serveur. Il est préférable de l'installer via Volta pour lui permettre de gérer les changements de version.
```sh
volta install node
```

## PHP
Source : [Installer Composer sur Ubuntu 22.04](https://www.ionos.fr/digitalguide/serveur/configuration/installation-de-php-composer-sur-ubuntu-2204/)
PHP est un langage de programmation côté serveur principalement utilisé pour le développement web et la création de sites dynamiques. Il est ici nécessaire à l'installation de Composer.
```sh
Codesudo apt-get install -y php libapache2-mod-php
sudo apt-get install -y php-curl php-gd php-json php-mbstring php-xml
```

## Composer
Source : [Installer Composer sur Ubuntu 22.04](https://www.ionos.fr/digitalguide/serveur/configuration/installation-de-php-composer-sur-ubuntu-2204/)
Composer est un gestionnaire de dépendances pour PHP, un outil qui automatise l'installation, la mise à jour et la gestion des bibliothèques et modules nécessaires à un projet.
```sh
sudo apt install curl php-mbstring git unzip
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

## VIP-CLI
Source : [Install VIP-CLI](https://docs.wpvip.com/vip-cli/installing-vip-cli/)
Description
```sh
Code
```

## Docker Engine
Description
```sh
Code
```

## Docker Compose
Description
```sh
Code
```

## Gulp
Description
```sh
sudo apt install gulp
```
