# Use the Application

## Upcoming: Design commands and rounded lengths

For RC17, see [shortcuts, quick terminals and depth modes](Interface#design-improvements-in-rc17). This page describes the RC17 workflows.

A manual length edit retains the entered value: the edited cable is excluded from compensation, which searches above after shortening and below after lengthening. Only eligible unlocked cables in the same imposed-depth interval are proposed; without a candidate, an error replaces the proposal. See the screenshot in the upcoming Interface section.

Successive corrections after terminal insertion synchronize imposed clamp depths with their attachment ratios and supports, without re-entering an unchanged target. Out-of-support positions remain flagged; scientific targets retain their ratios.

After rounding at the selected step, **Adjust rope lengths** searches neighbouring lengths if a target exceeds tolerance. Every trial recalculates the whole equilibrium. Cable locks, original clamp supports and the requested tolerance are retained; the calculation does not force success when no admissible proposal is found.

![Preparation after rounding correction](images/preparation-rc17.png)

*Development version, isolated C1 project copy with 500 kg dry anchor mass: 0.1 m step and tolerance, segment #2 unlocked, targets satisfied. The supplied file’s zero-length automatic cable was removed from the copy to reproduce the maintainer’s screenshots.*


[Version française](UseApplication-fr).

This guide describes the workflows for the version stated on [Home](Home). For changes by version, see [History](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

## Quick start

1. Load a component library from the `Library` menu.
2. Create a new project or open an existing `*.mooring.sqlite3` file.
3. Define project metadata and global configuration.
4. Build the mooring line in the design workspace.
5. Define the environmental current profile.
6. Run the simulation.
7. Review the results and generate a PDF report.

## Shipped examples

Open the projects in the supplied `examples/demo/` directory:

| File | Usage |
| --- | --- |
| `FC1.mooring.sqlite3` | Native project for exploring Design and simulation. |
| `FC4.mooring.sqlite3` | More complete line for studying cables, instruments and clamps. |
| `FC4-current-profile.csv` | Current profile to import into FC4 environmental settings. |
| `Luckyscale.mooring.sqlite3`, `Microrio.mooring.sqlite3` | Additional ready-to-open native projects. |
| `FC1.py`, `FC4.py`, `Luckyscale.py`, `Microrio.py` | Examples for V1 import. |

Use **File > Save As** to retain a variant without replacing the example.
## Window size

The application remembers the main window size, position and maximized state when it closes. Restored windows are adjusted to the available screen, including after changing monitors. On first launch, the window opens maximized. Resize it directly with the window borders; global configuration no longer has screen width or height fields. Accepting global configuration does not resize the main window.

## Project format

With **surface** reference, the imposed anchor depth is stored in SQLite `project.water_depth` and JSON snapshots. Reopen and save an older project in the application before reading it externally. With **bottom** reference, water depth is an explicit project setting.


The native working format is an SQLite project file:

- `*.mooring.sqlite3`

The application also supports:

- JSON export/import for readable project snapshots
- import/export in the legacy V1 format (`.py` files), with compatibility checks; see the dedicated sections below


PDF outputs are working documents, separate from the SQLite project:

- **Report > Generate report** creates a PDF with selectable chapters: figure, charts, summary, segments, inventory, rope markings and recovery/breakage analyses.
- **Deployment Sheet** creates the A3 preparation sheet with the diagram and field-work forms.
- In the preview, **Save PDF…** saves the document. Fill field-work forms in a compatible PDF reader; PDFs cannot be reopened as editable mooring projects.
- The selected **Design** or **Preparation** source determines the exported geometry; see the report instructions below.

## Several moorings for a cruise

Save and Save As are available only when the active designer contains at least one segment. Closing the last tab leaves an empty Untitled editor. Opening a project reuses the active unsaved empty editor if it has no pending edits, including when its working database was restored at startup. An already saved mooring or an empty mooring with edited project information or environmental settings keeps its own tab. New tabs reuse the loaded component library; after changing its Excel file, use **Library > Reload current library**. Use **Help > User documentation (Wiki)** to open the public English/French guide in your browser.

Each open mooring has its own tab above the designer. **File > New mooring** and **Open mooring** add a project without replacing the others. Opening an already open file selects its tab. A ***** marks unsaved work. Each tab keeps its own bathymetry, depth reference, current profile, selection, simulation results and undo/redo history. Switching tabs returns to its existing views; detached simulation results are docked before switching to another mooring.

**File > Duplicate mooring** copies the complete design and current profile to a new unsaved tab. Depth constraints, locked slings, adjustable rope and clamped instruments are retained. Simulation results are not copied: adapt the new mooring, save it under another filename and run its simulation. Save and report actions apply to the active tab. A file already open in another tab cannot be overwritten by Save As.

To reuse a portion of a line, **Ctrl+click** selects several segments and **Shift+click** selects a range. Use **Edit > Copy segments / Cut segments / Paste segments**, the segment context menu, or **Ctrl+C / Ctrl+X / Ctrl+V** while the designer has focus. Click component names or depths with Ctrl to add or remove individual segments, or Shift to select a consecutive range. The editor shows the last selected segment, while copy/cut uses the entire highlighted group. Press Escape to cancel the group selection and return focus to the segment selected before the group was formed. Ctrl+A selects every segment in the active designer, including clamped instruments, so Ctrl+C then Ctrl+V in another mooring transfers the complete line. In a text field, Ctrl+A still selects only its text. These shortcuts keep their normal text-editing behavior in input fields. Paste inserts before or after the current segment according to **Insert**, or at the end of an empty line. A cordage support and its clamped instruments travel together; selecting a clamped instrument includes its support and the other instruments attached to it.

Copied groups preserve fixed lengths, locks, adjustment roles, constraint choices and clamp ratios. Depth targets are converted to retain their physical immersion when pasting between surface/bottom references or bottom references with different bathymetry. Review all imposed depths for the new mooring. A paste creating two **ajustable** ropes or several **auto** ropes in one interval is refused. Other geometry conflicts appear in the editor and prevent simulation until corrected. Simulated plans remain read-only.

Cut and paste can be undone separately in their respective mooring tabs. Closing a tab, or the application, asks to save each unsaved mooring; cancelling keeps it open. Save each mooring in its own file. Drag the tabs to reorganize their order. On the next launch, all open moorings are restored in that order and the previously active tab is selected. Discarded edits are not restored; saved projects reopen from their last explicit save. Missing or unreadable files are reported without preventing the other moorings from reopening. Simulations must be run again after reopening.

The close confirmation identifies the mooring using its tab name (for example FC1). A saved filename is shown without its project extension; a new mooring uses its project name or Untitled.

In the simulation **Segments** table, **Static length**, **Design depth** and **Simulated depth** display one decimal place in metres, while calculations retain full precision.

Static length shows only the current nominal length. Initial-length comparisons remain in the dedicated Preparation tables.

Saved mooring tabs display the filename without its project extension. The tooltip shows the full path and internal project name, which can differ after duplication or Save As. Unsaved tabs display the project name. **Open mooring** and Save share the last selected project directory across tabs and application restarts; cancelling the dialog keeps the previous directory. Duplicating a saved mooring uses its tab name for the copy, even if its internal project name differs. Saving over an existing file honors the overwrite confirmation. If correcting the extension selects a different existing file, a confirmation names that final destination before replacing it. Files open in another tab remain protected.

Save adds a single `.mooring.sqlite3` extension; entering just the mooring name is sufficient. Repeated extensions are corrected. On its first save, a duplicate takes the chosen filename as its project name unless explicitly renamed using **Define project**. Its tab is renamed immediately. Session and recent-file paths still find files whose repeated extensions have been corrected.

Right-click a mooring tab to **Rename mooring…** or **Duplicate mooring**. Commands act on the clicked tab. Rename changes an unsaved project's name; for a saved mooring, it also saves current edits and renames its file in the same folder. The tab updates immediately, existing filenames cannot be overwritten, and the next launch reopens the renamed file.

## Component library

The default Excel library is typically:

- `library/Library-v2.xls`

Current behavior:

- the Excel workbook is loaded into a local SQLite cache
- the cache improves startup and reload speed
- the `Show library` action opens the spreadsheet-style dock when needed
- the design workspace also exposes a visual component palette

**Library > Show library** uses the same category-tab
style as the application. Select a complete row, or double-click it to add the
component. The compact **Filter** field searches names and properties across all
categories while keeping the current tab open; use its clear button to restore
all rows. The library is read-only; drag column boundaries to adjust widths and
use the scrollbars for additional properties. The library stays anchored in the
main window. Its compact close button turns red on hover; reopen the panel with
**Library > Show library**. Drag the separator below the panel to adjust its height.

![component library browser with category tabs and a compact filter](images/component-library-browser.png)

You can add components from the selected library row using:

- `Add selected`
- drag-and-drop into the workspace

Important clamp-related library fields:

- `supports_clamp`: the support segment accepts clamped instruments
- `is_clampable`: the component can be clamped onto a support

### Excel mass magnitudes

From library v2 onward, **all numeric magnitudes in Excel are positive**; the solver applies sign internally.

- **Floats** — `Buoyancy (kg)`: net buoyancy magnitude.
- **Ropes, Terminals, Instruments, Releases** — wet submerged mass as a positive magnitude (workshop measurement or datasheet).
- **Anchors** — `Mass (kg, dry)`: mass measured in air; if left empty for ballast, the value is calculated automatically by simulation (solver). `Density (kg/m³)` converts to submerged mass.
- **Projected area** — for a vertical cylinder (anchor, compact float), use circular section $`\pi D^2/4`$, not lateral area $`D\times L`$. For rope, about $`D\times 1\,\mathrm{m}`$ per metre.

Detailed guide: [`docs/component-library-excel.en.md`](Component-library) (not available from the packaged in-app help).

### Library migration and project saving

The V2 workbook and SQLite cache carry format metadata. When opening a recognized legacy library, accept conversion to a separate V2 file; keep the original for V1. Unknown or newer formats are rejected. Use the shipped V2 library for a new installation. Missing historical default paths are redirected to the V2 default; this does not convert every custom library automatically.

Edits and undo/redo use a working database. **Save / Save As** updates the project file. **Discard** abandons unsaved edits and restores the last explicit save on next launch; a never-saved project is removed when discarded.

Opening or restoring a saved mooring preserves its saved component properties, even if the library has changed. Loading the library for display does not mark the mooring as modified. To update its components from the library, explicitly select a library or use Library > Reload current library; changed components then require saving and a new simulation.

## Design workspace

The central workspace is now the main editing area.

It includes:

- a graphical mooring line view
- a component palette on the right
- a segment inspector / component editor
- zoom controls
- selection-aware drag-and-drop
- a context menu on segments

Main editing actions:

- insert before or after the selected segment
- move a segment up or down
- delete a segment
- flip a compatible component vertically
- clamp or unclamp an instrument
- **undo / redo** design edits (edit toolbar, Ctrl+Y for redo)

Notes:

- the visible segment numbering follows the `line index`
- insertion mode defaults to `After`
- after any design change, previous simulation results become outdated until you run the simulation again

### Editing and rope markings

**Visual scale...** in the segment context menu applies only to the selected segments, including a single selection, including PDF rendering, with undo/redo. It changes neither library data nor physical dimensions. New insertions keep the scale from the current library (empty means 1), even when older occurrences retain another saved scale. To harmonize several occurrences, select them explicitly with Ctrl, choose **Visual scale...** and enter one shared value.

In the clamp dialog, Target depth and Clamp ratio update each other; the last field edited determines placement. The configured rope-marking tail initializes placement. Depth-review alerts depend on changes to the support’s top depth or length; unrelated settings do not rewrite depths or trigger review. Applying unchanged values acknowledges a reviewed position without moving the instrument.

Global configuration accepts calibration of the counting-sheave rope counter as a percentage or ratio. The PDF pairs each instrument with its nominal and calibrated distances from both rope ends; the configured tail is included where applicable.

## Segment editor

The editor adapts to the selected component category.

Examples:

- ropes expose `Length mode` and `Length value`
- instruments expose `Target depth`
- anchors expose `Anchor ballast`
- clampable items can expose `Clamp ratio`

For ropes:

- `fixed`: known length; the `auto` choice is disabled once a rope is fixed
- `auto`: provisional length calculated as soon as one rope lies between two known depths, then changed to `fixed`
- `ajustable`: one rope above the anchor whose length follows changes to the anchor target depth; its parenthesized length and [ajustable] marker are amber, and its role is preserved through simulation, save, and reopen
- `none`: no editable length value

New library ropes start in `auto`, including drag and drop. Multiple auto ropes can occupy separate intervals divided by a fixed-depth component. The editor prevents a second auto rope in the same interval; a dropped rope in that case is inserted as `fixed` with a warning. If fixed lengths miss a target depth, the warning shows the proposed rope's exact final length.

Length mode changes save immediately. Press **Enter** in any editable text field to apply its values. **Apply changes** is enabled only while text edits are pending. The ajustable role remains available for later seabed-depth revisions after a simulation or project save.

### Scientific targets and cable adjustment

Component-editor selectors and checkboxes apply immediately. Numeric edits save with Enter or when leaving the field. Select **Depth constraint > Scientific target** instead of the separate creation button. **Report** also exposes **Deployment Sheet (F7)** and **Generate report (F8)**, identical to File > Print.

**Published RC16 workflow:**

1. Select a float or instrument in **Design**, enter its depth and commit with **Enter** or **Apply changes**.
2. **Use as scientific target** adopts that depth as an immersion objective; the editor then shows **Keep scientific target** and **Scientific target (m)**. Leave it checked to retain the preparation objective; uncheck to release it.
3. Editing a target does not automatically resize cables or reposition clamps. The displayed nominal depth can therefore differ from the target.
4. **Adjust rope lengths…**, in the editor or **Simulate** menu, finds cable lengths that meet the targets after elongation in the selected current. Clamped instruments remain on their original support.
5. Review adjustable cables, staged locks, residuals and tolerance. **Calculate / Recalculate** does not change the project. **Apply** adopts a valid proposal in Design, updates Preparation and recalculates open scenarios; **Undo** restores the previous state.

**Impose this depth** constrains nominal geometry while building the line. **Keep scientific target** retains an objective for preparation; it does not guarantee the same depth in every simulation with a different current.

![Editor retaining a scientific target](images/design-scientific-target.png)

![Cable selection and preparation settings before calculation](images/adjust-rope-lengths.png)

### Position constraints and prepared sling lengths

- **Impose this depth** keeps the entered depth (surface reference) or height above seabed (bottom reference) during conception. Uncheck it to let the component follow the line; the field then shows its calculated position in read-only mode. Check it again to impose that position. Existing saved targets remain imposed until released. A free head follows bathymetry changes without resizing fixed ropes. Simulation can still change immersion through elongation and current.
- A padlock after the component name in the right-hand column identifies an imposed depth, including for clamped instruments; it disappears when the position is released. A padlock beside a rope length identifies a locked length instead. Hover over a segment name, depth or image: below the segment number and length, its tooltip shows the available depth (or height above seabed) and Locked/Free status. Locked rope lengths are identified separately. Tooltips use normal text weight.
- **Lock this length** protects a prepared fixed rope or sling. Its length appears in the normal text colour between parentheses with a lock marker. Explicitly unlock it before editing its length or changing its mode. Locked ropes cannot be `auto` or `ajustable` and are excluded from automatic adjustments and correction proposals.

locking requires a finite, strictly positive length. NaN and infinite values are rejected before project data is written.

- **Apply correction** applies the editor's exact proposed length, with an undo snapshot. **Choose another rope** lets you click an eligible unlocked rope in the affected interval; another interval, a locked rope or an insufficient length is refused. Press **Esc** to cancel selection. Imposed clamped positions must stay within the corrected rope and are preserved by updating their ratios. Discrepancies greater than 1 mm are reported.
- Adding terminals before or after simulation recalculates an `ajustable` rope in its constrained interval when possible. Otherwise apply a proposed correction; prepared locked slings retain their lengths.
- Simulation validates the entire design, independently of selection. Incompatible imposed positions, unresolved auto ropes, invalid rope lengths, out-of-support clamps and components outside the water column block calculation with an explanatory dialog. Informational review reminders are separate from blocking errors.
- the main line must end with an **Anchors** component (seabed ballast). Simulation is blocked otherwise: add the anchor or move it to the end of the main line. Clamped instruments do not change this order. An initially zero ballast mass remains allowed so the simulation can recommend a mass.

Position constraints and length locks persist through project save/reopen, simulation and library refresh.

### Understand imposed positions

Each **Impose this depth** checkbox applies to one component. Releasing the head does not release an inline instrument: an instrument imposed at 500 m still positions the upper line. With fixed ropes, an anchor moved from 1200 to 1000 m cannot keep this instrument at 500 m without a length correction. Release that instrument too to move the whole line upward by 200 m (head 400 → 200 m, instrument 500 → 300 m). V1 imports and new designs use the same rules; imported clamped instruments do not define main-line length intervals. Their imposed attachment positions must still fit their supports.

Designer tooltips show the segment number and current length below the component type. During **Choose another rope**, an unsuitable segment remains selected and a banner explains why it cannot absorb the correction. **Apply correction** stays disabled until a suitable rope is chosen; **Esc** cancels selection.

**Apply correction to segment …** accepts the proposal directly. With **Choose another rope**, clicking a suitable rope immediately applies the same correction, including on the originally proposed rope. No second confirmation click is required. **Undo** restores its previous length. Refusals explain the available length, the amount to remove and, where needed, the two imposed components between which to choose a rope.

## Clamped instruments

Clampable instruments can be attached only to compatible support segments.

Current UI behavior:

- dropping a clampable component onto a valid support creates a clamped branch
- dropping it onto an invalid support is rejected with a warning
- dropping a non-clampable item inserts it into the main line instead

For clamped instruments:

- `Target depth` and `Clamp ratio` stay linked
- the workspace can display the target depth
- the workspace can also display the rope marking distance from the top of the support
- marking restarts on every rope segment; when the first clamp sits near the upper end, a **tail margin** is applied (1 m by default in new configurations, editable in `Configuration > Set global configuration` through **Rope marking tail (m)**)
- **Target depth review** :
  - **Red** : stored target depth is **outside** the support rope span — fix before simulation.
  - **Orange** (text + border in the diagram, highlighted field in the inspector) : target is still in-span but may be **stale** after a layout change (rope length, move, absorber) — review **Target depth** and press **Enter** in that field, even when its value is unchanged.
  - Stored target depths are **no longer silently resynced** after layout changes.

## Rope counter calibration

Open **Configuration > Rope counter calibration…**, or **Edit measurement profiles…** in global configuration. Calibration affects workshop measurements and PDF markings; it changes neither physical cable lengths, elongation calculations nor scientific targets.

- For one common correction, edit **Default (unassigned)**: its value is applied to every profile.
- For individual corrections, edit a named profile: Default returns to 0% and every other correction must be entered explicitly, including 0%, before **OK**. **Enter** commits a field without closing the dialog.
- **Add profile** adds a measurement profile. Name it, then associate it with exact cable references in **Cable assignments**; no material is guessed from its name and the Excel library is unchanged.
- **Load saved calibration** replaces the draft with the saved reusable calibration. **OK** saves this project's copy and templates for new projects; other projects retain their own copy. **Cancel** discards the draft.

$`L_{\mathrm{counter}}=L_{\mathrm{Design}}\,k`$, where $`k`$ is the counter-calibration ratio. For example, −2.5% is 0.9750: a 100 m cable gives a 97.5 m counter reading. Marking distances from the top and bottom use the same ratio; the marking tail remains separate.

![Counter measurement profiles](images/rope-counter-profiles.png)

![Explicit cable-to-profile assignments](images/rope-counter-assignments.png)

See also [Modelisation: counter calibration](Modelisation#counter-calibration-by-cable-type).

## Environmental current profile

Current is a **signed** horizontal component in m/s along a fixed axis. Positive and negative values indicate opposite directions; profiles may reverse with depth. The planar model does not define a geographical bearing. Check imported units and flow direction.


Open:

- `Configuration > Set environmental conditions`

Supported workflows:

- manual editing of `depth / speed` points
- `CSV/TXT` import and export (reimportable file)
- `NetCDF` import
- reset to a null profile

Conventions:

- depth is positive downward
- speed is expressed in `m/s`

The dialog provides an immediate preview chart so the imported or edited profile can be checked before validation.

## Simulation

**No current** shows the zero-current reference; **Current 1**, **Current 2**, etc. show compared profiles. Each tab selects its matching read-only simulated plan on the left, including when undocked. **Design** returns to the editable design. **Set new environmental conditions** calculates a modified profile in a new tab; design changes invalidate comparisons. See the [comparison workflow](Interface#compare-no-current-and-several-current-profiles).

The summary currently includes:

- min static anchor
- min deployment anchor
- recommended anchor
- selected anchor
- max structural anchor from launch-load limits
- maximum launch tension percentage
- launch terminal speed
- recovery timing and recovery drift indicators when applicable
- depth reference used for display

Other result views include:

- `Segments`
- `Inventory`
- `Breaking strength`
- `Rupture recovery`
- `Charts`

Main charts:

- Mooring profile
- Static tension
- Launch tension
- Current profile
- Launch speed
- Backup profile
- Head ascent speed
- Segment angle

Interactive chart hovers:

- `Static Tension` and `Launch Tension` show component name, segment number, rope length when relevant, and the plotted values.
- `Launch Speed` shows the component entering the water, segment number, immersed length, time, and speed; the corresponding segment is highlighted in the mooring design view until another chart point is hovered.
- `Backup Profile` shows rupture metadata on hover and highlights the rupture segment in the mooring design view with the same persistence rule when the cursor leaves the curve.
- Selecting a segment on the mooring canvas no longer forces a switch back to the Design tab, so chart exploration stays on the Simulation tab.

### Simulation results

In **Summary**, **Selected anchor dry** is the dry mass chosen for the design; **Selected anchor wet** is its submerged mass. Distinguish these from calculated minima and recommendations. **Static convergence** reports convergence status; **Launch end** reports the actual end of the launch calculation. Check these diagnostics before interpreting charts.

**Recommended anchor dry** is first in bold, followed by **Selected anchor dry**, also in bold. Operational guideline: generally select twice **Recommended anchor dry**, up to about **1.5 t of selected dry ballast after doubling** (for example 500 kg recommended → 1000 kg selected). Above this, the designer adapts the ballast to component characteristics and breaking-load limits. Check structural limits at every mass. This is an additional practical margin beyond the calculated recommendation, which already includes its own safety factor; it is not applied automatically by the solver.

**Simulation max rope piece (m)** defaults to 50 m. Existing saved settings are preserved. Summary shows the actual value; hover over it for convergence guidance. Compare 50, 25 and 10 m until the depths and tensions of interest stabilize.

**Segments** distinguishes nominal segment-start **Design depth** from **Simulated depth** after stretch and inclination, using the selected surface/bottom reference. For clamped instruments, these describe attachment positions. **Δz** gives immersion change at that same point (positive downward, negative upward), independently of the display reference. Click a cell or row number to focus the corresponding Design segment.

**Breaking strength** lists static and launch utilization for ropes and terminals: green below 100%, red at or above 100%, amber when not evaluable. These are percentages of breaking strength, not working load limits. Click a row to focus its segment; the PDF includes this table.

**Undock results** opens synchronized results in a separate window for easier reading; **Dock results** or closing it restores them. Chart hover shows values and highlights the corresponding component; Current Profile shows current/depth without selecting a segment. Launch Tension uses red for launch and blue for static tension. Launch Speed starts at the surface, with the anchor entering first.

## Reports

Use:

- `Report > Generate report`

The generated PDF now includes:

- project metadata
- mooring figure
- simulation summary
- deployment and recovery indicators
- segment table
- inventory
- rope marking table (distances from the top and bottom of each rope segment, including the configured tail margin at the upper end when applicable)
- chart pages

The chart section now uses dedicated pages for readability.

### PDF preview and preparation sheet

After simulation, **Report > Generate report** opens the embedded PDF preview directly. The wait cursor remains visible during preparation. Navigate pages and zoom, then choose **Save PDF…** or **Print…** (printer preview). Closing without saving discards the preview; saving is optional and no external PDF reader is required.

Without simulation, use **File > Print > Deployment Sheet…** for A3 preparation sheets on one or two columns. The continuous Mooring Figure layout preserves component proportions and support groups, with instrument names and blank S/N boxes. Reopen after editing the design. The same Save PDF and Print actions are available.

The report retains Mooring Figure after removal of the on-screen Mooring tab. Segment tables show separate component rows with individual wet weights and a labelled group total on the support row. Instruments, releases, anchors and the head float use black text on a light-blue background. Mainline depths are upper-end depths from the surface. Charts use two full-width plots per page. Inventory uses Quantity/pcs for counts and m for lengths.

## Legacy V1 import

Historical V1 project files can still be imported from Python source files.

The importer currently handles:

- conversion of V1 depth conventions to the positive-down V2 convention
- migration into the V2 SQLite-backed project model
- fallback use of project water depth when the last main-segment depth is missing in the V1 file

### Logs and V1 import

Use **Help > View Logs...** to open the current log in the default text editor. Rotating files retain DEBUG diagnostics; WARNING records failed operations or degraded results. Console diagnostics can be enabled with `--debug`. Include relevant log details when reporting a problem.

V1 anchor wet masses are converted to dry masses using anchor density. Re-import the original V1 project to correct an older import that predates this conversion. Imported auto ropes become fixed when their depth interval is bounded and unambiguous; review the resulting geometry.

The A3 sheet's S/N boxes follow the library equipment labels (`serial_number_labels`), including releases and equipment integrated into floats. Separate names with `|`: `RBR|Microcat` creates two boxes. An empty value creates no box. Refresh project components from the updated library to apply labels to an existing project.

## Export for Mooring Simulator V1

Use **File > Export for Mooring Simulator V1** to save a `.py` text project without changing the V2 project. Fixed rope lengths, clamp ratios, depths, the current profile and anchor submerged weight are exported. Resolve remaining auto ropes first.

The export prefers exact component names, then unique matches ignoring case, whitespace, hyphens and underscores, against the supplied V1.1 reference workbook, `library/Library-v1.xls`. Unique matches are written with their exact V1 spelling without renaming V2 components. Missing or ambiguous names are listed in a warning after the file is saved. **V1 silently skips components absent from its loaded library**, including the head float; the imported mooring can therefore have incorrect lengths and depths. Add the listed components to the V1 library with the same names and physical properties, then check the complete mooring before simulating. Renaming another float does not make it equivalent.

A custom V1 library may differ from the reference: this check is an aid, not a guarantee. Keep `Library-v1.xls` for V1 compatibility checks; do not load it as a V2 library.

Export requires positive water depth and an anchor last on the main line. V1 accepts at most one clamped instrument per support: split the support before exporting if necessary. Unresolved auto lengths, out-of-water positions or invalid anchor density produce an explained refusal. The exported current profile is limited to the water column, interpolating at the seabed or extending the nearest speed.
## Cache and session recovery

**Configuration > Clean cache…** shows the number and size of unused temporary files and asks for confirmation. Open moorings, their undo/redo history, saved files, configuration, logs and referenced session-recovery copies are kept. Unreferenced older recovery copies may contain unsaved work and will be permanently removed if you confirm. Close other instances, including older versions. Locked or inaccessible files are reported.

Normal shutdown removes temporary histories and saved-mooring working copies; files needed for unsaved session recovery are retained. On Windows, configuration lives in `AppData/Local/mooringDesignSimulator`, working databases in `cache`, and logs in `Log`. Settings and sessions from the previous directory remain readable. Logs retain rotation at 5 MB per file with five backups. Recovery warnings distinguish missing files from load failures; use **Help > View Logs** and reopen the original project file.

New configurations leave the project author blank; enter it through **Configuration > Define project**.

![Cache cleanup](images/cache-cleanup-unreleased.png)

On shutdown, old settings and logs are archived under Log/legacy-storage; the duplicated old directory is removed only when empty. Unknown files and recovery databases are kept.

## Reports and selection

<h3>Report chapters and field-work forms</h3>
<p>Before <b>Report &gt; Generate report</b>, choose the chapters to include. All are selected initially;
accepted choices are remembered between projects and application restarts. Select at least one chapter.
Cancel leaves the preferences unchanged. The Contents sidebar stays visible to the left while browsing. Click a chapter to navigate; the sidebar is not printed. Saved PDFs retain chapter bookmarks for compatible external readers.</p>
<p>The first page of both the report and the A3 preparation sheet contains nine blank, fillable PDF fields:
latitude and longitude for target, final and triangulated positions, plus date, time and operator.
Use <b>Save PDF…</b>, then fill and save these fields in a compatible PDF reader. The application's preview does not edit them.</p>
<p>In <b>Rope Markings</b>, <b>Design length (m)</b> is followed by <b>Measured counter length (m)</b>:
design length multiplied by the configured counter calibration factor, including cables without instruments.
No marking tail is added to this length. <b>Measured counter from top/bottom (m)</b> retain the calibrated marking positions;
the configured tail still applies to marking positions.</p>
<h3>Selection, locks and V1 export</h3>
<p>Click a segment in Design or an active simulated plan to select and reveal its row in Segments.
Clicking a table row focuses the same component in the active plan, including clamped instruments and split cables,
without changing tabs. The entire selected table row is bold; the previous row returns to normal text. Results remain read-only.</p>
<p>In Design, right-click an instrument or an eligible fixed cable and choose <b>Lock 🔒</b> or <b>Unlock 🔓</b>.
These actions use the same depth/length rules as the component editor and support Undo/Redo.
Automatic and adjustable cable lengths cannot be locked. Locked cables retain the padlock using the normal text colour.</p>
<p>V1 export prefers exact library names, then unique matches ignoring case, whitespace, hyphens and underscores.
It writes the exact V1 library spelling without renaming V2 components. Missing or ambiguous names are reported;
verify these components against the V1 library before importing.</p>

<ul>
      <li>The segment table uses a separate row for each component. Clamped instruments identify their support.
Weight shows individual signed wet weights and an explicitly labelled group total on the support row.
Instruments, releases, anchors and the head float use black text on a light-blue background across the full row.
Other floats keep their normal background. Main-line depths are upper-end depths from the surface;
clamped instrument depths are attachment positions. The simulation values are unchanged.</li>
</ul>

### Report preview

## prepare rope lengths

After validating the design and its static simulation, choose **Simulate > Adjust rope lengths…**. Select **No current** (default) or a current profile. Instrument immersion targets remain locked. Clamped instruments slide along their original cable support to reach their scientific immersion; neither their old ratio nor their distance from the upper end is fixed.

1. Review the cable locks and select **Calculate / Recalculate**. The first eligible unlocked rope from the top of each interval between main-line targets is used; adjusted ropes are excluded. Remaining auto lengths are resolved before the trials.
2. Red target rows show where the requested immersions cannot be reached. Stage a rope unlock and calculate again. Locking another cable lets the assistant select the next eligible one. Instruments are never unlocked. A clamp cannot leave its original support, and rope lengths must stay positive.
3. Review the corrected lengths and immersion residuals. **Apply** requires every scientific target within the selected tolerance, after rounding rope lengths to the selected step. Each trial recalculates the whole static equilibrium (up to 50 iterations); changing one length can affect several immersions.

Trials and staged locks do not alter the project. **Cancel**, including calculation cancellation, changes nothing. Apply adopts validated preparation as the editable working base, as described below.

Apply adopts the validated cable lengths, clamp positions and staged rope locks in Design as the new editable working base, preserving scientific targets and instrument depth constraints. The read-only Preparation tab retains the prepared lengths and calculated immersions under tension in its saved scenario. Double-click that tab to rename it. The comparison tables retain scientific targets, achieved immersions and residuals for the saved scenario. SQLite and JSON preserve the working design and preparation evidence. Undo/Redo restores the complete previous/next geometry, preparation and name in one step. Editing Design retains the saved preparation but marks it as needing recalculation. Reopen Adjust rope lengths to replace it with a newly validated preparation.

Editing a scientific immersion target keeps it valid and shows its new value beside a blue lock in the designer. Apply changes, then choose Adjust rope lengths to review a new preparation. Calculated positions remain separate from targets; cable lengths and clamp positions remain unchanged until a proposal is validated.

All instruments appear in the immersion table, including instruments without an imposed depth; Target and Residual are blank for these free instruments. The head reference is retained separately. The drawing and Achieved values use the same recalculated equilibrium in the saved scenario, including elongation. Selecting a cable or instrument in a table focuses its drawing; selecting it in the drawing selects and scrolls its table row. The segment status bar follows this selection, including with detached results.

Before Generate report or Deployment Sheet, choose Design or a valid saved Preparation as the diagram source. The source determines the geometry automatically; there is no independent elongation checkbox. Design prints the nominal working geometry without elastic elongation. For a simulation report, its result chapters are calculated under the project current profile without elongation and may differ from the nominal diagram because of inclination. The Design Deployment Sheet needs no simulation. Preparation uses the prepared cable lengths and clamp positions and recalculates its saved current scenario including elastic elongation; this does not add elongation to lengths that are already stretched, because prepared lengths are unstretched. Export changes neither saved state. A valid saved Preparation is selected by default for export, with its current scenario shown in the source list; select Design explicitly to export the current working design with the project current profile. Reopening Adjust rope lengths retains the saved current profile. During calculation, the correction counter appears only while adjusting lengths; validation displays the current solver operation. The PDF cover alone identifies the source, geometry and scenario; the A3 sheet repeats this information in its footer. A stale preparation remains visible but cannot be selected for export until recalculated. Report generation is available before running a separate simulation.

![report source determines the geometry; there is no separate elongation checkbox.](images/report-source-and-chapters.png)

### Reading the preparation comparison

**Target** is the requested immersion. **Before correction** is the actual simulation of the existing design; **After correction** is the simulation of the proposal. Both use the selected scenario. Target and After should agree within the selected tolerance. The head's initial design immersion is retained as a reference even when it is not depth-locked: moving clamps alone must not hide stretch of the whole line. This reference persists across later preparations without locking the head or unlocking instruments.

**Design length** and **Prepared length** show the cable lengths before and after correction; **Change** and the total below show how much to remove or add. Changing locks or scenario clears the previous proposal. The compact progress window is displayed at 0% before calculation; most of its range is reserved for the complete simulation validation, and it reaches 100% only at completion.

If **Apply** is unavailable, read the reason below the tables: a component outside the water column, an immersion residual, or a convergence failure. In surface reference, the imposed anchor depth defines the seabed for preparation validation, matching ordinary design validation; a different stored bathymetry must not falsely reject an otherwise valid proposal.

**Project current** means the environmental settings saved in the project. **Current N** means the profile stored with that open simulation. Identical profiles share one choice, labelled with both sources; **No current** remains the default.

Leave **Use current Design lengths for 'Initial reference'** unchecked to preserve the initial lengths in comparison tables. It is disabled before the first preparation. On a later cruise, checking it makes Apply replace that length reference with the current design lengths. Scientific immersion targets and the retained head reference do not change.

![Overall preparation progress](images/rope-preparation-progress-unreleased.png)

The calculation window appears at zero before processing.

![Preparation progress at zero](images/rope-preparation-progress-zero-unreleased.png)

**Length step (m)** controls cable rounding and **Immersion tolerance (m)** controls the maximum absolute immersion error after rounding. Both default to **0.1 m (10 cm)**. Calculate saves these choices across projects and restarts; editing either field clears the previous proposal and requires recalculation. The cruise reference checkbox remains an explicit, unsaved choice. The PDF captions report the values actually used.

After valid preparation, the **Deployment Sheet** displays the achieved immersions of the saved preparation scenario with the corrected cable lengths, rather than the nominal depths before stretch. This is independent of the active simulation tab. Choose Design for a nominal sheet. A stale Preparation cannot be selected for export until recalculated.


![Deployment Sheet with prepared immersions](images/deployment-prepared-unreleased.png)

### report figures, profiles and pagination

**Mooring Figure** follows the selected source: nominal positions for Design, or the saved scenario’s simulated immersions for Preparation. Depths refer to upper ends of main-line components and clamp attachment points. Component proportions and prepared cable lengths are preserved. **Charts** includes **Mooring Profile** for each distinct open scenario, plus **Current Profile** for each nonzero current. Captions identify No current and Current profile N; duplicate profiles are omitted. Backup Profile, Launch Tension and Launch Speed correspond to the primary reported simulation.

The preparation validation caption appears only on page 1 of the report and the **Deployment Sheet**. Later sheet pages reuse the space of the fieldwork header and preparation caption without changing the component scale or splitting support groups. In **Summary**, a page break separates rope preparation from **Deployment** and keeps **Deployment** and **Recovery** together when recovery information is available.


![Simulated report figure](images/report-prepared-immersions-unreleased.png)

![Mooring and current profiles](images/report-current-charts-unreleased.png)

![Deployment Sheet continuation page](images/deployment-continuation-unreleased.png)

Validating a preparation recalculates **No current** and all open **Current** scenarios using the prepared cable lengths and clamp positions. Each Current tab retains its own current profile. Tables, charts and simulated plans use that same saved geometry; **Source** identifies it above the results. Design adopts those prepared lengths and clamp positions as the new editable working base. Scientific targets and initial-length comparisons are retained. Adopted lengths are unstretched; elastic elongation is calculated only in simulation. Subsequent simulations use the valid Preparation; without one they use Design. Design depth and Δz refer to the nominal geometry of the displayed source. Current-induced inclination can move instruments away from their scientific targets. If recalculation fails, outdated results are cleared while the saved preparation is retained.

## PDF segment columns

| Column | Meaning |
| --- | --- |
| Component | Project component name; indented rows identify clamped instruments and their support. |
| Static Length (m) | Nominal length before elastic stretch; split rope lengths are added. |
| Depth (m) | Simulated depth below surface at the segment start, or the clamped attachment. |
| Tension (Kp) | Static tension under the selected current; maximum across split pieces (1 Kp = 9.81 N). |
| Angle (deg) | Signed inclination from vertical; length-weighted for split ropes; not applicable to the grounded anchor. |
| Dx (m) | Horizontal distance from the mooring bottom at the segment lower end; clamps use their support piece. |
| Δz (m) | Simulated minus nominal immersion at the segment start or attachment; positive downward, negative upward. |
| Backup buoy (kg) | Net buoyancy from this whole component to the last release, including clamps; see Rupture recovery for breaks. |
| Weight (kg) | Signed submerged mass: positive downward, negative buoyant; support group totals include clamps; missing masses prevent totals. |
| Launch Tension (%) | Launch tension as a percentage of the component breaking strength. |
| Length Stretched (m) | Length under tension, followed by elastic elongation as a percentage of static length. |

A dash means unavailable or not applicable.

![Segments and column legend](images/report-segment-legend-rc17.png)

## Locks and targets after preparation

After **Apply**, all floats and instruments with a depth lock (including the head float and clamped instruments) become blue **Scientific target** objectives. Existing scientific targets remain targets. Free instruments remain free; a free head used only as a calculation reference is not converted. The anchor retains its imposed depth. Cable length locks are separate and do not create scientific targets.

![Adjust rope lengths](images/adjust-target-conversion-rc17.png)

The report gives one line per column; Δz compares simulated and nominal immersion. The assistant explains depth-lock conversion before Apply.

## Clamp order and removal (RC17 rebuilt assets)

The Segments table and PDF keep clamped instruments grouped below their support, from its top to bottom, independently of insertion order. Existing segment numbers and saved attachments remain unchanged. **Unclamp** removes the instrument like **Delete**, preserving the support; Undo restores the original attachment.

![Report rows in physical clamp order](images/clamp-order-report-post-rc17.png)

Actual generated report on a temporary C1 fixture with two additional Microcats: the attachments appear at 471.2, 599.9 and 679.7 m. Shared with the French guide; captured during development of the RC17 rebuild.

Upcoming fix after the RC17 rebuild: Deployment Sheet and simulation-report images use the current component library, even when a saved Preparation contains an old library path. Saved geometry and the preparation scenario remain unchanged.

![Deployment Sheet library images](images/report-library-sheet.png)

![Simulation report library images](images/report-library-report.png)

Actual PDFs rendered offscreen from a temporary C1 fixture and isolated library; the saved preparation deliberately contains an obsolete library path.
