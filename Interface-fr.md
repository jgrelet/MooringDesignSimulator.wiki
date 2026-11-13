# Guide de l'interface

## Améliorations Design de RC17

Ces fonctions concernent la version en développement et ne sont pas encore distribuées. Les instructions et captures RC16 ci-dessous décrivent la version publiée.

| Touche | Action |
| --- | --- |
| F1 | Aide |
| F2 | Sauvegarder le mouillage actif |
| F4 | Ajouter les terminaux aux extrémités des câbles sélectionnés |
| F5 | Lancer la simulation |
| F6 | Adjust rope lengths |
| F7 | Deployment Sheet |
| F8 | Generate report |

Ouvrir **Help > Keyboard shortcuts…** pour consulter les touches des menus et les commandes de sélection propres à Design. Les commandes suivent les conditions d’activation de leur menu. Dans les champs de texte, Ctrl+A/C/X/V conservent leur fonction d’édition du texte.

![Keyboard shortcuts](images/keyboard-shortcuts-rc17.png)

*Raccourcis clavier : touches de fonction, commandes des menus et sélection dans Design.*

Les raccourcis Ctrl existants restent disponibles. **Move up / Move down** sont aussi proposés dans le menu contextuel Design, avec le comportement des boutons.

Pour équiper une esquisse, sélectionner les câbles avec **Ctrl+clic**, choisir un terminal dans la librairie, puis appuyer sur **F4** ou utiliser **Edit > Add rope terminals**. Les composants sélectionnés autres que les câbles sont ignorés. Les extrémités déjà équipées ne sont pas doublonnées. **Chain + Ring** est un assemblage : F4 ajoute un connecteur distinct entre lui et le câble. Les connecteurs existants sont conservés, dont la manille côté ancre ; un nouvel appui sur F4 ne crée pas de doublon. Sans terminal sélectionné, le dernier sélectionné est repris ; sans choix antérieur, un dialogue propose les terminaux de la librairie. Entre deux câbles sélectionnés contigus, choisir **One shared terminal** ou **Two terminals**. Le type de terminal et le choix de jonction sont mémorisés pour la session, puis oubliés à la fermeture. Annuler ne modifie rien ; **Undo** annule tout l’ajout groupé. Les instruments clampés restent sur leurs supports.

**Report** et **File > Print** partagent les mêmes actions **Deployment Sheet (F7)** et **Generate report (F8)**. Help ne liste chaque raccourci qu’une fois. Après l’ajout groupé F4, les surbrillances des câbles suivent les positions finales de la grille, y compris après redimensionnement ou changement de zoom.

![Surbrillances des câbles sélectionnés après l’ajout groupé F4, avant correction des longueurs.](images/f4-selection-aligned-rc17.png)

*Surbrillances des câbles sélectionnés après l’ajout groupé F4, avant correction des longueurs.*

![Une manille distincte relie Chain + Ring au nylon ; une autre manille reste présente côté ancre.](images/nylon-end-connectors-rc17.png)

*Une manille distincte relie Chain + Ring au nylon ; une autre manille reste présente côté ancre.*

Le sélecteur **Depth constraint** remplace la case de profondeur : **Free** suit la ligne, **Impose this depth** impose une position nominale dans Design et **Scientific target** conserve un objectif d’immersion sous tension pour un flotteur ou instrument. Le choix du mode s’applique immédiatement. Les valeurs numériques sont enregistrées avec **Entrée** ou en quittant le champ ; aucun clic Apply supplémentaire n’est nécessaire. **Depth constraint** est l’unique sélecteur de cible scientifique ; le bouton redondant **Use as scientific target** est supprimé. On peut ainsi revenir d’une cible scientifique à une profondeur imposée après préparation. En mode Free, la position calculée reste en lecture seule.

Les instruments clampés portent **(clamped)** dans Design, le rapport de simulation et la fiche de déploiement A3.

Après une modification manuelle de longueur, le câble modifié est exclu de la compensation. Une diminution recherche un autre câble non verrouillé **au-dessus** ; une augmentation recherche **en dessous**, dans le même intervalle entre profondeurs imposées. Le plus proche admissible est proposé : sa longueur corrigée doit rester positive et ses attaches imposées doivent tenir dans son support. **Choose another rope** applique les mêmes restrictions. Sans candidat, un message d’erreur remplace les boutons de correction ; la longueur saisie est conservée. La compensation reste à valider, avec Undo/Redo.

![Compensation directionnelle après modification de longueur](images/directional-correction-rc17.png)

*Version en développement : #18 reste à 20 m et la proposition ajoute 134,3 m à #16 au-dessus. Capture hors écran d’une copie temporaire reconstruisant la configuration fournie par le mainteneur.*

Après l’ajout des terminaux, les corrections successives de longueur conservent les profondeurs imposées des instruments clampés, y compris lorsqu’une correction déplace un autre câble qui leur sert de support. Le ratio d’attache et la référence du support sont actualisés ensemble : une cible de **900 m** ne doit pas être ressaisie à l’identique pour supprimer une alerte orange. Les instruments libres et les cibles scientifiques gardent leur ratio. Une position réellement hors support reste signalée.

La synchronisation intervient aussi après **F4 avec une tête en cible scientifique**, avant toute éventuelle correction de longueur, et après les autres modifications validées dans Design. Les cibles nominales imposées situées dans leur câble d’origine sont conservées en recalculant les ratios d’attache ; aucune ressaisie identique n’est nécessaire. À l’ouverture, la copie de travail réconcilie les anciennes géométries d’attache encore valides. Les cibles réellement hors support restent signalées ; les attaches scientifiques et libres conservent leurs ratios.

![Profondeur imposée conservée après les corrections](images/scientific-head-clamps-rc17.png)

*Après F4 avec la tête en cible scientifique, le Microcat #4 reste à 600 m et le #13 à 900 m, sans demande de révision en orange.*

![Sélecteur explicite de contrainte de profondeur](images/depth-selector-immediate-rc17.png)

*Version en développement : le flotteur de tête est une cible scientifique ; le mode choisi s’applique immédiatement.*

![Libellés des instruments clampés dans Design](images/f4-selection-aligned-rc17.png)

*Version en développement : Microcat est identifié par (clamped), sans changer son nom dans la librairie.*


> **Use current Design lengths for 'Initial reference'** choisit la référence de comparaison. Laisser la case décochée pour les recalculs habituels conserve les valeurs enregistrées. Avec une référence de 100 m et un Design de 98 m, décochée conserve 100 m ; cochée utilise 98 m, avant le nouveau calcul. Les deux choix calculent les mêmes longueurs préparées et conservent les mêmes objectifs d’immersion. Seul **Apply** enregistre ce changement ; Cancel conserve les valeurs enregistrées. La première préparation utilise automatiquement les longueurs de Design ; la case est donc grisée dans ce cas.

> Une cible de la ligne principale hors tolérance sans câble disponible avant la référence suivante produit un diagnostic **Locked interval**. Il nomme les deux bornes et sélectionne le premier câble éligible verrouillé dans la table et Design. Décocher son verrou proposé **Locked** si ce câble peut être ajusté, puis recalculer. Modifier un câble au-dessus de cette cible ne fournit pas de réglage indépendant en dessous ; l’allongement peut exiger des corrections dans les deux intervalles, même sans courant. Les verrous restent sous le contrôle de l’utilisateur. Si l’intervalle ne contient que des câbles réservés à l’ajustement de bathymétrie, **Adjustment role** explique le verrou grisé et demande de revoir le rôle dans Design ou de rendre un autre câble éligible disponible, sans proposer un déverrouillage impossible.

> Dans **Adjust rope lengths**, un câble sélectionné arrivé à la borne numérique minimale sans respecter les cibles est signalé par **Minimum reached**, révélé par défilement et sélectionné dans Design. Le diagnostic nomme le câble bloquant et le suivant qui serait sélectionné en cochant **Locked** pour celui-ci. Modifier les verrous proposés et recalculer ; le projet ne change qu’après **Apply**. Une borne numérique n’est pas une longueur de chaîne ou d’élingue validée. Les écarts individuels restent dans la table et le message les résume.

> **Design** est la géométrie de travail modifiable. **Design depth** dans Segments reste la profondeur nominale de début de segment (ou de fixation d’un instrument clampé), capturée dans la géométrie choisie au lancement du calcul ; **Simulated depth** inclut l’allongement et l’inclinaison sous courant. Une Preparation validée est adoptée dans Design.

> Les info-bulles des composants n’affichent pas de masse sèche, sauf pour les lests dont la masse sèche sert à calculer le poids immergé. Les masses immergées restent disponibles pour la simulation.

> Les instruments clampés affichent toujours leur libellé numéroté, même sans profondeur imposée. Après une modification de structure, ils sont numérotés juste après leur support, sans changer l’ordre de la ligne principale, les positions de clampage ni les longueurs des câbles.

> L’icône de simulation représente un mouillage avec une flèche verte de lancement. Le raccourci câble et règle **Adjust rope lengths** se trouve juste après, avant **Deployment Sheet** et **Generate report**. Il ouvre le même assistant que **Simulate > Adjust rope lengths…**.

> Le message de lecture seule propose **Cancel** ou **Go to Design**. Un raccourci avec une icône de flottabilité ouvre **Deployment Sheet**, également dans **File > Print**. Les vitesses du courant sont affichées avec trois décimales sans modifier la précision du calcul.

> Edit aligne les raccourcis à droite ; File > Export regroupe JSON et Mooring Simulator V1 ; File > Print propose la fiche de préparation et Generate report. Global configuration ajuste sa taille aux champs et aux boutons OK/Cancel. La queue de marquage vaut 1 m dans une nouvelle configuration ; les valeurs enregistrées sont conservées. Les anciennes captures restent étiquetées selon leur version.


English version: [Interface guide](Interface).

Cette page explique les parcours de conception et de comparaison de la version documentée sur l'[accueil](Home-fr). Les libellés en gras reprennent ceux de l'application. Pour les autres fonctions, voir [Utilisation](UseApplication-fr) et [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

## Contraintes : choisir ce qui doit rester imposé

L'éditeur affiche la **Depth reference** du projet : `surface` pour une immersion positive depuis la surface, `bottom` pour une hauteur positive au-dessus du fond. Dans ce dernier cas, le champ devient **Height above seabed**. Le changement de référence convertit les positions lorsque la bathymétrie est renseignée et valide ; les longueurs des cordages sont conservées.

| Commande ou repère | Signification | Utilisation |
| --- | --- | --- |
| **Impose this depth** | Impose la position de ce composant pendant la conception. | Cocher pour maintenir une profondeur ou une hauteur ; décocher pour suivre la ligne et afficher la position calculée en lecture seule. |
| Cadenas après le nom, dans la colonne de droite | Position imposée, y compris pour un instrument clampé. | Repérer les positions à vérifier avant un changement de bathymétrie. |
| **Lock this length** ; longueur avec cadenas | Longueur de cordage ou d'élingue préparée, exclue des corrections automatiques. | Déverrouiller explicitement avant de modifier la longueur ou son mode. |
| `auto` | Longueur provisoire calculable entre deux positions connues. | Un seul cordage auto par intervalle ; une fois résolu, il devient `fixed`. |
| `ajustable` ; longueur et repère en ambre | Cordage conservant son rôle d'ajustement lors des changements de profondeur du lest. | Un seul dans le mouillage, au-dessus du lest ; les longueurs verrouillées restent protégées. |
| **[length undef]**, en rouge | Longueur positive manquante ou non résolue. | Renseigner la longueur ou compléter les contraintes avant simulation. |

Chaque contrainte de position est indépendante. Libérer la tête ne libère pas un instrument imposé plus bas sur la ligne. Par exemple, avec des longueurs fixes et un instrument imposé à 500 m, remonter le lest de 1200 à 1000 m nécessite une correction de longueur. Si les positions de la tête et de cet instrument sont toutes deux libres, la ligne peut remonter de 200 m, sous réserve de rester dans la colonne d'eau.

Une profondeur imposée est une **contrainte de conception** : sous courant, l'inclinaison et l'allongement peuvent modifier l'immersion simulée. Elle ne constitue pas un point immobilisé dans l'eau pendant le calcul physique.

En cas d'écart entre deux positions imposées, l'éditeur propose la longueur finale nécessaire. **Apply correction to segment …** l'applique directement ; **Choose another rope** permet de cliquer sur un autre cordage admissible du même intervalle. La correction est immédiate et annulable. Un cordage verrouillé, trop court ou situé dans un autre intervalle est refusé avec une explication ; **Échap** annule le choix.

les corrections nominales dans Design utilisent un pas de **0,1 m**. Les écarts jusqu’à **0,05 m** sont acceptés ; les longueurs finales proposées sont arrondies à 0,1 m. Un écart de 3 cm ne demande donc aucune correction. La tolérance d’immersion dans **Adjust rope lengths** reste réglable séparément.

Conserver **Apply correction to segment …** pour une correction individuelle, ou choisir **Correct all rope lengths…** pour examiner le lot complet. L’aperçu présente les longueurs actuelles et corrigées à 0,1 m. **Apply** applique le lot en une seule étape Undo/Redo ; **Cancel** laisse la conception inchangée. Un intervalle bloqué, une attache invalide ou une modification de la conception après l’aperçu empêche l’application du lot entier. Les verrous des câbles, les profondeurs imposées et le sens de compensation après une modification manuelle restent respectés. Cette correction nominale dans Design est distincte de **Adjust rope lengths**, qui utilise la simulation.

![Boutons de correction individuelle et globale dans l’éditeur de composants.](images/correction-buttons-rc17.png)

Boutons de correction individuelle et globale dans l’éditeur de composants.

![Aperçu réel hors écran sur une conception synthétique de dix intervalles de câbles. Aucune modification avant Apply.](images/rope-correction-batch-rc17.png)

Aperçu réel hors écran sur une conception synthétique de dix intervalles de câbles. Aucune modification avant Apply.

Les contraintes incompatibles, longueurs invalides, câbles auto non résolus, clamps hors support et composants hors de l’eau bloquent la simulation.

après une modification de géométrie d’un composant, les instruments à profondeur nominale imposée glissent sur leur câble support d’origine pour conserver leur immersion. Une confirmation informative présente un instrument par ligne. **OK** conserve les changements sans revalidation individuelle des profondeurs ; **Cancel** annule toute la modification, comme Annuler. Seules les cibles hors du support d’origine déclenchent un avertissement, avec leur profondeur et les limites du support ; corriger ces attaches avant simulation. Les attaches libres et les ratios issus d’une préparation de câbles validée conservent leurs règles distinctes.

## Deux niveaux d'onglets

| Niveau | Contenu | Ce qui est conservé |
| --- | --- | --- |
| Onglets de mouillages, au-dessus du concepteur | Un mouillage ou une variante par onglet. | Configuration, courant, sélection, historique Annuler/Rétablir et simulations propres au projet. |
| **Design**, **No current**, **Current 1**, etc. | Design éditable et résultats des différents calculs du mouillage actif. | Un plan simulé associé à chaque résultat ; les plans simulés sont en lecture seule. |

**File > New mooring** et **Open mooring** ajoutent un onglet. Ouvrir un fichier déjà ouvert retrouve son onglet. Faire glisser les onglets pour les réordonner ; leur ordre et l'onglet actif sont restaurés au prochain lancement. Les simulations doivent alors être relancées.

Le nom d'un mouillage enregistré vient de son fichier ; l'infobulle donne le chemin complet et le nom interne du projet. Un astérisque `*` signale les modifications non enregistrées. Un clic droit propose **Rename mooring…** et **Duplicate mooring** pour l'onglet cliqué. Renommer un mouillage enregistré sauvegarde aussi les modifications et renomme le fichier dans son répertoire.

La sauvegarde et le rapport concernent le mouillage actif. Fermer un onglet ou l'application propose d'enregistrer les projets modifiés ; annuler conserve le projet ouvert. **Save As** protège les fichiers déjà ouverts dans un autre onglet.

## Remplacer un composant

Dans **Design**, faire un clic droit sur un composant, choisir **Replace component type...**, puis sélectionner son remplaçant dans la librairie. Seule la même famille de composants est proposée. Toutes les familles sont concernées, ainsi que les instruments clampés. Le segment conserve sa position et ses contraintes ; les cordages conservent aussi leurs longueurs et leurs instruments clampés compatibles. Un instrument clampé conserve son support et sa position de fixation. Le nouveau composant fournit ses propriétés physiques et son image. Une fixation incompatible est refusée. Appuyer sur **Échap** pour annuler ; le remplacement peut être annulé par **Undo**.

## Dupliquer un mouillage ou réutiliser une portion de ligne

**Duplicate mooring** crée une copie complète dans un nouvel onglet non enregistré, avec courant, contraintes, cordages verrouillés, rôle ajustable et instruments clampés. Les résultats de simulation ne sont pas copiés.

Parcours conseillé pour une campagne :

1. Concevoir et enregistrer le mouillage de référence.
2. Le dupliquer depuis **File** ou le menu contextuel de son onglet.
3. Adapter la bathymétrie, vérifier les positions imposées et corriger les longueurs nécessaires.
4. Enregistrer le nouveau mouillage dans son propre fichier, puis simuler ses courants.

Pour transférer seulement une portion du mouillage, donner le focus au concepteur :

| Geste ou raccourci | Action |
| --- | --- |
| **Ctrl+clic** sur un nom, une profondeur ou un segment | Ajouter ou retirer un segment de la sélection. |
| **Shift+clic** | Sélectionner une plage consécutive. |
| **Ctrl+A** | Sélectionner tout le mouillage, instruments clampés inclus. |
| **Ctrl+C / Ctrl+X / Ctrl+V** | Copier / couper / coller le groupe sélectionné. |
| **Échap** | Annuler la sélection multiple et retrouver le segment actif avant sa constitution. |

L'éditeur décrit le dernier segment sélectionné, mais la copie porte sur **tout le groupe surligné**. Dans un champ de saisie, les raccourcis conservent leur fonction d'édition du texte.

Le collage suit **Insert: Before / After**, ou insère dans la ligne vide. Un support et ses instruments clampés sont transférés ensemble ; sélectionner un instrument clampé inclut son support et les autres instruments qui y sont attachés. Longueurs, verrouillages, contraintes et ratios sont conservés. Les positions sont converties entre références surface/fond ou entre bathymétries différentes pour conserver leur immersion physique : les vérifier pour le nouveau mouillage.

Le collage refuse un deuxième cordage `ajustable` ou plusieurs `auto` dans un même intervalle. Couper et coller peuvent être annulés séparément dans les projets source et destination.

Dans **Design**, **Edit > Unlock instruments** libère toutes les profondeurs imposées des instruments, y compris ceux clampés, en conservant leurs attaches et ratios. **Edit > Unlock rope lengths** retire les verrous de longueur sans modifier les longueurs fixes ni les modes. Chaque action s’annule en une fois avec **Undo** ; les résultats deviennent périmés et doivent être recalculés. Les actions sont désactivées dans les plans simulés et lorsqu’aucun verrou concerné n’existe.

Lors de la copie ou de la coupe d’un composant **Anchors**, sa profondeur de déploiement source et ses métadonnées de contrôle de position sont omises ; la masse du lest et les caractéristiques de l’équipement sont conservées. Définir ou vérifier la position du lest dans le mouillage destinataire au lieu d’hériter de la contrainte de fond du mouillage source.

## Comparer sans courant et avec plusieurs courants

**No current** fournit la référence statique sans courant. Un calcul avec un profil défini ajoute **Current 1** ; les profils suivants ont leurs propres onglets numérotés et fermables.

1. Lancer la simulation du mouillage actif : la progression distingue les passes sans courant et avec courant.
2. Sélectionner **No current** : le plan de gauche affiche les positions simulées de cette référence.
3. Sélectionner **Current 1** : le plan affiche les positions calculées sous ce courant ; consulter ses tableaux et graphes.
4. Utiliser **Set new environmental conditions**, à côté de **Undock results**, pour saisir ou charger un autre profil. Valider un profil modifié lance son calcul dans un nouvel onglet ; un profil inchangé ne crée pas de doublon.
5. Revenir à **Design** pour modifier le mouillage. Une modification de conception invalide les résultats et ferme les comparaisons de courant devenues obsolètes.

Juste à droite de **Display**, dans un plan non modifiable, choisir **ΔZ (m)** **Length stretched (m)** ou **Length stretched (%)**. Les libellés conservent la longueur nominale et ajoutent la variation d’immersion absolue (**20.0 m / ΔZ: 1.4 m**), la longueur étirée (**20.0 m / LS: 20.8 m**) ou le pourcentage d’allongement (**20.0 m / LS: 4.0 %**). **LS** abrège **Length stretched** ; les deux valeurs d’allongement sont affichées séparément. Les valeurs utilisent une décimale ; les valeurs indisponibles sont omises. ΔZ mesure le déplacement vertical par rapport à la conception, combinant allongement et inclinaison, sans représenter l’allongement propre du cordage. Le tableau conserve son Δz signé. Les libellés de Design restent inchangés.

**Undock results** détache ensemble la référence et les résultats de la simulation dans une fenêtre séparée que l'on peut agrandir à souhait pour une expérience de lecture améliorée. La sélection d'un onglet dans cette fenêtre commande toujours l'affichage du plan correspondant. **Dock results** ou fermer la fenêtre réintègre l'ensemble dans la fenêtre principale. Passer à un autre mouillage réintègre les résultats détachés du précédent.

Le passage entre **No current** et les onglets **Current** conserve la page de résultats et le graphique sélectionnés, y compris dans la fenêtre détachée, pour comparer directement les mêmes informations. Un clic droit ou un geste d’édition sur un composant simulé rappelle de revenir à **Design**.

**Mooring Profile** suit la géométrie des tronçons du solveur. Les marqueurs des flotteurs et des instruments, y compris ceux clampés à l’intérieur d’un cordage, se trouvent sur ce tracé dans les graphiques et les rapports.

Dans **Mooring Profile**, le marqueur d’un flotteur ou d’un instrument de la ligne principale utilise la profondeur du début du segment affichée dans **Simulated depth** ; un instrument clampé utilise la profondeur de sa fixation. Les informations de survol évitent les libellés des instruments en choisissant le côté disponible ou en se décalant verticalement, et affichent les coordonnées avec une décimale. Les points intermédiaires d’un cordage indiquent la profondeur locale du tronçon du solveur sur la courbe, plutôt que celle du début du cordage entier.

### Relier le diagramme, les tableaux et les graphes

- **Segments** distingue **Design depth** et **Simulated depth** à l'extrémité haute du segment, ou à l'attache d'un instrument clampé. Les deux utilisent la référence du projet et affichent une décimale.
- **Δz** mesure la variation d'immersion au même point : positif vers le bas, négatif vers le haut, quelle que soit la référence d'affichage. Même sans courant, l'allongement peut modifier l'immersion.
- **Vertical distance from top** est une projection verticale cumulée, distincte de Δz.
- Cliquer dans **Segments** ou **Breaking strength** retrouve le composant correspondant dans Design. Survoler les courbes affiche les valeurs et met en évidence le segment associé ; **Current Profile** montre vitesse/profondeur sans sélectionner de segment.
- **Mooring Profile** permet de suivre les instruments, leurs profondeurs et Δz. **Static Tension**, **Launch Tension**, **Launch Speed** et **Segment Angle** complètent l'analyse ; **Summary** expose aussi la convergence et les masses de lest sélectionnées ou recommandées.
- **Rupture recovery** compare la récupération après rupture d'un terminal, avec ou sans largage du lest, et identifie les équipements concernés et les déficits de flottabilité. Le choix du terminal est synchronisé avec Design.

Lorsque les résultats sont périmés, cliquer sur **Run simulation** sous l'avertissement, dans n'importe quelle page de résultats, pour recalculer le mouillage courant avec ses conditions environnementales actuelles. Ce bouton déclenche la même action que la barre d'outils et le menu.

La traction de mise à l’eau et **Max structural anchor wet** tiennent compte de la flottabilité qui s’ajoute à la traînée pendant la descente, tandis que le poids immergé dirigé vers le bas réduit la traction. **Launch Tension (%)** est un pourcentage de la résistance à la rupture au déploiement, y compris dans **No current** ; il se distingue de la sollicitation statique et de l’allongement des câbles. Relancer les anciennes simulations avant comparaison. Les valeurs peuvent différer de la V1, dont les hypothèses de lancement et la préparation de la traînée des câbles diffèrent. La limite structurelle du lest reste une estimation du modèle en descente stationnaire, pas une recommandation opérationnelle de masse de lest ; vérifier aussi les maxima transitoires de lancement calculés par rapport aux charges de rupture des composants.

## Affichage, rapports et préparation

Passer entre Design, No current, Current et Preparation rétablit le segment courant dans le dessin et la ligne correspondante du tableau, y compris pour les instruments clampés et les résultats détachés. Revenir à Design fait défiler la vue jusqu’au segment sélectionné sans supprimer une sélection multiple.

Le dernier zoom choisi avec le curseur ou le champ numérique est partagé entre les vues Design, No current, Current et Preparation du mouillage en cours. Les plans recalculés et les résultats détachés conservent ce zoom ; les autres mouillages ouverts gardent leur propre zoom.

- **Display columns** : choisir **1 column** ou **2 columns** dans Design ; le choix est conservé au redémarrage.

Le dernier choix Display est partagé entre les vues Design, No current, Current et Preparation du mouillage en cours, y compris les résultats détachés, et reste conservé après recalcul. Les autres mouillages ouverts gardent leur propre mode d’affichage.

- Menu contextuel : remplacer tout composant, y compris un instrument clampé, par un composant de la même famille de la librairie ; les positions, contraintes et fixations compatibles sont conservées.
- Valider les champs texte avec **Entrée** ; **Apply changes** est actif quand des modifications restent à valider. Les infobulles expliquent les unités et les références ; le curseur d'attente accompagne les traitements.
- **Report > Generate report** ouvre l'aperçu intégré, avec **Save PDF…** et **Print…**. Le rapport liste les profils de courant ouverts sous forme de tableaux profondeur/vitesse.
- **File > Print > Deployment Sheet…** prépare une fiche A3 avant simulation, avec noms d'instruments et champs S/N définis par la librairie.
- L'import/export V1 dispose de contrôles de compatibilité ; vérifier les noms dans la librairie V1 pour éviter des composants omis lors de l'import dans V1.

Voir [Utilisation](UseApplication-fr) pour les réglages détaillés et [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) pour l'historique.

## cache et reprise de session

**Configuration > Clean cache…** affiche le nombre et la taille des fichiers temporaires inutilisés et demande confirmation. Les mouillages ouverts, leur historique Annuler/Rétablir, les fichiers enregistrés, la configuration, les journaux et les copies référencées pour la reprise de session sont conservés. Les anciennes copies de récupération non référencées peuvent contenir du travail non enregistré et seront supprimées définitivement si vous confirmez. Fermer les autres instances, y compris les anciennes versions. Un fichier verrouillé ou inaccessible est signalé.

À la fermeture normale, les historiques temporaires et les copies de travail des mouillages enregistrés sont supprimés ; les copies nécessaires à une reprise non enregistrée restent conservées. Sous Windows, la configuration se trouve dans `AppData/Local/mooringDesignSimulator`, les bases de travail dans `cache` et les journaux dans `Log`. Les paramètres et sessions de l’ancien dossier restent lisibles. Les journaux gardent une rotation de 5 Mo par fichier avec cinq sauvegardes. Une erreur de reprise distingue un fichier manquant d’un échec de lecture ; consulter **Help > View Logs** et rouvrir le fichier original.

Les nouvelles configurations laissent l’auteur du projet vide ; le renseigner via **Configuration > Define project**.

![Nettoyage du cache](images/cache-cleanup-unreleased.png)

À la fermeture, les anciens paramètres et journaux sont archivés dans Log/legacy-storage ; l’ancien dossier dupliqué est supprimé uniquement s’il est vide. Les fichiers inconnus et les bases de récupération sont conservés.

la sélection est réciproque entre Segments et Design ou le plan simulé actif, sans changement d'onglet ; toute la ligne sélectionnée est en gras. Un clic droit sur un instrument ou un câble fixe éligible dans Design donne accès à Lock/Unlock avec Undo/Redo ; les longueurs verrouillées conservent un cadenas avec une couleur de texte normale.

## déplacer directement un composant

Dans **Design**, faire glisser un composant de la ligne principale par son image ou son nom, puis le déposer sur la ligne bleue d'insertion. Le curseur détermine la position, indépendamment de **After | Before**, qui reste utilisé pour les ajouts depuis la librairie. Maintenir le curseur près du bord supérieur ou inférieur pour faire défiler un long mouillage ; les deux colonnes acceptent les déplacements.

Un câble support se déplace avec ses instruments clampés. Leurs supports et immersions demandées sont conservés ; la confirmation habituelle apparaît si la géométrie change, et son annulation restaure la conception précédente. Ce geste ne détache pas un instrument clampé et ne change pas son support. Le composant déplacé reste sélectionné. **Undo/Redo** annule ou rétablit tout le déplacement en une opération ; les résultats deviennent périmés. Les plans simulés restent en lecture seule.

choisir **Depth constraint > Scientific target** adopte immédiatement la profondeur affichée. Les valeurs numériques sont enregistrées avec Entrée ou en quittant le champ ; **Adjust rope lengths** enregistre aussi une cible en cours de saisie avant d’ouvrir la préparation.

Glisser les onglets Design, No current, Current et Preparation pour les réorganiser. Les résultats peuvent aussi être réorganisés dans la fenêtre détachée. Les nouveaux scénarios Current apparaissent avant Preparation. Seuls les scénarios Current supplémentaires ont un bouton de fermeture : Design et No current sont des vues de base, et Preparation reste liée à la préparation enregistrée. L’ordre choisi est conservé lors du réancrage des résultats et de l’actualisation de Preparation ; il n’est pas enregistré pour la réouverture du projet.

## Affichage des distances et verrou courant

Les longueurs, profondeurs et distances de fixation du mouillage sont affichées avec **une décimale** dans l’éditeur, les messages, les résultats et les tables de préparation. Les calculs et les valeurs enregistrées conservent toute leur précision. Choisir **Impose this depth** sur une position calculée inchangée verrouille sa valeur exacte : cela ne déplace ni l’instrument ni les clamps en aval. Une valeur explicitement modifiée reste un véritable changement de géométrie et peut demander confirmation des déplacements d’attaches.

![Design sans déplacement des clamps](images/current-depth-lock-rc17.png)

La profondeur de l’ADCP est verrouillée sans déplacer les clamps à 600/900 m ; la position exacte de 774,842 m est affichée à 774,8 m. Les longueurs et profondeurs des résultats utilisent une décimale.

![Segments](images/results-one-decimal-rc17.png)

## Actions contextuelles sur une sélection

Sélectionner plusieurs segments avec **Ctrl**, puis faire un clic droit sur l’un d’eux. Les actions contextuelles **Flip vertically**, **Visual scale...** et **Replace component type...** utilisent le groupe. Flip inverse chaque composant sélectionné réversible ; les autres composants sélectionnés sont ignorés. Visual scale applique une même valeur uniquement aux segments sélectionnés, même pour une sélection simple. Le remplacement exige une seule catégorie. Choisir un remplaçant dans cette catégorie ; le groupe entier est validé avant application. Les longueurs des câbles, verrous, cibles scientifiques et attaches clampées compatibles sont conservés. Annuler/Échap ne change rien ; chaque action groupée a une seule étape Undo/Redo. **Insert selected component** est regroupé avec **Delete segment**.

![Menu contextuel de composants réversibles sélectionnés](images/mixed-selection-menu-rc17.png)

![Replace component](images/group-replacement-rc17.png)

La sélection mixte conserve Copy/Cut/Paste et Delete disponibles ; les actions propres à une catégorie et celles exigeant un seul segment sont désactivées. La bannière de remplacement montre deux ADCP sélectionnés et uniquement Instruments dans la librairie.

Lock/Unlock s’applique à tous les câbles ou instruments sélectionnés. Si leurs états de verrouillage diffèrent, choisir Lock ou Unlock pour toute la sélection ; Annuler ne change rien. Les longueurs des câbles et les cibles scientifiques existantes conservent toute leur précision. Chaque modification groupée des contraintes a une seule étape Undo/Redo. Pour des catégories différentes, Flip, Visual scale et Replace component sont désactivés ; Lock/Unlock exige également une seule catégorie. Copy/Cut/Paste gardent leurs conditions habituelles de disponibilité. Insert est désactivé en sélection multiple. Move up/down, Clamp et Unclamp sont également désactivés en sélection multiple. Delete supprime le groupe sélectionné avec une seule étape Undo/Redo ; supprimer des composants attachés non sélectionnés demande confirmation. Supprimer uniquement les instruments clampés sélectionnés conserve leurs supports non sélectionnés.

![Lock / Unlock](images/group-lock-menu-rc17.png)

Des câbles aux états de verrouillage différents proposent un choix explicite Lock/Unlock pour la sélection.

Corrections à venir après RC17 : Préparation retrouve les images dans la librairie chargée, même si son instantané conserve un ancien chemin. Dans Segments, la table des cibles de préparation et le PDF, les instruments clampés sont regroupés sous leur support, du haut vers le bas ; leurs numéros d’origine sont conservés. Unclamp supprime l’instrument clampé comme Delete, en conservant son support ; Undo restaure l’instrument et son attache.

![Préparation avec images des composants](images/preparation-images-post-rc17.png)

![Lignes clampées dans l’ordre physique](images/clamp-order-post-rc17.png)

Corrections à venir après RC17, capturées depuis les vrais widgets hors écran avec une copie temporaire de la fixture C1 et une librairie isolée. Deux Microcat supplémentaires ont été insérés dans l’ordre inverse de leurs positions : la table affiche #42, #4 puis #41 du haut vers le bas en conservant leurs numéros. Les instruments libres restent sans cible scientifique. L’instantané contient volontairement un chemin de librairie obsolète ; les images proviennent de la librairie chargée. Son état demandant un recalcul reste visible.

À venir après RC17 : Sélectionner un instrument clampé dans Design ou depuis un tableau Segments encadre toute sa ligne avec le même cadre bleu qu’un segment classique et fait défiler le plan vers sa position. Sélectionner le câble porteur met en évidence le support entier.

![Clamp focus](images/clamp-focus-post-rc17.png)

Exemple synthétique hors écran : le capteur clampé inférieur a un cadre bleu sur toute sa ligne ; le câble porteur reste sans cadre de sélection.
