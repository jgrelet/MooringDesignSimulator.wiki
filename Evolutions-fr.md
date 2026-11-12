# Évolutions V1 → V2

> la marge de queue par défaut passe à 1 m pour les nouvelles configurations. Les longueurs de queue enregistrées, y compris les anciennes valeurs de 2,6 m, sont conservées.


Cette page décrit comment **Mooring Design Simulator v2** prolonge l'application V1 originale : architecture, modèle de simulation, restitution et sorties opérationnelles. Elle s'adresse aux contributeurs et aux utilisateurs avancés qui doivent comprendre ce qui a changé dans la chaîne de traitement physique et dans les résultats affichés.

English version: [V1 to V2 evolution (English)](Evolutions).

## Périmètre et références

La V2 conserve la formulation statique de la V1 (`simulation_solver.py`, reprend explicitement les équations originales). Le rapport de stage d'Arnaud Le Fur documente un état intermédiaire de la V1 ; la référence utile pour comparer les comportements reste le code V1 actuel dans le dépôt `Mooring-simulator`, complété par les notes du dépôt principal :

- [Modélisation](Modelisation-fr) — conventions et interprétation des résultats

## Structure de l'application

La V2 s'organise en quatre couches :

1. **IHM (PySide6)** — vue de conception, éditeur de segments, résultats, export PDF
2. **Persistance projet** — projets SQLite (`*.mooring.sqlite3`), import/export JSON, import V1 `.py`
3. **Librairie** — source Excel avec cache SQLite
4. **Chaîne de traitement de simulation** — adaptateur → prétraitement → solveur → IHM et rapport

```text
main.py
  → mooring_simulator.main()
      → MainAppWindow
           → WorkspaceWidget
           → ProjectRepository
           → run_project_simulation()
                → simulation_project_adapter
                → simulation_preprocessor
                → simulation_solver
                → SimulationResultsWidget / report_service
```

Points d'entrée principaux : `main.py`, `mooring_simulator.py`, `main_app_window.py`, `simulation_service.run_project_simulation()`.

## Modèle de simulation

Le solveur (`simulation_solver.py`) combine équilibre statique, discrétisation des câbles, couplage d'allongement, dynamique de lancement, profil de sauvegarde et indicateurs de récupération après largage.

### Équilibre statique sous courant

Chaque segment porte un angle d'inclinaison $`\alpha`$, résolu itérativement de la tête de ligne vers l'ancre.

Le courant horizontal signé $`u`$ est projeté sur la normale et la tangente au segment :

Le repère utilise un axe horizontal $`x`$ et un axe $`y`$ positif vers le bas. L’angle $`\alpha`$ est mesuré depuis la verticale descendante ; la tangente est $`(\sin\alpha,\cos\alpha)`$ et la normale $`(\cos\alpha,-\sin\alpha)`$. Les composantes de traînée sont des forces en N ; $`A`$ est la surface projetée du tronçon et $`\rho`$ la masse volumique de l’eau.

```math
\begin{aligned}
u_n &= u\cos\alpha, & u_t &= u\sin\alpha, \\
D_n &= \frac{1}{2}\rho C_n A\,u_n\lvert u_n\rvert, &
D_t &= \frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
\end{aligned}
```

Les efforts se cumulent le long de la ligne :

```math
\begin{aligned}
F_{x,i} &= D_{n,i}\cos\alpha_i + D_{t,i}\sin\alpha_i + F_{x,i-1}, \\
F_{y,i} &= D_{t,i}\cos\alpha_i - D_{n,i}\sin\alpha_i + P_i + F_{y,i-1}.
\end{aligned}
```

$`P_i`$ est le poids immergé signé du tronçon en N : positif vers le bas, négatif pour une flottabilité nette.

La V2 calcule l'angle avec `atan2`, puis replie le résultat vers la convention historique $`\arctan(F_x/F_y)`$. La masse volumique en statique est `1025 kg/m³` ; les profondeurs sont positives vers le bas.

La V2 conserve la récurrence d’accumulation des forces, mais utilise les vitesses projetées signées $`u_n\lvert u_n\rvert`$ et $`u_t\lvert u_t\rvert`$, à la place des seuls carrés de vitesse historiques. Les deux contributions conservent ainsi leur sens, y compris dans un profil qui change de signe avec la profondeur. En conditions symétriques, inverser tout le profil inverse angles et déplacements horizontaux, en conservant profondeurs, tensions et recommandations de lest. Avant le calcul, la V2 prépare les données dans un module de **prétraitement** (`simulation_preprocessor`) : résolution des longueurs `auto`, détermination des positions de fixation manquantes et recalcul des masses et surfaces des câbles et cordages à partir des longueurs obtenues. Ce module produit ensuite les **tronçons de calcul** (`solver_segments`), distincts des segments définis dans le projet. Leur découpage est piloté par le réglage **Simulation max rope piece (m)**, détaillé ci-dessous.

#### Correction du signe des efforts tangentiels

La correction concerne la composante projetée elle-même : on utilise $`u_t\lvert u_t\rvert`$, et non $`u_t^2`$, dans l’effort tangentiel. Remplacer le carré par la seule valeur absolue serait aussi incorrect : il faut conserver le produit de la composante signée par sa valeur absolue.

```math
D_t^{\mathrm{ancien}}=\frac{1}{2}\rho C_t A\,u_t^2,
\qquad
D_t^{\mathrm{corrige}}=\frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
```

Par exemple, pour $`u_t=-0.2\,\mathrm{m\,s^{-1}}`$, le carré donne $`+0.04`$, alors que $`u_t\lvert u_t\rvert=-0.04`$. Le signe de la force est donc conservé. Si le courant global $`u`$ est positif mais que $`\sin\alpha`$ est négatif, la projection tangentielle est déjà négative : appliquer seulement le signe de $`u`$ ne suffit pas.

La même règle s’applique à la composante normale $`u_n=u\cos\alpha`$. Chaque projection conserve ainsi son propre signe, y compris avec un profil qui inverse son sens selon la profondeur. La correction porte sur les forces du solveur, pas sur les seules coordonnées affichées.

### Masse volumique de l’eau de mer : différence avec la V1

La V1 originale utilisait **1028 kg/m³ en statique**. La V2 adopte une valeur standard unique de **1025 kg/m³ (1,025 g/cm³)** pour toute la chaîne de traitement, avec ou sans courant. Les premières versions de la V2 utilisaient encore 1028 kg/m³ en statique et 1025 kg/m³ pour le lancement et la remontée ; cette différence interne est supprimée.

La nouvelle valeur intervient dans la traînée et les conversions de masse sèche/immergée. Elle peut donc modifier légèrement les tensions, la géométrie sous courant et les masses de lest calculées par rapport aux résultats antérieurs. Les masses immergées saisies directement dans la librairie restent des données de la librairie. Relancer la simulation pour obtenir les résultats avec cette convention ; les anciens projets ne sont pas réécrits automatiquement.

### Discrétisation des longs câbles et cordages

Dans **Global configuration**, le réglage **Simulation max rope piece (m)** fixe la longueur maximale nominale, avant allongement, des tronçons de câble ou de cordage utilisés par le solveur statique. Sa valeur par défaut est **50 m** ; une valeur déjà enregistrée est conservée.

Un segment plus long que cette limite est divisé en tronçons de même longueur : par exemple, un câble de **120 m** avec une limite de **50 m** donne **trois tronçons de calcul de 40 m**. Sa masse et sa surface projetée sont réparties entre ces tronçons. Le câble reste un seul segment dans le projet et les résultats sont regroupés à ce niveau pour l’affichage et les rapports. Ce découpage numérique ne définit donc ni une coupe physique du câble ni un nouveau segment dans la conception.

Des tronçons plus courts permettent un calcul plus fin de l’équilibre le long du câble, mais augmentent le temps de calcul. Comparer les profondeurs et les tensions obtenues avec **50 m**, puis **25 m** et **10 m**, pour vérifier leur stabilisation et choisir le compromis adapté au mouillage. La rubrique **Summary** affiche la valeur utilisée pour chaque simulation.

| | V1 | V2 |
| --- | --- | --- |
| Mécanisme | Découpe inline dans `simulate_window.py` (`l_max = 10`) | `simulation_preprocessor.py` produit des `solver_segments` |
| Sortie | Pièces résolues dans la boucle UI | Physique sur les solver segments, agrégation vers les segments métier |

La discrétisation devient ainsi visible dans la chaîne de traitement et testable indépendamment de l'interface.

### Allongement des câbles et cordages

L'allongement suit le polynôme original sur le pourcentage de charge de rupture :

```math
\begin{aligned}
r &= \frac{100\,T}{g\,F_r}, \\
\varepsilon &= \frac{a_1r^2+a_2r+a_3}{100}, \\
\varepsilon_{\%} &= 100\,\varepsilon, \\
L_{\mathrm{s}} &= L\,(1+\varepsilon)
               = L\left(1+\frac{\varepsilon_{\%}}{100}\right).
\end{aligned}
```

Ici, $`T`$ est la tension en N, $`F_r`$ la valeur **Breaking strength (kg)** de la librairie et $`g=9.81\,\mathrm{m\,s^{-2}}`$. Le produit $`gF_r`$ convertit cette charge de rupture en N ; $`r`$ est son taux de sollicitation en pourcentage. Les coefficients $`a_1`$, $`a_2`$, $`a_3`$ correspondent à `poly_1`, `poly_2`, `poly_3`. $`\varepsilon`$ est la fraction d’allongement, $`\varepsilon_{\%}`$ sa valeur en pourcentage et $`L_{\mathrm{s}}`$ la longueur étirée en m.

La V1 appliquait l'allongement une seule fois après convergence statique, sans relancer l'équilibre.

La V2 exécute une boucle de couplage :

1. résoudre l'équilibre avec les longueurs effectives courantes ;
2. calculer l'allongement à partir des tensions convergées ;
3. reconstruire les longueurs étirées ;
4. répéter jusqu'à stabilisation.

Cela renforce la cohérence entre tension, allongement et géométrie finale. Un avertissement est émis si la boucle n'a pas convergé dans la limite configurée.

### Dynamique de mise à l'eau

Le lancement repose sur un modèle 1D à traînée quadratique :

```math
\begin{aligned}
\frac{\mathrm{d}V}{\mathrm{d}t} &= b-aV^2, \\
T_{\max,i} &= k_iV^2+T_i.
\end{aligned}
```

La V1 estimait les tensions de lancement à partir de la vitesse terminale. La V2 intègre le déploiement pas à pas avec immersion progressive (`_run_launch_model`). Le lancement et la remontée utilisent la même masse volumique de l’eau de mer que l’équilibre statique : **1025 kg/m³**.

### Guidage du poids de lest

La V2 expose un guidage structuré dans le résumé de simulation et le PDF :

| Libellé | Signification |
| --- | --- |
| Min static anchor | Poids mouillé minimal pour tenir la ligne en statique |
| Min deployment anchor | Poids minimal compatible avec une chute effective au lancement |
| Recommended anchor | Poids conseillé (Visbeck / RunMoor) avec marge opérationnelle |
| Max structural anchor | Borne théorique liée aux charges de rupture au lancement |
| Selected anchor | Lest saisi dans le projet |

Le calcul du lest recommandé utilise la charge verticale et l’**amplitude** de la charge horizontale juste au-dessus du lest, avec le coefficient de sécurité existant de 1,5 : $`M_{\mathrm{wet}} = 1.5\left(V+0.6\lvert H\rvert\right)`$, où V et H sont les charges en kg-force. Un angle négatif décrit la géométrie de la ligne ; il ne doit pas soustraire la charge horizontale. Le résultat est converti en masse sèche selon la masse volumique du matériau du lest. Cette indication de dimensionnement ne simule ni la tenue au fond, ni le glissement, ni le basculement du lest.

L'interface avertit si le lest choisi est trop léger ou au-dessus de la borne structurelle. Le champ interne `safe_anchor_weight_kg` est conservé et correspond au poids recommandé.

### Profil de sauvegarde (backup)

Pour chaque point de rupture au-dessus du largueur, la V2 calcule la flottabilité résiduelle de la branche supérieure récupérable. L'abscisse est la flottabilité restante (N), l'ordonnée la profondeur au point de rupture.

Le profil est limité à la partie récupérable au-dessus du largueur, ce qui correspond à l'analyse opérationnelle de récupération.

### Récupération après largage

La V2 ajoute des indicateurs absents du jeu de sorties historique V1 :

| Sortie | Description |
| --- | --- |
| Head arrival time | Temps d'arrivée de la tête de ligne à la surface |
| Head ascent average speed | Vitesse moyenne de remontée |
| Head surface drift | Dérive horizontale estimée pendant la remontée |
| Last float arrival time | Arrivée en surface de la dernière flottabilité récupérable |
| Head Ascent Speed | Courbe vitesse / temps |

Après déclenchement du largueur, le calcul porte sur la partie récupérable du mouillage, de la tête de ligne jusqu’au largueur inclus. Le poids, la contribution à la masse inertielle et la traînée du largueur sont donc pris en compte dans le calcul de remontée. Sa remontée est calculée avec la même méthode d’intégration du mouvement vertical que pour la mise à l’eau, mais avec une force résultante dirigée vers le haut lorsque la flottabilité est suffisante.

La dérive horizontale de la tête est estimée par intégration du courant signé aux profondeurs traversées, avec une moyenne trapézoïdale entre deux instants :

```math
\Delta x \approx \sum_k \frac{u(z_k)+u(z_{k+1})}{2}\,\Delta t_k.
```

Un courant inversé donne une dérive de signe opposé. Ce déplacement est exprimé selon l’axe horizontal du modèle ; il ne fournit pas une trajectoire ni une position géographique d’arrivée. Le calcul ne représente pas séparément les composantes géographiques $`u(z)`$ et $`v(z)`$ et ne résout pas le mouvement horizontal de tout le mouillage.

### Instruments clampés

**En V1**, un élément fixé et son segment porteur étaient enregistrés dans une même entrée sous la forme d’une paire `[support, élément fixé]`, avec une seule position de fixation. Ce modèle permettait **un seul élément fixé par segment porteur** ; il ne gérait pas plusieurs instruments fixés à différentes positions sur un même segment.

Pour l’équilibre statique, le solveur additionnait les poids du support et de l’élément fixé, ainsi que leurs contributions à la traînée (coefficient × surface projetée). La longueur de la ligne et l’allongement restaient ceux du support : la longueur de l’instrument n’était pas ajoutée à celle du câble. Lorsque le support était découpé pour le calcul, la paire restait associée au premier tronçon ; les tronçons suivants ne contenaient que le support. La position affichée de l’instrument était ensuite déterminée à partir du ratio de fixation sur la longueur totale du support.

**En V2**, chaque instrument fixé reste un segment distinct du projet, relié à son support par `support_segment_id`. **Plusieurs instruments peuvent partager le même câble ou cordage**, chacun avec son ratio de fixation (`clamp_ratio`) ou sa profondeur cible (`target_depth_m`). Le prétraitement détermine le ratio à partir de la profondeur cible si nécessaire.

Pour l’équilibre statique, chaque instrument est rattaché au **tronçon de calcul correspondant à sa position sur le support**. Son poids mouillé et ses contributions à la traînée sont ajoutés à ceux de ce tronçon. Il ne constitue pas un élément supplémentaire en série dans la ligne et n’ajoute pas sa longueur à celle du support. Sa position graphique et sa profondeur simulée sont calculées le long du support discrétisé.

La V2 conserve ainsi le principe d’une charge portée par le support, tout en ajoutant le multi-clampage et une affectation des charges selon la position de chaque instrument.

## Reporting

L'onglet Segments et le tableau PDF reprennent les onze colonnes V1 :

Component, Static Length, Depth, Tension, Angle, Dx, Dz, Buoy, Weight, Launch Tension %, Length Stretched.

À venir pour RC17 : le PDF remplace Dz cumulé par la variation d’immersion signée **Δz**, cohérente avec les résultats à l’écran, et explique chaque colonne sur une ligne distincte. Voir les [colonnes du rapport](UseApplication-fr#colonnes-du-tableau-segments-dans-le-pdf-à-venir-pour-rc17).

Le rapport inclut aussi l'inventaire, les graphes principaux, les lignes de synthèse déploiement / récupération et le marquage des câbles et cordages.

Le **marquage des câbles et cordages** liste, pour chaque tronçon, les distances depuis le haut et depuis le bas vers chaque instrument fixé. Comme dans la conception, le marquage redémarre à chaque segment de câble ou de cordage. Si le premier instrument d'un tronçon est voisin de son extrémité supérieure, une **marge de queue configurée (1 m par défaut pour les nouvelles configurations)** est appliquée : on ne mesure pas depuis l'extrémité mécanique exacte (épissure, manille, terminaison), mais depuis un repère reculé de la longueur de queue configurée depuis l'extrémité du tronçon.

## Principales améliorations V2 par rapport à V1

| Domaine | Apport V2 |
| --- | --- |
| Projets | Persistance SQLite, échange JSON, réouverture avec profil de courant |
| Librairie | Cache SQLite pour rechargement plus rapide |
| Courant | Saisie, import CSV/TXT/NetCDF, stockage dans le projet |
| Chaîne de traitement | Modules explicites : adaptateur / prétraitement / solveur / restitution |
| Câbles et cordages | `solver_segments` consommés par le solveur ; boucle de couplage d'allongement |
| Lancement | Modèle à immersion progressive, séparé du statique |
| Lest | Guidage min / deployment / recommended / max + avertissements |
| Récupération | Temps de remontée, dérive, dernière flottabilité, graphe dédié |
| IHM | Figure de mouillage, marquage des câbles et cordages, état `Not recoverable` |
| Import | Projets V1 `.py` via `legacy_v1_import.py` |

## Hypothèses et limites du modèle

- Tous les calculs utilisent une masse volumique standard de l’eau de mer de **1025 kg/m³ (1,025 g/cm³)** : équilibre statique avec ou sans courant, lancement, remontée et conversions de masse sèche/immergée.
- **Max structural anchor** est une borne supérieure théorique fondée sur la résistance à la rupture au lancement, pas une recommandation opérationnelle de lest.
- La dérive de récupération utilise un profil scalaire signé selon un axe fixe ; les deux composantes géographiques $`u(z)`$ et $`v(z)`$ ne sont pas modélisées séparément.

## Vérification du modèle

Les résultats dépendent du projet, de la librairie et des réglages. Pour les conventions et l’interprétation, consulter [les conventions de modélisation](Modelisation-fr). Des valeurs obtenues avec une ancienne version ne certifient pas les résultats actuels.

## Pages associées

- [Modélisation](Modelisation-fr) — concepts fonctionnels
- [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md)
- [Problèmes connus](Issues-fr)
