# Advanced features

[Français](Interface-fr) · [How to use](UseApplication) · [What’s new](Whats-new)

This guide groups settings and diagnostics used after the first steps. Physical conventions and equations are explained in [Modelisation](Modelisation) and the [V1/V2 comparison](Evolutions).

## Jump to a task

- [Constraints and corrections](#constraints-and-corrections)
- [Current profiles and scenarios](#environmental-current-profile)
- [Solver settings and tables](#solver-settings-and-reading-results)
- [Adjust rope lengths](#adjust-rope-lengths)
- [Counter calibration](#rope-counter-calibration)
- [Reports and Deployment Sheet](#reports-and-deployment-sheet)
- [Cache and recovery](#cache-and-session-recovery)

## Solver engine

**Configuration > Set global configuration > Simulation engine** selects **Python** (the default reference) or **Rust (experimental)**. Distributed binaries include the native engine; no Rust installation is needed. The application remembers this choice outside project files. It applies to simulations, report calculations and rope-length preparation, with unchanged discretization and numerical precision. Choose Python to compare results or return to the reference engine. This is distinct from the standalone Rust interface.

An unavailable or incompatible native extension produces an explicit error; a failed native calculation never switches silently to Python.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/solver-engine.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/solver-engine.png" alt="Simulation engine" width="620"></a></p>
<p align="center"><em>Global configuration with the optional Rust numerical engine selected.</em></p>

**Help > About** identifies the selected engine and the installed Rust extension, including its version, build compiler and target platform. These values describe the embedded extension, independently of any Rust toolchain on the computer. Unavailable native support is stated explicitly.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/about-runtime.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/about-runtime.png" alt="Help About native solver information" width="440"></a></p>
<p align="center"><em>Help > About with the selected solver and the embedded native build.</em></p>

## Constraints and corrections

The editor shows the project **Depth reference**: `surface` means positive immersion below the surface; `bottom` means positive height above the seabed, with the field labelled **Height above seabed**. Switching references converts positions when valid bathymetry is available and preserves rope lengths.

| Control or cue | Meaning | How to use it |
| --- | --- | --- |
| **Impose this depth** | Imposes this component's position during conception. | Choose this mode in Depth constraint; Free follows the line and Scientific target retains an immersion objective. |
| Padlock after the name in the right-hand column | Imposed position, including clamped instruments. | Identify positions to review before changing bathymetry. |
| **Lock this length**; length with a padlock | Prepared rope or sling length excluded from automatic corrections. | Explicitly unlock before editing its length or mode. |
| `auto` | Provisional length calculated between known positions. | One auto rope per interval; it becomes `fixed` once resolved. |
| `ajustable`; amber length and marker | Rope retaining its adjustment role when anchor depth changes. | One per mooring, above the anchor; locked lengths stay protected. |
| Red **[length undef]** | Missing or unresolved positive length. | Enter a length or complete the constraints before simulation. |

Position constraints are independent. Freeing the head does not free an imposed instrument farther down the line. With fixed lengths and an instrument imposed at 500 m, moving the anchor from 1200 to 1000 m requires a length correction. If both head and instrument positions are free, the line can move up by 200 m, provided it remains within the water column.

An imposed depth is a **design constraint**. Stretch and current-induced inclination can still change simulated immersion; it does not immobilize that component in the water during the physical calculation.

When a span does not close between imposed positions, the editor proposes the required final rope length. **Apply correction to segment …** applies it directly. **Choose another rope** lets you click another eligible rope in the same interval. Corrections are immediate and undoable. Locked ropes, insufficient lengths and ropes outside the interval are refused with an explanation; **Escape** cancels the choice.

Nominal Design corrections use a **0.1 m** length step. Residuals up to **0.05 m** are accepted; proposed final lengths are rounded to 0.1 m. A 3 cm discrepancy therefore requires no correction. The immersion tolerance in **Adjust rope lengths** remains independently configurable.

Keep **Apply correction to segment …** for an individual change, or choose **Correct all rope lengths…** to review the complete batch. The preview lists current and corrected lengths at 0.1 m precision. **Apply** commits the whole batch in one Undo/Redo step; **Cancel** leaves the design unchanged. A blocked interval, an invalid attachment or an intervening design edit prevents the complete batch from being applied. Cable locks, imposed depths and the direction of compensation after a manual length edit remain respected. This nominal Design correction is separate from simulation-based **Adjust rope lengths**.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/correction-buttons-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/correction-buttons-rc17.png" alt="Individual and global correction buttons in the Component editor." width="280"></a>
</p>
<p align="center"><em>Individual and global correction buttons in the Component editor.</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-correction-batch-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-correction-batch-rc17.png" alt="Preview of ten proposed corrections; no changes before Apply." width="820"></a>
</p>
<p align="center"><em>Preview of ten proposed corrections; no changes before Apply.</em></p>

Preview of ten proposed corrections; no changes before Apply.

Incompatible constraints, invalid lengths, unresolved auto ropes, out-of-support clamps and components outside the water column block simulation.

after a component geometry edit, instruments with imposed nominal depths slide along their original support cable to keep their immersion. An information dialog lists each instrument on its own line. **OK** keeps all changes without individual depth revalidation; **Cancel** restores the entire edit, like Undo. Only targets outside the original support produce a warning, with their target and the support depth limits; correct these attachments before simulation. Free attachments and ratios from validated rope preparation retain their separate rules.

After a manual length change, the edited cable is excluded from compensation: shortening searches above, lengthening below, for an unlocked cable in the same constrained interval. The proposal retains a positive length and imposed attachments within their support. Without an eligible cable, an error explains the blockage; the entered value is retained.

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

## Solver settings and reading results

**Simulation max rope piece (m)** controls cable discretisation, with a 50 m default. Saved settings are retained. Compare 50, 25 and 10 m until relevant depths and tensions stabilise; smaller pieces increase calculation time. **Summary** shows the value used and **Static convergence** reports convergence. Also check **Launch end**, which describes the actual end of the launch calculation.

**Selected anchor dry** is the chosen dry mass; **Selected anchor wet** is its submerged mass. Static and deployment minima, recommendation and structural limit are different results. The recommendation does not replace a seabed-holding study. The practical anchor guideline generally doubles the recommended dry mass, up to approximately 1.5 t of chosen ballast after doubling; above this, adapt ballast to equipment and verify breaking-load limits. This additional margin is not automatically applied by the calculation.

Lengths and distances display one decimal without rounding calculation data. Adding displayed nominal lengths may differ from a simulated position: the latter uses exact values, elongation and inclination. Clamped instruments do not add main-line length.

### Segments table columns

| Column | Meaning |
| --- | --- |
| Component | Project component; clamped instruments are grouped below their support in attachment order. |
| Static length (m) | Nominal length before elastic elongation; split cable lengths are combined. |
| Design depth (m) | Nominal segment-start or attachment position in the selected reference. |
| Simulated depth (m) | Simulated position of the same point after stretch and inclination. |
| Δz (m) | Simulated minus nominal immersion at start or attachment; positive downwards, even in bottom reference. |
| Tension (Kp) | Static tension, maximum across grouped pieces; 1 Kp = 9.81 N. |
| Angle (deg) | Signed inclination from vertical, length-weighted for cables; not applicable to the grounded anchor. |
| Dx (m) | Non-negative horizontal distance from the mooring bottom at the lower end; not shown here for clamps. |
| Vertical distance from top (m) | Cumulative vertical distance from the mooring top to the segment lower end; for a clamp, the associated support-piece value. |
| Backup buoy (kg) | Net buoyancy from this component down to the last release, including clamps. |
| Weight (kg) | Signed submerged mass, positive downwards; support totals include clamps. |
| Launch tension (%) | Launch tension as a percentage of breaking strength. |
| Length stretched (m) | Length under tension with elongation as a percentage. |

A dash means unavailable or not applicable. Cable marking is local to its cable; it is distinct from **Vertical distance from top**. Immersion change **Δz** is a different quantity again.

## Adjust rope lengths

After validating the design and its static simulation, choose **Simulate > Adjust rope lengths…**. Select **No current** (default) or a current profile. Instrument immersion targets remain locked. Clamped instruments slide along their original cable support to reach their scientific immersion; neither their old ratio nor their distance from the upper end is fixed.

After **Apply**, all floats and instruments with a depth lock (including the head float and clamped instruments) become blue **Scientific target** objectives. Existing scientific targets remain targets. Free instruments remain free; a free head used only as a calculation reference is not converted. The anchor retains its imposed depth. Cable length locks are separate and do not create scientific targets.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/adjust-target-conversion-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/adjust-target-conversion-rc17.png" alt="Length adjustment and depth-lock conversion" width="900"></a>
</p>
<p align="center"><em>Length adjustment and depth-lock conversion</em></p>

1. Review the cable locks and select **Calculate / Recalculate**. The first eligible unlocked rope from the top of each interval between main-line targets is used; adjusted ropes are excluded. Remaining auto lengths are resolved before the trials.
2. Red target rows show where the requested immersions cannot be reached. Stage a rope unlock and calculate again. Locking another cable lets the assistant select the next eligible one. Instruments are never unlocked. A clamp cannot leave its original support, and rope lengths must stay positive.
3. Review the corrected lengths and immersion residuals. **Apply** requires every scientific target within the selected tolerance, after rounding rope lengths to the selected step. Each trial recalculates the whole static equilibrium (up to 50 iterations); changing one length can affect several immersions.

Trials and staged locks do not alter the project. **Cancel**, including calculation cancellation, changes nothing. Apply adopts validated preparation as the editable working base, as described below.

Apply adopts the validated cable lengths, clamp positions and staged rope locks in Design as the new editable working base, preserving scientific targets and instrument depth constraints. The read-only Preparation tab retains the prepared lengths and calculated immersions under tension in its saved scenario. Double-click that tab to rename it. The comparison tables retain scientific targets, achieved immersions and residuals for the saved scenario. SQLite and JSON preserve the working design and preparation evidence. Undo/Redo restores the complete previous/next geometry, preparation and name in one step. Editing Design retains the saved preparation but marks it as needing recalculation. Reopen Adjust rope lengths to replace it with a newly validated preparation.

Editing a scientific immersion target keeps it valid and shows its new value beside a blue lock in the designer. Choose Adjust rope lengths to review a new preparation. Calculated positions remain separate from targets; cable lengths and clamp positions remain unchanged until a proposal is validated.

All instruments appear in the immersion table, including instruments without an imposed depth; Target and Residual are blank for these free instruments. The head reference is retained separately. The drawing and Achieved values use the same recalculated equilibrium in the saved scenario, including elongation. Selecting a cable or instrument in a table focuses its drawing; selecting it in the drawing selects and scrolls its table row. The segment status bar follows this selection, including with detached results.

### Reading the preparation comparison

**Target** is the requested immersion. **Before correction** is the actual simulation of the existing design; **After correction** is the simulation of the proposal. Both use the selected scenario. Target and After should agree within the selected tolerance. The head's initial design immersion is retained as a reference even when it is not depth-locked: moving clamps alone must not hide stretch of the whole line. This reference persists across later preparations without locking the head or unlocking instruments.

**Design length** and **Prepared length** show the cable lengths before and after correction; **Change** and the total below show how much to remove or add. Changing locks or scenario clears the previous proposal. The compact progress window is displayed at 0% before calculation; most of its range is reserved for the complete simulation validation, and it reaches 100% only at completion.

If **Apply** is unavailable, read the reason below the tables: a component outside the water column, an immersion residual, or a convergence failure. In surface reference, the imposed anchor depth defines the seabed for preparation validation, matching ordinary design validation; a different stored bathymetry must not falsely reject an otherwise valid proposal.

**Project current** means the environmental settings saved in the project. **Current N** means the profile stored with that open simulation. Identical profiles share one choice, labelled with both sources; **No current** remains the default.

Leave **Use current Design lengths for 'Initial reference'** unchecked to preserve the initial lengths in comparison tables. It is disabled before the first preparation. On a later cruise, checking it makes Apply replace that length reference with the current design lengths. Scientific immersion targets and the retained head reference do not change.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-unreleased.png" alt="Overall preparation progress" width="434"></a>
</p>
<p align="center"><em>Overall preparation progress</em></p>

The calculation window appears at zero before processing.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-zero-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-preparation-progress-zero-unreleased.png" alt="Preparation progress at zero" width="434"></a>
</p>
<p align="center"><em>Preparation progress at zero</em></p>

**Length step (m)** controls cable rounding and **Immersion tolerance (m)** controls the maximum absolute immersion error after rounding. Both default to **0.1 m (10 cm)**. Calculate saves these choices across projects and restarts; editing either field clears the previous proposal and requires recalculation. The cruise reference checkbox remains an explicit, unsaved choice. The PDF captions report the values actually used.

After valid preparation, the **Deployment Sheet** displays the achieved immersions of the saved preparation scenario with the corrected cable lengths, rather than the nominal depths before stretch. This is independent of the active simulation tab. Choose Design for a nominal sheet. A stale Preparation cannot be selected for export until recalculated.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-library-sheet.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-library-sheet.png" alt="Deployment Sheet with prepared immersions" width="900"></a>
</p>
<p align="center"><em>Deployment Sheet with prepared immersions</em></p>

Validating a preparation recalculates **No current** and all open **Current** scenarios using the prepared cable lengths and clamp positions. Each Current tab retains its own current profile. Tables, charts and simulated plans use that same saved geometry; **Source** identifies it above the results. Design adopts those prepared lengths and clamp positions as the new editable working base. Scientific targets and initial-length comparisons are retained. Adopted lengths are unstretched; elastic elongation is calculated only in simulation. Subsequent simulations use the valid Preparation; without one they use Design. Design depth and Δz refer to the nominal geometry of the displayed source. Current-induced inclination can move instruments away from their scientific targets. If recalculation fails, outdated results are cleared while the saved preparation is retained.

### Diagnostics

A failed main-line target with no available cable before the next reference produces a **Locked interval** diagnosis. It names both interval endpoints and focuses the first locked eligible cable in the table and Design. Uncheck its staged **Locked** box if it may be adjusted, then recalculate. Changing a cable above that target does not provide an independent length adjustment below it; elastic elongation may require corrections in both intervals even with no current. Locks remain under user control. If the interval only contains cables reserved for seabed-depth adjustment, **Adjustment role** explains the disabled lock control and asks for a role review in Design or another eligible cable instead of suggesting an impossible unlock.

In **Adjust rope lengths**, a selected cable reaching the numerical minimum while targets remain outside tolerance is highlighted as **Minimum reached**, scrolled into view and selected in Design. The diagnostic names the limiting cable and the next cable that would be selected after checking **Locked** for it. Change the staged locks and recalculate; no changes reach the project before **Apply**. A numerical lower bound is not a validated chain or sling length. The target table retains individual residuals; the message summarizes them.

After rounding to the requested step, the search tries neighbouring combinations if a target exceeds tolerance; each trial recalculates the complete equilibrium. Locks, original supports and the requested tolerance are retained. Do not bypass an inadmissible result by increasing tolerance.

## Rope counter calibration

Open **Configuration > Rope counter calibration…**, or **Edit measurement profiles…** in global configuration. Calibration affects workshop measurements and PDF markings; it changes neither physical cable lengths, elongation calculations nor scientific targets.

- For one common correction, edit **Default (unassigned)**: its value is applied to every profile.
- For individual corrections, edit a named profile: Default returns to 0% and every other correction must be entered explicitly, including 0%, before **OK**. **Enter** commits a field without closing the dialog.
- **Add profile** adds a measurement profile. Name it, then associate it with exact cable references in **Cable assignments**; no material is guessed from its name and the Excel library is unchanged.
- **Load saved calibration** replaces the draft with the saved reusable calibration. **OK** saves this project's copy and templates for new projects; other projects retain their own copy. **Cancel** discards the draft.

$`L_{\mathrm{counter}}=L_{\mathrm{Design}}\,k`$, where $`k`$ is the counter-calibration ratio. For example, −2.5% is 0.9750: a 100 m cable gives a 97.5 m counter reading. Marking distances from the top and bottom use the same ratio; the marking tail remains separate.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-profiles.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-profiles.png" alt="Counter measurement profiles" width="870"></a>
</p>
<p align="center"><em>Counter measurement profiles</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-assignments.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-assignments.png" alt="Explicit cable-to-profile assignments" width="870"></a>
</p>
<p align="center"><em>Explicit cable-to-profile assignments</em></p>

See also [Modelisation: counter calibration](Modelisation#counter-calibration-by-cable-type).

## Reports and Deployment Sheet

The diagram uses the clamp-distance reference selected in Design when the document is opened: FT means From Top and FB means From Bottom. Exports spell out the reference. Changing the Deployment Sheet column layout keeps this choice.

Summary opens in Standard mode: recommended and selected dry anchor masses, maximum launch tension, convergence status and launch end. Select Advanced to reveal the remaining results and convergence details, with each convergence diagnostic on a separate line. Anchor load resultant, Vertical anchor load and Horizontal anchor load are forces in newtons; the components are magnitudes above the anchor, without a seabed holding margin. The PDF always shows Standard first, then complementary Advanced results without repeating Standard values.

The anchor load resultant and both components are available with either simulation engine. Recompute the scenario after updating the application.

Advanced is shared by No current and every Current tab; new scenarios inherit this choice.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/summary-standard.png" width="1000" alt="Summary standard"/></p>
<p align="center"><em>Standard summary and access to Advanced results.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/summary-advanced.png" width="1000" alt="Summary advanced"/></p>
<p align="center"><em>Anchor loads and diagnostics in Advanced.</em></p>

**Report > Generate report** and **Deployment Sheet**, also available under **File > Print**, open a preview with **Save PDF…** and **Print…**. Select at least one report chapter; accepted choices are remembered across projects and restarts. Cancel leaves preferences unchanged. The left-hand Contents sidebar navigates the document and is not printed; the PDF retains bookmarks.

The first page of both documents has nine fillable field-work fields: latitude and longitude for target, final and triangulated positions, date, time and operator. Fill them in a compatible PDF reader after saving; the preview does not edit them. A3 S/N boxes come only from library `serial_number_labels`: `RBR|Microcat` creates two boxes; an empty field creates none.

**Diagram source** determines geometry; there is no independent elongation checkbox.

| Source | Diagram and calculation |
| --- | --- |
| **Design** | Nominal diagram without elongation; the A3 sheet needs no simulation. In the next update, report result chapters use the project current including elastic elongation, as in simulation and may differ from the diagram through inclination. |
| **Preparation** | Prepared unstretched lengths and saved attachments; equilibrium recalculated in the saved scenario with elongation. Immersions belong to that scenario, independently of the active simulation tab. |

A valid Preparation is offered by default, with its scenario identified in the list. Select Design explicitly for the current working geometry. Stale preparation remains inspectable but requires recalculation before export. Export changes neither Design nor saved preparation. The report cover and A3 footer identify source, geometry and scenario.

Both documents use images from the loaded library, even when preparation retains an old library path. Saved geometry and scenario remain unchanged.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-source-and-chapters.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-source-and-chapters.png" alt="Report source determines the geometry; there is no separate elongation checkbox." width="470"></a>
</p>
<p align="center"><em>Report source determines the geometry; there is no separate elongation checkbox.</em></p>

### Report figures, profiles and pagination

**Mooring Figure** follows the selected source: nominal positions for Design, or the saved scenario’s simulated immersions for Preparation. Depths refer to upper ends of main-line components and clamp attachment points. Component proportions and prepared cable lengths are preserved. **Charts** includes **Mooring Profile** for each distinct open scenario, plus **Current Profile** for each nonzero current. Captions identify No current and Current profile N; duplicate profiles are omitted. Backup Profile, Launch Tension and Launch Speed correspond to the primary reported simulation.

The preparation validation caption appears only on page 1 of the report and the **Deployment Sheet**. Later sheet pages reuse the space of the fieldwork header and preparation caption without changing the component scale or splitting support groups. In **Summary**, a page break separates rope preparation from **Standard**, followed by complementary **Advanced** results.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-prepared-immersions-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-prepared-immersions-unreleased.png" alt="Simulated report figure" width="900"></a>
</p>
<p align="center"><em>Simulated report figure</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-current-charts-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-current-charts-unreleased.png" alt="Mooring and current profiles" width="900"></a>
</p>
<p align="center"><em>Mooring and current profiles</em></p>

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-continuation-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-continuation-unreleased.png" alt="Deployment Sheet continuation page" width="900"></a>
</p>
<p align="center"><em>Deployment Sheet continuation page</em></p>

The **Environmental current profiles** chapter lists the non-zero profiles used by the reported simulations. When none is defined, it explicitly states **No current** rather than leaving the chapter empty.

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

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-segment-legend-rc17.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/report-segment-legend-rc17.png" alt="Segments and column legend" width="893"></a>
</p>
<p align="center"><em>Segments and column legend</em></p>

## Cache and session recovery

**Configuration > Clean cache…** shows the number and size of unused temporary files and asks for confirmation. Open moorings, their undo/redo history, saved files, configuration, logs and referenced session-recovery copies are kept. Unreferenced older recovery copies may contain unsaved work and will be permanently removed if you confirm. Close other instances, including older versions. Locked or inaccessible files are reported.

Normal shutdown removes temporary histories and saved-mooring working copies; files needed for unsaved session recovery are retained. On Windows, configuration lives in `AppData/Local/mooringDesignSimulator`, working databases in `cache`, and logs in `Log`. Settings and sessions from the previous directory remain readable. Logs retain rotation at 5 MB per file with five backups. Recovery warnings distinguish missing files from load failures; use **Help > View Logs** and reopen the original project file.

New configurations leave the project author blank; enter it through **Configuration > Define project**.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/cache-cleanup-unreleased.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/cache-cleanup-unreleased.png" alt="Cache cleanup" width="400"></a>
</p>
<p align="center"><em>Cache cleanup</em></p>

On shutdown, old settings and logs are archived under Log/legacy-storage; the duplicated old directory is removed only when empty. Unknown files and recovery databases are kept.

<!-- wiki-navigation -->

---

[← Previous : How to use](UseApplication) · [Contents](Home#choose-a-guide) · [Next : Modelisation →](Modelisation)
