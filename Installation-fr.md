# Installation

English version: [Installation](Installation).

## Installation binaire

Choisir une archive compatible avec votre système parmi les fichiers de la version souhaitée sur GitHub :

[Télécharger les binaires mooringDesignSimulator-v2](https://1drv.ms/f/c/be92ea594b94cdce/IgAfXMAZMKe4RaSl96BxX8dJAYGNgDWp-cUukze5fb-j1Eg?e=F0Br07)

Téléchargez l'archive correspondant à votre système, extrayez-la dans un dossier de travail, puis lancez l'exécutable fourni.

Conservez ensemble l'exécutable, les dossiers `library/` et `examples/`.

**Mise à jour depuis la v2.0.12** : remplacez le dossier `library/`, puis *Bibliothèque → Recharger la bibliothèque courante*.

**Exemples** : ouvrir `examples/demo/FC1.mooring.sqlite3` ou importer les fichiers Python `examples/demo/Luckyscale.py` / `examples/demo/Microrio.py` (voir [Utilisation](UseApplication-fr)).

## Installation et premier lancement

Consulter les [instructions détaillées](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION-fr.md). Le dépôt public contient la documentation ; le code source de l’application est maintenu dans un dépôt privé.

## Conserver une bibliothèque V1 lors de la migration

Conserver une copie des bibliothèques personnalisées V1. La distribution V2 utilise `library/Library-v2.xls` et `Library-v2.sqlite3`. Pour une ancienne bibliothèque reconnue, utiliser la conversion proposée dans un fichier distinct ; ne pas remplacer son original. Les formats incompatibles sont refusés. Voir [Utilisation](UseApplication-fr).

## Vérifier le téléchargement (SHA-256)

Si la livraison fournit un fichier `mooringDesignSimulator-release.zip.sha256`, téléchargez-le à côté du ZIP avant de décompresser l’archive. Dans PowerShell, comparez les deux empreintes :

```powershell
Get-FileHash .\mooringDesignSimulator-release.zip -Algorithm SHA256
Get-Content .\mooringDesignSimulator-release.zip.sha256
```

Elles doivent être identiques (sans tenir compte des majuscules/minuscules). Sur Linux, utilisez `sha256sum -c mooringDesignSimulator-release.zip.sha256` ; sur macOS, `shasum -a 256 -c mooringDesignSimulator-release.zip.sha256`.

Après extraction, vérifiez de la même manière `mooringDesignSimulator.exe` avec `mooringDesignSimulator.exe.sha256`. Le fichier `SHA256SUMS-<version>.txt`, fourni séparément avec la livraison, regroupe les empreintes de l’exécutable, du ZIP et du changelog.

Téléchargez les empreintes depuis la publication officielle. Une empreinte SHA-256 permet de vérifier l’intégrité du fichier par comparaison avec cette référence ; elle ne constitue pas une signature numérique de l’éditeur.
