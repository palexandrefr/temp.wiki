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

Lister les distributions disponibles à l'installation 

```sh
wsl --list --online
```

Installer la distribution de son choix, par ex : Ubuntu 24.04
```sh
wsl --install -d Ubuntu-24.04
```

## Volta
Description
```sh
curl https://get.volta.sh | bash
```

## Node (avec Volta)
Description
```sh
volta install node
```

## PHP
Description
```sh
Codesudo apt-get install -y php libapache2-mod-php
sudo apt-get install -y php-curl php-gd php-json php-mbstring php-xml
```

## Composer
Description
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
