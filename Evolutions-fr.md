# Évolutions V1 → V2

Cette page décrit comment **Mooring Design Simulator v2** prolonge l'application V1 historique : architecture, modèle de simulation, restitution et sorties opérationnelles. Elle s'adresse aux contributeurs et aux utilisateurs avancés qui doivent comprendre ce qui a changé dans le pipeline physique et dans les résultats affichés.

English version: [V1 to V2 evolution (English)](Evolutions).

## Périmètre et références

La V2 conserve la formulation statique de la V1 (`simulation_solver.py` reprend explicitement les équations legacy). Le rapport de stage d'Arnaud Le Fur documente un état intermédiaire de la V1 ; la référence utile pour comparer les comportements reste le code V1 actuel dans le dépôt `Mooring-simulator`, complété par les notes du dépôt principal :

- [Modélisation](Modelisation-fr) — conventions et interprétation des résultats

## Structure de l'application

La V2 s'organise en quatre couches :

1. **IHM (PySide6)** — workspace de conception, éditeur de segments, résultats, export PDF
2. **Persistance projet** — projets SQLite (`*.mooring.sqlite3`), import/export JSON, import V1 `.py`
3. **Bibliothèque** — source Excel avec cache SQLite
4. **Pipeline simulation** — adaptateur → preprocessor → solveur → IHM et rapport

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

Chaque segment porte un angle d'inclinaison `α`, résolu itérativement de la tête de ligne vers l'ancre.

La traînée normale et tangentielle suit la forme legacy :

```text
Tn = 0.5 * rho * Cn * S * (V * cos(alpha))^2
Tt = 0.5 * rho * Ct * S * (V * sin(alpha))^2
```

Les efforts se cumulent le long de la ligne :

```text
Fx = Tn * cos(alpha) + Tt * sin(alpha) + Fx[i-1]
Fy = Tt * cos(alpha) - Tn * sin(alpha) + P[i] + Fy[i-1]
```

La V2 calcule l'angle avec `atan2`, puis replie le résultat vers la convention historique `atan(Fx/Fy)`. La masse volumique en statique est `1028 kg/m³` ; les profondeurs sont positives vers le bas.

Par rapport à la V1, la récurrence et la forme de la traînée sont identiques. La V2 ajoute la gestion explicite du mode de profondeur, la normalisation en preprocessor et une séparation claire entre segments utilisateur et `solver_segments` internes.

### Discrétisation des longs câbles et cordages

Les câbles et cordages sont découpés en tronçons de 50 m maximum par défaut, selon la variables **Simulation max rope piece**. Les réglages enregistrés sont conservés ; comparer avec 25 m puis 10 m pour contrôler la convergence. Summary indique la valeur utilisée.

| | V1 | V2 |
| --- | --- | --- |
| Mécanisme | Découpe inline dans `simulate_window.py` (`l_max = 10`) | `simulation_preprocessor.py` produit des `solver_segments` |
| Sortie | Pièces résolues dans la boucle UI | Physique sur les solver segments, agrégation vers les segments métier |

La discrétisation devient ainsi visible dans le pipeline et testable indépendamment de l'interface.

### Allongement des câbles et cordages

L'allongement suit le polynôme legacy sur le pourcentage de charge de rupture :

```text
ratio = (100 / g) * (F / F_rupture)
epsilon = (a1 * ratio^2 + a2 * ratio + a3) / 100
L_etiree = L * (1 + epsilon)
```

La V1 appliquait l'allongement une seule fois après convergence statique, sans relancer l'équilibre.

La V2 exécute une boucle de couplage :

1. résoudre l'équilibre avec les longueurs effectives courantes ;
2. calculer l'allongement à partir des tensions convergées ;
3. reconstruire les longueurs étirées ;
4. répéter jusqu'à stabilisation.

Cela renforce la cohérence entre tension, allongement et géométrie finale. Un avertissement est émis si la boucle n'a pas convergé dans la limite configurée.

### Dynamique de mise à l'eau

Le lancement repose sur un modèle 1D à traînée quadratique :

```text
dV/dt = b - a * V^2
T_max(i) = k_i * V^2 + T_i
```

La V1 estimait les tensions de lancement à partir de la vitesse terminale. La V2 intègre le déploiement pas à pas avec immersion progressive (`_run_launch_model`). La masse volumique au lancement reste `1025 kg/m³` (legacy V1) ; le statique utilise `1028 kg/m³`.

### Guidage du poids de lest

La V2 expose un guidage structuré dans le résumé de simulation et le PDF :

| Libellé | Signification |
| --- | --- |
| Min static anchor | Poids mouillé minimal pour tenir la ligne en statique |
| Min deployment anchor | Poids minimal compatible avec une chute effective au lancement |
| Recommended anchor | Poids conseillé (Visbeck / RunMoor) avec marge opérationnelle |
| Max structural anchor | Borne théorique liée aux charges de rupture au lancement |
| Selected anchor | Lest saisi dans le projet |

L'interface avertit si le lest choisi est trop léger ou au-dessus de la borne structurelle. Le champ interne `safe_anchor_weight_kg` est conservé et correspond au poids recommandé.

### Profil de sauvegarde (backup)

Pour chaque point de rupture au-dessus du largueur, la V2 calcule la flottabilité résiduelle de la branche supérieure récupérable. L'abscisse est la flottabilité restante (N), l'ordonnée la profondeur au point de rupture.

Le profil est limité à la partie récupérable au-dessus du release, ce qui correspond à l'analyse opérationnelle de récupération.

### Récupération après largage

La V2 ajoute des indicateurs absents du jeu de sorties historique V1 :

| Sortie | Description |
| --- | --- |
| Head arrival time | Temps d'arrivée de la tête de ligne à la surface |
| Head ascent average speed | Vitesse moyenne de remontée |
| Head surface drift | Dérive horizontale estimée pendant la remontée |
| Last float arrival time | Arrivée en surface de la dernière flottabilité récupérable |
| Head Ascent Speed | Courbe vitesse / temps |

Le modèle réutilise l'intégrateur vertical du lancement, sur la branche récupérable jusqu'au release. Le courant est scalaire ; il n'y a pas encore de modèle vectoriel `u(z)` / `v(z)`.

### Instruments clampés

En V1, les paires clampées étaient traitées comme des entrées combinées dans la boucle principale.

En V2 :

- rattachement via `support_segment_id` et `clamp_ratio` ou `target_depth_m` ;
- inférence du ratio de clampage à partir de la profondeur cible si nécessaire ;
- poids mouillé et surface projetée portés par le tronçon support (câble ou cordage) ;
- position graphique interpolée le long du support, y compris sur les tronçons discretisés.

L'effet physique sur la ligne principale est équivalent ; l'implémentation est alignée avec l'éditeur de segments V2.

## Reporting

L'onglet Segments et le tableau PDF reprennent les onze colonnes V1 :

Component, Static Length, Depth, Tension, Angle, Dx, Dz, Buoy, Weight, Launch Tension %, Length Stretched.

Le rapport inclut aussi l'inventaire, les graphes principaux, les lignes de synthèse déploiement / récupération et le marquage des câbles et cordages.

Le **marquage des câbles et cordages** liste, pour chaque tronçon, les distances depuis le haut et depuis le bas vers chaque instrument fixé. Comme dans la conception, le marquage redémarre à chaque segment de câble ou de cordage. Si le premier instrument d'un tronçon est voisin de son extrémité supérieure, une **marge de 2,6 m** est appliquée : on ne mesure pas depuis l'extrémité mécanique exacte (épissure, manille, terminaison), mais depuis un repère reculé de 2,6 m depuis l'extrémité du tronçon.

## Principales améliorations V2 par rapport à V1

| Domaine | Apport V2 |
| --- | --- |
| Projets | Persistance SQLite, échange JSON, réouverture avec profil de courant |
| Bibliothèque | Cache SQLite pour rechargement plus rapide |
| Courant | Saisie, import CSV/TXT/NetCDF, stockage dans le projet |
| Pipeline | Modules adaptateur / preprocessor / solveur / reporting explicites |
| Câbles et cordages | `solver_segments` consommés par le solveur ; boucle de couplage d'allongement |
| Lancement | Modèle à immersion progressive, séparé du statique |
| Lest | Guidage min / deployment / recommended / max + avertissements |
| Récupération | Temps de remontée, dérive, dernière flottabilité, graphe dédié |
| IHM | Figure de mouillage, marquage des câbles et cordages, état `Not recoverable` |
| Import | Projets V1 `.py` via `legacy_v1_import.py` |

## Hypothèses et limites du modèle

- Les calculs statiques utilisent une masse volumique de l’eau de mer de 1028 kg/m³ ; le modèle de transit de lancement/remontée hérité de V1 utilise 1025 kg/m³.
- **Max structural anchor** est une borne supérieure théorique fondée sur la résistance à la rupture au lancement, pas une recommandation opérationnelle de lest.
- La dérive de récupération est estimée à partir d’un profil scalaire de vitesse du courant pendant la remontée ; le calcul ne modélise pas séparément les composantes horizontales `u(z)` et `v(z)` ni leur direction.

## Vérification du modèle

Les résultats dépendent du projet, de la bibliothèque et des réglages. Pour les conventions et l’interprétation, consulter [les conventions de modélisation](Modelisation-fr). Des valeurs obtenues avec une ancienne version ne certifient pas les résultats actuels.

## Pages associées

- [Modélisation](Modelisation-fr) — concepts fonctionnels
- [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md)
- [Problèmes connus](Issues-fr)
