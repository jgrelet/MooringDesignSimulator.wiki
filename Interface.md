# Interface guide

## Design improvements in RC17

These features belong to the development version and have not been distributed yet. The RC16 instructions and screenshots below describe the published version.

| Key | Action |
| --- | --- |
| F1 | Help |
| F2 | Save the active mooring |
| F4 | Add terminals at selected cable ends |
| F5 | Run simulation |
| F6 | Adjust rope lengths |
| F7 | Deployment Sheet |
| F8 | Generate report |

Open **Help > Keyboard shortcuts…** for the configured menu keys and contextual Design selection commands. Commands follow their menu activation conditions. In text fields, Ctrl+A/C/X/V retain their text-editing functions.

![Keyboard shortcuts](images/keyboard-shortcuts-rc17.png)

*Keyboard shortcuts: function keys, menu commands and Design selection.*

Existing Ctrl shortcuts remain available. **Move up / Move down** are also available in the Design context menu, matching the existing buttons.

To equip a sketch, select cables with **Ctrl+click**, select a terminal in the library, then press **F4** or use **Edit > Add rope terminals**. Selected components other than cables are ignored. Ends already equipped with terminals are not duplicated. **Chain + Ring** is an inline assembly: F4 adds a separate connector between it and the cable. Existing end connectors are retained, including the shackle on the anchor side; repeating F4 adds no duplicate. Without a selected terminal, the last selected terminal is reused; without a previous choice, a dialog lists library terminals. At adjacent selected cables, choose **One shared terminal** or **Two terminals**. The terminal type and junction choice are remembered for the session, then forgotten at exit. Cancelling changes nothing; **Undo** reverses the entire group insertion. Clamped instruments stay on their original supports.

**Report** and **File > Print** share the same **Deployment Sheet (F7)** and **Generate report (F8)** actions. Help lists each shortcut once. After grouped F4 insertion, selected cable highlights follow the final grid positions, including after resizing or zooming.

![Selected cable highlights after grouped F4 insertion, before length corrections.](images/f4-selection-aligned-rc17.png)

*Selected cable highlights after grouped F4 insertion, before length corrections.*

![A separate shackle joins Chain + Ring to the nylon; another shackle remains on the anchor side.](images/nylon-end-connectors-rc17.png)

*A separate shackle joins Chain + Ring to the nylon; another shackle remains on the anchor side.*

The **Depth constraint** selector replaces the depth checkbox: **Free** follows the line, **Impose this depth** constrains nominal Design geometry, and **Scientific target** retains an immersion objective under tension for a float or instrument. Selecting a mode applies it immediately. Numeric edits save with **Enter** or when leaving the field; no extra Apply click is required. **Depth constraint** is the sole scientific-target selector; the redundant **Use as scientific target** button is removed. A prepared scientific target can therefore become a nominal imposed depth again. Free mode shows the calculated position read-only.

Clamped instruments show **(clamped)** in Design, the simulation report and the A3 Deployment Sheet.

After a manual length edit, the edited cable is excluded from compensation. Shortening searches for another unlocked cable **above**; lengthening searches **below**, within the same imposed-depth interval. The nearest eligible cable is proposed: its corrected length must stay positive and imposed attachments must fit its support. **Choose another rope** uses the same restrictions. Without a candidate, an error replaces the correction buttons; the entered length is retained. Compensation still requires confirmation and supports Undo/Redo.

![Directional compensation after a length edit](images/directional-correction-rc17.png)

*Development version: #18 stays at 20 m and the proposal adds 134.3 m to #16 above. Offscreen capture of a temporary copy reconstructing the configuration supplied by the maintainer.*

After terminal insertion, successive cable-length corrections retain imposed depths of clamped instruments, including when a correction moves a different cable supporting them. Attachment ratios and support references are updated together: a **900 m** target should not need identical re-entry to clear an orange warning. Free instruments and scientific targets keep their ratios. Positions genuinely outside the support remain flagged.

Synchronization also runs after **F4 with a scientific head reference**, before any rope-length correction is needed, and after other committed Design edits. Imposed nominal targets within their original cable are retained by recalculating attachment ratios; no identical depth re-entry is required. Opening a saved project reconciles valid older attachment geometry in the working copy. Truly out-of-support targets remain flagged; scientific and free attachments retain their ratios.

![Imposed clamp depth retained after corrections](images/scientific-head-clamps-rc17.png)

*After F4 with the head as a scientific target, Microcat #4 remains at 600 m and #13 at 900 m without orange review prompts.*

![Explicit depth constraint selector](images/depth-selector-immediate-rc17.png)

*Development version: the head float is a scientific target; the selected mode is applied immediately.*

![Clamped instrument labels in Design](images/f4-selection-aligned-rc17.png)

*Development version: Microcat is identified by (clamped) without changing its library name.*


> **Use current Design lengths for 'Initial reference'** changes the comparison reference. Leave it unchecked for normal recalculations to retain the saved values. If the saved reference is 100 m and Design is 98 m, unchecked keeps 100 m; checked uses 98 m, before the new calculation. Both choices calculate the same prepared lengths and keep the same immersion targets. Only **Apply** saves the reference change; Cancel retains the saved values. The first preparation automatically uses Design lengths, so the option is disabled then.

> A failed main-line target with no available cable before the next reference produces a **Locked interval** diagnosis. It names both interval endpoints and focuses the first locked eligible cable in the table and Design. Uncheck its staged **Locked** box if it may be adjusted, then recalculate. Changing a cable above that target does not provide an independent length adjustment below it; elastic elongation may require corrections in both intervals even with no current. Locks remain under user control. If the interval only contains cables reserved for seabed-depth adjustment, **Adjustment role** explains the disabled lock control and asks for a role review in Design or another eligible cable instead of suggesting an impossible unlock.

> In **Adjust rope lengths**, a selected cable reaching the numerical minimum while targets remain outside tolerance is highlighted as **Minimum reached**, scrolled into view and selected in Design. The diagnostic names the limiting cable and the next cable that would be selected after checking **Locked** for it. Change the staged locks and recalculate; no changes reach the project before **Apply**. A numerical lower bound is not a validated chain or sling length. The target table retains individual residuals; the message summarizes them.

> **Design** is the editable working geometry. **Design depth** in Segments remains the nominal start depth (or clamped attachment depth) captured from the selected geometry when simulation runs; **Simulated depth** includes stretch and current-induced inclination. A validated Preparation adopts its geometry into Design.

> Component tooltips omit dry mass except for anchors, whose dry mass is used to derive submerged weight. Submerged masses remain available for simulation.

> Clamped instruments always show their numbered names, including free attachments. After a structural edit, attached instruments are numbered immediately after their support, preserving main-line order. Attachment positions and cable lengths are unchanged.

> The simulation toolbar icon shows a mooring with a green launch arrow. The cable-and-ruler **Adjust rope lengths** shortcut sits immediately after it, before **Deployment Sheet** and **Generate report**. It opens the same assistant as **Simulate > Adjust rope lengths…**.

> The read-only notice offers **Cancel** or **Go to Design**. A buoy toolbar shortcut opens **Deployment Sheet**, also available under **File > Print**. Environmental current speeds display three decimals while retaining calculation precision.

> Edit aligns shortcuts on the right; File > Export groups JSON and Mooring Simulator V1; File > Print offers the preparation sheet and Generate report. Global configuration fits its fields and OK/Cancel buttons. New configurations use a 1 m rope marking tail; saved values are preserved.


French version: [Guide de l'interface](Interface-fr).

This guide explains design and comparison workflows for the version documented on [Home](Home). Bold labels match the application. See [Usage](UseApplication) and [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) for other features.

## Constraints: choose what stays imposed

The editor shows the project **Depth reference**: `surface` means positive immersion below the surface; `bottom` means positive height above the seabed, with the field labelled **Height above seabed**. Switching references converts positions when valid bathymetry is available and preserves rope lengths.

| Control or cue | Meaning | How to use it |
| --- | --- | --- |
| **Impose this depth** | Imposes this component's position during conception. | Check to retain a depth or height; uncheck to follow the line and show its calculated position read-only. |
| Padlock after the name in the right-hand column | Imposed position, including clamped instruments. | Identify positions to review before changing bathymetry. |
| **Lock this length**; length with a padlock | Prepared rope or sling length excluded from automatic corrections. | Explicitly unlock before editing its length or mode. |
| `auto` | Provisional length calculated between known positions. | One auto rope per interval; it becomes `fixed` once resolved. |
| `ajustable`; amber length and marker | Rope retaining its adjustment role when anchor depth changes. | One per mooring, above the anchor; locked lengths stay protected. |
| Red **[length undef]** | Missing or unresolved positive length. | Enter a length or complete the constraints before simulation. |

Position constraints are independent. Freeing the head does not free an imposed instrument farther down the line. With fixed lengths and an instrument imposed at 500 m, moving the anchor from 1200 to 1000 m requires a length correction. If both head and instrument positions are free, the line can move up by 200 m, provided it remains within the water column.

An imposed depth is a **design constraint**. Stretch and current-induced inclination can still change simulated immersion; it does not immobilize that component in the water during the physical calculation.

When a span does not close between imposed positions, the editor proposes the required final rope length. **Apply correction to segment …** applies it directly. **Choose another rope** lets you click another eligible rope in the same interval. Corrections are immediate and undoable. Locked ropes, insufficient lengths and ropes outside the interval are refused with an explanation; **Escape** cancels the choice.

nominal Design corrections use a **0.1 m** length step. Residuals up to **0.05 m** are accepted; proposed final lengths are rounded to 0.1 m. A 3 cm discrepancy therefore requires no correction. The immersion tolerance in **Adjust rope lengths** remains independently configurable.

Keep **Apply correction to segment …** for an individual change, or choose **Correct all rope lengths…** to review the complete batch. The preview lists current and corrected lengths at 0.1 m precision. **Apply** commits the whole batch in one Undo/Redo step; **Cancel** leaves the design unchanged. A blocked interval, an invalid attachment or an intervening design edit prevents the complete batch from being applied. Cable locks, imposed depths and the direction of compensation after a manual length edit remain respected. This nominal Design correction is separate from simulation-based **Adjust rope lengths**.

![Individual and global correction buttons in the Component editor.](images/correction-buttons-rc17.png)

Individual and global correction buttons in the Component editor.

![Real offscreen preview on a synthetic design with ten cable intervals. No changes are made before Apply.](images/rope-correction-batch-rc17.png)

Real offscreen preview on a synthetic design with ten cable intervals. No changes are made before Apply.

Incompatible constraints, invalid lengths, unresolved auto ropes, out-of-support clamps and components outside the water column block simulation.

after a component geometry edit, instruments with imposed nominal depths slide along their original support cable to keep their immersion. An information dialog lists each instrument on its own line. **OK** keeps all changes without individual depth revalidation; **Cancel** restores the entire edit, like Undo. Only targets outside the original support produce a warning, with their target and the support depth limits; correct these attachments before simulation. Free attachments and ratios from validated rope preparation retain their separate rules.

## Two levels of tabs

| Level | Contents | What belongs to it |
| --- | --- | --- |
| Mooring tabs above the designer | One mooring or variant per tab. | Its configuration, current profile, selection, undo/redo history and simulations. |
| **Design**, **No current**, **Current 1**, etc. | Editable design and calculations for the active mooring. | A matching simulated plan for each result; simulated plans are read-only. |

**File > New mooring** and **Open mooring** add tabs. Opening an already open file selects its tab. Drag tabs to reorder them; their order and the active tab are restored on restart. Simulations must then be run again.

A saved tab uses the filename; its tooltip shows the full path and internal project name. An asterisk `*` marks unsaved edits. Right-click a tab for **Rename mooring…** or **Duplicate mooring**. Renaming a saved mooring also saves current edits and renames its file in the same directory.

Save and report commands apply to the active mooring. Closing a tab or the application offers to save modified projects; cancelling keeps the project open. **Save As** protects files already open in another tab.

## Replace a component

Right-click a component in **Design**, choose **Replace component type...**, then select a replacement from the library. Only the same component family is offered. This applies to all families and to clamped instruments. The segment keeps its position and constraints; ropes also keep their lengths and compatible clamped instruments. A clamped replacement keeps its support and attachment position. The new component supplies its physical properties and image. An incompatible clamp attachment is refused. Press **Esc** to cancel; the replacement can be undone.

## Duplicate a mooring or reuse part of a line

**Duplicate mooring** creates a complete copy in a new unsaved tab, preserving current profile, constraints, locked ropes, adjustment role and clamped instruments. Simulation results are not copied.

Suggested cruise workflow:

1. Design and save the reference mooring.
2. Duplicate it through **File** or its tab's context menu.
3. Adapt bathymetry, review imposed positions and correct lengths as needed.
4. Save the new mooring in its own file, then simulate its currents.

To transfer part of the line, focus the designer:

| Gesture or shortcut | Action |
| --- | --- |
| **Ctrl+click** a name, depth or segment | Add or remove an individual segment. |
| **Shift+click** | Select a consecutive range. |
| **Ctrl+A** | Select the whole mooring, including clamped instruments. |
| **Ctrl+C / Ctrl+X / Ctrl+V** | Copy / cut / paste the selected group. |
| **Escape** | Cancel group selection and restore the segment active before the group was formed. |

The editor describes the last selected segment, while copy uses the **whole highlighted group**. Shortcuts retain their usual text-editing functions in input fields.

Paste follows **Insert: Before / After**, or inserts into an empty line. A support and its clamped instruments travel together; selecting a clamped instrument includes its support and siblings. Lengths, locks, constraints and ratios are preserved. Positions are converted between surface/bottom references or different bathymetries to preserve physical immersion: review them for the new mooring.

Paste refuses a second `ajustable` rope or several `auto` ropes in one interval. Cut and paste can be undone independently in the source and destination projects.

In **Design**, **Edit > Unlock instruments** releases all instrument depth constraints, including clamped instruments, while retaining their attachments and ratios. **Edit > Unlock rope lengths** removes the length locks without changing fixed lengths or modes. Each action is undone in one step with **Undo**; results become outdated and must be recalculated. The actions are disabled in simulated plans and when no relevant lock exists.

When copying or cutting an **Anchors** component, its source deployment depth and position-review metadata are omitted; ballast mass and equipment characteristics are kept. Set or check the anchor position for the destination design instead of inheriting the source seabed constraint.

## Compare no current and several current profiles

**No current** is the static zero-current reference. A calculation with a defined current profile adds **Current 1**; subsequent profiles get their own numbered, closable tabs.

1. Simulate the active mooring: progress identifies the no-current and current passes.
2. Select **No current**: the left-hand plan shows simulated positions for that reference.
3. Select **Current 1**: its plan shows positions computed under that current; explore its tables and charts.
4. Use **Set new environmental conditions**, beside **Undock results**, to enter or load another profile. Accepting a modified profile calculates it in a new tab; an unchanged profile creates no duplicate.
5. Return to **Design** to edit the mooring. Design changes invalidate results and close obsolete current comparisons.

Immediately right of **Display** in a read-only plan, choose **ΔZ (m)** **Length stretched (m)**, or **Length stretched (%)**. Labels keep the nominal length and add the absolute immersion change (**20.0 m / ΔZ: 1.4 m**), stretched rope length (**20.0 m / LS: 20.8 m**), or stretch percentage (**20.0 m / LS: 4.0 %**). **LS** abbreviates **Length stretched**; the two stretch values are displayed separately. Values use one decimal place; unavailable values are omitted. ΔZ measures vertical displacement from conception, including stretch and inclination effects, rather than the rope’s own elongation. The table retains its signed Δz value. Design labels are unchanged.

**Undock results** moves the reference and current tabs together into a separate window. Selecting a tab there still displays its matching plan. **Dock results** or closing the window restores the whole set. Switching moorings reintegrates the previous mooring's detached results.

When results are outdated, click **Run simulation** below the warning on any result page to rerun the current mooring with its current environmental settings. This uses the same action as the toolbar and menu.

Switching between **No current** and **Current** tabs retains the selected result page and chart, including in the detached window, so you can compare the same information directly. A right-click or editing gesture on a simulated component reminds you to return to **Design**.

**Mooring Profile** follows the geometry of the solver pieces. Float and instrument markers, including instruments clamped inside a rope, lie on this line in the charts and reports.

In **Mooring Profile**, a main-line float or instrument marker uses the segment-start depth shown in **Simulated depth**; a clamped instrument uses its attachment depth. Hover details avoid instrument labels by choosing the available side or moving vertically, and show coordinates to one decimal place. Intermediate rope points show the local solver-piece depth along the curve, rather than the start of the entire rope.

### Connect the diagram, tables and charts

- **Segments** distinguishes **Design depth** and **Simulated depth** at the segment start or clamped attachment. Both use the project's reference and display one decimal place.
- **Δz** is the immersion change at that same point: positive downward, negative upward, independently of the display reference. Stretch can change immersion even without current.
- **Vertical distance from top** is a cumulative vertical projection, distinct from Δz.
- Click **Segments** or **Breaking strength** to focus the matching component in Design. Chart hover shows values and highlights the corresponding segment; **Current Profile** shows speed/depth without selecting a segment.
- **Mooring Profile** helps track instruments, depths and Δz. **Static Tension**, **Launch Tension**, **Launch Speed** and **Segment Angle** support further analysis; **Summary** also reports convergence and selected or recommended anchor masses.
- **Rupture recovery** compares recovery following terminal breakage, with or without ballast release, and identifies affected equipment and buoyancy deficits. Terminal selection is synchronized with Design.

Launch traction and **Max structural anchor wet** account for buoyancy adding to drag during descent, while downward wet weight reduces traction. **Launch Tension (%)** is a percentage of breaking strength during deployment, including in **No current**; it is distinct from static utilization and rope stretch. Rerun older simulations before comparing results. Values may differ from V1, whose launch assumptions and rope-drag preparation differ. The structural anchor limit remains a steady-descent model estimate, not an operational ballast recommendation; also check the simulated transient launch maxima against component breaking loads.

## Display, reports and preparation

Switching between Design, No current, Current and Preparation restores the current segment in the diagram and the matching table row, including clamped instruments and detached results. Returning to Design scrolls the selected segment into view without discarding a multiple selection.

The last zoom chosen with the slider or numeric field is shared by Design, No current, Current and Preparation views of the current mooring. Recalculated plans and detached results retain that zoom; other open moorings keep their own zoom.

- **Display columns**: choose **1 column** or **2 columns** in Design; the choice persists across restarts.

The last Display choice is shared by Design, No current, Current and Preparation views of the current mooring, including detached results, and survives recalculation. Other open moorings keep their own displayed mode.

- Context menu: replace any component, including a clamped instrument, with a component from the same library family; compatible positions, constraints and attachments are preserved.
- Validate text fields with **Enter**; **Apply changes** is enabled for pending edits. Tooltips explain units and references; a wait cursor accompanies processing.
- **Report > Generate report** opens the embedded preview with **Save PDF…** and **Print…**. The report lists open current profiles as depth/speed tables.
- **File > Print > Deployment Sheet…** creates an A3 sheet before simulation, with instrument names and library-defined S/N fields.
- V1 import/export includes compatibility checks; verify component names in the V1 library to avoid silent omissions when importing into V1.

See [Usage](UseApplication) for detailed settings and [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) for the history.

## cache and session recovery

**Configuration > Clean cache…** shows the number and size of unused temporary files and asks for confirmation. Open moorings, their undo/redo history, saved files, configuration, logs and referenced session-recovery copies are kept. Unreferenced older recovery copies may contain unsaved work and will be permanently removed if you confirm. Close other instances, including older versions. Locked or inaccessible files are reported.

Normal shutdown removes temporary histories and saved-mooring working copies; files needed for unsaved session recovery are retained. On Windows, configuration lives in `AppData/Local/mooringDesignSimulator`, working databases in `cache`, and logs in `Log`. Settings and sessions from the previous directory remain readable. On shutdown, old settings and logs are archived under Log/legacy-storage; the duplicated old directory is removed only when empty. Unknown files and recovery databases are kept. Logs retain rotation at 5 MB per file with five backups. Recovery warnings distinguish missing files from load failures; use **Help > View Logs** and reopen the original project file.

New configurations leave the project author blank; enter it through **Configuration > Define project**.

![Cache cleanup](images/cache-cleanup-unreleased.png)

segment selection is reciprocal between Segments and Design or the active simulated plan, without switching tabs; the entire selected table row is bold. Right-click eligible instruments/fixed cables in Design for Lock/Unlock with Undo/Redo; locked cable lengths retain a padlock with normal text colour.

## move a component directly

In **Design**, drag a main-line component by its image or name and release it at the blue insertion line. The pointer position determines the move boundary, independently of **After | Before**, which still controls additions from the library. Hold near the top or bottom edge to scroll a long mooring; both diagram columns accept moves.

A support travels with its clamped instruments. Their support relationships and requested immersions are retained; the usual attachment confirmation appears when geometry changes, and cancelling restores the previous design. A clamped instrument cannot be detached or reassigned by this gesture. The moved component stays selected. **Undo/Redo** handles the whole move in one step and results become outdated. Simulated plans remain read-only.

Choose **Depth constraint > Scientific target** to adopt the displayed depth immediately. Numeric edits save with Enter or on leaving the field; **Adjust rope lengths** also commits any pending target before opening preparation.

Drag the Design, No current, Current and Preparation tabs to reorder them. Result tabs can also be reordered in the detached window. New Current scenarios appear before Preparation. Only additional Current scenarios have a close button: Design and No current are base views, and Preparation stays linked to the saved preparation. The chosen order is kept while docking results and refreshing Preparation; it is not saved when reopening the project.

## Distance display and locking the current position

Mooring lengths, depths and attachment distances display **one decimal place** in the editor, messages, results and preparation tables. Calculations and saved values retain full precision. Choosing **Impose this depth** on an unchanged calculated position locks its exact value: it moves neither the instrument nor downstream clamps. An explicitly edited value remains a genuine geometry change and may require confirmation of attachment moves.

![Design with unchanged clamps](images/current-depth-lock-rc17.png)

The ADCP depth is locked without moving the 600/900 m clamps; the exact 774.842 m position is displayed as 774.8 m. Lengths and depths in results use one decimal place.

![Segments](images/results-one-decimal-rc17.png)

## Context actions on a selection

Select several segments with **Ctrl**, then right-click one of them. The context actions **Flip vertically**, **Visual scale...** and **Replace component type...** use the group. Flip toggles each reversible selected component; other selected components are ignored. Visual scale applies one value only to the selected segments, even for a single selection. Replacement requires one category. Choose one replacement from that category; the entire group is validated before applying. Cable lengths, locks, scientific targets and compatible clamp attachments are retained. Cancel/Esc changes nothing; each group action has one Undo/Redo step. **Insert selected component** is grouped with **Delete segment**.

![Context menu for selected reversible components](images/mixed-selection-menu-rc17.png)

![Replace component](images/group-replacement-rc17.png)

The mixed selection keeps Copy/Cut/Paste and Delete available; category-specific actions and actions requiring a single segment are disabled. The replacement banner shows two ADCPs selected and only Instruments available in the library.

Lock/Unlock applies to all selected cables or instruments. When lock states differ, choose Lock or Unlock for the whole selection; Cancel changes nothing. Cable lengths and existing scientific targets retain their full precision. Each group constraint edit has one Undo/Redo step. For mixed categories, Flip, Visual scale and Replace component are disabled; Lock/Unlock requires one category too. Copy/Cut/Paste retain their usual availability. Insert is disabled for multiple selections. Move up/down, Clamp and Unclamp are also disabled for multiple selections. Delete removes the selected group with one Undo/Redo step; removing unselected attached components requires confirmation. Deleting selected clamped instruments alone retains their unselected supports.

![Lock / Unlock](images/group-lock-menu-rc17.png)

Mixed cable lock states offer an explicit Lock/Unlock choice for the selection.

Upcoming fixes after RC17: Preparation resolves component images from the loaded library even when its saved snapshot contains an old path. In Segments, the preparation target table and the PDF, clamped instruments are grouped below their support from top to bottom; original segment numbers are retained. Unclamp removes the clamped instrument like Delete, leaving its support intact; Undo restores the instrument and its attachment.

![Preparation with component images](images/preparation-images-post-rc17.png)

![Physically ordered clamp rows](images/clamp-order-post-rc17.png)

Upcoming fixes after RC17, captured from real offscreen widgets using a temporary C1 fixture copy and an isolated library. Two additional Microcats were inserted in reverse position order: the table lists #42, #4 and #41 from top to bottom while preserving their numbers. Free instruments retain no scientific target. The snapshot deliberately carries an obsolete library path; component images resolve from the loaded library. Its recalculation status remains visible.

Upcoming after RC17: Selecting a clamped instrument in Design or from a Segments table highlights its entire row with the same blue frame as a standard segment and scrolls to its position. Select the carrier itself to highlight the entire support.

![Clamp focus](images/clamp-focus-post-rc17.png)

Offscreen synthetic example: the lower clamped sensor has a full-width blue selection frame; the carrier remains unhighlighted.
