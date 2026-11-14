# Problèmes connus et limites

[English version](Issues). Les corrections et changements par version sont décrits dans le [CHANGELOG.md public](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md). Cette page explique les limites actuelles et les contrôles utiles avant de signaler un problème.

## Comportements à comprendre

| Situation | Explication et action |
| --- | --- |
| Résultats ou Preparation à recalculer | Une modification de Design, du courant ou des paramètres physiques invalide les calculs concernés. Relancer la simulation ou **Adjust rope lengths** ; une ancienne préparation reste consultable mais n’est pas exportable comme préparation valide. |
| Profondeur différente de **Scientific target** | La cible est un objectif, pas une profondeur simulée imposée. Valider le champ, puis calculer une préparation dans le scénario voulu. Un autre courant peut donner une autre immersion. |
| Immersion signalée sur un instrument clampé | Vérifier les limites et la longueur du support d’origine. L’application ne transfère pas silencieusement l’instrument sur un autre câble. |
| **Apply** désactivé dans la préparation | Lire les écarts et le diagnostic sous les tables. **Minimum reached** identifie le câble arrivé à sa borne numérique ; revoir ses verrous proposés et le câble suivant. **Locked interval** identifie un intervalle sans câble modifiable. Les câbles réservés à l’ajustement de bathymétrie restent exclus. Une borne numérique n’est pas une longueur mécanique validée. |
| Longueur sans mention « initial » dans Segments | **Static length** indique la longueur nominale actuelle. Les comparaisons avec la référence initiale sont dans les tableaux Preparation. |
| Masse sèche absente d’une info-bulle | Les composants utilisent leurs masses immergées ou flottabilités renseignées. Seuls les lests exposent une masse sèche, convertie en masse immergée avec leur densité. |
| Fichiers `.xls.sqlite3` ou `.xlsx.sqlite3` | Ce sont les caches générés de la librairie. Modifier le classeur Excel puis le recharger, pas le cache. |
| Fichier PDF verrouillé | Fermer le document dans le lecteur externe ou enregistrer sous un autre nom. L’aperçu intégré ne verrouille pas le PDF exporté. |

## Limites de conception et de préparation

- Un seul câble **auto** est autorisé par intervalle entre deux références de profondeur. Utiliser une longueur fixe ou ajouter une référence pour séparer les intervalles. Une longueur auto résolue devient fixe.
- Un seul câble porte le rôle **ajustable**. Les longueurs verrouillées sont protégées ; la préparation ne les déverrouille pas automatiquement.
- Les instruments clampés restent sur leur support d’origine. L’ajustement peut nécessiter plusieurs intervalles de câble ; un câble au-dessus d’un instrument ne fournit pas un réglage indépendant en dessous.
- La précision dépend du pas de découpage des câbles, des arrondis et de la convergence. Vérifier le résumé et la tolérance d’immersion ; comparer plusieurs valeurs de **Simulation max rope piece (m)** pour une ligne sensible.

## Limites physiques

- Le modèle est statique et plan, avec allongement élastique et courant horizontal signé selon un axe fixe. Les profils qui changent de sens avec la profondeur sont pris en compte ; en conditions symétriques, inverser le courant inverse la géométrie horizontale sans changer profondeurs ou tensions.
- Des composantes géographiques indépendantes $`u(z)`$ et $`v(z)`$, une géométrie 3D et une simulation dynamique complète ne sont pas prises en charge. Un profil d’amplitude importé seul ne donne pas de cap géographique.
- Les estimations de lancement et de remontée ainsi que les recommandations de lest ne remplacent pas une étude dynamique ou de tenue du fond : glissement, renversement et capacité d’ancrage du sédiment ne sont pas calculés.

## Imports et librairie

- Vérifier les noms, dimensions, masses immergées et images après une modification de librairie ou un import V1. Une masse sèche approximative d’instrument ne doit pas remplacer une masse immergée connue.
- L’export V1 accepte au plus un instrument clampé par support ; contrôler les avertissements de compatibilité et les correspondances avec la librairie V1. Un composant absent de cette librairie peut être ignoré par V1.
- Les imports NetCDF reconnaissent des conventions courantes. Pour un fichier non reconnu, préparer un CSV/TXT avec profondeur et vitesse en unités vérifiées.
- Les formules Excel doivent avoir leurs résultats enregistrés par Excel ou LibreOffice. Les cellules en erreur et les résultats de formule absents sont refusés.

## Signaler un problème

Joindre la version indiquée par **Help > About**, les étapes exactes, le scénario de courant, un projet reproductible et une capture de la fenêtre concernée. Consulter **Help > View Logs** et retirer les informations sensibles avant de partager les journaux. Utiliser les [issues du dépôt public](https://github.com/jgrelet/MooringDesignSimulator/issues).

Voir [Utilisation](UseApplication-fr), [Fonctions avancées](Interface-fr), [Modélisation](Modelisation-fr) et [Guide de la librairie](Component-library-fr).

<!-- wiki-navigation -->

---

[← Précédent : Librairie](Component-library-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Auteur →](Author-fr)
