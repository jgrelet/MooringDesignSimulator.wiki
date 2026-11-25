# How to use the application

[Français](UseApplication-fr) · [What’s new](Whats-new) · [Advanced features](Interface)

Follow the normal workflow from an empty project to the report. Start with [Installation](Installation) if needed. [Modelisation](Modelisation) explains the physical conventions.

## Find your way around

| Area | Purpose |
| --- | --- |
| Menus and toolbar | Open, save, undo, simulate and prepare documents. Tooltips explain the commands. |
| Mooring tabs | Switch between independent projects or variants. An asterisk marks unsaved changes. |
| Diagram on the left | Build the line in **Design**, then examine calculated plans. Zoom and **Display** control scale and one/two-column layout. |
| **Component Library** | Choose components by category and add them to the line. |
| **Component editor** | Edit the selected segment, its length, depth constraint or attachment. |
| **Design / No current / Current / Preparation** | Select the editable design, simulation or saved preparation. Calculated plans are read-only. |
| Tables and charts | Read results and select a component to find it in the diagram. |

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/design-overview.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/design-overview.png" alt="Overview: Design diagram on the left, library and editor on the right" width="900"></a>
</p>
<p align="center"><em>Overview: Design diagram on the left, library and editor on the right</em></p>

Design view: menus and tools are at the top, the diagram on the left, the palette and editor on the right. The window remembers its size and position; resize it with its borders. Zoom and display choices are shared between views of the active mooring; other moorings keep their own settings.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/component-library-browser.png" alt="Component library with categories and filter" width="900"></a>
</p>
<p align="center"><em>Component library with categories and filter</em></p>

Open the tabular library with **Library > Show library**. Its filter searches names and properties; the panel is read-only. Resize columns or its splitter to reveal useful values.

## 1. Open or create a mooring

1. Load the supplied `library/Library-v2.xlsx` through **Library > Load new library** if necessary.
2. Choose **File > Open mooring**, or **New mooring**.
3. Enter project details through **Configuration > Define project**. Check the depth reference and environmental conditions.
4. Use **Save As** with a new name to preserve the original. The native format is `*.mooring.sqlite3`; its extension is added automatically.

Try `examples/demo/FC1.mooring.sqlite3` or `FC4.mooring.sqlite3`. `FC4-current-profile.csv` supplies a current profile. The `.py` files in this folder are V1 text projects to import, not programs to execute.

Each mooring has its own constraints, current and Undo/Redo history. Opening an already open file selects its tab. **File > Duplicate mooring**, also available by right-clicking its tab, creates an unsaved variant with its geometry and current, without simulations. Save each variant separately. **Rename mooring…** also renames a saved project's file and saves its changes.

Drag tabs to organise a cruise. Their order and active project are restored at startup; rerun simulations after reopening. Closing a modified project offers save or discard. **Save As** protects files open in another tab. Save regularly: working databases and session recovery do not replace an explicit save.

**File > Export** also provides a readable JSON snapshot, which can be imported separately from PDF documents. Opening a project retains its saved component properties. **Library > Reload current library** explicitly updates components from the workbook: then review geometry, save and rerun simulation. Follow the [component library guide](Component-library) for XLS/XLSX formats, masses and images.

## 2. Build the line

Choose a category and component in the library, select an insertion point in Design, then use **Add selected**. **Insert: Before / After** controls which side receives the component. Dragging from the library is also supported.

Use **Move up / Move down**, their context-menu entries, or drag a main-line component's image or name onto the blue insertion line. A carrier cable moves with its clamped instruments. **Delete** removes the selection; **Undo/Redo** reverses or reapplies a change. Design changes invalidate affected results.

### Selection and group actions

| Gesture | Action |
| --- | --- |
| Click | Select a segment and show its editor. |
| Ctrl+click | Add or remove a segment from the selection. |
| Shift+click | Select a range. |
| Ctrl+A | Select the whole line, including clamped instruments. |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / cut / paste the group according to **Before / After**. |
| Escape | Leave multiple selection or cancel an action in progress. |

In text fields, shortcuts retain their text-editing functions. Copying a support includes its instruments; copying a clamped instrument includes its support and other attached instruments. Pasting retains constraints and converts positions between depth references: check them in the destination project. A copied anchor's deployment depth must be defined again. A second `ajustable` cable or several `auto` cables in one interval are refused.

Right-click a same-category selection to apply **Flip vertically**, **Visual scale…** or **Replace component type…** to the group. Visual scale affects only selected segments, without changing physical dimensions or the library; new insertions use the library scale. Replacement offers the same category and retains compatible constraints and attachments; incompatibility refuses the whole batch.

**Lock / Unlock** applies to all selected cables or instruments of one category. Mixed lock states offer an explicit choice for the group. Each group change is one Undo/Redo step. With mixed categories, Flip, Visual scale, Replace and Lock/Unlock are disabled; Copy/Cut/Paste and Delete keep their usual availability conditions. Insert, Move up/down, Clamp and Unclamp require a single selection. Deleting unselected attachments requires confirmation.

**Edit > Unlock instruments** releases imposed instrument depths without moving attachments; **Unlock rope lengths** removes locks without changing lengths or roles. Each command is one Undo step and invalidates affected results.

### Complete cable ends

Select cables with Ctrl+click, choose a shackle or other terminal in the library, then press **F4** (**Edit > Add rope terminals**). Other selected components are ignored. Equipped ends are not duplicated. **Chain + Ring** does not replace an end shackle: a separate connector is inserted between this assembly and the cable, including the nylon near the anchor.

Without a selected terminal, the last session choice is reused; without a previous choice, a list opens. At two adjacent selected cables, choose one shared terminal or two terminals; this choice is remembered for the session. Cancel changes nothing; Undo reverses the complete group insertion. Clamped instruments remain on their support.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/f4-selection-aligned-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/f4-selection-aligned-rc17.png" alt="Cable selection after grouped terminal insertion" width="900"></a>
</p>
<p align="center"><em>Cable selection after grouped terminal insertion</em></p>

### Read the mooring plan

The diagram shows the line from top to bottom with numbered components. Depth annotations carry physical values; cables are shortened graphically to keep the plan readable. Clamped instruments appear on their carrier cable. Use **Zoom** and **Display: 1 column / 2 columns** to adapt the view.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-plan.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-plan.png" alt="Complete two-column FC1 plan with components, depths and clamped instruments" width="900"></a>
</p>
<p align="center"><em>Complete two-column FC1 plan with components, depths and clamped instruments</em></p>

## 3. Define lengths and constraints

Select a component in Design. Editor selectors and checkboxes apply immediately; commit numeric values with Enter or by leaving the field. Lengths and depths display one decimal place while calculations and saved values retain full precision.

| **Depth constraint** | Effect |
| --- | --- |
| **Free** | The position follows the line; its calculated value is read-only. |
| **Impose this depth** | Maintains a position in nominal Design geometry. |
| **Scientific target** | Retains an immersion objective for preparing lengths under tension. A blue target does not immobilise the instrument in every simulation. |

In `surface` reference, depth is positive downwards; in `bottom` reference, it is positive height above seabed. Check bathymetry before changing reference.

For cables, enter a known **fixed** length. **auto** resolves a provisional length between two known positions, then becomes fixed; only one auto cable is allowed per interval. **ajustable** reserves one cable for adjusting anchor depth. **Lock this length** protects fixed lengths from automatic correction. See [Constraints and corrections](Interface#constraints-and-corrections) for individual or global proposals.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/depth-selector-immediate-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/depth-selector-immediate-rc17.png" alt="Depth constraint selector" width="464"></a>
</p>
<p align="center"><em>Depth constraint selector</em></p>

### Clamped instruments

In the next update, **Clamp distance**, to the right of **Display**, selects the cable end for the distance in parentheses: **from top** (initial choice, shown as **FT**) or **from bottom** (shown as **FB**). Only the display changes; depth, attachment and calculations stay unchanged.

Inserting an anchor with an undefined or zero dry mass triggers a warning; the anchor remains editable.

<p align="center"><img src="images/clamp-distance-reference.png" alt="Nominal example: 100.0 m cable, instrument 25.0 m from the top or 75.0 m from the bottom." width="900"></p>
<p align="center"><em>Nominal example: 100.0 m cable, instrument 25.0 m from the top or 75.0 m from the bottom.</em></p>

Drag a clampable instrument onto a compatible support, then enter **Target depth** or **Clamp ratio**. These fields are linked; the last edited determines the attachment. **(clamped)** identifies the instrument in Design and documents without changing its library name.

Geometry corrections retain imposed nominal depths by adjusting attachments on their original support. A valid target within that support does not need identical re-entry. A position genuinely outside the support remains flagged and must be corrected before simulation. Free attachments and scientific targets follow their distinct rules.

Clicking the instrument or its Segments row frames its own row in blue and scrolls to it; selecting the cable frames the whole support. Tables and the PDF list instruments below their support from top to bottom, preserving their numbers. **Unclamp** removes the instrument like Delete, retaining its cable; Undo restores the instrument and attachment.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/clamped-instrument-focus.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/clamped-instrument-focus.png" alt="Individual selection frame for a clamped instrument" width="781"></a>
</p>
<p align="center"><em>Individual selection frame for a clamped instrument</em></p>

## 4. Simulate and inspect results

Open **Configuration > Set environmental conditions**: enter depth/speed points or import CSV/TXT or NetCDF. Signed speeds, in m/s, describe opposite directions on a fixed horizontal axis. Check units and the preview before accepting.

Run **Simulate** or **F5**. First resolve missing lengths, incompatible constraints and out-of-support attachments. **No current** shows the zero-current reference; **Current** tabs show compared profiles. Each matching plan is read-only; return to Design to edit the line.

In **Summary**, review convergence, anchor guidance and launch limits. **Segments** gives component values; **Inventory**, **Breaking strength**, **Rupture recovery** and **Charts** complete the analysis. Clicking a row reveals its component in the diagram. **Undock results** detaches the results; closing that window docks them again. **Run simulation** directly recalculates stale results.

For comparing scenarios, reading columns or interpreting forces, see [Advanced features](Interface) and [Modelisation](Modelisation).

## 5. Prepare lengths and export

To reach scientific immersions with elongation, open **Simulate > Adjust rope lengths… (F6)**. Choose the scenario, review locks, calculate, then accept only a proposal within tolerance. **Apply** adopts prepared lengths and attachments in Design and saves the result in Preparation; Cancel changes nothing. Depth-locked floats and instruments become blue scientific targets; free instruments are not converted. See [settings, diagnostics and comparisons](Interface#adjust-rope-lengths).

Open **Report > Deployment Sheet (F7)** for the A3 sheet or **Generate report (F8)** for the chapter-based report. The same actions are under **File > Print**. Choose **Design** for nominal geometry, or a valid **Preparation** for calculated immersions in its saved scenario. Stale preparation must be recalculated before export.

Use **Save PDF…** or **Print…** in the preview. Fill field-work forms later in a compatible PDF reader. PDFs do not replace the editable project: save the SQLite file too. See [Report options](Interface#reports-and-deployment-sheet).

## Main keyboard shortcuts

| Key | Action |
| --- | --- |
| F1 | Help |
| F2 | Save the active mooring |
| F4 | Add terminals to selected cables |
| F5 | Run simulation |
| F6 | Adjust rope lengths |
| F7 | Deployment Sheet |
| F8 | Generate report |

**Help > Keyboard shortcuts…** shows the complete list. Shortcuts follow menu activation conditions. Existing Ctrl commands remain available.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/keyboard-shortcuts-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/keyboard-shortcuts-rc17.png" alt="Keyboard shortcut summary" width="800"></a>
</p>
<p align="center"><em>Keyboard shortcut summary</em></p>

## Legacy V1 import

If a catalogue component is missing or ambiguous, import continues with the recognized segments. The final warning lists original segment positions, names and reasons for each omission. Instruments on a missing support are skipped too; an unknown instrument does not remove its known support. A missing bottom does not transfer its constraint or ballast to the preceding component. The status bar identifies a partial import. Review the incomplete geometry and ballast before simulation. The source V1 file remains unchanged. Malformed data and unsafe wet-to-dry ballast conversion still stop the import.

The historical anchor name **1 Rain train** can resolve to **Rain train** in the current library if the original entry is absent. Import requires a unique renamed anchor and keeps its density for the wet-to-dry ballast conversion. Numbers in other component names remain significant. V1 export restores **1 Rain train** when the reference library requires it.

Historical V1 project files can still be imported from Python source files.

The importer currently handles:

- conversion of V1 depth conventions to the positive-down V2 convention
- migration into the V2 SQLite-backed project model
- fallback use of project water depth when the last main-segment depth is missing in the V1 file

### Logs and V1 import

Use **Help > View Logs...** to open the current log in the default text editor. Rotating files retain DEBUG diagnostics; WARNING records failed operations or degraded results. Console diagnostics can be enabled with `--debug`. Include relevant log details when reporting a problem.

V1 anchor wet masses are converted to dry masses using anchor density. Re-import the original V1 project to correct an older import that predates this conversion. Imported auto ropes become fixed when their depth interval is bounded and unambiguous; review the resulting geometry.

## Export for Mooring Simulator V1

Use **File > Export for Mooring Simulator V1** to save a `.py` text project without changing the V2 project. Fixed rope lengths, clamp ratios, depths, the current profile and anchor submerged weight are exported. Resolve remaining auto ropes first.

The export prefers exact component names, then unique matches ignoring case, whitespace, hyphens and underscores, against the supplied V1.1 reference workbook, `library/Library-v1.xls`. Unique matches are written with their exact V1 spelling without renaming V2 components. Missing or ambiguous names are listed in a warning after the file is saved. **V1 silently skips components absent from its loaded library**, including the head float; the imported mooring can therefore have incorrect lengths and depths. Add the listed components to the V1 library with the same names and physical properties, then check the complete mooring before simulating. Renaming another float does not make it equivalent.

A custom V1 library may differ from the reference: this check is an aid, not a guarantee. Keep `Library-v1.xls` for V1 compatibility checks; do not load it as a V2 library.

Export requires positive water depth and an anchor last on the main line. V1 accepts at most one clamped instrument per support: split the support before exporting if necessary. Unresolved auto lengths, out-of-water positions or invalid anchor density produce an explained refusal. The exported current profile is limited to the water column, interpolating at the seabed or extending the nearest speed.

<!-- wiki-navigation -->

---

[← Previous : Installation](Installation) · [Contents](Home#choose-a-guide) · [Next : Advanced features →](Interface)
