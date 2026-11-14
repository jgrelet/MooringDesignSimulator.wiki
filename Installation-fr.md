# Installation

English version: [Installation](Installation).

## Installation binaire

Télécharger la dernière version disponible depuis GitHub ou le miroir OneDrive :

- [Versions sur GitHub](https://github.com/jgrelet/MooringDesignSimulator/releases)
- [Miroir OneDrive](https://1drv.ms/f/c/be92ea594b94cdce/IgAfXMAZMKe4RaSl96BxX8dJAfWHU9u-r8ky-FK3yJPCdiw?e=hUyrJx)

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
