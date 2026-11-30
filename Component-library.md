# Component library Excel guide (`Library-v2.xlsx`)

## Add an instrument and reload the library

In the next update, the **Show library** panel title shows the full path to the active file. Hover over **Open Excel library** to see which workbook and folder it will open. The **Reload current library** tooltip names the workbook it reloads. The last workbook successfully selected with **Load new library** becomes the startup default. Reopened moorings use their own library.

1. Back up the workbook you use, then open it in Excel or LibreOffice. In **Instruments**, duplicate a comparable row and assign a unique **Name**. Enter dimensions, submerged mass, drag coefficients and clamp capabilities from verified data; do not infer dry mass from an approximate volume.
2. [Prepare the image](#preparing-component-images), then copy the PNG into the appropriate subdirectory, for example `library/Pictures/Instruments/`. Set **Image file** to a library-relative path such as `\Pictures\Instruments\SBE56.png`. Match the filename and extension exactly; retain the images beside the workbook when moving the library.
3. Save the workbook, including evaluated formula results. Preserve `_MooringMetadata` and its format identifiers.
4. In the application, choose **Library > Reload current library** for the current workbook, or **Library > Load new library** to select another `.xls` or `.xlsx`.
5. The application validates the data and creates or updates its SQLite cache in local application storage, outside the workbook folder. These are generated application files; edit the source workbook, never the cache. XLS and XLSX have separate caches.
6. Check the new instrument in the palette or **Library > Show library**, including its picture and properties. Reload also resynchronizes components in open moorings: review their geometry and rerun affected simulations.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png" alt="Browsing the reloaded component library" width="900"></a>
</p>
<p align="center"><em>Browsing the reloaded component library</em></p>

[Use the Application](UseApplication) · [History](Whats-new#history)


Open either **.xls** or **.xlsx** with **Library > Load new library**. Both use the same V2 metadata, component rules and physical-value normalization. The chosen source is never rewritten. Each source path and format has a separate local cache, so same-name workbooks remain independent. Share the workbook and its image folder; the recipient rebuilds their own cache. Existing databases beside the workbook are left untouched. Formula results must already be saved by Excel or LibreOffice; unresolved calculations and Excel error cells are rejected. The bundled `Library-v2.xlsx` provides the initial library. Explicit conversion of an older library creates a separate `.xls` V2 copy.

This document explains how to fill the columns in `library/Library-v2.xlsx`, worksheet
by worksheet. These values feed the SQLite cache, tooltips, the static simulation,
and PDF reports.

For load / edit / reload workflows, see [INSTALLATION.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION.md) and
the in-app help.

## Format identity

Keep the `_MooringMetadata` sheet with `format_id = mooring-component-library`
and `format_version = 2`. It is excluded from component categories. This format
version is independent of the application release number. SQLite caches also
carry these fields and `library_schema_version = 2`; source timestamps alone do
not establish compatibility.

Use the application's conversion prompt for a recognized legacy file. Conversion
requires a new destination and never overwrites the original. Excel conversion
exports cell values (including evaluated formulas), without retaining formulas
or formatting; review the copy before use. Unknown identities and unsupported
versions are rejected. Keep the original V1 library for V1.
Legacy mass and buoyancy magnitudes become positive in the converted Excel file;
the original values remain in the V1 source. Existing image references are
relocated when the destination folder changes.


## 1. General principles

### 1.1 Workbook structure

- Each **worksheet** is a component family: `Terminals`, `Floats`, `Ropes`,
  `Instruments`, `Releases`, `Anchors`.
- Each **row** (from row 2 onward) is one library entry.
- The **name** (`Name`) must stay unique and stable: legacy V1 import resolves
  components by name, not by row number.
- After editing: save the Excel file, then use **Reload current library**. Open
  project segments are resynchronised from the library (project-only preferences
  such as vertical flip are preserved).

### 1.2 Recognised headers

The importer `excel2json.py` normalises headers.
Examples:

| Excel header (examples) | Internal key |
|---|---|
| `Category`, **`Laboratory`** | `category` |
| `Name` | `name` |
| `Mass (kg, Wet)`, `Buoyancy (kg)`, `Mass (Wet, kg per meter)`, `Mass (kg, dry)` | `mass` |
| `Density (kg/m³)` | `density` |
| `Projected area (m²)` | `projected_area` |
| `Normal drag coeff` | `nl_drag_cf` |
| `Tangential drag coeff` | `tl_drag_cf` |
| `Polynomial coeff for stretch` (×3) | `poly_1`, `poly_2`, `poly_3` |

The **`Laboratory`** column replaces **`Category`** without changing meaning.

### 1.3 Reference physical constants

| Quantity | Symbol | Application value |
|---|---|---|
| Seawater density | $`\rho_e`$ | 1025 kg/m³ |
| Gravity | $`g`$ | 9.81 m/s² |
| Steel (library) | $`\rho_a`$ | 7850 kg/m³ |
| Concrete (library) | $`\rho_b`$ | 2400 kg/m³ |

Defined in `physical_constants.py`.

### 1.4 Mass sign convention (`mass`)

**Library schema v2:** all numeric magnitudes in Excel are **positive**. Column headers
define the physical quantity. Import computes internal fields `mass_solver_kg`,
`mass_submerged_kg`, and `mass_dry_kg` (anchors). See
[Modelisation](Modelisation).

| Worksheet | Column | Meaning |
|---|---|---|
| `Floats` | `Buoyancy (kg)` | net buoyancy magnitude |
| `Ropes`, `Terminals`, `Instruments`, `Releases` | wet mass columns | submerged weight magnitude |
| `Anchors` | `Mass (kg, dry)` | dry mass in air (empty if ballast is calculated by simulation) |

Solver convention (internal): negative = buoyancy, positive = submerged mass.
Legacy V1 projects still use sign inversion at simulation time.

### 1.5 Projected area — important convention

In this simulator, **`Projected area (m²)` is not always the side-view area seen
by horizontal flow**. The historical Excel convention is:

| Geometry | Recommended formula | Example Ø 1 m × L 1 m |
|---|---|---|
| **Vertical cylinder** (anchors, compact floats) | Circular section $`A = \dfrac{\pi D^2}{4}`$ | **0.785 m²** (≈ $`\pi/4`$) |
| **Rope / cable** (per linear metre) | $`A \approx D \times 1\,\text{m}`$ | Ø 8.5 mm → **0.0085 m²** |
| **Compact body** (instrument, terminal) | Actual frontal area | measured or estimated |

Do **not** use the lateral area $`D \times L`$ (1.0 m² for Ø 1 m × L 1 m) for
vertical cylinders: the application derives volume as

```math
V = L \times A_{\text{proj}}
```

which would overestimate anchor volume and buoyancy
(`mass_conversion.py`).

### 1.6 Hydrodynamic drag

The frame uses horizontal $`x`$ and downward-positive $`y`$. Inclination $`\alpha`$ is measured from the downward vertical; the tangent is $`(\sin\alpha,\cos\alpha)`$ and the normal is $`(\cos\alpha,-\sin\alpha)`$. Drag components are forces in N; $`A`$ is the calculation piece’s projected area and $`\rho`$ is seawater density.

```math
\begin{aligned}
u_n &= u\cos\alpha, & u_t &= u\sin\alpha, \\
D_n &= \frac{1}{2}\rho C_n A\,u_n\lvert u_n\rvert, &
D_t &= \frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
\end{aligned}
```

Coefficients $`C_n`$ and $`C_t`$ come from the library. Current $`u`$ is signed, in m/s, and $`\alpha`$ is inclination from the downward vertical. Velocity times its absolute value retains the direction of each projection. See the frame and force recurrence in [V1 to V2 evolution](Evolutions#static-equilibrium-under-current).

### 1.7 UI columns

| Column | Values | Role |
|---|---|---|
| `Is clampable` | 0 / 1 | may be clamped on a support |
| `Supports clamp` | 0 / 1 | support may receive clamped instruments |
| `Flip vertical` | 0 / 1 | default vertical sprite flip |
| `Visual scale` | number or empty | pictogram scale factor |
| `Image file` | `\Pictures\…` | path relative to `library/` |
| `Serial number labels` | names separated by `\|` | A3 S/N field labels; empty: no field |

---

## 2. Worksheet `Terminals`

| Column | Unit | How to fill |
|---|---|---|
| `Mass (kg, Wet)` | kg | submerged weight (**positive magnitude**, measured in water) |
| `Length (m)` | m | axial length |
| `Projected area (m²)` | m² | frontal / equivalent drag area |
| Drag coefficients | — | see §1.6 |
| `Breaking strength (kg)` | kg | mechanical strength when relevant |

---

## 3. Worksheet `Floats`

| Column | Unit | How to fill |
|---|---|---|
| `Buoyancy (kg)` | kg | net buoyancy (**positive**) |
| `Length (m)`, `Diameter (m)` | m | geometry |
| `Projected area (m²)` | m² | $`\pi D^2/4`$ if cylindrical |

---

## 4. Worksheet `Ropes`

| Column | Unit | How to fill |
|---|---|---|
| `Mass (Wet, kg per meter)` | kg/m | submerged linear mass (**positive magnitude**) |
| `Diameter (m)` | m | nominal diameter |
| `Projected area (m²)` | m² | **per metre**: $`A \approx D \times 1\,\text{m}`$ |
| Stretch polynomial (3 columns) | — | see §4.1 |
| `Breaking strength (kg)` | kg | breaking load for stretch model |

### 4.1 Rope stretch

```math
\begin{aligned}
r &= \frac{100\,T}{g\,F_r}, \\
\varepsilon &= \frac{a_1r^2+a_2r+a_3}{100}, \\
\varepsilon_{\%} &= 100\,\varepsilon, \\
L_{\mathrm{s}} &= L\,(1+\varepsilon)
               = L\left(1+\frac{\varepsilon_{\%}}{100}\right).
\end{aligned}
```

Here $`T`$ is tension in N, $`F_r`$ is the library **Breaking strength (kg)** value and $`g=9.81\,\mathrm{m\,s^{-2}}`$. The product $`gF_r`$ converts that breaking load to N; $`r`$ is the percentage of breaking load. Coefficients $`a_1`$, $`a_2`$, $`a_3`$ are `poly_1`, `poly_2`, `poly_3`. $`\varepsilon`$ is fractional elongation, $`\varepsilon_{\%}`$ its percentage value and $`L_{\mathrm{s}}`$ the stretched length in m.

---

## 5. Worksheets `Instruments` and `Releases`

Wet submerged mass (**positive magnitude**, measured by weighing the component under
seawater), length, projected area, drag coefficients. Geometry-based wet-mass
estimates are avoided for these parts because complex housings make volume models
unreliable. Instruments usually have `Is clampable = 1`.

---

## 6. Worksheet `Anchors`

| Column | Unit | How to fill |
|---|---|---|
| `Mass (kg, dry)` | kg | mass **measured in air**; leave **empty** if ballast should be calculated by simulation (the solver then recommends dry mass) |
| `Density (kg/m³)` | kg/m³ | material density (7850 steel, 2400 concrete) |
| `Length (m)`, `Diameter (m)` | m | geometry |
| `Projected area (m²)` | m² | **circular section** $`A = \pi D^2 / 4`$ |

### 6.1 Dry → apparent mass

```math
W_{\text{apparent}} = m_{\text{dry}} - \rho_e V
\quad\text{or}\quad
W_{\text{apparent}} = m_{\text{dry}} \left(1 - \frac{\rho_e}{\rho_m}\right)
```

### 6.2 Example: concrete cylinder Ø 1 m × 1 m

| Quantity | Value |
|---|---|
| Dry mass | 1885 kg |
| Apparent mass | ≈ 1078 kg |
| Projected area | 0.785 m² (0.786 acceptable) |

### 6.3 Example: steel lead train (Rain train)

- `Mass (kg, dry)`: **empty** — dry mass is calculated by simulation (then copied into the project if the field was still empty)
- `Density (kg/m³)`: **7850**
- `Length`, `Diameter`, `Projected area`: actual ballast geometry

---

## Preparing component images

### Format and transparency: 24, 32 or 64 bits?

The image represents a component in the library, diagram and reports. It does
not define its actual length, mass or drag: those values belong in the
component's physical columns. **Pictures** is the image directory;
**Image file** is the field linking a component to its image file.

For a new image, prefer **PNG RGBA, 8 bits per channel, or 32 bits per pixel,
with a transparent background**. The differences are:

| Image setting | Meaning | Use in MDS |
| --- | --- | --- |
| 24-bit RGB | 8 bits each for red, green and blue, without an explicit alpha channel | Usable, especially on white, but without an alpha channel carrying gradual transparency |
| 32-bit RGBA | 24-bit RGB plus 8-bit alpha for transparency | Recommended for new PNG images |
| 64-bit RGBA | 16 bits for each of the four channels | Unnecessary for these symbols; export at 8 bits per channel |

Image colour depth is unrelated to a 64-bit Windows installation or executable.
Existing BMP files remain usable; there is no need to convert an image that
already displays correctly. Avoid JPEG for new silhouettes: it has no alpha
channel and its compression can leave halos. The
[PNG format](https://www.w3.org/TR/png/) preserves edges and transparency losslessly.

### Prepare the silhouette and its axis

1. Start from a side drawing or photograph you are allowed to share. Retain only
   the component, without captions, rulers, drop shadows or an added mooring
   cable. A side view with little perspective makes connections easier to align.
2. Orient the item as it should appear in the diagram. For a main-line component,
   place the upper attachment at the top and the lower attachment at the bottom,
   on the same vertical line.
3. In the image editor, display the grid or place a vertical guide at the
   **horizontal centre of the image**. Move the silhouette so its attachment
   points lie on that guide. The connection axis matters, rather than the centre
   of the visible mass. Do not stretch the photograph to centre it: move its
   contents or adjust the canvas while preserving proportions.
4. Remove the background and retain clean transparency. Remove stray pixels and
   excessive margins without cutting eyelets or ends. Delete the guide before
   exporting: MDS draws the line itself.
5. Compare pixel dimensions with a supplied image from the same family. There is
   no single mandatory size. Print resolution in DPI does not set the component's
   display scale in MDS. Adjust **Visual scale** after checking the result;
   do not alter physical dimensions to correct the picture.

MDS centres the image on the axis and removes white or near-white pixels. Useful
pale details can disappear too: check edges and retain adequate contrast.
Transparent borders may also be cropped depending on the component, especially
for cables and clamped instruments. Large margins are therefore not a reliable
way to shift those elements. Terminals retain their canvas width, but vertical
margins are trimmed to allow consecutive connections.

For a clamped instrument, prepare the instrument alone. The application places
it beside its supporting cable and draws the connecting arm; do not include a
piece of cable in every instrument image to force its position.

### Using Paint or another editor

In **Paint**, open a copy, straighten and crop the component, then position it
on the axis. If your version provides layers and transparency, hide or remove
the background and export as PNG. The editor's checkerboard represents
transparent areas: do not draw that pattern into the image. Reopen the exported
PNG to check that transparency is preserved. If Paint cannot retain it, use an
editor with an alpha channel, such as **GIMP**. A uniform white background is
still possible for an older BMP workflow, but check the result after MDS removes
white pixels.

In **GIMP**, use RGB mode, add an alpha channel to the layer if necessary,
remove the background, use a central vertical guide for alignment, then export
as PNG with 8 bits per channel and alpha. Keep the layered working document
separate from the PNG you distribute. See
[PNG export](https://docs.gimp.org/en_GB/gimp-images-out.html) and
[Paint layers and transparency](https://blogs.windows.com/windows-insider/2023/09/18/paint-app-update-adding-support-for-layers-and-transparency-begins-rolling-out-to-windows-insiders/).

### Link the image to the library and check the result

For example, copy `MySensor.png` into `Pictures/Instruments/` beside the workbook,
then set **Image file** to `Pictures/Instruments/MySensor.png` (the historical
`\Pictures\Instruments\MySensor.png` notation is also recognized). Match the name,
extension and letter case exactly, particularly for Linux. Do not embed the
image in an Excel cell: MDS reads the referenced file. Share the workbook and
its Pictures directory together.

If the maintainer supplied **mooringLibraryViewer.exe**, open it and select the
workbook with **Open** or **Browse**. **Cards** shows images and properties;
**Mooring line** shows alignment on an axis and terminal connections;
**Clamp demo** illustrates instruments beside a supporting cable. Use **Filter**
to locate the component and **Zoom** to check edges, background, connections and
proportions. If a replaced image is still displayed, close and reopen the viewer
before loading the workbook again.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-image-axis-viewer.png" alt="Library viewer, Mooring line view showing real terminal images." width="1040"></p>
<p align="center"><em>The viewer's Mooring line view displays terminal images on a shared axis with their visual_scale factor.</em></p>

Finally, use **Library > Reload current library** in MDS and inspect the
component in a test mooring and in the report or deployment sheet if its image
is used there. The viewer does not validate physical properties or simulations.

## 7. Pre-publication checks

1. Unique names per worksheet.
2. Projected area convention (§1.5).
3. Anchor dry mass, density, and volume consistency.
4. Rope linear mass and $`A \approx D`$ per metre.
5. Image file present, exact path, transparency and axis checked; see [Preparing component images](#preparing-component-images).
6. Reload library and run a reference simulation.

---

[Version française](Component-library-fr).

<!-- wiki-navigation -->

---

[← Previous : V1/V2 comparison](Evolutions) · [Contents](Home#choose-a-guide) · [Next : Known issues →](Issues)
