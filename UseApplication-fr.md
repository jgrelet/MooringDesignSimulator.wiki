# Utilisation

[English](UseApplication) · [Nouveautés](Whats-new-fr) · [Fonctions avancées](Interface-fr)

Ce guide suit le parcours courant, depuis un projet vide jusqu’au rapport. Commencer par [Installation](Installation-fr) si l’application n’est pas encore installée. Les conventions physiques sont expliquées dans [Modélisation](Modelisation-fr).

## Repérer les zones de l’écran

| Zone | Utilisation |
| --- | --- |
| Menus et barre d’outils | Ouvrir, enregistrer, annuler, simuler et préparer les documents. Les infobulles précisent les commandes. |
| Onglets de mouillages | Passer entre plusieurs projets ou variantes indépendants. Un astérisque indique des modifications non enregistrées. |
| Plan à gauche | Construire la ligne dans **Design**, puis examiner les plans calculés. Zoom et **Display** règlent l’affichage sur une ou deux colonnes. |
| **Component Library** | Choisir les composants par catégorie et les ajouter à la ligne. |
| **Component editor** | Modifier les propriétés du segment sélectionné, sa longueur, sa contrainte de profondeur ou sa fixation. |
| **Design / No current / Current / Preparation** | Choisir la conception modifiable, un résultat simulé ou la préparation enregistrée. Les plans calculés sont en lecture seule. |
| Tableaux et graphiques | Lire les résultats et sélectionner un composant pour le retrouver sur le dessin. |

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/design-overview.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/design-overview.png" alt="Vue d’ensemble : plan Design à gauche, librairie et éditeur à droite" width="900"></a>
</p>
<p align="center"><em>Vue d’ensemble : plan Design à gauche, librairie et éditeur à droite</em></p>

Vue Design : les menus et outils sont en haut, le plan à gauche, la palette et l’éditeur à droite. La fenêtre mémorise sa taille et sa position ; l’ajuster avec ses bordures. Zoom et affichage sont partagés entre les vues du mouillage actif ; les autres mouillages gardent leurs réglages.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png" alt="Librairie de composants avec catégories et filtre" width="900"></a>
</p>
<p align="center"><em>Librairie de composants avec catégories et filtre</em></p>

La librairie tabulaire s’ouvre avec **Library > Show library**. Son filtre recherche dans les noms et propriétés ; le panneau reste en lecture seule. Redimensionner ses colonnes ou son séparateur pour afficher les valeurs utiles.

## 1. Ouvrir ou créer un mouillage

1. Charger la librairie fournie, `library/Library-v2.xlsx`, avec **Library > Load new library** si nécessaire.
2. Ouvrir un projet avec **File > Open mooring**, ou choisir **New mooring**.
3. Dans **Configuration > Define project**, renseigner le nom et les informations du projet. Vérifier la référence de profondeur et les conditions environnementales.
4. Enregistrer avec **Save As** sous un nouveau nom pour conserver l’original. Le format natif est `*.mooring.sqlite3` ; l’extension est ajoutée automatiquement.

Pour découvrir l’application, ouvrir `examples/demo/FC1.mooring.sqlite3` ou `FC4.mooring.sqlite3`. `FC4-current-profile.csv` fournit un profil de courant. Les fichiers `.py` du dossier sont des projets texte pour l’import V1, pas des programmes à exécuter.

Chaque mouillage possède ses propres contraintes, courant et historique Annuler/Rétablir. Ouvrir un fichier déjà ouvert retrouve son onglet. **File > Duplicate mooring**, également disponible par clic droit sur l’onglet, crée une variante non enregistrée avec sa géométrie et son courant ; les simulations ne sont pas copiées. Enregistrer chaque variante séparément. **Rename mooring…** renomme aussi le fichier d’un projet enregistré et sauvegarde ses modifications.

Déplacer les onglets pour organiser une campagne. Leur ordre et le mouillage actif sont restaurés au démarrage ; relancer les simulations après réouverture. Fermer un projet modifié propose de sauvegarder ou d’abandonner les changements. **Save As** protège les fichiers déjà ouverts dans un autre onglet. Enregistrer régulièrement : les bases de travail et la reprise de session ne remplacent pas une sauvegarde explicite.

**File > Export** propose également un instantané JSON lisible, réimportable séparément du PDF. À l’ouverture d’un projet, ses propriétés de composants enregistrées sont conservées. **Library > Reload current library** actualise explicitement les composants depuis le classeur : vérifier ensuite la géométrie, sauvegarder et relancer la simulation. Modifier une librairie suit le [guide de la librairie](Component-library-fr), notamment pour les formats XLS/XLSX, les masses et les images.

## 2. Construire la ligne

Choisir la catégorie et le composant dans la librairie, sélectionner un point d’insertion dans Design, puis utiliser **Add selected**. **Insert: Before / After** détermine de quel côté insérer. Le glisser-déposer depuis la librairie est également disponible.

Utiliser **Move up / Move down**, leurs entrées contextuelles, ou faire glisser l’image ou le nom d’un composant de la ligne principale vers la ligne bleue d’insertion. Un câble support se déplace avec ses instruments clampés. **Delete** supprime la sélection ; **Undo/Redo** restaure ou réapplique une modification. Une modification de conception rend les résultats concernés périmés.

### Sélection et actions groupées

| Geste | Action |
| --- | --- |
| Clic | Sélectionner un segment et afficher son éditeur. |
| Ctrl+clic | Ajouter ou retirer un segment de la sélection. |
| Shift+clic | Sélectionner une plage. |
| Ctrl+A | Sélectionner toute la ligne, instruments clampés inclus. |
| Ctrl+C / Ctrl+X / Ctrl+V | Copier / couper / coller le groupe, selon **Before / After**. |
| Échap | Quitter une sélection multiple ou annuler une action en cours. |

Dans un champ texte, ces raccourcis gardent leur fonction d’édition. Copier un support inclut ses instruments ; copier un instrument clampé inclut son support et les autres instruments attachés. Le collage conserve les contraintes et convertit les positions entre références de profondeur : les vérifier dans le projet destinataire. La profondeur de déploiement d’une ancre copiée doit être redéfinie. Un second câble `ajustable` ou plusieurs `auto` dans le même intervalle sont refusés.

Le clic droit sur une sélection de même catégorie permet **Flip vertically**, **Visual scale…** et **Replace component type…** sur le groupe. L’échelle visuelle ne modifie que les segments sélectionnés, sans changer leurs dimensions physiques ni la librairie ; les nouvelles insertions gardent l’échelle de la librairie. Le remplacement propose la même catégorie et conserve les contraintes et attaches compatibles ; une incompatibilité annule le lot.

**Lock / Unlock** traite tous les câbles ou instruments sélectionnés de même catégorie. Si les états diffèrent, choisir explicitement de verrouiller ou déverrouiller le groupe. Les actions groupées sont annulables en une étape. Avec plusieurs catégories, Flip, Visual scale, Replace et Lock/Unlock sont désactivés ; Copy/Cut/Paste et Delete gardent leurs conditions habituelles. Insert, Move up/down, Clamp et Unclamp exigent une sélection simple. Supprimer des attaches non sélectionnées demande confirmation.

**Edit > Unlock instruments** libère les profondeurs imposées des instruments sans déplacer leurs attaches ; **Unlock rope lengths** retire les verrous sans changer les longueurs ni les rôles. Chaque commande s’annule en une étape et demande de recalculer les résultats concernés.

### Compléter les extrémités des câbles

Sélectionner les câbles avec Ctrl+clic, choisir une manille ou un autre terminal dans la librairie, puis appuyer sur **F4** (**Edit > Add rope terminals**). Les autres composants sélectionnés sont ignorés. Les extrémités équipées ne sont pas doublées. **Chain + Ring** ne remplace pas une manille d’extrémité : une connexion distincte est ajoutée entre cet assemblage et le câble, y compris le nylon près de l’ancre.

Sans terminal sélectionné, le dernier choix de la session est réutilisé ; sans choix antérieur, une liste est proposée. Pour deux câbles sélectionnés contigus, choisir un terminal partagé ou deux terminaux ; cette réponse est mémorisée pour la session. Annuler ne change rien ; Undo retire tout l’ajout groupé. Les instruments clampés restent sur leur support.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/f4-selection-aligned-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/f4-selection-aligned-rc17.png" alt="Sélection des câbles après ajout groupé des terminaux" width="900"></a>
</p>
<p align="center"><em>Sélection des câbles après ajout groupé des terminaux</em></p>

### Lire le plan du mouillage

Le dessin est un schéma de la ligne, avec les composants de haut en bas et leur numéro. Les profondeurs annotées portent les valeurs physiques ; les câbles sont raccourcis graphiquement pour garder le plan lisible. Les instruments clampés sont dessinés sur leur câble porteur. Utiliser **Zoom** et **Display: 1 column / 2 columns** pour adapter la vue.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-plan.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-plan.png" alt="Plan complet de FC1 en deux colonnes, avec composants, profondeurs et instruments clampés" width="900"></a>
</p>
<p align="center"><em>Plan complet de FC1 en deux colonnes, avec composants, profondeurs et instruments clampés</em></p>

## 3. Définir longueurs et contraintes

Sélectionner un composant dans Design. Les listes et cases de l’éditeur s’appliquent immédiatement ; valider les valeurs numériques avec Entrée ou en quittant le champ. Les longueurs et profondeurs sont affichées avec une décimale, mais les calculs et l’enregistrement conservent la précision complète.

| **Depth constraint** | Effet |
| --- | --- |
| **Free** | La position suit la ligne ; sa valeur calculée est en lecture seule. |
| **Impose this depth** | Maintient une position dans la géométrie nominale de Design. |
| **Scientific target** | Conserve un objectif d’immersion pour préparer les longueurs sous tension. La cible bleue n’immobilise pas l’instrument dans toute simulation. |

En référence `surface`, la profondeur est positive vers le bas ; en référence `bottom`, il s’agit d’une hauteur positive au-dessus du fond. Vérifier la bathymétrie avant de changer de référence.

Pour les câbles, saisir une longueur **fixed** connue. **auto** résout une longueur provisoire entre deux positions connues, puis devient fixed ; un seul câble auto est admis par intervalle. **ajustable** réserve un câble au réglage de la profondeur du lest. **Lock this length** protège une longueur fixe contre les corrections automatiques. Voir [Contraintes et corrections](Interface-fr#contraintes-et-corrections) pour les propositions individuelles ou globales.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/depth-selector-immediate-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/depth-selector-immediate-rc17.png" alt="Sélecteur de contrainte de profondeur" width="464"></a>
</p>
<p align="center"><em>Sélecteur de contrainte de profondeur</em></p>

### Instruments clampés

Dans la prochaine mise à jour, **Clamp distance**, à droite de **Display**, permet de lire la distance entre parenthèses depuis le haut (**from top**, choix initial, affiché **FT**) ou le bas (**from bottom**, affiché **FB**) du câble. Seul l’affichage change : profondeur, attache et calculs restent identiques.

À l’ajout d’un lest, une masse sèche nulle ou non définie déclenche un avertissement ; le lest reste modifiable dans l’éditeur.

<p align="center"><img src="images/clamp-distance-reference.png" alt="Exemple nominal : câble de 100,0 m, instrument à 25,0 m du haut ou 75,0 m du bas." width="900"></p>
<p align="center"><em>Exemple nominal : câble de 100,0 m, instrument à 25,0 m du haut ou 75,0 m du bas.</em></p>

Glisser un instrument clampable sur un support compatible, puis définir **Target depth** ou **Clamp ratio**. Ces champs sont liés ; le dernier modifié détermine la fixation. Le libellé **(clamped)** identifie l’instrument dans Design et les documents, sans changer son nom dans la librairie.

Les corrections de géométrie conservent les profondeurs nominales imposées en ajustant les attaches sur leur support d’origine. Une cible encore valide dans ce support ne demande pas de ressaisie identique. Une position réellement hors support reste signalée et doit être corrigée avant simulation. Les attaches libres et les cibles scientifiques suivent leurs règles distinctes.

Cliquer sur l’instrument ou sa ligne dans Segments encadre sa propre ligne en bleu et fait défiler le plan vers lui ; sélectionner le câble encadre le support entier. Les tableaux et le PDF rangent les instruments sous leur support, du haut vers le bas, en conservant leurs numéros. **Unclamp** supprime l’instrument comme Delete, en conservant le câble ; Undo restaure l’instrument et son attache.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/clamped-instrument-focus.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/clamped-instrument-focus.png" alt="Cadre de sélection propre à l’instrument clampé" width="781"></a>
</p>
<p align="center"><em>Cadre de sélection propre à l’instrument clampé</em></p>

## 4. Simuler et consulter les résultats

Définir le courant avec **Configuration > Set environmental conditions** : saisir les points profondeur/vitesse ou importer CSV/TXT ou NetCDF. Les vitesses signées, en m/s, représentent les deux sens d’un axe horizontal fixe. Vérifier unités et aperçu avant validation.

Lancer **Simulate** ou **F5**. Corriger d’abord les longueurs non résolues, les contraintes incompatibles et les attaches hors support. **No current** montre la référence sans courant ; les onglets **Current** montrent les profils comparés. Le plan associé reste en lecture seule ; revenir à Design pour modifier la ligne.

Dans **Summary**, vérifier convergence, lest et limites de lancement. **Segments** détaille les valeurs par composant ; **Inventory**, **Breaking strength**, **Rupture recovery** et **Charts** complètent l’analyse. Cliquer une ligne retrouve le composant sur le dessin. **Undock results** détache les résultats ; fermer cette fenêtre les réintègre. Si les résultats sont périmés, **Run simulation** les recalcule directement.

Pour comparer les scénarios, lire les colonnes ou interpréter les forces, consulter [Fonctions avancées](Interface-fr) et [Modélisation](Modelisation-fr).

## 5. Préparer les longueurs et exporter

Pour atteindre les immersions scientifiques avec allongement, ouvrir **Simulate > Adjust rope lengths… (F6)**. Choisir le scénario, examiner les verrous, calculer puis valider uniquement une proposition dans la tolérance. **Apply** adopte les longueurs préparées et les attaches dans Design et conserve le résultat dans Preparation ; Cancel ne change rien. Les flotteurs et instruments à profondeur verrouillée deviennent alors des cibles scientifiques bleues ; les instruments libres ne sont pas convertis. Les [réglages, diagnostics et comparaisons](Interface-fr#ajuster-les-longueurs) sont détaillés dans le guide avancé.

Ouvrir **Report > Deployment Sheet (F7)** pour la fiche A3 ou **Generate report (F8)** pour le rapport à chapitres. Ces actions sont également dans **File > Print**. Choisir la source **Design** pour la géométrie nominale, ou une **Preparation** valide pour les immersions calculées dans son scénario. Une préparation périmée doit être recalculée avant export.

Dans l’aperçu, utiliser **Save PDF…** ou **Print…**. Les champs de terrain se remplissent ensuite dans un lecteur PDF compatible. Les PDF ne remplacent pas le projet éditable : enregistrer aussi le fichier SQLite. Voir [Options des rapports](Interface-fr#rapports-et-fiche-de-déploiement).

## Raccourcis principaux

| Touche | Action |
| --- | --- |
| F1 | Aide |
| F2 | Enregistrer le mouillage actif |
| F4 | Ajouter les terminaux aux câbles sélectionnés |
| F5 | Simuler |
| F6 | Adjust rope lengths |
| F7 | Deployment Sheet |
| F8 | Generate report |

**Help > Keyboard shortcuts…** présente la liste complète. Les raccourcis suivent les conditions d’activation des menus. Les commandes Ctrl existantes restent disponibles.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/keyboard-shortcuts-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/keyboard-shortcuts-rc17.png" alt="Résumé des raccourcis clavier" width="800"></a>
</p>
<p align="center"><em>Résumé des raccourcis clavier</em></p>

## Import V1

Si un composant est absent ou ambigu dans la librairie, l’import continue avec les segments reconnus. Le bilan final donne les positions et noms d’origine, ainsi que la raison de chaque omission. Les instruments d’un support absent sont aussi ignorés ; un instrument inconnu ne supprime pas son support reconnu. Un bas de mouillage manquant ne reporte ni sa contrainte ni son lest sur le composant précédent. La barre d’état indique un import partiel. Vérifier la géométrie incomplète et le lest avant simulation. Le fichier V1 d’origine reste intact. Les données mal formées et une conversion dangereuse du poids immergé en masse sèche bloquent toujours l’import.

Le nom historique du lest **1 Rain train** peut correspondre à **Rain train** dans la librairie actuelle si l’entrée originale est absente. L’import exige un unique lest renommé et conserve sa densité pour convertir le poids immergé en masse sèche. Les chiffres des autres noms de composants restent significatifs. L’export V1 rétablit **1 Rain train** lorsque la librairie de référence l’exige.

Les projets V1 s’importent depuis des fichiers texte `.py` avec File > Import ; ne pas les exécuter comme programmes Python.

L'importeur gère :

- la conversion des conventions de profondeur V1 vers la V2 (positif vers le bas) ;
- la migration vers le modèle SQLite V2 ;
- le repli sur la profondeur d'eau du projet si la profondeur du dernier segment principal est absente.

### Journaux et import V1

**Help > View Logs...** ouvre le journal courant dans l’éditeur de texte par défaut. Les fichiers rotatifs conservent les diagnostics DEBUG ; WARNING signale les opérations échouées ou les résultats dégradés. `--debug` active les diagnostics dans la console. Joindre les détails pertinents du journal à un signalement.

Les masses immergées des ancres V1 sont converties en masses sèches selon leur densité. Réimporter le fichier V1 original pour corriger un import antérieur à cette conversion. Les cordages auto importés deviennent fixes lorsque leur intervalle de profondeur est délimité et non ambigu ; contrôler la géométrie obtenue.

## Export vers Mooring Simulator V1

Utiliser **File > Export for Mooring Simulator V1** pour enregistrer un projet texte `.py` sans modifier le projet V2. Les longueurs fixes, les ratios de clampage, les profondeurs, le profil de courant et le poids immergé du lest sont exportés. Résoudre d’abord les cordages encore en auto.

L’export privilégie les noms exacts, puis les correspondances uniques en ignorant la casse, les espaces, les tirets et les underscores, dans la librairie V1.1 de référence fournie, `library/Library-v1.xls`. Les correspondances uniques sont écrites avec leur nom exact V1 sans renommer les composants V2. Les noms absents ou ambigus sont listés dans un avertissement après l’enregistrement du fichier. **La V1 ignore silencieusement les composants absents de sa librairie active**, y compris le flotteur de tête : les longueurs et profondeurs du mouillage importé peuvent donc être incorrectes. Ajouter les composants signalés à la librairie V1 avec les mêmes noms et propriétés physiques, puis vérifier que le mouillage est complet avant de simuler. Renommer un autre flotteur ne la rend pas équivalente.

Une librairie V1 personnalisée peut différer de la référence : ce contrôle est une aide, pas une garantie. Conserver `Library-v1.xls` pour la compatibilité V1 ; ne pas la charger comme librairie V2.

L’export exige une bathymétrie positive et un lest en dernier sur la ligne principale. Le format V1 accepte au maximum un instrument clampé par support : diviser le support avant export si nécessaire. Une longueur auto non résolue, une position hors de l’eau ou une densité de lest invalide entraîne un refus expliqué. Le profil de courant exporté est limité à la colonne d’eau, avec interpolation au fond ou prolongement de la vitesse la plus proche.

<!-- wiki-navigation -->

---

[← Précédent : Installation](Installation-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Fonctions avancées →](Interface-fr)
