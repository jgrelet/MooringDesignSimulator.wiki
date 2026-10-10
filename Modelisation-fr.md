# Modélisation

> **À venir après RC11 (Unreleased)** : la marge de queue par défaut passe à 1 m pour les nouvelles configurations. Les valeurs enregistrées sont conservées ; les descriptions à 2,6 m ci-dessous concernent RC11.


English version: [Modelisation](Modelisation).

## Périmètre fonctionnel

`Mooring Simulator v2` est destiné à la conception et l'analyse de mouillages océanographiques **statiques**.

Le parcours consiste à définir les composants, longueurs et positions de conception, puis à comparer la géométrie simulée sans courant et sous les profils de courant souhaités. Vérifier les tensions, le lest et les indicateurs de récupération avant de préparer le rapport.

## Concepts principaux

### Modèle de projet

Le projet éditable contient :

- métadonnées ;
- segments de la ligne dans l'ordre d'affichage ;
- propriétés copiées depuis la bibliothèque ;
- points du profil de courant.

La persistance se fait en SQLite (plus en flux texte comme en V1).

### Catégories de segments

La bibliothèque et le workspace distinguent notamment :

- ropes (câbles et cordages)
- instruments
- floats (flotteurs)
- releases (largueurs)
- terminals
- anchors (lests ou ancres)

Certains éléments sont discrets ; les câbles et cordages portent une longueur et peuvent servir de support au clampage selon leurs propriétés.

### Conventions de profondeur

- `surface` : immersion positive vers le bas depuis la surface.
- `bottom` : hauteur positive au-dessus du fond ; à bathymétrie H, une hauteur h correspond à l'immersion H − h.
- Changer de référence convertit les positions si la bathymétrie est valide, sans changer les longueurs.
- **Design depth** et **Simulated depth** décrivent le même point : extrémité haute d'un segment ou attache d'un instrument clampé, avant et après simulation.
- **Δz** est la variation d'immersion à ce point : positive vers le bas, négative vers le haut, même en référence `bottom`. La distance verticale cumulée depuis la tête est une autre grandeur.

### Longueurs et contraintes de conception

- `fixed` : longueur connue. **Lock this length** protège une longueur préparée des corrections automatiques.
- `auto` : longueur provisoire ; un seul cordage auto peut être résolu entre deux positions connues. Plusieurs intervalles distincts sont possibles. Une longueur résolue devient `fixed`.
- `ajustable` : un seul cordage autorisé placé au-dessus du lest conserve son rôle d'adaptation à la profondeur du lest, après simulation et sauvegarde.
- `none` : pas de longueur éditable.

**Impose this depth** maintient une position pendant la conception. Chaque contrainte est indépendante ; elle n'immobilise pas le composant dans le calcul sous courant. Une position libre suit la ligne. Corriger les incohérences avant simulation ; voir le [guide de l'interface](Interface-fr).

### Instruments clampés

Un instrument peut être attaché à un support lorsque :

- le support autorise le clampage ;
- l'instrument est clampable.

Le placement peut être défini par `target_depth_m` et/ou `clamp_ratio`. L'interface maintient la cohérence entre ces champs.

### Marquage des câbles et cordages

Pour chaque instrument fixé sur un segment de câble ou de cordage, la vue conception et le rapport PDF affichent :

- la profondeur cible ;
- la distance de marquage depuis le haut du segment support (valeur entre parenthèses dans le design) ;
- la distance depuis le bas dans le tableau PDF dédié.

Le marquage **redémarre à chaque nouveau segment de câble ou de cordage** : les distances sont locales au tronçon support, pas cumulées le long de la ligne principale.

Quand le **premier** instrument d'un tronçon est voisin de l'extrémité supérieure, le logiciel n'utilise pas l'extrémité mécanique exacte (épissure, manille, terminaison) comme origine. Il applique une **marge réglable de 2,6 m par défaut**, héritée de la V1 et de la pratique atelier : le repère est reculé de cette marge sous l'extrémité du tronçon, ce qui laisse une longueur opérationnelle avant le premier point de fixation. Les instruments plus bas sur le même tronçon conservent une distance calculée géométriquement.

## Discrétisation et précision du calcul

Les longs câbles et cordages sont découpés pour le calcul, sans multiplier les composants de la conception. **Simulation max rope piece (m)** vaut 50 m par défaut ; les réglages enregistrés sont conservés. Comparer 50, 25 puis 10 m pour vérifier la stabilité des profondeurs et tensions pertinentes. Des morceaux plus courts augmentent le temps de calcul. **Summary** indique la valeur utilisée et l'état de convergence.

Le calcul prend en compte l'allongement et l'inclinaison sous courant. La géométrie simulée peut donc différer de la conception, même sans courant. Les modèles de lancement et de récupération sont des estimations associées au solveur statique, pas une simulation dynamique complète.

## Familles de sorties

- profil géométrique du mouillage ;
- tensions statiques ;
- tensions de lancement ;
- vitesse de lancement ;
- profil de sauvegarde (backup) ;
- indicateurs de récupération ;
- inventaire ;
- marquage des câbles et cordages.

## Limite importante

L'application implémente un solveur **statique** et des indicateurs opérationnels associés. Ce n'est pas un simulateur dynamique temporel complet.

Le résumé de simulation expose le guidage du lest :

- **Min static anchor** — tenue statique minimale ;
- **Min deployment anchor** — compatibilité avec le modèle de lancement ;
- **Recommended anchor** — poids conseillé (Visbeck / RunMoor) ;
- **Max structural anchor** — borne théorique liée aux ruptures au lancement.

Pour le détail des équations, du couplage d'allongement et des évolutions V1→V2 : [Évolutions V1→V2](Evolutions-fr) ou [version anglaise](Evolutions).

## Lest recommandé et angle signé

Le calcul du lest recommandé utilise la charge verticale et l’**amplitude** de la charge horizontale juste au-dessus du lest, avec le coefficient de sécurité existant de 1,5 : `Mimmergé = 1,5 × (V + 0,6 × |H|)`, où V et H sont les charges en kg-force. Un angle négatif décrit la géométrie de la ligne ; il ne doit pas soustraire la charge horizontale. Le résultat est converti en masse sèche selon la masse volumique du matériau du lest. Cette indication de dimensionnement ne simule ni la tenue au fond, ni le glissement, ni le basculement du lest.
