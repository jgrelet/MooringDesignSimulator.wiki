# Mooring Design Simulator — Wiki

Mooring Design Simulator (ou MDS) est issu du travail d’Arnaud Le Fur, alors élève ingénieur, réalisé en 2014 au **Laboratoire d’Océanographie Physique et Spatiale** [(LOPS)](https://www.umr-lops.fr/) de l’Ifremer dans le cadre du stage « Développement et validation d’un logiciel de simulation de ligne de mouillage ». Ce travail avait pour objectif de remplacer deux logiciels utilisés par la communauté océanographique, tous deux développés en MATLAB : Runmoor et Mooring Design and Dynamics (MDD). Cette première version, écrite en Python 2 avec Qt4, n’étant plus maintenable et présentant certaines limitations, nous avons entrepris de reprendre son développement sous Python 3.14 et PySide6, tout en conservant les principes de l’interface utilisateur d'origine en y ajoutant de nouvelles fonctionnalités.

À la fin des années 1990, les calculs nécessaires à la conception d’un mouillage étaient généralement réalisés à l’aide de routines MATLAB. Le dessin du plan pouvait toutefois encore être réalisé à la main, comme l’illustre le document ci-dessous.

<p align="center">
  <a href="images/Pirata_10w.jpg"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/Pirata_10w.jpg" alt="Exemple historique de plan de mouillage PIRATA." width="420"></a>
</p>

<p align="center"><em>Exemple historique de plan de mouillage PIRATA.</em></p>

## Deux applications et un cœur de calcul (solveur) partagé

Mooring Design Simulator comprend deux applications distinctes, toutes deux multiplateformes (**Windows, Linux et macOS**) :

- **L’application Python / PySide6**, qui sert de référence pour les fonctionnalités et les parcours décrits dans ce guide.
- **Le portage en langage Rust / mds-gui**, une application qui suit l’évolution de la version Python. Elle utilise la même librairie de composants et les mêmes fichiers de projet SQLite `*.mooring.sqlite3` ; certains contrôles de l’interface peuvent différer.

**mds-core** est le cœur du solveur expérimental écrit en Rust et partagé entre ces deux applications. C’est un *crate*, l’équivalent d’une librairie dans l’écosystème Rust : il effectue les calculs numériques avec une vitesse bien supérieure à celle du moteur natif Python. L’application Python peut donc utiliser ce moteur en remplacement de son solveur Python. Voir [Nouveautés](Whats-new-fr) pour sa disponibilité et [Fonctions avancées](Interface-fr) pour le choix du moteur.

Pour essayer l’application Rust dans une installation existante, il suffit d’ajouter son binaire à côté du dossier `library/` ; aucune installation de Rust ni de Python n’est nécessaire. Les binaires proposés dépendent de la plateforme et de l’architecture ; les compilations macOS sont réalisées sur demande. Voir [Installation](Installation-fr#application-rust).

## Choisir un guide

Commencer par Installation puis Utilisation. Fonctions avancées approfondit les calculs et les documents ; Modélisation explique les conventions physiques.

| Besoin | Page |
| --- | --- |
| Découvrir les ajouts et la version couverte | [Nouveautés](Whats-new-fr) |
| Installer ou remplacer le binaire | [Prérequis](Prequisites-fr), [Installation](Installation-fr) |
| Prendre en main l’interface et construire une ligne | [Utilisation](UseApplication-fr) |
| Régler le solveur, ajuster les câbles et lire les résultats | [Fonctions avancées](Interface-fr) |
| Modifier les composants et leurs images | [Guide de la librairie](Component-library-fr) |
| Comprendre les conventions physiques | [Modélisation](Modelisation-fr) |
| Comparer les modèles et formats V1/V2 | [Évolutions V1→V2](Evolutions-fr) |
| Diagnostiquer une difficulté | [Problèmes connus](Issues-fr) |
| Auteur et licence | [Auteur](Author-fr), [Licence](License-fr) |

[English documentation](Home).

<!-- wiki-navigation -->

---

[← Précédent : Licence](License-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Nouveautés →](Whats-new-fr)
