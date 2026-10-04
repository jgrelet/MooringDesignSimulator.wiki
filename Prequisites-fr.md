# Prérequis

Pour utiliser une archive packagée, Python, Conda et Git ne sont pas nécessaires. Extraire les fichiers et conserver la bibliothèque fournie ; voir [Installation](Installation-fr).

Un environnement de bureau capable d’exécuter une application Qt est nécessaire. Utiliser une archive correspondant au système et à l’architecture de la machine. Le code source reste privé.

English version: [Prerequisites](Prequisites).

## Note Linux

En cas d'erreur Qt liée au plugin `xcb`, réinstaller ce paquet corrige généralement le problème :

```bash
sudo apt-get install --reinstall libxcb-xinerama0
```
