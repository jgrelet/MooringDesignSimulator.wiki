# Utilisation de l’application

## À venir : commandes Design et arrondi des longueurs

Pour RC17, voir les [raccourcis, terminaux rapides et modes de profondeur](Interface-fr#améliorations-design-de-rc17). Cette page décrit les parcours de RC17.

Une modification manuelle de longueur conserve la valeur saisie : le câble modifié est exclu de la compensation, recherchée au-dessus s’il est raccourci et en dessous s’il est allongé. Seuls les câbles admissibles non verrouillés du même intervalle entre profondeurs imposées sont proposés ; sans candidat, un message d’erreur remplace la proposition. Voir la capture dans la section à venir de l’interface.

Les corrections successives après ajout des terminaux synchronisent les profondeurs clampées imposées avec leurs ratios et supports, sans devoir ressaisir une cible inchangée. Les positions hors support restent signalées ; les cibles scientifiques conservent leurs ratios.

Après arrondi au pas choisi, **Adjust rope lengths** recherche des longueurs voisines si une cible sort de la tolérance. Chaque essai recalcule l’équilibre complet. Le calcul conserve les verrous des câbles, les supports d’origine des clamps et la tolérance demandée ; il ne force pas un résultat lorsqu’aucune proposition admissible n’est trouvée.

![Préparation après correction des arrondis](images/preparation-rc17.png)

*Version en développement, copie isolée du projet C1 avec une ancre sèche de 500 kg : pas et tolérance de 0,1 m, segment #2 non verrouillé, cibles respectées. Le câble automatique nul du fichier fourni a été retiré de la copie pour reproduire la configuration des captures du mainteneur.*


[English version](UseApplication).

Ce guide décrit les manipulations de la version indiquée sur [Accueil](Home-fr). Pour les changements par version, consulter l’[historique](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

## Démarrage rapide

1. Charger une librairie de composants via le menu `Library`.
2. Créer un projet ou ouvrir un fichier `*.mooring.sqlite3`.
3. Définir les métadonnées et la configuration globale.
4. Construire la ligne de mouillage dans le workspace.
5. Définir le profil de courant environnemental.
6. Lancer la simulation.
7. Consulter les résultats et générer le rapport PDF.

## Taille de la fenêtre

L’application mémorise la taille, la position et l’état maximisé de la fenêtre principale à sa fermeture. La restauration tient compte de l’écran disponible, notamment après un changement de moniteur. Au premier lancement, la fenêtre s’ouvre maximisée. La redimensionner directement avec ses bordures ; la configuration globale ne contient plus de champs de largeur ou hauteur d’écran. Valider la configuration globale ne redimensionne pas la fenêtre principale.

## Exemples fournis

Ouvrir les projets du dossier `examples/demo/` livré avec l’application :

| Fichier | Usage |
| --- | --- |
| `FC1.mooring.sqlite3` | Projet natif pour découvrir Design et la simulation. |
| `FC4.mooring.sqlite3` | Ligne plus complète pour étudier les câbles, instruments et clampages. |
| `FC4-current-profile.csv` | Profil à importer dans les conditions environnementales de FC4. |
| `Luckyscale.mooring.sqlite3`, `Microrio.mooring.sqlite3` | Autres projets natifs prêts à ouvrir. |
| `FC1.py`, `FC4.py`, `Luckyscale.py`, `Microrio.py` | Exemples pour l’import V1. |

Utiliser **File > Save As** pour conserver une variante sans remplacer l’exemple.
## Format de projet

En référence **surface**, la profondeur imposée au lest est enregistrée dans le champ SQLite `project.water_depth` et les instantanés JSON. Avant une lecture externe d’un ancien projet, le rouvrir puis l’enregistrer dans l’application. En référence **bottom**, la profondeur d’eau est un paramètre explicite.


Format natif : fichier SQLite `*.mooring.sqlite3`.

L'application accepte aussi :

- l'export/import JSON pour des snapshots lisibles ;
- l'import/export au format V1 historique (`.py`), avec contrôles de compatibilité ; voir les sections dédiées ci-dessous.


Les sorties PDF sont des documents de travail, distincts du projet SQLite :

- **Report > Generate report** produit un rapport PDF dont les chapitres sont sélectionnables : figure, graphiques, résumé, segments, inventaire, marquage des câbles et analyses de récupération/rupture.
- **Deployment Sheet** produit la fiche de préparation A3 avec le dessin et les champs de terrain.
- Dans l’aperçu, **Save PDF…** enregistre le document. Les champs de terrain se remplissent dans un lecteur PDF compatible ; les PDF ne se réimportent pas comme projets éditables.
- La source choisie (**Design** ou **Preparation**) détermine la géométrie exportée ; voir la section consacrée aux rapports.

## Plusieurs mouillages pour une campagne

Save et Save As sont disponibles uniquement si le concepteur actif contient au moins un segment. Fermer le dernier onglet laisse un concepteur vide Untitled. Ouvrir un projet réutilise le concepteur actif vide et non enregistré s’il n’a aucune modification en cours, même si sa base de travail a été restaurée au démarrage. Un mouillage déjà enregistré, ou un mouillage vide dont les informations de projet ou les conditions environnementales ont été modifiées, conserve son onglet. Les nouveaux onglets réutilisent la librairie chargée ; après modification de son fichier Excel, utiliser **Library > Reload current library**. La commande **Help > User documentation (Wiki)** ouvre le guide public anglais/français dans le navigateur.

Chaque mouillage ouvert possède son onglet au-dessus du concepteur. **File > New mooring** et **Open mooring** ajoutent un projet sans remplacer les autres. Ouvrir un fichier déjà ouvert sélectionne son onglet. Un astérisque `*` indique un travail non sauvegardé. Chaque onglet conserve sa bathymétrie, sa référence de profondeur, son profil de courant, sa sélection, ses simulations et son historique Annuler/Rétablir. Le changement d’onglet retrouve les vues existantes ; les résultats de simulation détachés sont réintégrés avant de passer à un autre mouillage.

**File > Duplicate mooring** copie la conception complète et le profil de courant dans un nouvel onglet non sauvegardé. Les contraintes de profondeur, les élingues verrouillées, le cordage ajustable et les instruments clampés sont conservés. Les résultats de simulation ne sont pas copiés : adapter le nouveau mouillage, l’enregistrer sous un autre nom et lancer sa simulation. La sauvegarde et les rapports concernent l’onglet actif. Save As ne peut pas écraser un fichier déjà ouvert dans un autre onglet.

Pour réutiliser une portion de ligne, **Ctrl+clic** sélectionne plusieurs segments et **Shift+clic** sélectionne une plage. Utiliser **Edit > Copy segments / Cut segments / Paste segments**, le menu contextuel d’un segment ou **Ctrl+C / Ctrl+X / Ctrl+V** lorsque le concepteur a le focus. Cliquer sur les noms ou les profondeurs avec Ctrl ajoute ou retire un segment ; Maj sélectionne une plage consécutive. L’éditeur affiche le dernier segment sélectionné, mais copier/couper utilise tout le groupe surligné. Appuyer sur Échap annule la sélection multiple et rend le focus au segment sélectionné avant la constitution du groupe. Ctrl+A sélectionne tous les segments du concepteur actif, y compris les instruments clampés : Ctrl+C puis Ctrl+V dans un autre mouillage transfère toute la ligne. Dans un champ de saisie, Ctrl+A sélectionne uniquement son texte. Dans les champs de saisie, ces raccourcis gardent leur fonction habituelle d’édition du texte. Le collage se fait avant ou après le segment courant selon **Insert**, ou en fin de ligne si elle est vide. Un cordage support et ses instruments clampés sont transférés ensemble ; sélectionner un instrument clampé inclut son support et les autres instruments qui y sont attachés.

Les groupes copiés conservent les longueurs fixes, les verrouillages, les rôles ajustables, les choix de contraintes et les ratios de clampage. Les positions cibles sont converties pour conserver l’immersion physique lors d’un collage entre les références surface/bottom, ou entre deux références bottom de bathymétries différentes. Vérifier toutes les profondeurs imposées pour le nouveau mouillage. Le collage est refusé s’il crée deux cordages **ajustable** ou plusieurs cordages **auto** dans un même intervalle. Les autres conflits géométriques sont signalés dans l’éditeur et bloquent la simulation jusqu’à correction. Les plans simulés restent non modifiables.

La coupe et le collage peuvent être annulés séparément dans leurs onglets respectifs. Fermer un onglet ou l’application propose de sauvegarder chaque mouillage non enregistré ; annuler le garde ouvert. Enregistrer chaque mouillage dans son propre fichier. Faire glisser les onglets pour réorganiser leur ordre. Au prochain lancement, tous les mouillages ouverts sont restaurés dans cet ordre et l’onglet précédemment actif est sélectionné. Les modifications abandonnées ne sont pas restaurées ; les projets enregistrés sont rouverts depuis leur dernière sauvegarde explicite. Les fichiers introuvables ou illisibles sont signalés sans empêcher la réouverture des autres mouillages. Les simulations doivent être relancées après réouverture.

La confirmation de fermeture identifie le mouillage avec le nom de son onglet (par exemple FC1). Un fichier enregistré est nommé sans son extension de projet ; un nouveau mouillage utilise son nom ou Untitled.

Dans le tableau **Segments** de simulation, **Static length**, **Design depth** et **Simulated depth** affichent une décimale en mètres, tout en conservant la précision complète des calculs.

Static length affiche uniquement la longueur nominale actuelle. Les comparaisons avec les longueurs initiales restent dans les tableaux dédiés à Preparation.

Les onglets des mouillages enregistrés affichent le nom du fichier sans son extension de projet. L’infobulle indique le chemin complet et le nom interne du projet, qui peut différer après duplication ou Save As. Les onglets non enregistrés affichent le nom du projet. **Open mooring** et Save partagent le dernier répertoire de projet choisi entre les onglets et les redémarrages ; annuler la boîte de dialogue conserve le répertoire précédent. La copie d’un mouillage enregistré reprend le nom de son onglet, même si son nom interne diffère. La sauvegarde respecte la confirmation de remplacement d’un fichier existant. Si la correction de l’extension désigne un autre fichier existant, une confirmation indique cette destination finale avant son remplacement. Les fichiers ouverts dans un autre onglet restent protégés.

La sauvegarde ajoute une seule extension `.mooring.sqlite3` ; saisir le nom du mouillage suffit. Les extensions répétées sont corrigées. À sa première sauvegarde, une copie prend le nom du fichier choisi comme nom de projet, sauf si elle a été explicitement renommée avec **Define project**. Son onglet est renommé immédiatement. Les chemins de session et de fichiers récents retrouvent les fichiers dont l’extension répétée a été corrigée.

Faire un clic droit sur un onglet pour **Rename mooring…** ou **Duplicate mooring**. La commande concerne l’onglet cliqué. Rename change le nom d’un projet non enregistré ; pour un mouillage enregistré, il sauvegarde aussi les modifications en cours et renomme son fichier dans le même répertoire. L’onglet est immédiatement mis à jour, les noms de fichier existants sont refusés et le prochain lancement rouvre le fichier renommé.

## Librairie de composants

Librairie Excel par défaut : `library/Library-v2.xls`.

Comportement actuel :

- le classeur est chargé dans un cache SQLite local ;
- le cache accélère les rechargements ;
- l'action `Show library` ouvre le dock tabulaire à la demande ;
- le workspace expose aussi une palette visuelle.

**Library > Show library** reprend le style des onglets
de catégorie de l'application. Sélectionnez une ligne complète ou double-cliquez
dessus pour ajouter le composant. Le champ compact **Filter** recherche dans les
noms et propriétés de toutes les catégories, en conservant l'onglet ouvert ; son
bouton d'effacement réaffiche toutes les lignes. La librairie est en lecture seule :
faites glisser les séparateurs des colonnes pour ajuster leur largeur et utilisez
les barres de défilement pour consulter les autres propriétés. La librairie
reste ancrée dans la fenêtre principale. Son bouton de fermeture compact devient
rouge au survol ; **Library > Show library** permet de réouvrir le panneau.
Faites glisser le séparateur sous le panneau pour ajuster sa hauteur.

![component library browser, avec onglets et filtre compact](images/component-library-browser.png)

Ajout de composants :

- `Add selected`
- glisser-déposer dans le workspace

Champs utiles pour le clampage :

- `supports_clamp` : le support accepte des instruments clampés ;
- `is_clampable` : le composant peut être clampé sur un support.

### Masses dans Excel

Depuis la librairie v2, **toutes les masses dans Excel sont saisies en valeurs positives** ; le solveur applique ensuite une **valeur négative** (flottabilité) ou une **valeur positive** (masse immergée).

- **Floats** — `Buoyancy (kg)` : flottabilité nette (**valeur positive**).
- **Ropes, Terminals, Instruments, Releases** — **masse immergée** (**valeur positive**, mesure atelier ou fiche technique).
- **Anchors** — `Mass (kg, dry)` : masse mesurée dans l'air ; si la valeur est laissée vide pour un lest, elle est calculée automatiquement par la simulation (solveur). `Density (kg/m³)` sert à la conversion vers la masse immergée.
- **Aire projetée** — pour un cylindre vertical (ancre, flotteur compact), utiliser la section circulaire $`\pi D^2/4`$, pas l'aire latérale $`D\times L`$. Pour un câble d'acier ou un cordage, environ $`D\times 1\,\mathrm{m}`$ par mètre.

Guide détaillé : [`docs/component-library-excel.md`](Component-library-fr) (non accessible depuis l'aide intégrée de l'application packagée).

### Migration de librairie et sauvegarde

Le classeur V2 et son cache SQLite portent des métadonnées de format. À l’ouverture d’une librairie historique reconnue, accepter la conversion dans un fichier V2 distinct et conserver l’original pour V1. Les formats inconnus ou plus récents sont refusés. Utiliser la librairie V2 fournie pour une nouvelle installation. Les anciens chemins par défaut absents sont redirigés vers la librairie V2 ; les librairies personnalisées ne sont pas toutes converties automatiquement.

Les modifications et annuler/rétablir utilisent une base de travail. **Save / Save As** met à jour le fichier du projet. **Discard** abandonne les modifications non enregistrées et restaure le dernier enregistrement explicite au prochain lancement ; un projet jamais enregistré est supprimé s’il est abandonné.

Ouvrir ou restaurer un mouillage enregistré conserve les propriétés sauvegardées de ses composants, même si la librairie a changé. Le chargement de la librairie pour son affichage ne marque pas le mouillage comme modifié. Pour actualiser ses composants depuis la librairie, sélectionner explicitement une librairie ou utiliser Library > Reload current library ; les composants modifiés nécessitent alors une sauvegarde et une nouvelle simulation.

## Workspace de conception

Zone centrale d'édition comprenant :

- vue graphique de la ligne ;
- palette de composants ;
- inspecteur / éditeur de segment ;
- zoom ;
- glisser-déposer selon la sélection ;
- menu contextuel sur les segments.

Actions principales :

- insérer avant ou après le segment sélectionné ;
- monter / descendre un segment ;
- supprimer ;
- retourner verticalement un composant compatible ;
- clamper ou déclamper un instrument ;
- **annuler / rétablir** les modifications (barre d'édition, Ctrl+Y pour rétablir).

Notes :

- la numérotation visible suit l'index de ligne ;
- le mode d'insertion par défaut est `After` ;
- toute modification invalide les résultats de simulation jusqu'au prochain calcul.

### Édition et marquage

**Visual scale...** dans le menu contextuel modifie uniquement les segments sélectionnés, même pour une sélection simple, y compris dans le PDF, avec annuler/rétablir. Les données de librairie et les dimensions physiques ne changent pas. Les nouvelles insertions conservent l’échelle de la librairie actuelle (vide signifie 1), même si les occurrences plus anciennes ont une autre échelle enregistrée. Pour harmoniser plusieurs occurrences, les sélectionner explicitement avec Ctrl, choisir **Visual scale...** et saisir une valeur commune.

Dans la fenêtre de fixation, Target depth et Clamp ratio se mettent à jour mutuellement ; le dernier champ modifié détermine la position. La marge de marquage configurée initialise le placement. Les alertes de profondeur dépendent des changements de profondeur haute ou de longueur du support ; les réglages sans effet géométrique ne réécrivent pas les profondeurs et ne déclenchent pas de contrôle. Appliquer les valeurs inchangées confirme une position vérifiée sans déplacer l’instrument.

La configuration globale accepte la calibration du compteur de la poulie compteuse en pourcentage ou en ratio. Le PDF associe chaque instrument à ses distances nominales et calibrées depuis les deux extrémités du support, avec la marge configurée lorsque applicable.

## Éditeur de segment

L'éditeur s'adapte à la catégorie du composant.

Exemples :

- câbles et cordages : `Length mode`, `Length value` ;
- instruments : `Target depth` ;
- ancres : `Anchor ballast` ;
- éléments clampables : `Clamp ratio`.

Pour les câbles et cordages :

- `fixed` : longueur connue ; le choix `auto` est grisé dès qu'un cordage devient fixe ;
- `auto` : longueur provisoire calculée dès qu'un cordage unique se trouve entre deux profondeurs connues, puis passée en `fixed` ;
- `ajustable` : un seul cordage au-dessus du lest dont la longueur suit la profondeur cible du lest ; sa longueur entre parenthèses et le repère [ajustable] apparaissent en ambre, et il conserve ce rôle après simulation, sauvegarde et réouverture ;
- `none` : pas de longueur éditable.

Les nouveaux cordages de la librairie démarrent en `auto`, y compris par glisser-déposer. Plusieurs cordages auto peuvent occuper des intervalles distincts séparés par un composant à profondeur fixée. L'éditeur empêche un second cordage auto dans le même intervalle ; un cordage déposé dans ce cas est inséré en `fixed` avec avertissement. Si des longueurs fixes ne rejoignent pas une profondeur cible, l'avertissement indique la longueur finale exacte proposée pour le cordage.

Le choix du mode de longueur est enregistré immédiatement. Appuyer sur **Entrée** dans un champ texte éditable valide ses valeurs. **Apply changes** n'est actif que si des modifications restent à valider. Le rôle `ajustable` reste disponible pour modifier ultérieurement la bathymétrie après simulation ou sauvegarde.

### Objectifs scientifiques et ajustement des câbles

les sélecteurs et cases de l’éditeur s’appliquent immédiatement. Les valeurs numériques sont enregistrées avec Entrée ou en quittant le champ. Choisir **Depth constraint > Scientific target** remplace le bouton de création séparé. **Report** propose aussi **Deployment Sheet (F7)** et **Generate report (F8)**, identiques à File > Print.

**Parcours de la version publiée RC16 :**

1. Sélectionner un flotteur ou un instrument dans **Design**, saisir sa profondeur puis valider avec **Entrée** ou **Apply changes**.
2. **Use as scientific target** adopte la profondeur comme objectif d’immersion ; l’éditeur affiche alors **Keep scientific target** et **Scientific target (m)**. Garder cette option cochée conserve l’objectif pour la préparation. Décocher le libère.
3. Modifier un objectif ne recalcule pas automatiquement les longueurs des câbles ou les positions des clamps. La profondeur nominale affichée peut donc différer de l’objectif.
4. **Adjust rope lengths…**, dans l’éditeur ou le menu **Simulate**, ouvre la recherche des longueurs permettant d’atteindre les objectifs après allongement sous le courant choisi. Les instruments clampés restent sur leur support d’origine.
5. Examiner les câbles modifiables, les verrous proposés, les écarts et la tolérance. **Calculate / Recalculate** ne modifie pas le projet. **Apply** adopte uniquement une proposition valide dans Design, actualise Preparation et recalcule les scénarios ouverts ; **Undo** restaure l’état précédent.

**Impose this depth** contraint la géométrie nominale pendant la construction. **Keep scientific target** conserve un objectif pour le calcul de préparation ; ce n’est pas la garantie que toute simulation, avec un autre courant, atteindra exactement cette profondeur.

![Éditeur avec objectif scientifique conservé](images/design-scientific-target.png)

![Choix des câbles et paramètres de préparation avant calcul](images/adjust-rope-lengths.png)

### Contraintes de position et longueurs d'élingues préparées

- **Impose this depth** maintient la profondeur saisie (référence surface) ou la hauteur au-dessus du fond (référence bottom) pendant la conception. Décocher laisse le composant suivre la ligne ; le champ affiche alors sa position calculée en lecture seule. Recocher impose cette position. Les cibles déjà sauvegardées restent imposées jusqu'à leur libération explicite. Une tête libre suit les variations de bathymétrie sans modifier les cordages fixes. La simulation peut néanmoins modifier l'immersion sous l'effet de l'allongement et du courant.
- Un cadenas après le nom du composant dans la colonne de droite identifie une profondeur imposée, y compris pour les instruments clampés ; il disparaît lorsque la position est libérée. Le cadenas à côté de la longueur d'un cordage indique, lui, une longueur verrouillée. Survoler le nom, la profondeur ou l’image d’un segment : sous son numéro et sa longueur, l’infobulle affiche la profondeur disponible (ou la hauteur au-dessus du fond) et son état Locked/Free. Les longueurs de cordage verrouillées sont indiquées séparément. Les infobulles restent en police normale.
- **Lock this length** protège une longueur préparée de cordage fixe ou d'élingue. Elle apparaît dans la couleur normale du texte, entre parenthèses avec un cadenas. Déverrouiller explicitement avant de modifier la longueur ou le mode. Un cordage verrouillé ne peut pas être `auto` ou `ajustable` et est exclu des ajustements automatiques et des propositions de correction.

le verrouillage exige une longueur finie et strictement positive. Les valeurs NaN et infinies sont refusées avant écriture des données du projet.

- **Apply correction** applique la longueur exacte proposée par l'éditeur, avec possibilité d'annulation. **Choose another rope** permet de cliquer sur un cordage non verrouillé du tronçon concerné ; un autre tronçon, un cordage verrouillé ou trop court sont refusés. **Échap** annule la sélection. Les positions clampées imposées doivent rester dans le support corrigé et sont conservées par actualisation des ratios. Les écarts supérieurs à 1 mm sont signalés.
- Ajouter des terminaux avant ou après simulation recalcule si possible un cordage `ajustable` dans son tronçon contraint. Sinon, appliquer une correction proposée ; les élingues verrouillées conservent leurs longueurs préparées.
- La simulation valide toute la conception, indépendamment de la sélection. Des positions imposées incompatibles, des cordages auto non résolus, des longueurs invalides, des clamps hors du support ou des composants hors de la colonne d'eau bloquent le calcul avec une boîte explicative. Les rappels d'information restent distincts des erreurs bloquantes.
- la ligne principale doit se terminer par un composant **Anchors** (lest au fond). Sinon, la simulation est bloquée : ajouter le lest ou le déplacer en fin de ligne principale. Les instruments clampés ne modifient pas cet ordre. Une masse de lest initialement nulle reste autorisée pour que la simulation puisse proposer une masse.

Contraintes de position et verrouillages persistent après sauvegarde/réouverture, simulation et actualisation de librairie.

### Comprendre les positions imposées

Chaque case **Impose this depth** concerne un seul composant. Libérer la tête ne libère pas un instrument en ligne : un instrument imposé à 500 m maintient encore le haut du mouillage. Avec des cordages fixes, passer le lest de 1200 à 1000 m ne permet pas de maintenir cet instrument à 500 m sans correction de longueur. Libérer aussi cet instrument permet de remonter toute la ligne de 200 m (tête 400 → 200 m, instrument 500 → 300 m). La règle est identique pour les imports V1 et les nouvelles conceptions ; les instruments clampés importés ne délimitent pas les tronçons de longueur de la ligne principale. Leurs positions d'attache imposées doivent néanmoins rester dans leurs supports.

Les infobulles du concepteur affichent le numéro du segment et sa longueur actuelle sous le type de composant. Avec **Choose another rope**, un segment refusé reste sélectionné et le bandeau explique le refus. **Apply correction** reste désactivé jusqu'au choix d'un cordage admissible ; **Échap** annule la sélection.

Le bouton **Apply correction to segment …** applique la proposition directement. Avec **Choose another rope**, cliquer sur un cordage admissible applique immédiatement la même correction, y compris sur le cordage proposé initialement. Aucun second clic de confirmation n'est nécessaire. **Undo** restaure la longueur précédente. Un refus précise la longueur disponible, la quantité à retirer et, si nécessaire, les deux composants imposés entre lesquels choisir un cordage.

## Instruments clampés

Un instrument clampable ne peut être attaché qu'à un support compatible.

Comportement UI :

- déposer sur un support valide crée une branche clampée ;
- déposer sur un support invalide affiche un avertissement ;
- un élément non clampable est inséré sur la ligne principale.

Pour les instruments clampés :

- `Target depth` et `Clamp ratio` restent liés ;
- le workspace peut afficher la profondeur cible ;
- le workspace peut afficher la distance de marquage depuis le haut du support ;
- le marquage redémarre à chaque segment de câble ou de cordage ; si le premier instrument fixé est voisin de l'extrémité supérieure, une **marge** est appliquée (1 m par défaut dans les nouvelles configurations, réglable dans `Configuration > Set global configuration` via **Rope marking tail (m)**).
- **Relecture des profondeurs cibles** :
  - **Rouge** : la profondeur cible enregistrée est **en dehors** du tronçon support (câble ou cordage) — à corriger avant la simulation.
  - **Orange** (texte et bordure dans le diagramme, champ mis en évidence dans l'inspecteur) : la profondeur reste dans le tronçon mais peut être **obsolète** après une modification de la ligne (longueur d'un câble ou d'un cordage, déplacement, tronçon d'ajustement) — vérifier `Target depth` puis appuyer sur **Entrée** dans ce champ, même si sa valeur est inchangée.
  - Les profondeurs cibles ne sont **plus modifiées automatiquement** après une modification de la ligne.

## Rope counter calibration

Ouvrir **Configuration > Rope counter calibration…**, ou **Edit measurement profiles…** dans la configuration globale. Cet étalonnage concerne les mesures atelier et le marquage PDF ; il ne change ni les longueurs physiques, ni le calcul d’allongement, ni les cibles scientifiques.

- Pour une correction commune, saisir **Default (unassigned)** : sa valeur est appliquée à tous les profils.
- Pour des corrections par câble, modifier un profil particulier : Default revient à 0 % et les autres corrections doivent toutes être renseignées explicitement, y compris 0 %, avant **OK**. **Entrée** valide un champ sans fermer la boîte.
- **Add profile** ajoute un profil de mesure. Le nommer puis l’associer aux références exactes de câbles dans **Cable assignments** ; aucun matériau n’est déduit du nom et la librairie Excel reste inchangée.
- **Load saved calibration** remplace le brouillon par l’étalonnage réutilisable enregistré. **OK** enregistre la copie du projet et les modèles pour les nouveaux projets ; les autres projets gardent leur propre copie. **Cancel** abandonne le brouillon.

$`L_{\mathrm{compteur}}=L_{\mathrm{Design}}\,k`$, où $`k`$ est le ratio d’étalonnage du compteur. Par exemple, −2,5 % correspond à 0,9750 : un câble de 100 m donne une lecture de 97,5 m. Les distances de marquage depuis le haut et le bas utilisent le même ratio ; la marge de queue reste distincte.

![Profils de mesure du compteur](images/rope-counter-profiles.png)

![Association explicite des câbles aux profils](images/rope-counter-assignments.png)

Voir aussi [Modélisation : étalonnage du compteur](Modelisation-fr#étalonnage-du-compteur-par-type-de-câble).

## Profil de courant environnemental

Le courant est une composante horizontale **signée**, en m/s, selon un axe fixe. Les valeurs positives et négatives représentent des sens opposés ; un profil peut changer de signe avec la profondeur. Le modèle plan ne définit pas un cap géographique. Vérifier les unités et le sens du profil importé.


Menu : `Configuration > Set environmental conditions`.

Workflows :

- saisie manuelle profondeur / vitesse ;
- import `CSV/TXT` ;
- export `CSV/TXT` (fichier réimportable) ;
- import `NetCDF` ;
- réinitialisation à un profil nul.

Conventions :

- profondeur positive vers le bas ;
- vitesse en `m/s`.

Un aperçu graphique permet de valider le profil avant confirmation.

## Simulation

**No current** affiche la référence calculée sans courant ; **Current 1**, **Current 2**, etc. affichent les résultats des profils comparés. Chaque onglet sélectionne son plan simulé en lecture seule à gauche, même dans la fenêtre détachée. **Design** retrouve le mouillage éditable. **Set new environmental conditions** lance un profil modifié dans un nouvel onglet ; modifier la conception invalide les comparaisons. Voir le [parcours de comparaison](Interface-fr#comparer-sans-courant-et-avec-plusieurs-courants).

Le résumé inclut notamment :

- lest minimal statique ;
- lest minimal de déploiement ;
- lest recommandé ;
- lest sélectionné ;
- borne structurelle maximale au lancement ;
- pourcentage de tension max au lancement ;
- vitesse terminale de lancement ;
- indicateurs de récupération (temps, dérive) le cas échéant ;
- référence de profondeur utilisée pour l'affichage.

Autres vues : `Segments`, `Inventory`, `Breaking strength`, `Rupture recovery`, `Charts`.

Graphes principaux : profil de mouillage, tension statique, tension de lancement, profil de courant, vitesse de lancement, backup profile, vitesse de remontée de la tête, angle des segments.

Survol interactif des graphes :

- `Static Tension` et `Launch Tension` affichent le nom du composant, le numéro de segment, la longueur du câble ou du cordage le cas échéant, et les valeurs tracées.
- `Launch Speed` affiche le composant en cours d'immersion, le numéro de segment, la longueur immergée, le temps et la vitesse ; le segment correspondant est surligné dans la vue de conception tant qu'un autre point du graphe n'est pas survolé.
- `Backup Profile` affiche les métadonnées de rupture au survol et surligne le segment de rupture dans la vue de conception avec la même règle de persistance lorsque le curseur quitte la courbe.
- La sélection d'un segment sur la vue conception du mouillage ne force pas le retour à l'onglet Design, ce qui permet de rester sur l'onglet Simulation pendant l'exploration des graphes.

### Résultats de simulation

Dans **Summary**, **Selected anchor dry** est la masse sèche choisie pour la conception ; **Selected anchor wet** est sa masse immergée. Ne pas confondre ces valeurs avec les minima et la recommandation calculés. **Static convergence** indique l’état de convergence ; **Launch end** indique la fin effective du calcul de lancement. Vérifier ces diagnostics avant d’interpréter les courbes.

**Recommended anchor dry** est affiché en premier et en gras, suivi de **Selected anchor dry**, également en gras. Consigne opérationnelle : généralement, retenir deux fois **Recommended anchor dry**, jusqu’à environ **1,5 t de lest sec sélectionné après multiplication par deux** (par exemple 500 kg recommandés → 1000 kg sélectionnés). Au-delà, le concepteur adapte le lest aux caractéristiques des éléments et aux contraintes de rupture. Vérifier les limites structurelles quelle que soit la masse. Cette marge pratique s’ajoute à la recommandation calculée, qui inclut déjà son propre coefficient de sécurité ; elle n’est pas appliquée automatiquement par le solveur.

**Simulation max rope piece (m)** vaut 50 m par défaut. Les réglages déjà enregistrés sont conservés. Summary indique la valeur utilisée ; son survol affiche les conseils de convergence. Comparer avec 50, 25 et 10 m jusqu’à stabilisation des profondeurs et tensions pertinentes.

**Segments** distingue **Design depth**, position nominale du début du segment, et **Simulated depth**, position calculée après allongement et inclinaison, selon la référence surface/fond choisie. Pour les instruments clampés, ces valeurs décrivent les positions d'attache. **Δz** donne la variation d'immersion au même point (positif vers le bas, négatif vers le haut), indépendamment de la référence affichée. Cliquer une cellule ou un numéro de ligne pour retrouver le segment dans Design.

**Breaking strength** indique les taux rupture statique et au lancement des câbles et terminaux : vert sous 100 %, rouge à partir de 100 %, orange si non évaluable. Il s’agit de pourcentages de résistance à la rupture, pas de CMU. Cliquer une ligne sélectionne le segment ; le PDF reprend ce tableau.

**Undock results** ouvre les résultats synchronisés dans une fenêtre séparée pour une meilleure expérience de lecture; **Dock results** ou sa fermeture les réintègre. Le survol des graphes affiche les valeurs et met en évidence le composant correspondant ; Current Profile affiche courant/profondeur sans sélectionner de segment. Launch Tension utilise le rouge pour le lancement et le bleu pour le statique. Launch Speed démarre à la surface, ancre en premier.

## Rapports

Menu : `Report > Generate report`.

Le PDF généré contient :

- métadonnées du projet ;
- figure de mouillage ;
- synthèse de simulation ;
- indicateurs déploiement et récupération ;
- tableau des segments ;
- inventaire ;
- marquage des câbles et cordages (distances depuis le haut et le bas de chaque tronçon, avec la marge de queue configurée en tête du tronçon lorsque applicable) ;
- pages de graphes.

### Aperçu PDF et fiche de préparation

Après simulation, **Report > Generate report** ouvre directement l’aperçu PDF intégré. Le sablier reste visible pendant sa préparation. Parcourir les pages et ajuster le zoom, puis choisir **Save PDF…** ou **Print…** (aperçu avant impression). Fermer sans enregistrer abandonne l’aperçu ; la sauvegarde est facultative et aucun lecteur PDF externe n’est nécessaire.

Sans simulation, **File > Print > Deployment Sheet…** produit une fiche A3 sur une ou deux colonnes. La disposition continue Mooring Figure conserve les proportions des composants et les groupes de support, avec noms des instruments et cases S/N vierges. Rouvrir après modification de la conception. Les mêmes actions Save PDF et Print sont disponibles.

Le rapport conserve Mooring Figure malgré le retrait de l’onglet Mooring à l’écran. Les tableaux présentent une ligne par composant avec les poids immergés individuels et un total de groupe identifié sur la ligne du support. Les instruments, largueurs, lests et le flotteur de tête ont un texte noir sur fond bleu clair. Les profondeurs de ligne principale correspondent aux extrémités hautes depuis la surface. Les graphes occupent deux tracés pleine largeur par page. L’inventaire utilise Quantity/pcs pour les quantités et m pour les longueurs.

## Import V1

Les projets V1 peuvent être importés depuis des fichiers Python.

L'importeur gère :

- la conversion des conventions de profondeur V1 vers la V2 (positif vers le bas) ;
- la migration vers le modèle SQLite V2 ;
- le repli sur la profondeur d'eau du projet si la profondeur du dernier segment principal est absente.

### Journaux et import V1

**Help > View Logs...** ouvre le journal courant dans l’éditeur de texte par défaut. Les fichiers rotatifs conservent les diagnostics DEBUG ; WARNING signale les opérations échouées ou les résultats dégradés. `--debug` active les diagnostics dans la console. Joindre les détails pertinents du journal à un signalement.

Les masses immergées des ancres V1 sont converties en masses sèches selon leur densité. Réimporter le fichier V1 original pour corriger un import antérieur à cette conversion. Les cordages auto importés deviennent fixes lorsque leur intervalle de profondeur est délimité et non ambigu ; contrôler la géométrie obtenue.

Les cases S/N de la fiche A3 sont définies par les libellés d'équipements de la librairie (`serial_number_labels`). Elles suivent les données du composant, y compris pour les largueurs et les équipements intégrés aux flotteurs. Séparer les noms par `|` : `RBR|Microcat` crée deux cases. Une valeur vide ne crée aucune case. Actualiser les composants du projet depuis la librairie modifiée pour appliquer ces libellés à un projet existant.

## Export vers Mooring Simulator V1

Utiliser **File > Export for Mooring Simulator V1** pour enregistrer un projet texte `.py` sans modifier le projet V2. Les longueurs fixes, les ratios de clampage, les profondeurs, le profil de courant et le poids immergé du lest sont exportés. Résoudre d’abord les cordages encore en auto.

L’export privilégie les noms exacts, puis les correspondances uniques en ignorant la casse, les espaces, les tirets et les underscores, dans la librairie V1.1 de référence fournie, `library/Library-v1.xls`. Les correspondances uniques sont écrites avec leur nom exact V1 sans renommer les composants V2. Les noms absents ou ambigus sont listés dans un avertissement après l’enregistrement du fichier. **La V1 ignore silencieusement les composants absents de sa librairie active**, y compris la flotta de tête : les longueurs et profondeurs du mouillage importé peuvent donc être incorrectes. Ajouter les composants signalés à la librairie V1 avec les mêmes noms et propriétés physiques, puis vérifier que le mouillage est complet avant de simuler. Renommer une autre flotta ne la rend pas équivalente.

Une librairie V1 personnalisée peut différer de la référence : ce contrôle est une aide, pas une garantie. Conserver `Library-v1.xls` pour la compatibilité V1 ; ne pas la charger comme librairie V2.

L’export exige une bathymétrie positive et un lest en dernier sur la ligne principale. Le format V1 accepte au maximum un instrument clampé par support : diviser le support avant export si nécessaire. Une longueur auto non résolue, une position hors de l’eau ou une densité de lest invalide entraîne un refus expliqué. Le profil de courant exporté est limité à la colonne d’eau, avec interpolation au fond ou prolongement de la vitesse la plus proche.
## Cache et reprise de session

**Configuration > Clean cache…** affiche le nombre et la taille des fichiers temporaires inutilisés et demande confirmation. Les mouillages ouverts, leur historique Annuler/Rétablir, les fichiers enregistrés, la configuration, les journaux et les copies référencées pour la reprise de session sont conservés. Les anciennes copies de récupération non référencées peuvent contenir du travail non enregistré et seront supprimées définitivement si vous confirmez. Fermer les autres instances, y compris les anciennes versions. Un fichier verrouillé ou inaccessible est signalé.

À la fermeture normale, les historiques temporaires et les copies de travail des mouillages enregistrés sont supprimés ; les copies nécessaires à une reprise non enregistrée restent conservées. Sous Windows, la configuration se trouve dans `AppData/Local/mooringDesignSimulator`, les bases de travail dans `cache` et les journaux dans `Log`. Les paramètres et sessions de l’ancien dossier restent lisibles. Les journaux gardent une rotation de 5 Mo par fichier avec cinq sauvegardes. Une erreur de reprise distingue un fichier manquant d’un échec de lecture ; consulter **Help > View Logs** et rouvrir le fichier original.

Les nouvelles configurations laissent l’auteur du projet vide ; le renseigner via **Configuration > Define project**.

![Nettoyage du cache](images/cache-cleanup-unreleased.png)

À la fermeture, les anciens paramètres et journaux sont archivés dans Log/legacy-storage ; l’ancien dossier dupliqué est supprimé uniquement s’il est vide. Les fichiers inconnus et les bases de récupération sont conservés.

## Rapports et sélection

<h3>Chapitres du rapport et formulaires de terrain</h3>
<p>Avant <b>Report &gt; Generate report</b>, choisir les chapitres à inclure. Ils sont tous cochés initialement ;
les choix validés sont mémorisés entre projets et redémarrages. Sélectionner au moins un chapitre.
Annuler conserve les préférences précédentes. Le volet Contents reste visible à gauche pendant la lecture. Cliquer un chapitre pour le rejoindre ; ce volet n’est pas imprimé. Le PDF enregistré conserve les signets des chapitres pour les lecteurs externes compatibles.</p>
<p>La première page du rapport et de la fiche de préparation A3 contient neuf champs PDF remplissables et vierges :
latitude et longitude des positions visée, finale et triangulée, puis date, heure et opérateur.
Utiliser <b>Save PDF…</b>, puis remplir et enregistrer ces champs dans un lecteur PDF compatible.
L'aperçu de l'application ne permet pas leur saisie.</p>
<p>Dans <b>Rope Markings</b>, <b>Design length (m)</b> est suivi de <b>Measured counter length (m)</b> :
la longueur de conception multipliée par le coefficient d'étalonnage du compteur, même pour les câbles sans instrument.
La queue de marquage n'est pas ajoutée à cette longueur. <b>Measured counter from top/bottom (m)</b> conservent les repères
étalonnés depuis le haut et le bas ; la queue configurée continue à s'appliquer aux positions de marquage.</p>
<h3>Sélection, verrouillages et export V1</h3>
<p>Cliquer un segment dans Design ou dans le plan simulé actif sélectionne et révèle sa ligne dans Segments.
Un clic dans le tableau retrouve le composant dans le plan actif, y compris les instruments clampés et les câbles
découpés pour le calcul, sans changer d'onglet. Toute la ligne sélectionnée passe en gras ; la précédente retrouve sa police normale. Les résultats restent en lecture seule.</p>
<p>Dans Design, faire un clic droit sur un instrument ou un câble fixe éligible, puis choisir <b>Lock 🔒</b>
ou <b>Unlock 🔓</b>. Ces actions reprennent les règles de profondeur/longueur de l'éditeur et acceptent Undo/Redo.
Les longueurs automatiques et ajustables ne peuvent pas être verrouillées. Le cadenas reste affiché avec le texte de couleur normale.</p>
<p>L'export V1 privilégie les noms exacts de la librairie, puis les correspondances uniques en ignorant la casse,
les espaces, les tirets et les underscores. Il écrit le nom exact de la librairie V1 sans renommer les composants V2.
Les noms absents ou ambigus sont signalés ; vérifier ces composants dans la librairie V1 avant import.</p>

<ul>
      <li>Le tableau des segments présente une ligne par composant. Les instruments clampés indiquent leur support.
Weight conserve les poids immergés individuels et affiche un total de groupe explicitement identifié sur la ligne du support.
Les instruments, largueurs, lests et le flotteur de tête ont un texte noir sur fond bleu clair sur toute la ligne.
Les autres flottabilités conservent leur fond normal. Les profondeurs sont mesurées depuis la surface au haut des éléments
principaux et aux points d'attache des instruments clampés. Les valeurs de simulation sont inchangées.</li>
</ul>

### Aperçu du rapport

## préparer les longueurs des câbles

Après validation de la conception et de sa simulation statique, choisir **Simulate > Adjust rope lengths…**. Sélectionner **No current** par défaut ou un profil de courant. Les immersions scientifiques des instruments restent verrouillées. Les instruments clampés glissent sur leur câble support d'origine pour retrouver leur immersion ; ni leur ancien ratio ni leur distance depuis l'extrémité haute ne sont conservés.

1. Vérifier les câbles verrouillés puis choisir **Calculate / Recalculate**. L'assistant utilise le premier câble éligible déverrouillé depuis le haut de chaque intervalle entre les objectifs de la ligne principale ; les câbles ajustables sont exclus. Les longueurs automatiques restantes sont résolues avant les essais.
2. Les lignes rouges indiquent les immersions non atteintes. Préparer le déverrouillage d'un câble puis recalculer. Verrouiller un autre câble permet de sélectionner le suivant. Les instruments ne sont jamais déverrouillés. Un clamp reste sur son support d'origine et les longueurs doivent rester positives.
3. Vérifier les longueurs proposées et les écarts d'immersion. **Apply** exige que chaque objectif soit atteint dans la tolérance choisie après arrondi des longueurs au pas choisi. Chaque essai recalcule l'équilibre statique complet, dans une limite de 50 itérations ; changer une longueur peut modifier plusieurs immersions.

Les essais et verrouillages préparés ne modifient pas le projet. **Cancel**, y compris pendant le calcul, ne change rien. Apply adopte la préparation validée comme base de travail modifiable, comme décrit ci-dessous.

Apply adopte dans Design les longueurs de câbles, les positions de clamps et les verrouillages de câbles validés comme nouvelle base de travail modifiable, en conservant les objectifs scientifiques et les contraintes de profondeur des instruments. L’onglet Preparation en lecture seule conserve les longueurs préparées et les immersions calculées sous tension dans son scénario enregistré. Double-cliquer sur cet onglet pour le renommer. Les tableaux conservent les objectifs scientifiques, les immersions atteintes et les écarts du scénario enregistré. SQLite et JSON conservent la conception de travail et la référence de préparation. Annuler/Rétablir restaure en une seule étape la géométrie complète, la préparation et son nom. Modifier Design conserve la préparation mais la marque comme à recalculer. Rouvrir Adjust rope lengths pour la remplacer par une nouvelle préparation validée.

Modifier une immersion scientifique conserve cet objectif et affiche sa nouvelle valeur avec un cadenas bleu dans le concepteur. Valider avec Apply changes, puis choisir Adjust rope lengths pour examiner une nouvelle préparation. Les positions calculées restent distinctes des objectifs ; les longueurs des câbles et les positions des clamps restent inchangées jusqu’à validation d’une proposition.

Tous les instruments figurent dans le tableau des immersions, y compris ceux sans profondeur imposée ; Target et Residual restent vides pour ces instruments libres. La référence de tête est également conservée. Le dessin et Achieved utilisent le même équilibre recalculé dans le scénario enregistré, avec allongement. Sélectionner un câble ou un instrument dans un tableau donne le focus à son dessin ; le sélectionner dans le dessin sélectionne et fait défiler sa ligne du tableau. La barre de statut suit ce segment, y compris lorsque les résultats sont détachés.

Avant Generate report ou Deployment Sheet, choisir Design ou une Preparation enregistrée valide comme origine du schéma. La source détermine automatiquement la géométrie ; aucune case indépendante ne permet de choisir l’allongement. Design imprime la géométrie nominale de travail sans allongement élastique. Dans le rapport de simulation, ses chapitres de résultats sont calculés sous le courant du projet sans allongement et peuvent différer du schéma nominal à cause de l’inclinaison. La fiche A3 Design ne nécessite aucune simulation. Preparation reprend les longueurs préparées et les positions de clampage et recalcule son scénario de courant enregistré avec allongement élastique ; cet allongement n’est pas ajouté à des longueurs déjà étirées, car les longueurs préparées sont au repos. L’export ne modifie aucun état enregistré. Une Preparation enregistrée valide est sélectionnée par défaut pour l’export, avec son scénario de courant dans la liste des origines ; choisir explicitement Design pour exporter la conception de travail actuelle avec le profil de courant du projet. Rouvrir Adjust rope lengths conserve le profil de courant enregistré. Pendant le calcul, le compteur de corrections apparaît uniquement lors de l’ajustement des longueurs ; la validation affiche l’opération du solveur en cours. La couverture du rapport PDF indique seule l’origine, la géométrie et le scénario ; la fiche A3 reprend ces informations en pied de page. Une préparation périmée reste visible mais ne peut être sélectionnée pour l’export avant recalcul. Le rapport est disponible sans simulation préalable séparée.

![la source du rapport détermine la géométrie ; aucune case séparée ne choisit l’allongement.](images/report-source-and-chapters.png)

### Lire les comparaisons de préparation

**Target** est l'immersion demandée. **Before correction** est la simulation réelle de la conception actuelle ; **After correction** est celle de la proposition. Les deux utilisent le même scénario. Target et After doivent coïncider dans la tolérance choisie. L'immersion initiale de conception de la tête reste une référence même si sa profondeur n'est pas verrouillée : déplacer les clamps seuls ne doit pas masquer l'allongement de toute la ligne. Cette référence reste conservée lors des préparations suivantes, sans verrouiller la tête ni déverrouiller les instruments.

**Design length** et **Prepared length** indiquent les longueurs des câbles avant et après correction ; **Change** et le total en dessous indiquent la longueur à retirer ou ajouter. Changer les verrouillages ou le scénario efface la proposition précédente. La fenêtre de progression compacte est affichée à 0 % avant le calcul ; la majeure partie de sa plage est réservée à la validation par simulation complète, et elle n'atteint 100 % qu'à la fin.

Si **Apply** est indisponible, lire le motif sous les tableaux : composant hors de la colonne d'eau, écart d'immersion ou défaut de convergence. En référence surface, la profondeur imposée du lest définit le fond pour la validation de préparation, comme pour la conception ; une bathymétrie enregistrée différente ne doit pas provoquer un faux refus.

**Project current** désigne les conditions environnementales enregistrées dans le projet. **Current N** reprend le profil de cette simulation ouverte. Les profils identiques sont regroupés avec leurs deux origines ; **No current** reste le choix par défaut.

Laisser **Use current Design lengths for 'Initial reference'** décoché pour conserver les longueurs initiales dans les tableaux comparatifs. Cette case est inactive avant la première préparation. Pour une campagne suivante, la cocher fait remplacer cette référence de longueur par les longueurs de conception actuelles lors d'Apply. Les immersions scientifiques et la référence de tête ne changent pas.

![Progression globale de préparation](images/rope-preparation-progress-unreleased.png)

La fenêtre de calcul apparaît à zéro avant le traitement.

![Preparation progress at zero](images/rope-preparation-progress-zero-unreleased.png)

**Length step (m)** fixe le pas d’arrondi des câbles et **Immersion tolerance (m)** fixe l’écart absolu maximal sur les immersions après arrondi. Les deux valent **0,1 m (10 cm)** par défaut. Calculate mémorise ces choix entre projets et redémarrages ; modifier un champ efface la proposition précédente et exige un recalcul. La case de renouvellement de référence de campagne reste un choix explicite non mémorisé. Les mentions PDF reprennent les valeurs réellement utilisées.

Après une préparation valide, la **Deployment Sheet** affiche les immersions atteintes du scénario de préparation enregistré avec les longueurs corrigées, au lieu des profondeurs nominales avant allongement. Cet affichage est indépendant de l’onglet de simulation actif. Choisir Design pour une fiche nominale. Une Preparation à recalculer ne peut pas être sélectionnée pour l’export.


![Deployment Sheet avec immersions préparées](images/deployment-prepared-unreleased.png)

### figures, profils et pagination du rapport

**Mooring Figure** suit la source choisie : géométrie nominale de Design ou immersions simulées du scénario enregistré de Preparation. Les profondeurs désignent les extrémités hautes de la ligne principale et les points d’attache des instruments clampés. Les proportions des composants et les longueurs préparées restent conservées. **Charts** comprend **Mooring Profile** pour chaque scénario ouvert distinct et **Current Profile** pour chaque courant non nul. Les légendes No current et Current profile N identifient les scénarios ; les profils identiques ne sont pas répétés. Backup Profile, Launch Tension et Launch Speed correspondent à la simulation principale du rapport.

La mention de validation de préparation reste uniquement sur la page 1 du rapport et de la **Deployment Sheet**. Les pages suivantes de la fiche récupèrent l’espace de l’en-tête de terrain et de cette mention, sans changer l’échelle des composants ni couper les groupes support/instruments. Dans **Summary**, un saut de page sépare la préparation des câbles de **Deployment** ; **Deployment** et **Recovery** restent sur la même page lorsque les informations de récupération sont disponibles.


![Figure du rapport avec immersions simulées](images/report-prepared-immersions-unreleased.png)

![Profils du mouillage et du courant](images/report-current-charts-unreleased.png)

![Page de suite de la Deployment Sheet](images/deployment-continuation-unreleased.png)

Valider une préparation recalcule **No current** et tous les scénarios **Current** ouverts avec les longueurs de câbles et les positions de clamps préparées. Chaque onglet Current conserve son propre profil de courant. Les tableaux, graphiques et plans simulés utilisent cette même géométrie enregistrée ; **Source** l’identifie au-dessus des résultats. Design adopte ces longueurs préparées et positions de clamps comme nouvelle base de travail modifiable. Les objectifs scientifiques et les comparaisons aux longueurs initiales sont conservés. Les longueurs adoptées sont hors allongement ; l’allongement élastique est calculé uniquement en simulation. Les simulations suivantes utilisent la Preparation valide ; en son absence, elles utilisent Design. Design depth et Δz se rapportent à la géométrie nominale de la source affichée. L’inclinaison sous courant peut éloigner les instruments de leurs objectifs scientifiques. En cas d’échec du recalcul, les résultats périmés sont effacés et la préparation enregistrée est conservée.

## Colonnes du tableau Segments dans le PDF

| Colonne | Signification |
| --- | --- |
| Component | Nom du composant ; les lignes décalées identifient les instruments clampés et leur support. |
| Static Length (m) | Longueur nominale avant allongement élastique ; les morceaux d’un câble scindé sont additionnés. |
| Depth (m) | Profondeur simulée sous la surface au début du segment ou à la fixation clampée. |
| Tension (Kp) | Tension statique sous le courant choisi ; maximum des morceaux scindés (1 Kp = 9,81 N). |
| Angle (deg) | Inclinaison signée par rapport à la verticale, pondérée par la longueur des morceaux ; sans objet pour l’ancre au fond. |
| Dx (m) | Distance horizontale depuis le bas du mouillage à l’extrémité inférieure du segment ; pour un clamp, valeur du morceau support. |
| Δz (m) | Immersion simulée moins immersion nominale au début du segment ou à la fixation ; positif vers le bas, négatif vers le haut. |
| Backup buoy (kg) | Flottabilité nette de ce composant entier au dernier largueur, clamps inclus ; voir Rupture recovery pour les ruptures. |
| Weight (kg) | Masse immergée signée : positive vers le bas, négative flottante ; le total du support inclut les clamps ; une masse manquante empêche le total. |
| Launch Tension (%) | Tension au lancement en pourcentage de la résistance à la rupture du composant. |
| Length Stretched (m) | Longueur sous tension suivie de l’allongement élastique en pourcentage de la longueur nominale. |

Un tiret indique une valeur indisponible ou sans objet.

![Segments et légende](images/report-segment-legend-rc17.png)

## Verrous et cibles après préparation

Après **Apply**, tous les flotteurs et instruments dont la profondeur est verrouillée (dont le flotteur de tête et les instruments clampés) deviennent des objectifs **Scientific target** bleus. Les cibles scientifiques existantes restent des cibles. Les instruments libres restent libres ; une tête libre utilisée uniquement comme référence de calcul n’est pas convertie. L’ancre conserve sa profondeur imposée. Les verrous de longueur des câbles sont distincts et ne créent pas de cible scientifique.

![Adjust rope lengths](images/adjust-target-conversion-rc17.png)

Le rapport donne une ligne par colonne ; Δz compare les immersions simulée et nominale. L’assistant explique la conversion des verrous de profondeur avant Apply.

## Ordre et suppression des clamps (assets RC17 reconstruits)

La table Segments et le PDF regroupent les instruments clampés sous leur support, du haut vers le bas, indépendamment de leur ordre d’insertion. Les numéros existants et les attaches enregistrées restent inchangés. **Unclamp** supprime l’instrument comme **Delete**, en conservant le support ; Undo restaure son attache d’origine.

![Lignes du rapport dans l’ordre physique des clamps](images/clamp-order-report-post-rc17.png)

Rapport réellement généré sur une copie temporaire de la fixture C1 avec deux Microcat supplémentaires : les attaches apparaissent à 471,2, 599,9 et 679,7 m. Capture partagée avec le guide anglais ; capture durant le développement de la reconstruction RC17.

Correction à venir après la reconstruction RC17 : Les images de la fiche de déploiement et du rapport de simulation utilisent la librairie de composants actuelle, même si une Préparation sauvegardée contient un ancien chemin. La géométrie et le scénario de préparation sauvegardés restent inchangés.

![Deployment Sheet library images](images/report-library-sheet.png)

![Simulation report library images](images/report-library-report.png)

PDF réellement générés hors écran depuis une copie temporaire de la fixture C1 et une librairie isolée ; la préparation sauvegardée contient volontairement un ancien chemin de librairie.
