# Mooring Design Simulator v2 — Wiki

Mooring Design Simulator est issu du travail d’Arnaud Le Fur, alors élève ingénieur, réalisé en 2014 au LOPS de l’Ifremer dans le cadre du stage « Développement et validation d’un logiciel de simulation de ligne de mouillage ». Ce travail avait pour objectif de remplacer deux logiciels utilisés par la communauté océanographique, tous deux développés en MATLAB : Runmoor et Mooring Design and Dynamics (MDD). Cette première version, écrite en Python 2 avec Qt4, n’étant plus maintenable et présentant certaines limitations, nous avons entrepris de reprendre son développement sous Python 3.14 et PySide6.

> **À venir après RC15 :** L’onglet modifiable **Conception** devient **Design**, ainsi que les commandes de retour à l’édition et les choix de source des rapports. **Design depth** dans Segments reste la profondeur nominale de début de segment (ou de fixation d’un instrument clampé), capturée dans la géométrie choisie au lancement du calcul ; **Simulated depth** inclut l’allongement et l’inclinaison sous courant. Une Preparation validée est adoptée dans Design. Les captures de versions antérieures peuvent encore montrer l’ancien nom.

## Documentation v2.1.0-RC15

Le wiki couvre les évolutions jusqu'à **v2.1.0-RC15**. Commencer par le [guide de l'interface](Interface-fr), puis consulter [Utilisation](UseApplication-fr) et [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md). RC15 est une préversion de test ; les archives disponibles sont listées sur [GitHub Releases](https://github.com/jgrelet/MooringDesignSimulator/releases).

### Une interface utilisateur pour concevoir et simuler simultanément un ou plusieurs mouillages océanographiques de subsurface

- **Préparation des câbles** : adopter les longueurs de câbles et positions de clamps validées comme nouvel état modifiable dans Design, conserver les objectifs scientifiques et les comparaisons aux longueurs initiales, puis recalculer chaque scénario ouvert avec son profil de courant. Les résultats indiquent leur origine ; Annuler restaure toute la conception précédente.
- **Librairies Excel** : ouvrir une source XLS ou XLSX avec les mêmes validations V2 et des caches distincts.
- **Contraintes explicites** : imposer ou libérer chaque position, protéger les longueurs préparées, appliquer une correction proposée. Les cadenas indiquent les contraintes ; la couleur spécifique reste réservée au câble `ajustable`.
- **Plusieurs mouillages ouverts** : onglets indépendants, réorganisation, renommage et restauration de la session ; chaque mouillage conserve ses paramètres et son historique.
- **Duplication et copier/coller** : dupliquer un mouillage complet ou transférer un groupe de segments avec ses instruments clampés ; Ctrl+A sélectionne toute la ligne.
- **Comparaison des simulations** : référence **No current**, onglets **Current 1**, **Current 2**, etc., chacun associé à son plan simulé en lecture seule. Détacher les résultats permet de consulter les graphes et le diagramme ensemble.
- **Lecture des résultats** : survol interactif, sélection liée aux tableaux, profondeur nominale/simulée et variation d'immersion Δz ; analyse de récupération après rupture.
- **Présentation et atelier** : choix persistant d'une ou deux colonnes, aperçu PDF avec sommaire latéral non imprimé, choix des chapitres et champs de terrain remplissables dans le rapport et la fiche A3.

`Mooring Design Simulator v2` est une application desktop Python/Qt pour concevoir des mouillages océanographiques statiques, gérer une bibliothèque de composants, lancer des simulations, visualiser les résultats et générer des rapports PDF.

Ce wiki a été aligné sur l'application V2 actuelle, publiée sous le nom **Mooring Design Simulator**.

English version: [Home (English)](Home).

![Vue de conception RC13](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-designer-rc13.png)

<p align="center"><em>RC13 — Conception sur deux colonnes, librairie d’instruments, éditeur de composants et onglets de simulation.</em></p>

![Résultats de la simulation en statique ou avec courant](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-simulation-results-rc8.png)

<p align="center"><em>Résultats de la simulation en statique ou avec courant.</em></p>

## Nouveautés de la V2

- Persistance réelle des projets en `*.mooring.sqlite3`.
- Vue de conception graphique : palette, éditeur de segments, zoom, glisser-déposer, actions contextuelles.
- Bibliothèque Excel avec cache SQLite local.
- Profils de courant éditables : saisie manuelle, import/export `CSV/TXT` et import `NetCDF`.
- Import/export des projets au format V1 historiques (fichiers `.py`).
- Chaîne de traitement de simulation complète : adaptateur, prétraitement, solveur, tableaux, graphes, rapport PDF.
- Rapports enrichis : synthèse, segments, inventaire, graphes, déploiement/récupération, marquage des câbles et cordages.
- Vue d'ensemble des évolutions V1→V2 : [Évolutions V1→V2](Evolutions-fr) ([English](Evolutions)).

## Liens rapides

| Français | English |
| --- | --- |
| [Prérequis](Prequisites-fr) | [Prerequisites](Prequisites) |
| [Installation](Installation-fr) | [Installation](Installation) |
| [Utilisation](UseApplication-fr) | [How to use the application](UseApplication) |
| [Guide de l'interface](Interface-fr) | [Interface guide](Interface) |
| [Modélisation](Modelisation-fr) | [Modelisation](Modelisation) |
| [Évolutions V1→V2](Evolutions-fr) | [V1 to V2 evolution](Evolutions) |
| [Icônes et ressources](Resources-fr) | [Using icons and resources](Resources) |
| [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) | [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) |
| [Problèmes connus](Issues-fr) | [Known issues](Issues) |
| [Auteur](Author-fr) | [About the author](Author) |
| [Licence](License-fr) | [License](License) |

## Guides complémentaires

- [Bibliothèque Excel](Component-library-fr) ([English](Component-library)).
- [Installation et premier lancement](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION-fr.md).

## Liste des révisions

Consulter le [CHANGELOG.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) pour la liste des changements par version.
