# Problèmes connus et limites

English version: [Known issues and limitations](Issues).

Cette page aide à distinguer ce qui est **normal**, ce qui est une **limite connue** du logiciel, et ce qui **n'est pas prévu** dans la version actuelle. Elle complète [Utilisation](UseApplication-fr) et [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

Pour signaler un dysfonctionnement non listé ici : [issues GitHub](https://github.com/jgrelet/MooringDesignSimulator/issues).

---

## Comportements normaux (à ne pas confondre avec un bug)

| Situation | Explication |
| --- | --- |
| Résultats de simulation barrés ou obsolètes | Toute modification du projet (segments, profondeurs, courant, lest…) **invalide** la dernière simulation. Relancez *Simulate → Start simulation*. |
| Profondeur cible **orange** sur un instrument fixé | Après changement de la ligne, la profondeur enregistrée peut être encore dans le câble ou le cordage support mais **à revoir**. C'est voulu : le logiciel ne modifie plus ces valeurs en silence. Validez la profondeur cible dans l'inspecteur. |
| Un seul cordage **auto** par intervalle de profondeur | Plusieurs intervalles peuvent chacun contenir un cordage auto. Un second dans le même intervalle est refusé avec avertissement. |
| Cordage **auto** devenu **fixed** | Dès que deux profondeurs connues encadrent un cordage auto unique, sa longueur est calculée et figée. Il ne peut plus revenir en auto. |
| Cordage **ajustable** après sauvegarde | Le rôle ajustable est conservé après simulation, sauvegarde et réouverture pour permettre un ajustement ultérieur de la profondeur du lest. |
| Export PDF refusé | L’aperçu intégré ne verrouille pas le fichier exporté. Si une autre application verrouille la destination, fermer ce fichier ou enregistrer l’aperçu sous un autre nom. |

---

## Limitations connues

### Vue de conception

- **Profondeurs comparées** : Design depth et Simulated depth décrivent l’extrémité haute du segment ou l’attache clampée, avant et après simulation. Voir [Modélisation](Modelisation-fr).
- **Répartition de plusieurs cordages auto dans le même intervalle** : aucune règle de répartition n'est définie ; l'interface refuse ce choix. Placez un repère de profondeur entre les cordages ou utilisez une longueur fixe.

### Import et bibliothèque

- **Projets version 1** : une longueur automatique importée est figée seulement si son intervalle est délimité et non ambigu. Contrôler la géométrie après import.
- **Masses** : l'import détecte les conventions de signe V1/V2 ; un projet mélangeant des sources ou corrigé à la main peut donner des résultats incohérents — vérifiez l'inventaire et les masses immergées.
- **Profil de courant NetCDF** : l'import reconnaît les noms de variables les plus courants ; des fichiers atypiques peuvent nécessiter un export CSV/TXT préalable.
- **Mise à jour de version** : après passage depuis la v2.0.12, les nouveaux terminaux de bibliothèque n'apparaissent qu'après *Bibliothèque → Recharger la bibliothèque courante* (et remplacement du dossier `library/` si besoin).

### Exemples fournis

Les exemples fournis permettent de démarrer avec :

- `examples/demo/FC1.mooring.sqlite3` — projet direct ;
- `examples/demo/Luckyscale.py` et `examples/demo/Microrio.py` — à ouvrir pour **import version 1**.

Les anciens fichiers `.mooring.sqlite3` d'exemple parfois présents dans d'anciennes archives **sans métadonnées de projet** ne s'ouvrent pas : utilisez les fichiers ci-dessus.

---

## Hors périmètre de la version actuelle

| Sujet | Détail |
| --- | --- |
| Dynamique temporelle complète | Solveur **statique** sous courant + modèles de **lancement** et de **récupération** simplifiés — pas de simulation hydrodynamique 3D dans le temps. |
| Courant vectoriel variable en profondeur | Le courant est traité comme **scalaire** le long de la ligne ; pas de composantes `u(z)` / `v(z)` séparées. |
| macOS | Au premier lancement, le système peut bloquer l'application téléchargée : clic droit → *Ouvrir*, puis confirmer (voir [Installation](Installation-fr)). |

---

## Où trouver plus d'informations

| Besoin | Page |
| --- | --- |
| Utilisation au quotidien | [Utilisation](UseApplication-fr) |
| Dernières nouveautés | [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) |
| Modèle physique et solveur | [Modélisation](Modelisation-fr), [Évolutions V1→V2](Evolutions-fr) |
| Aide dans l'application | Menu *Help → Help Content* |

Pour les contributeurs : le dépôt source contient une documentation technique plus détaillée (`docs/`), mise à jour en parallèle du code.
