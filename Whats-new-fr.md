# Nouveautés

[English](Whats-new) · [Accueil](Home-fr) · [Utilisation](UseApplication-fr) · [Fonctions avancées](Interface-fr)

## Corrections à venir

- Ouvrir **Library > Edit library** pour ajouter, dupliquer ou modifier tous les composants chargés dans une fenêtre dédiée. **Show library** reste le navigateur de consultation et d’insertion dans le mouillage. Les boutons compacts **Add new component**, **Duplicate component** et **Edit component** ouvrent un formulaire avec unités physiques et aperçu de l’image. **Save** enregistre la révision du composant et **Cancel** abandonne le brouillon. **Delete component** retire la fiche sélectionnée après confirmation et conserve ses ressources historiques pour les mouillages existants. Un classeur Excel s’ouvre directement dans l’éditeur grâce à une copie de travail SQLite interne. Le choix du fichier se fait avec **Save library as…**. **Save library as…** sauvegarde tous les composants chargés et leurs images en SQLite natif, avec identifiants et historique, ou exporte les valeurs courantes en Excel `.xlsx`. Conserver le dossier `images` voisin avec le fichier lors du partage. Les chemins d’images exportés sont relatifs. Une sauvegarde native sélectionne le fichier enregistré comme librairie active. Les identifiants des fiches existantes sont conservés au rechargement d’un export Excel. Les valeurs enregistrées dans les projets sont préservées. Le téléchargement du catalogue public et l’échange des contributions restent en développement.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png" alt="Éditeur de librairie avec commandes de composants regroupées et sauvegarde en SQLite natif ou Excel." width="1000"></a></p>
<p align="center"><em>Éditeur de librairie avec commandes de composants regroupées et sauvegarde en SQLite natif ou Excel.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png" alt="Formulaire de composant avec caractéristiques de l’instrument et aperçu de son image" width="570"></a></p>
<p align="center"><em>Formulaire de composant rempli depuis la fiche Microcat de la librairie, avec unités physiques et aperçu de l’image.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png" alt="Vue Design après sauvegarde d’une librairie portable, avec les images des composants conservées." width="1200"></a></p>
<p align="center"><em>Vue Design après sauvegarde d’une librairie portable, avec les images des composants conservées.</em></p>

## Version couverte : 2.1.0-RC20

## 2.1.0-RC20 — Version candidate Windows

Version candidate Windows pour les essais, diffusée via le OneDrive du mainteneur.

- Les deux exports PDF proposent **Simulation** pour reprendre les résultats à jour de l’onglet sélectionné, ou la référence sans courant depuis les autres onglets. Les deux documents précisent le scénario et l’allongement.
- La barre d’état affiche le chemin du fichier ouvert, y compris celui de la source V1 avant enregistrement. La première sauvegarde propose le nom du fichier V1 sans son extension. **Help > View Logs...** ouvre une fenêtre MDS séparée à la dernière ligne du journal. **Ctrl+Maj+L** ouvre la console MDS en direct, y compris dans l’application compilée. Ce raccourci figure dans **Help > Keyboard shortcuts**.
- Les mouillages SQLite sont enregistrés avec une seule extension `.mooring.sqlite3`. Les anciens mouillages `.sqlite3` sont enregistrés avec l’extension standard.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/pdf-simulation-source.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/pdf-simulation-source.png" alt="Options du rapport de simulation avec le scénario sans courant sélectionné." width="490"></a></p>
<p align="center"><em>Options du rapport de simulation avec le scénario sans courant sélectionné.</em></p>

## 2.1.0-RC19 — Candidate de test Windows

Candidate Windows locale destinée aux tests. La publication GitHub est différée ; le README public conserve les liens vers les derniers téléchargements publiés.

- Poursuivre l’import V1 malgré les noms absents ou ambigus dans la librairie, puis lister les segments ignorés avec leur position d’origine et la raison. Les supports manquants entraînent aussi l’omission de leurs instruments clampés ; un composant inférieur absent ne reporte pas son lest sur les segments précédents. Vérifier le mouillage incomplet avant simulation.

- Rétablir l’import des anciens mouillages V1 utilisant le nom historique de lest **1 Rain train**, reconnu dans l’entrée actuelle **Rain train**. L’export V1 utilise le nom historique requis. Les autres noms numériques et les composants réellement absents conservent leurs contrôles.

- La librairie fournie devient **Library-v2.xlsx** par défaut ; le chargement explicite de XLS reste disponible. Les quatre démos SQLite fournies référencent ce classeur de façon portable, sans chemin de cache propre au poste du développeur. Leur conception, préparation et résultats enregistrés sont conservés.

- Les caches générés des librairies Excel passent dans les données locales de l’application. Excel reste la référence ; partager le classeur et ses images sans les caches SQLite. Les bases déjà présentes à côté des classeurs sont conservées. Voir le [guide de la librairie](Component-library-fr).

- L’export PDF mémorise le dernier dossier entre les sessions et le partage entre les rapports et les fiches A3. Sur les fiches A3, les images courtes s’adaptent à la hauteur du texte pour réduire les blancs entre segments.

- Régler la police, la taille et le style du plan de la fiche de déploiement A3. La fiche mémorise les réglages et imprime les profondeurs dans le même texte foncé que les noms des composants. Le plan affiche les profondeurs et les longueurs de câble utiles au déploiement, sans cadenas de conception ni mentions des cibles d’immersion.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png" alt="Boîte de dialogue de la fiche de déploiement avec les réglages de police, de taille et de style" width="490"></a>
</p>
<p align="center"><em>Boîte de dialogue de la fiche de déploiement avec les réglages de police, de taille et de style</em></p>


- Afficher le chemin complet du fichier actif et utiliser le dernier classeur chargé avec succès comme choix par défaut au démarrage. Voir le [guide de la librairie](Component-library-fr).
- Choisir le repère des distances des instruments clampés dans Design. **FT** signifie From Top (depuis le haut) et **FB** signifie From Bottom (depuis le bas). Les schémas du rapport et de la fiche de déploiement reprennent le repère choisi dans Design à leur ouverture et l’écrivent en toutes lettres. Le changement du nombre de colonnes de la fiche conserve ce choix. Voir [les instruments clampés](UseApplication-fr#instruments-clampés).
- Avertissement à l’ajout d’un lest sans masse sèche positive et résumé PDF limité aux résultats physiques.

- Les résultats du rapport Design incluent l’allongement élastique des câbles, comme en simulation ; le dessin Design reste nominal. Voir les [rapports](Interface-fr#rapports-et-fiche-de-déploiement).

Cette synthèse présente les fonctions distribuées et renvoie vers leurs guides pratiques. L’[historique complet](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) reste dans le changelog.

## 2.1.0-RC18

- **Help > About** identifie le moteur numérique sélectionné et la construction Rust embarquée. Voir [moteur de calcul](Interface-fr#moteur-de-calcul).
- Moteur numérique **Rust (experimental)** optionnel dans l’interface Python, inclus dans les binaires distribués. Python reste le choix par défaut. Le moteur choisi traite simulations, rapports et préparation des câbles. Voir [moteur de calcul](Interface-fr#moteur-de-calcul).
- Le rapport indique explicitement l’absence de profil de courant non nul. Voir [rapports](Interface-fr#rapports-et-fiche-de-déploiement).

[Télécharger la préversion de test](https://github.com/jgrelet/MooringDesignSimulator/releases/tag/v2.1.0-RC18). Python reste le choix par défaut ; sélectionner Rust explicitement dans la configuration globale.

## Fonctions déjà distribuées — 2.1.0-RC17

### Construire et modifier plus rapidement

- Les raccourcis F1, F2 et F4 à F8 donnent accès à l’aide, la sauvegarde, les terminaux, la simulation, l’ajustement et les documents. **Help > Keyboard shortcuts…** les récapitule. Voir [les commandes](UseApplication-fr#raccourcis-principaux).
- **F4** complète les extrémités des câbles sélectionnés, mémorise le terminal et le choix aux jonctions pour la session, sans doublonner les connexions. Voir [l’ajout de terminaux](UseApplication-fr#compléter-les-extrémités-des-câbles).
- Le menu contextuel propose Move up/down et des actions groupées : retournement, échelle visuelle, remplacement et verrouillage. Les sélections mixtes gardent les actions de copie et suppression adaptées. Voir [sélection et actions groupées](UseApplication-fr#sélection-et-actions-groupées).

### Clarifier les contraintes et préparer les câbles

- **Depth constraint** distingue Free, Impose this depth et Scientific target ; les changements de mode s’appliquent directement. Les longueurs et profondeurs s’affichent avec une décimale, sans réduire la précision des calculs. Voir [contraintes](UseApplication-fr#3-définir-longueurs-et-contraintes).
- Les corrections nominales individuelles ou globales respectent les verrous et la direction de compensation, avec aperçu groupé et Undo/Redo. Voir [corrections](Interface-fr#contraintes-et-corrections).
- La préparation recherche des longueurs voisines après arrondi, valide l’équilibre complet et explique la conversion des profondeurs verrouillées en cibles scientifiques bleues. Voir [ajustement](Interface-fr#ajuster-les-longueurs).

### Mieux repérer les instruments et lire les documents

- **(clamped)** identifie les instruments attachés. Leurs profondeurs imposées restent synchronisées avec leur support ; la sélection encadre individuellement l’instrument. Unclamp le supprime comme Delete et reste annulable. Voir [instruments clampés](UseApplication-fr#instruments-clampés).
- Les tableaux et rapports rangent les clamps du haut vers le bas sous leur support. Les images de Preparation et des documents utilisent la librairie chargée. Voir [résultats](Interface-fr#réglages-du-solveur-et-lecture-des-résultats) et [rapports](Interface-fr#rapports-et-fiche-de-déploiement).
- La légende du rapport explique chaque colonne séparément, notamment **Δz**, distinct de la distance verticale depuis le sommet.

## Autre interface : mds-gui

Une réécriture expérimentale en Rust, **mds-gui**, est proposée pour Windows, Linux et macOS. Elle vise à accélérer les calculs et simplifier l’installation. Son interface reprend celle de Python V2, mais sa validation est en cours et des fonctionnalités peuvent différer. Le binaire peut être placé dans le même dossier pour utiliser les mêmes fichiers de librairie et d’exemples. Ce wiki décrit l’application Python.

## Historique

La synthèse fonctionnelle ci-dessus et ses liens vers les guides restent accessibles dans le wiki avec son sommaire. Le [changelog complet](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) conserve l’historique détaillé dans le dépôt public ; ce lien quitte le wiki.

## Prochaines versions

Les fonctions non encore distribuées seront annoncées ici avec leur statut. Les guides décrivent le comportement disponible ; consulter aussi [Unreleased dans le changelog](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md#unreleased).


<!-- wiki-navigation -->

---

[← Précédent : Accueil](Home-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Prérequis →](Prequisites-fr)
