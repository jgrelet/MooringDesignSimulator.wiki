# Fonctions avancées

[English](Interface) · [Utilisation](UseApplication-fr) · [Nouveautés](Whats-new-fr)

Ce guide regroupe les réglages et les diagnostics nécessaires après la prise en main. Les conventions physiques et les équations sont dans [Modélisation](Modelisation-fr) et la [comparaison V1/V2](Evolutions-fr).

## Accès direct

- [Contraintes et corrections](#contraintes-et-corrections)
- [Profils et scénarios de courant](#profil-de-courant-environnemental)
- [Réglages du solveur et tableaux](#réglages-du-solveur-et-lecture-des-résultats)
- [Ajuster les longueurs](#ajuster-les-longueurs)
- [Étalonnage du compteur](#étalonnage-du-compteur)
- [Rapports et fiche de déploiement](#rapports-et-fiche-de-déploiement)
- [Cache et reprise de session](#cache-et-reprise-de-session)

## Moteur de calcul

**Configuration > Set global configuration > Simulation engine** sélectionne **Python** (référence par défaut) ou **Rust (experimental)**. Les binaires distribués incluent le moteur natif ; aucune installation de Rust n’est nécessaire. L’application mémorise ce choix hors des fichiers de projet. Il concerne les simulations, les calculs des rapports et la préparation des longueurs, avec la même discrétisation et la même précision numérique. Choisir Python pour comparer les résultats ou revenir au moteur de référence. Ce moteur est distinct de l’interface Rust autonome.

Une extension native absente ou incompatible produit une erreur explicite ; un échec de calcul natif ne provoque jamais de retour silencieux à Python.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/solver-engine.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/solver-engine.png" alt="Simulation engine" width="620"></a></p>
<p align="center"><em>Configuration globale avec le moteur numérique Rust optionnel sélectionné.</em></p>

**Help > About** indique le moteur sélectionné et l’extension Rust installée : version, compilateur de construction et plateforme cible. Ces valeurs décrivent l’extension embarquée, indépendamment d’une éventuelle installation de Rust sur la machine. Une extension indisponible est signalée explicitement.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/about-runtime.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/about-runtime.png" alt="Help About native solver information" width="440"></a></p>
<p align="center"><em>Help > About avec le moteur sélectionné et les informations de construction du moteur natif.</em></p>

## Contraintes et corrections

L'éditeur affiche la **Depth reference** du projet : `surface` pour une immersion positive depuis la surface, `bottom` pour une hauteur positive au-dessus du fond. Dans ce dernier cas, le champ devient **Height above seabed**. Le changement de référence convertit les positions lorsque la bathymétrie est renseignée et valide ; les longueurs des cordages sont conservées.

| Commande ou repère | Signification | Utilisation |
| --- | --- | --- |
| **Impose this depth** | Impose la position de ce composant pendant la conception. | Choisir ce mode dans Depth constraint ; Free suit la ligne et Scientific target conserve un objectif d’immersion. |
| Cadenas après le nom, dans la colonne de droite | Position imposée, y compris pour un instrument clampé. | Repérer les positions à vérifier avant un changement de bathymétrie. |
| **Lock this length** ; longueur avec cadenas | Longueur de cordage ou d'élingue préparée, exclue des corrections automatiques. | Déverrouiller explicitement avant de modifier la longueur ou son mode. |
| `auto` | Longueur provisoire calculable entre deux positions connues. | Un seul cordage auto par intervalle ; une fois résolu, il devient `fixed`. |
| `ajustable` ; longueur et repère en ambre | Cordage conservant son rôle d'ajustement lors des changements de profondeur du lest. | Un seul dans le mouillage, au-dessus du lest ; les longueurs verrouillées restent protégées. |
| **[length undef]**, en rouge | Longueur positive manquante ou non résolue. | Renseigner la longueur ou compléter les contraintes avant simulation. |

Chaque contrainte de position est indépendante. Libérer la tête ne libère pas un instrument imposé plus bas sur la ligne. Par exemple, avec des longueurs fixes et un instrument imposé à 500 m, remonter le lest de 1200 à 1000 m nécessite une correction de longueur. Si les positions de la tête et de cet instrument sont toutes deux libres, la ligne peut remonter de 200 m, sous réserve de rester dans la colonne d'eau.

Une profondeur imposée est une **contrainte de conception** : sous courant, l'inclinaison et l'allongement peuvent modifier l'immersion simulée. Elle ne constitue pas un point immobilisé dans l'eau pendant le calcul physique.

En cas d'écart entre deux positions imposées, l'éditeur propose la longueur finale nécessaire. **Apply correction to segment …** l'applique directement ; **Choose another rope** permet de cliquer sur un autre cordage admissible du même intervalle. La correction est immédiate et annulable. Un cordage verrouillé, trop court ou situé dans un autre intervalle est refusé avec une explication ; **Échap** annule le choix.

Les corrections nominales dans Design utilisent un pas de **0,1 m**. Les écarts jusqu’à **0,05 m** sont acceptés ; les longueurs finales proposées sont arrondies à 0,1 m. Un écart de 3 cm ne demande donc aucune correction. La tolérance d’immersion dans **Adjust rope lengths** reste réglable séparément.

Conserver **Apply correction to segment …** pour une correction individuelle, ou choisir **Correct all rope lengths…** pour examiner le lot complet. L’aperçu présente les longueurs actuelles et corrigées à 0,1 m. **Apply** applique le lot en une seule étape Undo/Redo ; **Cancel** laisse la conception inchangée. Un intervalle bloqué, une attache invalide ou une modification de la conception après l’aperçu empêche l’application du lot entier. Les verrous des câbles, les profondeurs imposées et le sens de compensation après une modification manuelle restent respectés. Cette correction nominale dans Design est distincte de **Adjust rope lengths**, qui utilise la simulation.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/correction-buttons-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/correction-buttons-rc17.png" alt="Boutons de correction individuelle et globale dans l’éditeur de composants." width="280"></a>
</p>
<p align="center"><em>Boutons de correction individuelle et globale dans l’éditeur de composants.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-correction-batch-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-correction-batch-rc17.png" alt="Aperçu des dix corrections proposées ; aucune modification avant Apply." width="820"></a>
</p>
<p align="center"><em>Aperçu des dix corrections proposées ; aucune modification avant Apply.</em></p>

Aperçu des dix corrections proposées ; aucune modification avant Apply.

Les contraintes incompatibles, longueurs invalides, câbles auto non résolus, clamps hors support et composants hors de l’eau bloquent la simulation.

Après une modification de géométrie d’un composant, les instruments à profondeur nominale imposée glissent sur leur câble support d’origine pour conserver leur immersion. Une confirmation informative présente un instrument par ligne. **OK** conserve les changements sans revalidation individuelle des profondeurs ; **Cancel** annule toute la modification, comme Annuler. Seules les cibles hors du support d’origine déclenchent un avertissement, avec leur profondeur et les limites du support ; corriger ces attaches avant simulation. Les attaches libres et les ratios issus d’une préparation de câbles validée conservent leurs règles distinctes.

Après modification manuelle d’une longueur, le câble modifié est exclu de la compensation : un raccourcissement recherche un câble non verrouillé au-dessus, un allongement en dessous, dans le même intervalle entre contraintes. La proposition conserve une longueur positive et les attaches imposées dans leur support. Sans câble admissible, un message explique le blocage ; la valeur saisie est conservée.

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

## Réglages du solveur et lecture des résultats

**Simulation max rope piece (m)** règle la discrétisation des câbles, avec 50 m par défaut. Les réglages enregistrés sont conservés. Comparer 50, 25 puis 10 m jusqu’à stabilisation des profondeurs et tensions utiles ; réduire le pas augmente le temps de calcul. **Summary** affiche la valeur utilisée et **Static convergence** indique la convergence. Vérifier également **Launch end**, qui décrit la fin réelle du calcul de mise à l’eau.

Le lest **Selected anchor dry** est la masse sèche choisie ; **Selected anchor wet** est sa masse immergée. Les minima statique et de déploiement, la recommandation et la limite structurelle sont des résultats différents. La recommandation ne remplace pas une étude de tenue du fond. La règle pratique présentée avec le lest consiste généralement à doubler la masse sèche recommandée, jusqu’à environ 1,5 t de lest choisi après doublement ; au-delà, adapter le lest aux équipements et vérifier les charges de rupture. Cette marge supplémentaire n’est pas appliquée automatiquement au calcul.

Les longueurs et distances affichent une décimale, sans arrondir les données du calcul. Le cumul de longueurs nominales affichées peut différer d’une position simulée : celle-ci utilise les valeurs exactes, l’allongement et l’inclinaison. Les instruments clampés ne sont pas des longueurs ajoutées à la ligne principale.

### Colonnes du tableau Segments

| Colonne | Signification |
| --- | --- |
| Component | Composant du projet ; les instruments clampés sont regroupés sous leur support dans l’ordre de leurs attaches. |
| Static length (m) | Longueur nominale, avant allongement élastique ; les tronçons d’un câble sont regroupés. |
| Design depth (m) | Position nominale du début du segment ou de l’attache, dans la référence sélectionnée. |
| Simulated depth (m) | Position simulée du même point après allongement et inclinaison. |
| Δz (m) | Immersion simulée moins nominale au début ou à l’attache ; positif vers le bas, même en référence fond. |
| Tension (Kp) | Tension statique, maximale sur les tronçons regroupés ; 1 Kp = 9,81 N. |
| Angle (deg) | Inclinaison signée depuis la verticale, pondérée par longueur pour les câbles ; sans objet pour l’ancre posée. |
| Dx (m) | Distance horizontale non négative depuis le fond du mouillage, à l’extrémité basse ; non affichée ici pour les clamps. |
| Vertical distance from top (m) | Distance verticale cumulée depuis le sommet du mouillage jusqu’à l’extrémité basse du segment ; pour un clamp, valeur du tronçon de support associé. |
| Backup buoy (kg) | Flottabilité nette de ce composant jusqu’au dernier largueur, clamps inclus. |
| Weight (kg) | Masse immergée signée, positive vers le bas ; le total du support inclut ses clamps. |
| Launch tension (%) | Tension de mise à l’eau rapportée à la charge de rupture. |
| Length stretched (m) | Longueur sous tension, accompagnée de l’allongement en pourcentage. |

Un tiret indique une valeur indisponible ou sans objet. Le marquage d’un câble se mesure localement depuis ce câble ; il ne faut pas le confondre avec **Vertical distance from top**. La variation **Δz** est encore une autre grandeur.

## Ajuster les longueurs

Après validation de la conception et de sa simulation statique, choisir **Simulate > Adjust rope lengths…**. Sélectionner **No current** par défaut ou un profil de courant. Les immersions scientifiques des instruments restent verrouillées. Les instruments clampés glissent sur leur câble support d'origine pour retrouver leur immersion ; ni leur ancien ratio ni leur distance depuis l'extrémité haute ne sont conservés.

Après **Apply**, tous les flotteurs et instruments dont la profondeur est verrouillée (dont le flotteur de tête et les instruments clampés) deviennent des objectifs **Scientific target** bleus. Les cibles scientifiques existantes restent des cibles. Les instruments libres restent libres ; une tête libre utilisée uniquement comme référence de calcul n’est pas convertie. L’ancre conserve sa profondeur imposée. Les verrous de longueur des câbles sont distincts et ne créent pas de cible scientifique.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/adjust-target-conversion-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/adjust-target-conversion-rc17.png" alt="Ajustement des longueurs et conversion des verrous" width="900"></a>
</p>
<p align="center"><em>Ajustement des longueurs et conversion des verrous</em></p>

1. Vérifier les câbles verrouillés puis choisir **Calculate / Recalculate**. L'assistant utilise le premier câble éligible déverrouillé depuis le haut de chaque intervalle entre les objectifs de la ligne principale ; les câbles ajustables sont exclus. Les longueurs automatiques restantes sont résolues avant les essais.
2. Les lignes rouges indiquent les immersions non atteintes. Préparer le déverrouillage d'un câble puis recalculer. Verrouiller un autre câble permet de sélectionner le suivant. Les instruments ne sont jamais déverrouillés. Un clamp reste sur son support d'origine et les longueurs doivent rester positives.
3. Vérifier les longueurs proposées et les écarts d'immersion. **Apply** exige que chaque objectif soit atteint dans la tolérance choisie après arrondi des longueurs au pas choisi. Chaque essai recalcule l'équilibre statique complet, dans une limite de 50 itérations ; changer une longueur peut modifier plusieurs immersions.

Les essais et verrouillages préparés ne modifient pas le projet. **Cancel**, y compris pendant le calcul, ne change rien. Apply adopte la préparation validée comme base de travail modifiable, comme décrit ci-dessous.

Apply adopte dans Design les longueurs de câbles, les positions de clamps et les verrouillages de câbles validés comme nouvelle base de travail modifiable, en conservant les objectifs scientifiques et les contraintes de profondeur des instruments. L’onglet Preparation en lecture seule conserve les longueurs préparées et les immersions calculées sous tension dans son scénario enregistré. Double-cliquer sur cet onglet pour le renommer. Les tableaux conservent les objectifs scientifiques, les immersions atteintes et les écarts du scénario enregistré. SQLite et JSON conservent la conception de travail et la référence de préparation. Annuler/Rétablir restaure en une seule étape la géométrie complète, la préparation et son nom. Modifier Design conserve la préparation mais la marque comme à recalculer. Rouvrir Adjust rope lengths pour la remplacer par une nouvelle préparation validée.

Modifier une immersion scientifique conserve cet objectif et affiche sa nouvelle valeur avec un cadenas bleu dans le concepteur. Valider la saisie avec Entrée, puis choisir Adjust rope lengths pour examiner une nouvelle préparation. Les positions calculées restent distinctes des objectifs ; les longueurs des câbles et les positions des clamps restent inchangées jusqu’à validation d’une proposition.

Tous les instruments figurent dans le tableau des immersions, y compris ceux sans profondeur imposée ; Target et Residual restent vides pour ces instruments libres. La référence de tête est également conservée. Le dessin et Achieved utilisent le même équilibre recalculé dans le scénario enregistré, avec allongement. Sélectionner un câble ou un instrument dans un tableau donne le focus à son dessin ; le sélectionner dans le dessin sélectionne et fait défiler sa ligne du tableau. La barre de statut suit ce segment, y compris lorsque les résultats sont détachés.

### Lire les comparaisons de préparation

**Target** est l'immersion demandée. **Before correction** est la simulation réelle de la conception actuelle ; **After correction** est celle de la proposition. Les deux utilisent le même scénario. Target et After doivent coïncider dans la tolérance choisie. L'immersion initiale de conception de la tête reste une référence même si sa profondeur n'est pas verrouillée : déplacer les clamps seuls ne doit pas masquer l'allongement de toute la ligne. Cette référence reste conservée lors des préparations suivantes, sans verrouiller la tête ni déverrouiller les instruments.

**Design length** et **Prepared length** indiquent les longueurs des câbles avant et après correction ; **Change** et le total en dessous indiquent la longueur à retirer ou ajouter. Changer les verrouillages ou le scénario efface la proposition précédente. La fenêtre de progression compacte est affichée à 0 % avant le calcul ; la majeure partie de sa plage est réservée à la validation par simulation complète, et elle n'atteint 100 % qu'à la fin.

Si **Apply** est indisponible, lire le motif sous les tableaux : composant hors de la colonne d'eau, écart d'immersion ou défaut de convergence. En référence surface, la profondeur imposée du lest définit le fond pour la validation de préparation, comme pour la conception ; une bathymétrie enregistrée différente ne doit pas provoquer un faux refus.

**Project current** désigne les conditions environnementales enregistrées dans le projet. **Current N** reprend le profil de cette simulation ouverte. Les profils identiques sont regroupés avec leurs deux origines ; **No current** reste le choix par défaut.

Laisser **Use current Design lengths for 'Initial reference'** décoché pour conserver les longueurs initiales dans les tableaux comparatifs. Cette case est inactive avant la première préparation. Pour une campagne suivante, la cocher fait remplacer cette référence de longueur par les longueurs de conception actuelles lors d'Apply. Les immersions scientifiques et la référence de tête ne changent pas.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-unreleased.png" alt="Progression globale de préparation" width="434"></a>
</p>
<p align="center"><em>Progression globale de préparation</em></p>

La fenêtre de calcul apparaît à zéro avant le traitement.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-zero-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-zero-unreleased.png" alt="Preparation progress at zero" width="434"></a>
</p>
<p align="center"><em>Preparation progress at zero</em></p>

**Length step (m)** fixe le pas d’arrondi des câbles et **Immersion tolerance (m)** fixe l’écart absolu maximal sur les immersions après arrondi. Les deux valent **0,1 m (10 cm)** par défaut. Calculate mémorise ces choix entre projets et redémarrages ; modifier un champ efface la proposition précédente et exige un recalcul. La case de renouvellement de référence de campagne reste un choix explicite non mémorisé. Les mentions PDF reprennent les valeurs réellement utilisées.

Après une préparation valide, la **Deployment Sheet** affiche les immersions atteintes du scénario de préparation enregistré avec les longueurs corrigées, au lieu des profondeurs nominales avant allongement. Cet affichage est indépendant de l’onglet de simulation actif. Choisir Design pour une fiche nominale. Une Preparation à recalculer ne peut pas être sélectionnée pour l’export.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-library-sheet.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-library-sheet.png" alt="Deployment Sheet avec immersions préparées" width="900"></a>
</p>
<p align="center"><em>Deployment Sheet avec immersions préparées</em></p>

Valider une préparation recalcule **No current** et tous les scénarios **Current** ouverts avec les longueurs de câbles et les positions de clamps préparées. Chaque onglet Current conserve son propre profil de courant. Les tableaux, graphiques et plans simulés utilisent cette même géométrie enregistrée ; **Source** l’identifie au-dessus des résultats. Design adopte ces longueurs préparées et positions de clamps comme nouvelle base de travail modifiable. Les objectifs scientifiques et les comparaisons aux longueurs initiales sont conservés. Les longueurs adoptées sont hors allongement ; l’allongement élastique est calculé uniquement en simulation. Les simulations suivantes utilisent la Preparation valide ; en son absence, elles utilisent Design. Design depth et Δz se rapportent à la géométrie nominale de la source affichée. L’inclinaison sous courant peut éloigner les instruments de leurs objectifs scientifiques. En cas d’échec du recalcul, les résultats périmés sont effacés et la préparation enregistrée est conservée.

### Diagnostics

Une cible de la ligne principale hors tolérance sans câble disponible avant la référence suivante produit un diagnostic **Locked interval**. Il nomme les deux bornes et sélectionne le premier câble éligible verrouillé dans la table et Design. Décocher son verrou proposé **Locked** si ce câble peut être ajusté, puis recalculer. Modifier un câble au-dessus de cette cible ne fournit pas de réglage indépendant en dessous ; l’allongement peut exiger des corrections dans les deux intervalles, même sans courant. Les verrous restent sous le contrôle de l’utilisateur. Si l’intervalle ne contient que des câbles réservés à l’ajustement de bathymétrie, **Adjustment role** explique le verrou grisé et demande de revoir le rôle dans Design ou de rendre un autre câble éligible disponible, sans proposer un déverrouillage impossible.

Dans **Adjust rope lengths**, un câble sélectionné arrivé à la borne numérique minimale sans respecter les cibles est signalé par **Minimum reached**, révélé par défilement et sélectionné dans Design. Le diagnostic nomme le câble bloquant et le suivant qui serait sélectionné en cochant **Locked** pour celui-ci. Modifier les verrous proposés et recalculer ; le projet ne change qu’après **Apply**. Une borne numérique n’est pas une longueur de chaîne ou d’élingue validée. Les écarts individuels restent dans la table et le message les résume.

Après arrondi au pas demandé, la recherche essaie des combinaisons voisines si une cible sort de la tolérance ; chaque essai recalcule l’équilibre complet. Les verrous, supports d’origine et tolérance demandée sont conservés. Une absence de solution admissible ne doit pas être contournée en augmentant la tolérance.

## Étalonnage du compteur

Ouvrir **Configuration > Rope counter calibration…**, ou **Edit measurement profiles…** dans la configuration globale. Cet étalonnage concerne les mesures atelier et le marquage PDF ; il ne change ni les longueurs physiques, ni le calcul d’allongement, ni les cibles scientifiques.

- Pour une correction commune, saisir **Default (unassigned)** : sa valeur est appliquée à tous les profils.
- Pour des corrections par câble, modifier un profil particulier : Default revient à 0 % et les autres corrections doivent toutes être renseignées explicitement, y compris 0 %, avant **OK**. **Entrée** valide un champ sans fermer la boîte.
- **Add profile** ajoute un profil de mesure. Le nommer puis l’associer aux références exactes de câbles dans **Cable assignments** ; aucun matériau n’est déduit du nom et la librairie Excel reste inchangée.
- **Load saved calibration** remplace le brouillon par l’étalonnage réutilisable enregistré. **OK** enregistre la copie du projet et les modèles pour les nouveaux projets ; les autres projets gardent leur propre copie. **Cancel** abandonne le brouillon.

$`L_{\mathrm{compteur}}=L_{\mathrm{Design}}\,k`$, où $`k`$ est le ratio d’étalonnage du compteur. Par exemple, −2,5 % correspond à 0,9750 : un câble de 100 m donne une lecture de 97,5 m. Les distances de marquage depuis le haut et le bas utilisent le même ratio ; la marge de queue reste distincte.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-profiles.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-profiles.png" alt="Profils de mesure du compteur" width="870"></a>
</p>
<p align="center"><em>Profils de mesure du compteur</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-assignments.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-assignments.png" alt="Association explicite des câbles aux profils" width="870"></a>
</p>
<p align="center"><em>Association explicite des câbles aux profils</em></p>

Voir aussi [Modélisation : étalonnage du compteur](Modelisation-fr#étalonnage-du-compteur-par-type-de-câble).

## Rapports et fiche de déploiement

Le schéma reprend le repère des distances clampées choisi dans Design à l’ouverture du document : FT signifie From Top (depuis le haut), FB signifie From Bottom (depuis le bas). Les exports écrivent ce repère en toutes lettres. Le changement du nombre de colonnes de la fiche conserve ce choix.

Summary s’ouvre en mode Standard : masses sèches recommandée et sélectionnée du lest, tension maximale au lancement, état de convergence et fin du lancement. Cochez Advanced pour afficher les autres résultats et les détails de convergence, avec chaque diagnostic de convergence sur une ligne distincte. Anchor load resultant, Vertical anchor load et Horizontal anchor load sont des efforts en newtons ; les composantes sont les amplitudes juste au-dessus du lest, sans marge de tenue au fond. Le PDF présente toujours Standard, puis les compléments Advanced sans reprendre les valeurs Standard.

La résultante de l’effort au lest et ses deux composantes sont disponibles avec les deux moteurs de simulation. Recalculez le scénario après la mise à jour de l’application.

Le choix Advanced est commun à No current et à tous les onglets Current ; les nouveaux scénarios reprennent ce choix.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/summary-standard.png" width="1000" alt="Summary standard"/></p>
<p align="center"><em>Résumé Standard et accès aux compléments Advanced.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/summary-advanced.png" width="1000" alt="Summary advanced"/></p>
<p align="center"><em>Efforts au lest et diagnostics dans Advanced.</em></p>

**Report > Generate report** et **Deployment Sheet**, également disponibles dans **File > Print**, ouvrent un aperçu avec **Save PDF…** et **Print…**. Choisir au moins un chapitre pour le rapport ; les choix acceptés sont mémorisés entre projets et redémarrages. Cancel ne modifie pas les préférences. La table des matières à gauche sert à naviguer et ne s’imprime pas ; le PDF conserve les signets.

La première page des deux documents contient neuf champs PDF de terrain : latitude et longitude des positions cible, finale et triangulée, date, heure et opérateur. Les remplir dans un lecteur PDF compatible après enregistrement ; l’aperçu ne les édite pas. Les cases S/N de la fiche A3 viennent uniquement des étiquettes `serial_number_labels` de la librairie : `RBR|Microcat` crée deux cases ; un champ vide n’en crée aucune.

La liste **Diagram source** détermine la géométrie ; il n’y a pas de case d’allongement indépendante.

| Source | Figure et calcul |
| --- | --- |
| **Design** | Figure nominale sans allongement ; fiche A3 disponible sans simulation. Dans la prochaine mise à jour, les chapitres de résultats du rapport utilisent le courant du projet avec allongement élastique, comme en simulation et peuvent différer du dessin par inclinaison. |
| **Preparation** | Longueurs préparées au repos et attaches enregistrées ; équilibre recalculé dans le scénario sauvegardé avec allongement. Les immersions sont celles de ce scénario, indépendamment de l’onglet de simulation actif. |

Une Preparation valide est proposée par défaut, avec son scénario indiqué dans la liste. Choisir Design explicitement pour la conception courante. Une préparation périmée reste consultable, mais l’export exige son recalcul. L’export ne modifie ni Design ni la préparation enregistrée. La couverture du rapport et le pied de page A3 précisent la source, la géométrie et le scénario.

Les deux documents utilisent les images de la librairie chargée, même si la préparation conserve un ancien chemin de librairie. La géométrie et le scénario enregistrés ne changent pas.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-source-and-chapters.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-source-and-chapters.png" alt="La source du rapport détermine la géométrie ; aucune case séparée ne choisit l’allongement." width="470"></a>
</p>
<p align="center"><em>La source du rapport détermine la géométrie ; aucune case séparée ne choisit l’allongement.</em></p>

### Figures, profils et pagination du rapport

**Mooring Figure** suit la source choisie : géométrie nominale de Design ou immersions simulées du scénario enregistré de Preparation. Les profondeurs désignent les extrémités hautes de la ligne principale et les points d’attache des instruments clampés. Les proportions des composants et les longueurs préparées restent conservées. **Charts** comprend **Mooring Profile** pour chaque scénario ouvert distinct et **Current Profile** pour chaque courant non nul. Les légendes No current et Current profile N identifient les scénarios ; les profils identiques ne sont pas répétés. Backup Profile, Launch Tension et Launch Speed correspondent à la simulation principale du rapport.

La mention de validation de préparation reste uniquement sur la page 1 du rapport et de la **Deployment Sheet**. Les pages suivantes de la fiche récupèrent l’espace de l’en-tête de terrain et de cette mention, sans changer l’échelle des composants ni couper les groupes support/instruments. Dans **Summary**, un saut de page sépare la préparation des câbles de **Standard**, suivi des compléments **Advanced**.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-prepared-immersions-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-prepared-immersions-unreleased.png" alt="Figure du rapport avec immersions simulées" width="900"></a>
</p>
<p align="center"><em>Figure du rapport avec immersions simulées</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-current-charts-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-current-charts-unreleased.png" alt="Profils du mouillage et du courant" width="900"></a>
</p>
<p align="center"><em>Profils du mouillage et du courant</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-continuation-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-continuation-unreleased.png" alt="Page de suite de la Deployment Sheet" width="900"></a>
</p>
<p align="center"><em>Page de suite de la Deployment Sheet</em></p>

Le chapitre **Environmental current profiles** présente les profils non nuls utilisés par les simulations du rapport. Si aucun n’est défini, il indique explicitement **No current** au lieu de laisser le chapitre vide.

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

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-segment-legend-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-segment-legend-rc17.png" alt="Segments et légende" width="893"></a>
</p>
<p align="center"><em>Segments et légende</em></p>

## Cache et reprise de session

**Configuration > Clean cache…** affiche le nombre et la taille des fichiers temporaires inutilisés et demande confirmation. Les mouillages ouverts, leur historique Annuler/Rétablir, les fichiers enregistrés, la configuration, les journaux et les copies référencées pour la reprise de session sont conservés. Les anciennes copies de récupération non référencées peuvent contenir du travail non enregistré et seront supprimées définitivement si vous confirmez. Fermer les autres instances, y compris les anciennes versions. Un fichier verrouillé ou inaccessible est signalé.

À la fermeture normale, les historiques temporaires et les copies de travail des mouillages enregistrés sont supprimés ; les copies nécessaires à une reprise non enregistrée restent conservées. Sous Windows, la configuration se trouve dans `AppData/Local/mooringDesignSimulator`, les bases de travail dans `cache` et les journaux dans `Log`. Les paramètres et sessions de l’ancien dossier restent lisibles. Les journaux gardent une rotation de 5 Mo par fichier avec cinq sauvegardes. Une erreur de reprise distingue un fichier manquant d’un échec de lecture ; consulter **Help > View Logs** et rouvrir le fichier original.

Les nouvelles configurations laissent l’auteur du projet vide ; le renseigner via **Configuration > Define project**.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/cache-cleanup-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/cache-cleanup-unreleased.png" alt="Nettoyage du cache" width="400"></a>
</p>
<p align="center"><em>Nettoyage du cache</em></p>

À la fermeture, les anciens paramètres et journaux sont archivés dans Log/legacy-storage ; l’ancien dossier dupliqué est supprimé uniquement s’il est vide. Les fichiers inconnus et les bases de récupération sont conservés.

<!-- wiki-navigation -->

---

[← Précédent : Utilisation](UseApplication-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Modélisation →](Modelisation-fr)
