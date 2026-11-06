# Mooring Design Simulator — Wiki

Mooring Design Simulator est issu du travail d’Arnaud Le Fur, alors élève ingénieur, réalisé en 2014 au LOPS de l’Ifremer dans le cadre du stage « Développement et validation d’un logiciel de simulation de ligne de mouillage ». Ce travail avait pour objectif de remplacer deux logiciels utilisés par la communauté océanographique, tous deux développés en MATLAB : Runmoor et Mooring Design and Dynamics (MDD). Cette première version, écrite en Python 2 avec Qt4, n’étant plus maintenable et présentant certaines limitations, nous avons entrepris de reprendre son développement sous Python 3.14 et PySide6.

<a href="images/Pirata_10w.jpg"><img src="images/Pirata_10w.jpg" alt="Exemple historique de plan de mouillage PIRATA." width="420"></a>

*Exemple historique de plan de mouillage PIRATA.*

## Documentation

Ce wiki décrit le fonctionnement de la version **v2.1.0-RC16**.

Commencer par [Installation](Installation-fr), puis suivre [Utilisation](UseApplication-fr). Le [guide de l’interface](Interface-fr) détaille les contraintes et les vues ; la [modélisation](Modelisation-fr) explique les conventions physiques et l’interprétation des résultats.

![Design et objectif scientifique sur un instrument de FC4](images/design-scientific-target.png)

## Guides

| Besoin | Page |
| --- | --- |
| Prérequis et installation | [Prérequis](Prequisites-fr), [Installation](Installation-fr) |
| Construire, simuler et préparer un mouillage | [Utilisation](UseApplication-fr) |
| Commandes, contraintes et scénarios | [Guide de l’interface](Interface-fr) |
| Compléter la librairie Excel et ses images | [Guide de la librairie](Component-library-fr) |
| Comprendre le calcul et les sorties | [Modélisation](Modelisation-fr) |
| Comparer les modèles V1 et V2 | [Évolutions V1→V2](Evolutions-fr) |
| Limites et diagnostic | [Problèmes connus](Issues-fr) |
| Auteur et licence | [Auteur](Author-fr), [Licence](License-fr) |

## Historique

Les changements par version sont regroupés dans le [CHANGELOG.md du dépôt public MDS](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

[English documentation](Home).
