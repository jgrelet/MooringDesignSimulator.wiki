# Nouveautés

[English](Whats-new) · [Accueil](Home-fr) · [Utilisation](UseApplication-fr) · [Fonctions avancées](Interface-fr)

## Version couverte : 2.1.0-RC24

## 2.1.0-RC24 — Résumé Standard et Advanced

La candidate est diffusée pour les tests utilisateurs sous Windows amd64 via le canal Preview (Google Drive). La publication des paquets GitHub et Linux est reportée à janvier. Voir [l’installation et les mises à jour](Installation-fr).

- Le résumé Standard affiche les valeurs essentielles à la vérification des résultats. Le choix Advanced est commun à No current et aux scénarios Current, y compris les nouvelles simulations et les fenêtres détachées.
- Advanced présente les compléments du solveur, avec chaque diagnostic de convergence sur sa propre ligne. Les valeurs sont alignées à gauche.
- Les efforts au lest sont exprimés en newtons : résultante et amplitudes verticale/horizontale, disponibles avec les moteurs Python et Rust. Ces efforts ne constituent pas une marge de tenue au fond.
- Le rapport PDF présente Standard puis les compléments Advanced, sans reprendre les mêmes résultats. Voir [les résultats et rapports](Interface-fr).
- Le guide de la librairie explique la création des images, la transparence PNG et l’alignement sur l’axe de connexion.

## 2.1.0-RC23 — Version candidate Windows et Linux

Les paquets Windows amd64, Linux amd64 et Linux arm64 sont disponibles pour une installation manuelle. Les mises à jour portables automatiques sont implémentées sous Linux avec les mêmes choix de librairie et le même mécanisme de récupération que sous Windows ; leur qualification Linux native reste à réaliser. Voir [l’installation et les mises à jour](Installation-fr).

- Le canal Testers devient **Preview** dans la configuration et les messages de mise à jour. Les préférences existantes et les paquets signés restent valides. Le nouveau libellé est inclus dans cette version.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-channel-preview.png" alt="Configuration globale avec Preview sélectionné." width="385"></p>
<p align="center"><em>Configuration globale avec Preview sélectionné.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-check-preview.png" alt="Recherche identifiant Preview et sa source Google Drive." width="580"></p>
<p align="center"><em>Recherche identifiant Preview et sa source Google Drive.</em></p>


- La recherche automatique au démarrage conserve le curseur normal. Après une mise à jour, la proposition de lire les nouveautés attend la fin de la recherche en arrière-plan. Cette correction est incluse dans cette version.

## Fonctions de librairie à venir

- Ouvrir **Library > Edit library** pour ajouter, dupliquer ou modifier tous les composants chargés dans une fenêtre dédiée. **Show library** reste le navigateur de consultation et d’insertion dans le mouillage. Les boutons compacts **Add new component**, **Duplicate component** et **Edit component** ouvrent un formulaire avec unités physiques et aperçu de l’image. **Save** enregistre la révision du composant et **Cancel** abandonne le brouillon. **Delete component** retire la fiche sélectionnée après confirmation et conserve ses ressources historiques pour les mouillages existants. Un classeur Excel s’ouvre directement dans l’éditeur grâce à une copie de travail SQLite interne. Le choix du fichier se fait avec **Save library as…**. **Save library as…** sauvegarde tous les composants chargés et leurs images en SQLite natif, avec identifiants et historique, ou exporte les valeurs courantes en Excel `.xlsx`. Conserver le dossier `images` voisin avec le fichier lors du partage. Les chemins d’images exportés sont relatifs. Une sauvegarde native sélectionne le fichier enregistré comme librairie active. Les identifiants des fiches existantes sont conservés au rechargement d’un export Excel. Les valeurs enregistrées dans les projets sont préservées. Le téléchargement du catalogue public et l’échange des contributions restent en développement.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png" alt="Éditeur de librairie avec commandes de composants regroupées et sauvegarde en SQLite natif ou Excel." width="1000"></a></p>
<p align="center"><em>Éditeur de librairie avec commandes de composants regroupées et sauvegarde en SQLite natif ou Excel.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png" alt="Formulaire de composant avec caractéristiques de l’instrument et aperçu de son image" width="570"></a></p>
<p align="center"><em>Formulaire de composant rempli depuis la fiche Microcat de la librairie, avec unités physiques et aperçu de l’image.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png" alt="Vue Design après sauvegarde d’une librairie portable, avec les images des composants conservées." width="1200"></a></p>
<p align="center"><em>Vue Design après sauvegarde d’une librairie portable, avec les images des composants conservées.</em></p>

## 2.1.0-RC22 — Version candidate Windows

Le client Windows de transition actualisé intègre Testers (Google Drive) et Stable (GitHub). Une nouvelle installation ne demande plus de lien ou fichier de clé. Les recherches identifient leur source et la version installée ; la préparation reste réactive et les dossiers terminés sont nettoyés automatiquement. Utiliser le paquet complet pour une première installation. Voir [la procédure de mise à jour](Installation-fr#mettre-mds-à-jour-sous-windows-et-linux). L’installateur Linux reste à qualifier nativement et la mise à jour automatique macOS est différée.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-progress.png" alt="Téléchargement de la mise à jour avec volume transféré et pourcentage." width="580"></p>
<p align="center"><em>Téléchargement de la mise à jour avec volume transféré et pourcentage.</em></p>

Mise à jour Windows par ZIP signé, destinée aux essais depuis le canal Google Drive MDS.

- Sous Windows, MDS expose aussi **Check for Updates...** en mode source avec **task run**, pour connaître la version disponible. L’installation utilise l’application MDS compilée.

- MDS protège les clés API Google Drive par Windows DPAPI. Les valeurs en clair et les références à un fichier sont migrées automatiquement. Help > View Console expose Ctrl+Maj+L, et Help > Changelogs ouvre une fenêtre Markdown dédiée proposée après une mise à jour automatique. Une installation compatible peut sauter les versions intermédiaires et installer le dernier ZIP complet signé après confirmation.

<p align="center"><img src="images/help-console-changelog.png" alt="Menu Help avec le raccourci de la console et les nouveautés." width="300"></p>
<p align="center"><em>Menu Help avec le raccourci de la console et les nouveautés.</em></p>

<p align="center"><img src="images/changelog-viewer.png" alt="Fenêtre dédiée de lecture des nouveautés en Markdown." width="850"></p>
<p align="center"><em>Fenêtre dédiée de lecture des nouveautés en Markdown.</em></p>

## 2.1.0-RC21 — Version candidate Windows

Le mainteneur a confirmé la mise à jour par ZIP signé de RC20 vers RC21 sur un second PC. Les nouvelles distributions Windows sont disponibles dans le dossier Google Drive MDS.

- Les mises à jour par ZIP signé installent l’application, les documents et la librairie fournie avec ses images. Si la librairie diffère, choisir **Replace** (remplacer), **Create a copy** (créer une copie) ou **Keep current library** (conserver la librairie actuelle). La copie est installée dans un dossier versionné voisin de l’exécutable et peut être ouverte par **Library > Load new library**. Les démonstrations existantes et les librairies situées ailleurs sont conservées. Après un échec d’installation ou de démarrage, les fichiers remplacés sont restaurés.

<p align="center"><img src="images/portable-update-library-choice.png" alt="Choix de mise à jour de la librairie avant installation du paquet signé." width="430"></p>
<p align="center"><em>Choix de mise à jour de la librairie avant installation du paquet signé.</em></p>

- À la première utilisation, **Help > Check for Updates...** ouvre la configuration Google Drive. Saisir le lien du dossier partagé et sélectionner le fichier local de clé API et la clé publique de signature.

## 2.1.0-RC20 — Version candidate Windows

Version candidate Windows pour les essais, diffusée via le OneDrive du mainteneur.

- Le binaire Windows révisé prend en charge les mises à jour signées depuis un dossier partagé Google Drive. Dans **Help > Check for Updates...**, sélectionner le lien du dossier, le fichier local de clé API et la clé publique de signature. **Check for Updates...** applique la mise à jour après les invites habituelles de sauvegarde.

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
