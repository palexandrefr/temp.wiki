# Environnement de développement OMNES x BeAPI
Installation sous Windows 11 avec WSL2 (Ubuntu 24.04)

## Environnement de développement

Pour fonctionner sous Windows, l'environnement de développement a besoin d'une distribution Linux installée dans un sous-système.

### WSL 2

Windows Subsystem for Linux (WSL) est une couche de compatibilité permettant d'exécuter un noyau Linux sous Windows. Il est possible d'installer WSL depuis le Microsoft Store ou en ligne de commande :
```sh
wsl --install
```

Source : [Comment installer Linux sur Windows avec WSL](https://learn.microsoft.com/fr-fr/windows/wsl/install)

### Distribution Linux

Lister les distributions disponibles à l'installation 
```sh
wsl --list --online
```

Installer la distribution de son choix, par ex : Ubuntu 24.04
```sh
wsl --install -d Ubuntu-24.04
```


## Stack applicative