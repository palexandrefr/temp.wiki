# Installation de la stack

Pour fonctionner sous Windows, l'environnement de développement a besoin d'une distribution Linux installée dans un sous-système.

## WSL 2

Source : [Installer la commande WSL](https://learn.microsoft.com/fr-fr/windows/wsl/install#install-wsl-command)

<br/>Windows Subsystem for Linux (WSL) est une couche de compatibilité permettant d'exécuter un noyau Linux sous Windows. Il est possible d'installer WSL depuis le Microsoft Store ou en ligne de commande :
```sh
wsl --install
```

## Distribution Linux

Source : [Modifier la distribution Linux par défaut installée](https://learn.microsoft.com/fr-fr/windows/wsl/install#change-the-default-linux-distribution-installed)

<br/>Lister les distributions disponibles à l'installation :

```sh
wsl --list --online
```

Installer la distribution de son choix (par ex : Ubuntu 24.04) : 
```sh
wsl --install -d Ubuntu-24.04
```

> [!NOTE]
> Rajouter `--name nom` pour personnaliser le nom de l'installation

<br/><br/>Lancer WSL 
```sh
wsl
```

> [!NOTE]
> Pour lancer une distribution spécifique `wsl -d nomdistribution`
<br />Mettre la distribution à jour avec `sudo apt update` suivi de `sudo apt upgrade`

Une fois à l'intérieur du sub-system, on va installer les différents outils nécessaires à l'environnement de développment.

## Volta
Source : [Install Volta](https://docs.volta.sh/guide/getting-started)
Volta est un gestionnaire d'environnement JavaScript pour Node.js. Il permet de gérer plusieurs versions de Node et npm/yarn.
```sh
curl https://get.volta.sh | bash
```
Quitter la console puis revenir dans WSL.

## Node.js (avec Volta)
Node.js est un environnement d'exécution JavaScript côté serveur. Il est préférable de l'installer via Volta pour lui permettre de gérer les changements de version.
```sh
volta install node
```

## PHP
Source : [How to install and configure PHP](https://documentation.ubuntu.com/server/how-to/web-services/install-php/index.html)

PHP est un langage de programmation côté serveur principalement utilisé pour le développement web et la création de sites dynamiques. Il est ici nécessaire à l'installation de Composer.
```sh
sudo apt install php libapache2-mod-php
```

## Composer
Source : [Installer Composer sur Ubuntu 22.04](https://www.ionos.fr/digitalguide/serveur/configuration/installation-de-php-composer-sur-ubuntu-2204/)

Composer est un gestionnaire de dépendances pour PHP, un outil qui automatise l'installation, la mise à jour et la gestion des bibliothèques et modules nécessaires à un projet.

```sh
sudo apt install curl php-curl php-mbstring git unzip php-gd php-xml
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

Pour fonctionner, VIP-CLI a besoin de composants de Docker : Docker Engine et Docker Compose. Comme il n'est pas nécessaire d'installer Docker Desktop, il est possible d'installer uniquement ces 2 composants.

## Docker Engine
Source : [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

Ajouter le repository de Docker
```sh
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
Installer les packages de Docker :
```sh
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Docker Compose
Source : [Install the Docker Compose plugin](https://docs.docker.com/compose/install/linux/#install-using-the-repository)

Compose a été installé à l'étape précédente, mais il faut le configurer en ajoutant son utilisateur au Docker group

```sh
sudo usermod -aG docker $USER
newgrp docker
```

## VIP-CLI
Source : [Install VIP-CLI](https://docs.wpvip.com/vip-cli/installing-vip-cli/)

VIP-CLI est un outil en ligne de commande pour WordPress VIP, utilisé pour gérer des sites sur cette plateforme.

```sh
npm install -g @automattic/vip
```
Puis s'authentifier au moyen d'un token :
```sh
vip
```

## GitHub CLI
Source : [Installing gh on Linux and BSD](https://github.com/cli/cli/blob/trunk/docs/install_linux.md#installing-gh-on-linux-and-bsd)

GitHub CLI est un outil en ligne de commande permettant d'intéragir avec GitHub directement depuis le terminal.
```sh
(type -p wget >/dev/null || (sudo apt update && sudo apt-get install wget -y)) \
	&& sudo mkdir -p -m 755 /etc/apt/keyrings \
        && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
	&& sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
	&& echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
	&& sudo apt update \
	&& sudo apt install gh -y
```
Puis s'authentifier au moyen d'un token :
```sh
gh auth login
```

## Gulp
Gulp est un outil d'automatisation des tâches pour JavaScript (minification, compilation, etc.).
```sh
sudo apt install gulp
```

# Configuration de la stack

## Cloner les fichiers du serveur
Se rendre dans le répertoire, ou l'on souhaite cloner le repository (ex : son dossier utilisateur)
```sh
cd ~
```
Puis cloner le repository dans ce dossier
```sh
gh repo clone wpcomvip/be-api-omnes-education
```

## Installer les dépendances
* Dans `/be-api-omnes-education`
```sh
yarn install
composer install
```
* Dans `/be-api-omnes-education/themes/omnes-generic`
```sh
yarn install
yarn add react react-dom
```

## Compiler les styles et les scripts
* Dans `/be-api-omnes-education`
```sh
gulp sass-all
```
* Dans `/be-api-omnes-education/themes/omnes-generic`
```sh
yarn build
```

## Créer un environnement de développement WP-VIP

Créer le projet
```sh
vip dev-env create --slug=be-api-omnes-education
```

Avec les réponses suivantes :
```sh
✔ WordPress site title · y
✔ Multisite · true
✔ PHP version to use · 8.2 (à vérifier sur le serveur)
✔ WordPress - Which version would you like · 6.6 (à verifier sur le serveur)
✔ How would you like to source application code · local
✔       What is a path to your local application code? · /home/nomdutilisateur/be-api-omnes-education
✔ Enable Elasticsearch (needed by Enterprise Search)? (y/N) · false
✔ Enable phpMyAdmin (y/N) · true
✔ Enable XDebug (y/N) · false
✔ Enable Mailpit (y/N) · true
✔ Enable Photon (y/N) · true
✔ Enable Cron (y/N) · false
```

Ajouter les plugins
```sh
vip dev-env update --slug=be-api-omnes-education --mu-plugins=/home/nomdutilisateur/be-api-omnes-education/client-mu-plugins
```

Lier aux media distants
```sh
vip dev-env update --slug=be-api-omnes-education --media-redirect-domain=omneseducation.net
```

Lancer le projet
```sh
vip dev-env start --slug=be-api-omnes-education
```

Si tout s'est bien passé, on obtient une liste d'URLs comme ceci :
```sh
 SLUG              be-api-omnes-education

 LOCATION          /home/nomdutilisateur/.local/share/vip/dev-environment/be-api-omnes-education

 SERVICES          nginx, php, database, memcached, phpmyadmin, wordpress, vip-mu-plugins, mailpit, photon

 NGINX URLS        http://be-api-omnes-education.vipdev.lndo.site:8000/

                   https://be-api-omnes-education.vipdev.lndo.site/

                   http://*.be-api-omnes-education.vipdev.lndo.site:8000/

                   https://*.be-api-omnes-education.vipdev.lndo.site/

 PHPMYADMIN URLS   http://localhost:32772

                   http://be-api-omnes-education-pma.vipdev.lndo.site:8000/

 MAILPIT URLS      http://be-api-omnes-education-mailpit.vipdev.lndo.site:8000/

 DATABASE          127.0.0.1:32769

 STATUS            UP

 LOGIN URL         http://be-api-omnes-education.vipdev.lndo.site:8000/wp-admin/?vip-dev-autologin=f7009710-d0a6-445c-9c89-aad68b2b731d
 DEFAULT USERNAME  vipgo

 DEFAULT PASSWORD  password

 DOCUMENTATION     https://docs.wpvip.com/vip-local-development-environment/
```

⚠️ Les URLs affichées en http et non https peuvent renvoyer une erreur en fonction du navigateur. Privilégier les URLs en https.

## Résoudre les erreurs
### 1. Résoudre l'erreur liée à Sunrise

Source : [Charger le client-sunrise.php nécessaire à l'autoload (en local)](https://github.com/wpcomvip/be-api-omnes-education/wiki/03-Dev-local#charger-le-client-sunrisephp-n%C3%A9cessaire-%C3%A0-lautoload-en-local)

Télécharger https://github.com/Automattic/vip-go-mu-plugins-built/blob/master/lib/sunrise/sunrise.php

Remplacer 
```sh
/**
 * When provided, load a client's sunrise too
 */
$client_sunrise = ABSPATH . '/vip-config/client-sunrise.php';
if ( file_exists( $client_sunrise ) ) {
	require_once $client_sunrise;
}
```

par

```sh
/**
 * When provided, load a client's sunrise too
 */
if ( file_exists( ABSPATH . '/wp-content/vip-config/client-sunrise.php' ) ) {
	require_once( ABSPATH . '/wp-content/vip-config/client-sunrise.php' );
} elseif ( file_exists( ABSPATH . '/vip-config/client-sunrise.php' ) ) {
	require_once( ABSPATH . '/vip-config/client-sunrise.php' );
}
```

Puis le placer dans `\\wsl.localhost\vip\home\{votre_user}\.local\share\vip\dev-environment\be-api-omnes-education\wordpress\wp-content`

Dans le fichier `\\wsl.localhost\vip\home\{votre_user}\.local\share\vip\dev-environment\be-api-omnes-education\config\wp-config.php` commenter la ligne 40 qui active Sunrise

```sh
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
//define( 'SUNRISE', true );
```



### 2. Résoudre l'erreur liée à l'utilisation de WSL2

Editer `~/be-api-omnes-education/vip-config/vip-config.php` et rajouter en haut du fichier : 

```sh
if ( ! function_exists( 'vip_get_env_var' ) ) {
    function vip_get_env_var( $name, $default = null ) {
        return $default;
    }
}

if ( ! defined( 'SUNRISE' ) ) { 
    define( 'SUNRISE', true );
}
```

### 3. Résoudre l'erreur de source inconnue liée aux mu-plugins

Une erreur liée aux Must Use plugins provoque une erreur 500 liée à l'autoload. Pour réparer ce bug, créer dans `~/be-api-omnes-education/client-mu-plugins` un fichier nommé `load-composer-autoload.php` comprenant le contenu suivant : 

```php
<?php
/**
 * Load Composer autoloader early for all plugins.
 *
 * This makes all PSR-4 namespaces in composer.json available to any plugin
 * without needing to require the autoload file individually.
 */

$autoload = dirname( __DIR__, 1 ) . '/client-mu-plugins/vendor/autoload.php';

if ( file_exists( $autoload ) ) {
	require_once $autoload;
}
```


## Installation de la base de données

**Supprimer la base de données existante**

En se rendant à l'adresse donnée sur la ligne PHPMYADMIN URLS, cliquer sur Base de données, cocher les lignes `wordpress` et `wordpress_test` puis supprimer

**Créer une nouvelle base de données vide**

Cliquer sur Base de données, l'intituler `wordpress`, laisser le réglage `utf8mb4_0900_ai_ci` puis Créer.

**Télécharger la base de données sql**

**Mettre à jour la base de données avec les URLs de développement local**

Faire un search-and-replace directement dans Linux, où la base de données est intitulée localisée dans le même répertoire et intitulée `bdd.sql`.
```sh
sed -i -e 's/omneseducation.net/be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.ece.fr/ece.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.monaco.edu/monaco.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.supdepub.com/supdepub.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.inseec.com/inseec.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.omneseducation.com/omneseducation.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.supcareer.com/supcareer.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.supdecreation.com/supdecreation.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.ebs-paris.fr/ebs-paris.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.esce.fr/esce.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.heip.fr/heip.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.ceds.fr/ceds.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.esce.fr/ecoles-esce.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.ece.fr/ecoles-ece.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.inseec.com/ecoles-inseec.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.heip.fr/ecoles-heip.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.ceds.fr/ecoles-ceds.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.supdepub.com/ecoles-supdepub.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.supdecreation.com/ecoles-supdecreation.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.supcareer.com/ecoles-supdecareer.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.monaco.edu/ecoles-monaco.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.omneseducation.com/ecoles-omneseducation.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/ecoles.creageneve.com/ecoles-creageneve.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.inseeconline.com/inseeconline.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.omnes-international.com/omnes-international.be-api-omnes-education.vipdev.lndo.site/g' \
-e 's/www.ece.ci/ece-ci.be-api-omnes-education.vipdev.lndo.site/g' bdd.sql
```

**Vérifier que la base de données est valide avant importation**
```sh
vip import validate-sql bdd.sql
```

**Importer la base de données**
```sh
vip --slug=be-api-omnes-education dev-env import sql bdd.sql
```


# Vérification

Afficher les infos de l'environnement de dev
```sh
vip dev-env info --slug=be-api-omnes-education
```

Vérifier le fonctionnement des différents sites, ainsi que l'affichage correct des CSS et images.

# Autres réglages (facultatif)

## autojump

Source : [autojump - a faster way to navigate your filesystem](https://github.com/wting/autojump/tree/master)


## Aliases

Pour créer des commandes personnalisées, il faut créer un fichier `.bash_aliases` à la racine de `~`. Dans cet exemple, on va créer le fichier `.bash_aliases` puis ajouter une commande `vip start` pour lancer l'environnement de dev VIP avec `vip dev-env start --slug=be-api-omnes-education`.

```sh
cd ~ && touch .bash_aliases
echo 'alias vipstart="vip dev-env start --slug=be-api-omnes-education"' >> .bash_aliases
echo 'alias vipstop="vip dev-env stop --slug=be-api-omnes-education"' >> .bash_aliases
```

Par la suite, il est possible d'éditer les alias via `sudo nano ~/.bash_aliases`.