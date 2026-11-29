# Installation

English version: [Installation](Installation).

Les deux applications, **Python / PySide6** et **Rust / mds-gui**, sont multiplateformes : **Windows, Linux et macOS**. La disponibilité des téléchargements est distincte de cette compatibilité ; les binaires macOS sont construits sur demande.

## Installation binaire

Télécharger la dernière version disponible depuis GitHub ou le dossier Google Drive :

- [Versions sur GitHub](https://github.com/jgrelet/MooringDesignSimulator/releases)
- [Google Drive](https://drive.google.com/drive/folders/1sHDrq_eoT6s5SJP03hzDAy8EkFaeUe5Z?usp=sharing)

Téléchargez l'archive correspondant à votre système, extrayez-la dans un dossier de travail, puis lancez l'exécutable fourni.

| Système | Archive distribuée |
| --- | --- |
| Windows amd64 | `mooringDesignSimulator-windows-amd64.zip` |
| Linux amd64 | `mooringDesignSimulator-linux-amd64.tar.gz` |
| Linux arm64 | `mooringDesignSimulator-linux-arm64.tar.gz` |

Les téléchargements actuels ne comprennent pas de binaire macOS. Choisir l’architecture correspondant à la machine, pas seulement au système.

Conservez ensemble l'exécutable, les dossiers `library/` et `examples/`.

Pour une installation Windows existante, la release fournit aussi **mooringDesignSimulator.exe** séparément : fermer l’application, vérifier son SHA-256, puis remplacer l’exécutable dans le dossier installé. Conserver la librairie et les ressources existantes ; il n’est pas nécessaire d’extraire le ZIP pour cette mise à jour. Utiliser l’archive complète pour une première installation.

**Exemples** : ouvrir `examples/demo/FC1.mooring.sqlite3` ou importer les projets texte V1 `examples/demo/Luckyscale.py` / `examples/demo/Microrio.py` (voir [Utilisation](UseApplication-fr)).

L’application Python inclut aussi un moteur numérique natif optionnel. Sélectionner **Rust (experimental)** dans la configuration globale pour l’utiliser ; Python reste le choix par défaut. Aucune installation séparée de Rust n’est nécessaire, avec la même librairie et les mêmes projets SQLite.

## Mettre MDS à jour sous Windows et Linux

Le client intégrant les canaux officiels recherche les mises à jour au
démarrage. **Help > Check for Updates...** permet aussi une recherche manuelle.
Aucun lien, fichier de clé API ou clé de signature n’est demandé.

La recherche et son résultat indiquent le canal et sa source. La version
affichée pendant la recherche est celle déjà installée.

1. Dans **Configuration > Set global configuration**, choisir **Update
   channel** si nécessaire. **Stable** reçoit les versions publiques GitHub et
   **Testers** les candidates du dossier MDS Google Drive.
2. Accepter la nouvelle version proposée. MDS télécharge le paquet complet et
   vérifie sa signature et son empreinte. Les versions intermédiaires peuvent
   être sautées. Une panne ne change pas le canal choisi.
3. Si la librairie diffère, choisir **Replace**, **Create a copy** ou **Keep
   current library**. La copie comprend les images.
4. Suivre la progression et les invites de sauvegarde du mouillage. MDS
   installe les fichiers et redémarre, puis propose la lecture des nouveautés.
   **Help > Changelogs...** permet aussi de les consulter.

L’installation automatique concerne Windows amd64 et Linux amd64/arm64 dans
un dossier modifiable par l’utilisateur. Pour un emplacement protégé,
télécharger l’archive complète et suivre la procédure de l’administrateur.
Sous macOS, télécharger et remplacer manuellement la distribution adaptée.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-channel-preferences.png" alt="Configuration globale avec le choix du canal de mise à jour." width="385"></p>
<p align="center"><em>Configuration globale avec le choix du canal de mise à jour.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-check-testers.png" alt="Recherche affichant la source Testers et la version installée." width="580"></p>
<p align="center"><em>Recherche affichant la source Testers et la version installée.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-result-stable.png" alt="Résultat identifiant la source Stable après fermeture de la progression." width="400"></p>
<p align="center"><em>Résultat identifiant la source Stable après fermeture de la progression.</em></p>

### Installations anciennes

Les anciens clients du canal d’essai demandent encore le lien Google Drive,
le fichier de clé API et la clé publique `.pub` pour recevoir le client de
transition. La clé privée reste exclusivement chez le mainteneur.
Après validation du nouveau canal, les anciens réglages officiels sont
retirés automatiquement. Une première installation du nouveau client
utilise directement les adresses et la clé publique intégrées.

## Application Rust

Pour une installation Python existante, il suffit de **copier le binaire Rust dans le même dossier**, à côté de `library/`. Il utilise la même librairie `library/Library-v2.xls`, ses images dans `library/Pictures/` et les projets SQLite `*.mooring.sqlite3` ; il n’est pas nécessaire de convertir les projets. Conserver une copie du projet pour comparer les deux applications sans écraser son travail.

1. Télécharger le binaire Rust correspondant au système : [Windows amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-windows-amd64.exe), [Linux amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-linux-amd64) ou [Linux arm64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-linux-arm64). Les binaires macOS sont fournis sur demande.
2. Fermer l’application avant de remplacer son binaire. Garder le dossier `library/` complet ; pour une première installation, récupérer également la librairie et ses images dans la distribution.
3. Lancer le binaire Rust, puis ouvrir un projet SQLite existant. Sous Linux ou macOS, rendre le fichier exécutable si nécessaire avec `chmod +x <binaire>`.

Aucune installation de Rust, Python ou Conda n’est nécessaire. Les deux applications utilisent leurs propres exécutables ; voir [Nouveautés](Whats-new-fr) pour le statut de validation de Rust. La compatibilité des fichiers ne garantit pas que tous les contrôles et toutes les fonctions des deux interfaces soient identiques.

## Installation et premier lancement

Consulter les [instructions détaillées](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION-fr.md).

## Conserver une librairie V1 lors de la migration

Conserver une copie des librairies personnalisées V1. La distribution V2 utilise `library/Library-v2.xls` et génère son cache `Library-v2.xls.sqlite3` au chargement. Un fichier XLSX utilise un cache distinct `.xlsx.sqlite3`. Pour une ancienne librairie reconnue, utiliser la conversion proposée dans un fichier distinct ; ne pas remplacer son original. Les formats incompatibles sont refusés. Voir [Utilisation](UseApplication-fr).

## Vérifier le téléchargement (SHA-256)

Utiliser le manifeste unique `SHA256SUMS-<version>.txt`
avec les archives. Aucun fichier `.sha256` individuel n'est requis.
Dans PowerShell, comparez l'empreinte de l'archive avec la ligne portant son nom
exact dans le manifeste (sans tenir compte des majuscules/minuscules) :

```powershell
Get-FileHash .\mooringDesignSimulator-windows-amd64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS-<version>.txt
```

Remplacez `<version>` par la version de la livraison. Sous Linux, utilisez
`sha256sum -c SHA256SUMS-<version>.txt` ; sous macOS,
`shasum -a 256 -c SHA256SUMS-<version>.txt`. Ces commandes examinent toutes les
lignes : il faut disposer de tous les fichiers ou comparer uniquement la ligne
de votre archive. Le manifeste GitHub couvre les archives de chaque plateforme,
le binaire Windows séparé et les documents de livraison.

Téléchargez les empreintes depuis la publication officielle. Une empreinte SHA-256 permet de vérifier l’intégrité du fichier par comparaison avec cette référence ; elle ne constitue pas une signature numérique de l’éditeur.


## Diagnostics des mises à jour

Utiliser **Help > View Console...** ou **Ctrl+Maj+L** pour les diagnostics en direct. **Help > Changelogs...** ouvre le lecteur Markdown des nouveautés. La procédure ci-dessus concerne le client des canaux officiels ; les anciens clients d’essai gardent leur configuration pour la transition.

<p align="center"><img src="images/help-console-changelog.png" alt="Menu Help avec vérification des mises à jour, console et nouveautés." width="300"></p>
<p align="center"><em>Menu Help avec vérification des mises à jour, console et nouveautés.</em></p>

<!-- wiki-navigation -->

---

[← Précédent : Prérequis](Prequisites-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Utilisation →](UseApplication-fr)
