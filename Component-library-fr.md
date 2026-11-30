# Guide du fichier Excel de librairie (`Library-v2.xlsx`)

## Ajouter un instrument et recharger la librairie

Dans la prochaine mise à jour, le titre du panneau **Show library** indique le chemin complet du fichier actif. Survoler **Open Excel library** pour voir le nom et le dossier du classeur qui sera ouvert. L’infobulle **Reload current library** indique le nom du classeur à recharger. Le dernier classeur chargé avec succès via **Load new library** devient le choix par défaut au démarrage. Les mouillages rouverts utilisent leur propre librairie.

1. Faire une copie de sauvegarde du classeur utilisé, puis l’ouvrir dans Excel ou LibreOffice. Dans **Instruments**, dupliquer une ligne comparable et donner au nouvel instrument un **Name** unique. Renseigner ses dimensions, sa masse immergée, ses coefficients de traînée et ses possibilités de clampage à partir de données vérifiées ; ne pas déduire une masse sèche d’un volume approximatif.
2. [Préparer son image](#préparer-les-images-des-composants), puis copier le PNG dans le sous-dossier approprié, par exemple `library/Pictures/Instruments/`. Dans **Image file**, saisir le chemin relatif à la librairie, par exemple `\Pictures\Instruments\SBE56.png`. Le nom et l’extension doivent correspondre au fichier ; conserver l’image avec le classeur lorsque la librairie est déplacée.
3. Enregistrer le classeur, y compris les résultats calculés des formules. Ne pas supprimer la feuille `_MooringMetadata` ni modifier ses identifiants de format.
4. Dans l’application, choisir **Library > Reload current library** pour recharger le classeur courant, ou **Library > Load new library** pour sélectionner un autre `.xls` ou `.xlsx`.
5. L’application valide les données et crée ou actualise son cache SQLite dans les données locales de l’application, hors du dossier des classeurs. Ces fichiers sont générés pour l’application ; modifier le classeur source, jamais le cache. Les deux formats ont des caches distincts.
6. Vérifier le nouvel instrument dans la palette ou **Library > Show library**, puis son image et ses propriétés. Le rechargement resynchronise aussi les composants des mouillages ouverts : vérifier leur géométrie et recalculer les simulations concernées.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png" alt="Consultation de la librairie rechargée" width="900"></a>
</p>
<p align="center"><em>Consultation de la librairie rechargée</em></p>

[Utilisation](UseApplication-fr) · [Historique](Whats-new-fr#historique)


Ouvrir au choix un fichier **.xls** ou **.xlsx** avec **Library > Load new library**. Les deux utilisent les mêmes métadonnées V2, règles de composants et normalisations des valeurs physiques. Le fichier choisi n’est jamais réécrit. Chaque chemin source et chaque format disposent d’un cache local distinct : les classeurs de même nom restent indépendants. Partager le classeur et son dossier d’images ; le destinataire reconstruit son propre cache. Les bases déjà présentes à côté du classeur restent intactes. Les résultats des formules doivent être enregistrés par Excel ou LibreOffice ; les calculs non enregistrés et cellules en erreur sont refusés. Le fichier fourni `Library-v2.xlsx` sert au premier démarrage. La conversion explicite d’une ancienne librairie produit une copie V2 distincte en `.xls`.

Ce document décrit comment remplir correctement les colonnes du classeur Excel
`library/Library-v2.xlsx`, feuille par feuille. Ces valeurs alimentent le cache
SQLite, les infobulles, la simulation statique et les rapports PDF.

Pour le flux de travail (charger, modifier, recharger) voir aussi
[INSTALLATION.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION-fr.md) et l'aide intégrée de l'application.

## Identification du format

Conserver la feuille `_MooringMetadata` avec `format_id = mooring-component-library`
et `format_version = 2`. Elle est exclue des familles de composants. Cette version
est indépendante de la version de l’application. Les caches SQLite portent aussi
ces champs et `library_schema_version = 2` ; la date du fichier source ne suffit
pas à établir la compatibilité.

Utiliser la proposition de conversion de l’application pour un ancien fichier
reconnu. La conversion exige une nouvelle destination et ne remplace jamais
l’original. La conversion Excel exporte les valeurs (y compris les résultats de
formules), sans conserver les formules ni la mise en forme ; vérifier la copie
avant utilisation. Les identifiants inconnus et versions incompatibles sont
refusés. Conserver la librairie V1 originale pour V1.
Les valeurs de masse et de flottabilité deviennent des magnitudes positives dans
la copie Excel ; l’original V1 conserve ses valeurs. Les références aux images
existantes sont adaptées si la copie est enregistrée dans un autre dossier.


## 1. Principes généraux

### 1.1 Structure du classeur

- Chaque **onglet** correspond à une famille de composants : `Terminals`, `Floats`,
  `Ropes`, `Instruments`, `Releases`, `Anchors`.
- Chaque **ligne** (à partir de la ligne 2) est un composant de la librairie.
- Le **nom** (`Name`) doit être unique et stable : l'import des projets V1 originaux résout les
  composants par nom, pas par numéro de ligne.
- Après modification : enregistrer le fichier Excel, puis **Reload current library**
  dans l'application. Les segments déjà présents dans le projet ouvert sont alors
  resynchronisés depuis la librairie (sauf préférences projet comme le retournement
  visuel).

### 1.2 En-têtes reconnus

L'importeur `excel2json.py` normalise les en-têtes.
Exemples :

| En-tête Excel (exemples) | Clé interne |
|---|---|
| `Category`, **`Laboratory`** | `category` |
| `Name` | `name` |
| `Mass (kg, Wet)`, `Buoyancy (kg)`, `Mass (Wet, kg per meter)`, `Mass (kg, dry)` | `mass` |
| `Density (kg/m³)` | `density` |
| `Projected area (m²)` | `projected_area` |
| `Normal drag coeff` | `nl_drag_cf` |
| `Tangential drag coeff` | `tl_drag_cf` |
| `Polynomial coeff for stretch` (×3) | `poly_1`, `poly_2`, `poly_3` |

La colonne **`Laboratory`** remplace **`Category`** sans changer le sens : laboratoire
ou service fournisseur (LPO, LOPS, IRD, …).

### 1.3 Constantes physiques de référence

| Grandeur | Symbole | Valeur dans l'application |
|---|---|---|
| Densité eau de mer | $`\rho_e`$ | 1025 kg/m³ |
| Gravité | $`g`$ | 9,81 m/s² |
| Acier | $`\rho_a`$ | 7850 kg/m³ |
| Béton | $`\rho_b`$ | 2400 kg/m³ |

Définies dans `physical_constants.py`.

### 1.4 Convention de signe sur la masse (`mass`)

**Depuis la librairie v2**, toutes les masses dans Excel sont saisies en **valeurs
positives**. Le libellé de colonne indique la nature physique :

| Feuille | Colonne | Interprétation |
|---|---|---|
| `Floats` | `Buoyancy (kg)` | flottabilité nette (**valeur positive**) |
| `Ropes`, `Terminals`, `Instruments`, `Releases` | `Mass (kg, Wet)` / `Mass (Wet, kg per meter)` | masse immergée (**valeur positive**) |
| `Anchors` | `Mass (kg, dry)` | masse mesurée dans l'air ; **vide** si le lest est calculé par la simulation |

L'import vers le cache SQLite local calcule alors les champs internes `mass_solver_kg`
(signe solveur), `mass_submerged_kg` et, pour les lests, `mass_dry_kg`. L'utilisateur
ne manipule pas ces conventions internes.

Convention **solveur** (invisible dans Excel) :

- **valeur négative** : effort net vers le haut (flottabilité) ;
- **valeur positive** : effort net vers le bas (masse immergée).

Les projets importés depuis la V1 conservent un chemin d'inversion des signes à la
simulation. Voir [Modélisation](Modelisation-fr).

### 1.5 Aire projetée (`Projected area`) — point important

Dans ce simulateur, **`Projected area (m²)` n'est pas toujours la surface « de
profil » vue par un courant horizontal**. La convention historique du fichier Excel
est la suivante :

| Géométrie | Formule recommandée | Exemple Ø 1 m × L 1 m |
|---|---|---|
| **Cylindre vertical** (lests, flotteurs compacts, instruments cylindriques) | Section circulaire $`A = \dfrac{\pi D^2}{4}`$ | **0,785 m²** (≈ $`\pi/4`$) |
| **Câble cylindrique** (par mètre linéaire) | $`A \approx D \times 1\,\text{m}`$ (aire latérale par mètre) | Ø 8,5 mm → **0,0085 m²** |
| **Corps compact** (instrument boîtier, terminal) | Surface frontale réelle ou section équivalente | mesure ou estimation |

**Ne pas confondre** avec l'aire latérale $`D \times L`$ d'un cylindre vertical
soumis à un courant horizontal (ex. 1,0 m² pour Ø 1 m × L 1 m). Utiliser 1,0 m²
à la place de 0,785 m² **fausserait le volume déduit** pour les lests, car
l'application calcule :

```math
V = L \times A_{\text{proj}}
```

(voir `mass_conversion.py`).

### 1.6 Traînée hydrodynamique

Le repère utilise un axe horizontal $`x`$ et un axe $`y`$ positif vers le bas. L’angle $`\alpha`$ est mesuré depuis la verticale descendante ; la tangente est $`(\sin\alpha,\cos\alpha)`$ et la normale $`(\cos\alpha,-\sin\alpha)`$. Les composantes de traînée sont des forces en N ; $`A`$ est la surface projetée du tronçon et $`\rho`$ la masse volumique de l’eau.

```math
\begin{aligned}
u_n &= u\cos\alpha, & u_t &= u\sin\alpha, \\
D_n &= \frac{1}{2}\rho C_n A\,u_n\lvert u_n\rvert, &
D_t &= \frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
\end{aligned}
```

Les coefficients $`C_n`$ et $`C_t`$ sont ceux de la librairie. Le courant $`u`$ est signé, en m/s, et $`\alpha`$ est l’inclinaison depuis la verticale descendante. Le facteur vitesse × valeur absolue conserve le sens de chaque projection. Voir le repère et les récurrences dans [Évolutions V1→V2](Evolutions-fr#équilibre-statique-sous-courant).

### 1.7 Colonnes d'interface

| Colonne | Valeurs | Rôle |
|---|---|---|
| `Is clampable` | 0 / 1 | le composant peut être clampé sur un support |
| `Supports clamp` | 0 / 1 | le segment peut recevoir un instrument clampé |
| `Flip vertical` | 0 / 1 | retournement vertical par défaut du sprite |
| `Visual scale` | nombre ou vide | facteur d'échelle du pictogramme |
| `Image file` | `\Pictures\…` | chemin relatif sous `library/` |
| `Serial number labels` | noms séparés par `\|` | étiquettes des cases S/N A3 ; vide : aucune case |

---

## 2. Feuille `Terminals`

Eléments de liaison entre les câbles, cordages, élingues, instruments (manilles, anneaux).

| Colonne | Unité | Comment la renseigner |
|---|---|---|
| `Laboratory` / `Category` | — | fournisseur ou service |
| `Name` | — | libellé unique |
| `Mass (kg, Wet)` | kg | masse immergée (**valeur positive**, mesurée au bassin ou au peson) |
| `Length (m)` | m | longueur du composant le long de la ligne |
| `Projected area (m²)` | m² | section frontale ou aire équivalente pour la traînée |
| `Normal drag coeff` | — | $`C_n`$ (typ. 1,0–1,3) |
| `Tangential drag coeff` | — | $`C_t`$ (typ. 0,1–1,0) |
| `Breaking strength (kg)` | kg | résistance mécanique si pertinente |

---

## 3. Feuille `Floats`

Flotteurs et éléments à flottabilité positive.

| Colonne | Unité | Comment la renseigner |
|---|---|---|
| `Buoyancy (kg)` | kg | flottabilité nette (**valeur positive**) |
| `Length (m)` | m | dimension axiale |
| `Projected area (m²)` | m² | section $`\pi D^2/4`$ si cylindrique, sinon mesure |
| `Diameter (m)` | m | diamètre externe (utilisé à l'affichage et comme secours géométrique) |
| Coefficients de traînée | — | idem §1.6 |

---

## 4. Feuille `Ropes`

Cordages, câbles, chaînes, élingues modélisées comme segments extensibles.

| Colonne | Unité | Comment la renseigner |
|---|---|---|
| `Mass (Wet, kg per meter)` | kg/m | masse immergée **par mètre linéaire** (**valeur positive**, mesure ou fiche fournisseur) |
| `Diameter (m)` | m | diamètre nominal |
| `Projected area (m²)` | m² | **par mètre** : $`A \approx D \times 1\,\text{m}`$ pour une ame cylindrique |
| `Normal drag coeff` | — | $`C_n`$ |
| `Tangential drag coeff` | — | $`C_t`$ |
| `Polynomial coeff for stretch` (3 colonnes) | — | coefficients du polynôme d'allongement (voir §4.1) |
| `Breaking strength (kg)` | kg | charge de rupture pour le calcul d'allongement |

### 4.1 Allongement des cordages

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

---

## 5. Feuille `Instruments`

Instruments de mesure (capteurs) sur la ligne principale ou clampés sur un cordage (câble, chaîne).

| Colonne | Unité | Comment la renseigner |
|---|---|---|
| `Mass (Wet, kg)` | kg | masse immergée du boîtier (**valeur positive**, mesurée en plongeant le composant dans l'eau de mer) |
| `Length (m)` | m | longueur axiale |
| `Projected area (m²)` | m² | aire frontale pour la traînée |
| Coefficients de traînée | — | idem §1.6 |
| `Is clampable` | 0 / 1 | **1** par défaut pour les instruments clampables |

Les instruments clampés transfèrent leur masse et leur aire projetée au segment
support dans le solveur.

Pour `Terminals`, `Instruments` et `Releases`, renseigner directement la **masse
immergée mesurée** (`Mass (kg, Wet)` / `Mass (Wet, kg)`). La géométrie de ces
éléments est souvent trop complexe pour déduire une masse immergée fiable à partir
des seules dimensions ; la mesure en atelier (avec un peson après immersion en eau de mer par exemple) est
la référence de la librairie. L'import applique ensuite le signe solveur (valeur négative
pour la flottabilité, valeur positive pour la masse immergée) sans modifier la
valeur positive saisie dans Excel.

---

## 6. Feuille `Releases`

Mécanismes de largage (largueurs simple ou double en tandem).

Même structure que `Instruments` : masse immergée **mesurée** (**valeur positive**),
longueur, aire projetée, coefficients de traînée.

---

## 7. Feuille `Anchors`

Lests, roues de train, acier moulé, chaînes, béton.

| Colonne | Unité | Comment la renseigner |
|---|---|---|
| `Laboratory` / `Category` | — | laboratoire / service |
| `Name` | — | libellé unique |
| `Mass (kg, dry)` | kg | masse **mesurée dans l'air** ; **laisser vide** si le lest doit être calculé par la simulation (le solveur propose alors une masse à sec recommandée) |
| `Density (kg/m³)` | kg/m³ | densité du matériau pour la conversion immergée (7850 acier, 2400 béton) |
| `Length (m)` | m | hauteur / longueur axiale du lest |
| `Diameter (m)` | m | diamètre externe |
| `Projected area (m²)` | m² | **section circulaire** $`A = \pi D^2 / 4`$ (pas $`D \times L`$) |
| Coefficients de traînée | — | idem §1.6 |

### 7.1 Conversion masse sèche → masse immergée

**Avec volume explicite ou déduit** ($`V = L \times A_{\text{proj}}`$ ou
$`V = \pi D^2 L / 4`$) :

```math
W_{\text{apparent}} = m_{\text{sec}} - \rho_e \, V
```

**Avec densité matériau** $`\rho_m`$ (si le volume n'est pas fiable) :

```math
W_{\text{apparent}} = m_{\text{sec}} \left(1 - \frac{\rho_e}{\rho_m}\right)
```

### 7.2 Exemple : cylindre béton Ø 1 m × 1 m

| Grandeur | Calcul | Valeur |
|---|---|---|
| Volume | $`V = \pi D^2 L / 4`$ | 0,785 m³ |
| Masse sèche | $`m = \rho_b \times V`$ | **1885 kg** |
| Masse immergée | $`1885 \times (1 - 1025/2400)`$ | **≈ 1080 kg** |
| Projected area | $`\pi D^2 / 4`$ | **0,785 m²** (0,786 acceptable) |

### 7.3 Exemple : roues de train en acier (Rain train)

- `Mass (kg, dry)` : **vide** — la masse à sec est calculée par la simulation (puis recopiée dans le projet si le champ était vide)
- `Density (kg/m³)` : **7850**
- `Length`, `Diameter`, `Projected area` : géométrie réelle du lest

---

## Préparer les images des composants

### Format et transparence : 24, 32 ou 64 bits ?

L'image sert à représenter le composant dans la librairie, le plan et les rapports.
Elle ne définit ni sa longueur réelle, ni sa masse, ni sa traînée : ces valeurs
restent dans les colonnes physiques du composant. **Pictures** désigne le dossier
des fichiers ; **Image file** est le champ qui relie le composant à son image.

Pour une nouvelle image, choisir de préférence un **PNG RVBA/RGBA, 8 bits par
canal, soit 32 bits par pixel, avec fond transparent**. Voici les différences :

| Réglage de l'image | Signification | Usage dans MDS |
| --- | --- | --- |
| RGB/RVB 24 bits | 8 bits de rouge, vert et bleu, sans canal alpha explicite | Utilisable, notamment sur fond blanc, mais sans transparence progressive portée par un canal alpha |
| RGBA/RVBA 32 bits | RGB 24 bits + 8 bits alpha pour la transparence | Choix conseillé pour de nouvelles images PNG |
| RGBA/RVBA 64 bits | 16 bits pour chacun des quatre canaux | Inutile pour ces pictogrammes ; exporter en 8 bits par canal |

La profondeur de l'image n'a aucun rapport avec un Windows ou un exécutable
64 bits. Les anciens BMP restent utilisables ; il n'est pas nécessaire de
convertir une image qui s'affiche correctement. Éviter JPEG pour les nouvelles
silhouettes : il ne conserve pas de canal alpha et sa compression peut laisser
un halo. Le [format PNG](https://www.w3.org/TR/png/) permet de conserver les
contours et la transparence sans perte.

### Préparer la silhouette et son axe

1. Partir d'un dessin ou d'une photo de profil que vous avez le droit de partager.
   Garder uniquement le composant, sans légende, règle graduée, ombre portée ni
   câble ajouté pour montrer le mouillage. Une vue de profil sans perspective
   prononcée facilite les raccordements.
2. Orienter l'élément tel qu'il doit apparaître dans le plan. Pour un composant
   traversé par la ligne principale, placer l'attache supérieure en haut et
   l'attache inférieure en bas, sur une même verticale.
3. Dans l'éditeur d'images, afficher la grille ou poser un repère vertical au
   **milieu de la largeur de l'image**. Déplacer la silhouette pour que ses points
   d'attache soient sur ce repère. C'est l'axe de raccordement qui compte, pas le
   centre de la masse visible. Ne pas étirer la photo pour la recentrer : déplacer
   le contenu ou ajuster le canevas, en gardant les proportions.
4. Détourer le composant et garder un fond transparent propre. Retirer les pixels
   isolés et les grandes marges inutiles ; ne pas couper les œillets ni les
   extrémités. Supprimer le repère avant l'export : MDS dessine lui-même la ligne.
5. Comparer la taille en pixels à celle d'une image fournie pour la même famille.
   Il n'existe pas de taille unique imposée. La résolution d'impression en DPI
   ne définit pas l'échelle du composant dans MDS. Ajuster **Visual scale** après
   contrôle, sans modifier les dimensions physiques pour corriger l'affichage.

MDS centre l'image sur l'axe et retire les pixels blancs ou presque blancs.
Des détails utiles très clairs peuvent donc disparaître : vérifier les contours
et conserver un contraste suffisant. Selon le type de composant, les bords
transparents peuvent aussi être recadrés, notamment pour les câbles et les
instruments clampés. Les grandes marges ne sont donc pas une méthode fiable
pour déplacer ces éléments. Les terminaux conservent leur largeur de canevas,
mais leurs marges verticales sont retirées pour permettre les raccordements.

Pour un instrument clampé, préparer l'image de l'instrument seul. L'application
le place à côté du câble support et trace sa liaison ; ne pas dessiner une portion
du câble dans chaque image pour essayer d'imposer cette position.

### Avec Paint ou un autre éditeur

Dans **Paint**, ouvrir une copie de l'image, redresser et recadrer le composant,
puis le positionner sur l'axe. Si votre version propose les calques et la
transparence, masquer ou retirer le fond et exporter en PNG. Le damier de
l'éditeur indique les zones transparentes : il ne doit pas être dessiné dans
l'image. Rouvrir le PNG exporté pour vérifier que le fond est bien transparent.
Si Paint ne permet pas de conserver ce fond, utiliser un éditeur avec canal
alpha, comme **GIMP**. Un fond blanc uniforme reste possible pour un ancien
flux BMP, mais il faut contrôler le résultat après suppression du blanc par MDS.

Dans **GIMP**, travailler en mode RVB, ajouter un canal alpha au calque si
nécessaire, retirer le fond, utiliser un guide vertical central pour l'alignement,
puis exporter en PNG avec 8 bits par canal et alpha. Garder le fichier de travail
avec ses calques séparément du PNG à diffuser. Voir les explications sur
[l'export PNG](https://docs.gimp.org/en_GB/gimp-images-out.html) et
[les calques et la transparence de Paint](https://blogs.windows.com/windows-insider/2023/09/18/paint-app-update-adding-support-for-layers-and-transparency-begins-rolling-out-to-windows-insiders/).

### Relier l'image à la librairie et vérifier le résultat

Copier par exemple `MonCapteur.png` dans `Pictures/Instruments/`, à côté du
classeur, puis renseigner **Image file** avec
`Pictures/Instruments/MonCapteur.png` (la notation historique
`\Pictures\Instruments\MonCapteur.png` est aussi reconnue). Respecter exactement
le nom, l'extension et les majuscules, en particulier pour une utilisation Linux.
Ne pas incorporer l'image dans une cellule Excel : MDS lit le fichier indiqué.
Partager le classeur et son dossier Pictures ensemble.

Si le mainteneur vous a fourni **mooringLibraryViewer.exe**, l'ouvrir puis choisir
le classeur avec **Open** ou **Browse**. **Cards** permet d'inspecter l'image et
ses propriétés ; **Mooring line** montre l'alignement sur un axe et les jonctions
des terminaux ; **Clamp demo** illustre le placement latéral des instruments.
Utiliser **Filter** pour retrouver le composant et **Zoom** pour contrôler
contours, fond, raccords et proportions. Si une image remplacée reste affichée,
fermer et rouvrir le visualiseur avant de recharger le classeur.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-image-axis-viewer.png" alt="Visualiseur de librairie, vue Mooring line avec les images réelles des terminaux." width="1040"></p>
<p align="center"><em>La vue Mooring line du visualiseur affiche les images des terminaux sur un axe commun, avec leur facteur visual_scale.</em></p>

Enfin, utiliser **Library > Reload current library** dans MDS et vérifier le
composant dans un mouillage d'essai ainsi que dans le rapport ou la fiche de
déploiement si l'image y est utilisée. Le visualiseur ne valide pas les
propriétés physiques ni la simulation.

## 8. Vérifications avant publication

1. **Nom unique** par feuille, cohérent avec les projets existants.
2. **Projected area** : vérifier la convention (§1.5) — ne pas mélanger section
   circulaire et aire latérale.
3. **Ancres** : contrôler $`m_{\text{sec}}`$, $`\rho_m`$ et $`A_{\text{proj}}`$ avec
   la formule de masse immergée.
4. **Câbles** : $`A \approx D`$ par mètre ; masse linéaire cohérente avec le
   diamètre et le matériau.
5. **Images** : fichier PNG ou BMP présent, chemin exact, transparence et axe vérifiés ; voir [Préparer les images des composants](#préparer-les-images-des-composants).
6. **Rechargement** : `Reload current library`, puis contrôler infobulles et une
   simulation de référence.

---

[English version](Component-library).

<!-- wiki-navigation -->

---

[← Précédent : Comparaison V1/V2](Evolutions-fr) · [Sommaire](Home-fr#choisir-un-guide) · [Suivant : Problèmes connus →](Issues-fr)
