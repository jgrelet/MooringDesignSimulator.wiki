# Component library Excel guide (`Library-v2.xls`)

> **Upcoming after RC12:** Open either **.xls** or **.xlsx** with **Library > Load new library**. Both use the same V2 metadata, component rules and physical-value normalization. The chosen source is never rewritten. Same-stem workbooks have separate `.xls.sqlite3` and `.xlsx.sqlite3` caches. Formula results must already be saved by Excel or LibreOffice; unresolved calculations and Excel error cells are rejected. The default stays `Library-v2.xls`. Explicit conversion of an older library creates a separate `.xls` V2 copy. Maintainer scripts that rewrite XLS sources are not XLSX editors.

This document explains how to fill the columns in `library/Library-v2.xls`, worksheet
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
| Seawater density | $\rho_e$ | 1025 kg/m³ |
| Gravity | $g$ | 9.81 m/s² |
| Steel (library) | $\rho_a$ | 7850 kg/m³ |
| Concrete (library) | $\rho_b$ | 2400 kg/m³ |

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
| **Vertical cylinder** (anchors, compact floats) | Circular section $A = \dfrac{\pi D^2}{4}$ | **0.785 m²** (≈ $\pi/4$) |
| **Rope / cable** (per linear metre) | $A \approx D \times 1\,\text{m}$ | Ø 8.5 mm → **0.0085 m²** |
| **Compact body** (instrument, terminal) | Actual frontal area | measured or estimated |

Do **not** use the lateral area $D \times L$ (1.0 m² for Ø 1 m × L 1 m) for
vertical cylinders: the application derives volume as

$$
V = L \times A_{\text{proj}}
$$

which would overestimate anchor volume and buoyancy
(`mass_conversion.py`).

### 1.6 Hydrodynamic drag

Static solver (per segment):

$$
F_n = \tfrac{1}{2}\,\rho_e\,C_n\,A\,V^2\cos^2\alpha, \qquad
F_t = \tfrac{1}{2}\,\rho_e\,C_t\,A\,V^2\sin^2\alpha
$$

### 1.7 UI columns

| Column | Values | Role |
|---|---|---|
| `Is clampable` | 0 / 1 | may be clamped on a support |
| `Supports clamp` | 0 / 1 | support may receive clamped instruments |
| `Flip vertical` | 0 / 1 | default vertical sprite flip |
| `Visual scale` | number or empty | pictogram scale factor |
| `Image file` | `\Pictures\…` | path relative to `library/` |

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
| `Projected area (m²)` | m² | $\pi D^2/4$ if cylindrical |

---

## 4. Worksheet `Ropes`

| Column | Unit | How to fill |
|---|---|---|
| `Mass (Wet, kg per meter)` | kg/m | submerged linear mass (**positive magnitude**) |
| `Diameter (m)` | m | nominal diameter |
| `Projected area (m²)` | m² | **per metre**: $A \approx D \times 1\,\text{m}$ |
| Stretch polynomial (3 columns) | — | see §4.1 |
| `Breaking strength (kg)` | kg | breaking load for stretch model |

### 4.1 Rope stretch

With tension $T$ and breaking strength $F_r$:

$$
\text{ratio} = \frac{T}{F_r}, \qquad
\varepsilon(\%) = \frac{\text{poly}_1 \cdot \text{ratio}^2 + \text{poly}_2 \cdot \text{ratio} + \text{poly}_3}{100}
$$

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
| `Projected area (m²)` | m² | **circular section** $A = \pi D^2 / 4$ |

### 6.1 Dry → apparent mass

$$
W_{\text{apparent}} = m_{\text{dry}} - \rho_e V
\quad\text{or}\quad
W_{\text{apparent}} = m_{\text{dry}} \left(1 - \frac{\rho_e}{\rho_m}\right)
$$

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

## 7. Pre-publication checks

1. Unique names per worksheet.
2. Projected area convention (§1.5).
3. Anchor dry mass, density, and volume consistency.
4. Rope linear mass and $A \approx D$ per metre.
5. BMP images under `library/Pictures/…`.
6. Reload library and run a reference simulation.

---

[Version française](Component-library-fr).
