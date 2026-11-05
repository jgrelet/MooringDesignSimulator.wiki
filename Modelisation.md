# Modelisation

> **Since RC12**: the default tail margin is 1 m for new configurations. Saved values are preserved; the 2.6 m descriptions below concern RC11.


French version: [Modélisation](Modelisation-fr).

## Functional scope

`Mooring Simulator v2` is designed for static oceanographic mooring design and analysis.

Define components, lengths and design positions, then compare the simulated geometry without current and under the required current profiles. Check tensions, anchor guidance and recovery indicators before preparing a report.

## Main concepts

### Project model

The editable project stores:

- project metadata
- the mooring segments in line order
- copied component properties
- environmental current points

Projects are persisted in SQLite rather than in the old text-first flow.

### Segment categories

The library and workspace distinguish categories such as:

- ropes
- instruments
- floats
- releases
- terminals
- anchors

Some segments are discrete components, while ropes and cables carry a length and can support clamp operations depending on their properties.

### Depth conventions

- `surface`: immersion positive downward from the surface.
- `bottom`: height positive above the seabed; with water depth H, height h corresponds to immersion H − h.
- Switching references converts positions with valid bathymetry, without changing lengths.
- **Design depth** and **Simulated depth** describe the same point: a segment's upper end or a clamped instrument's attachment, before and after simulation.
- **Δz** is immersion change at that point: positive downward, negative upward, including in `bottom` reference. Cumulative vertical distance from the head is a different quantity.

### Lengths and design constraints

- `fixed`: known length. **Lock this length** protects prepared lengths from automatic corrections.
- `auto`: provisional length; one auto rope can be resolved between two known positions. Separate intervals may each contain one. A resolved length becomes `fixed`.
- `ajustable`: one rope above the anchor retains its role of adapting to anchor depth, after simulation and saving.
- `none`: no editable length.

**Impose this depth** maintains a position during design. Each constraint is independent; it does not immobilize the component under simulated current. A free position follows the line. Resolve inconsistencies before simulation; see the [interface guide](Interface).

### Clamped instruments

An instrument can be attached to a support segment when:

- the support allows clamping
- the instrument is clampable

Clamp placement can be represented through:

- a `target_depth_m`
- a `clamp_ratio`

The UI keeps these values synchronized for editable segments.

### Rope marking

For each instrument clamped on a rope or cable segment, the design view and the PDF report show:

- the target depth;
- the marking distance from the top of the support segment (value in parentheses in the design view);
- the distance from the bottom in the dedicated PDF table.

Marking **restarts on every new rope segment**: distances are local to the support piece, not accumulated along the main line.

When the **first** instrument on a segment sits near its upper end, the software does not use the exact mechanical end (splice, shackle, termination hardware) as the measurement origin. It applies a **configurable tail margin, 2.6 m by default**, inherited from V1 and common workshop practice: the reference is shifted from this length below the rope top, leaving an operational tail length before the first attachment point. Clamps lower on the same segment still use a geometric distance from the actual segment top.

## Discretisation and calculation accuracy

Long ropes are divided for calculation without multiplying design components. **Simulation max rope piece (m)** defaults to 50 m; saved settings are preserved. Compare 50, 25 and 10 m to check stability of relevant depths and tensions. Shorter pieces increase calculation time. **Summary** reports the value used and convergence status.

The calculation accounts for stretch and inclination under current. Simulated geometry can therefore differ from the design, including without current. Launch and recovery models are estimates associated with the static solver, not a complete dynamic simulation.

## Current output families

The current model supports:

- mooring geometry profile
- static tensions
- launch tensions
- launch speed
- backup profile
- recovery indicators
- inventory aggregation
- rope marking extraction

## Important limitation

The application currently implements a static solver and associated operational indicators. It is not a full dynamic time-domain mooring simulator.

Simulation summary now exposes anchor guidance for deployment:

- **Min static anchor** — minimum wet weight to hold the line under current
- **Min deployment anchor** — minimum weight compatible with the launch model
- **Recommended anchor** — Visbeck / RunMoor optimum with operational margin
- **Max structural anchor** — theoretical upper bound from breaking-strength limits during launch

For a detailed comparison with the V1 stage report, the solver equations, stretch coupling, and intentional V2 evolutions, see [V1 to V2 evolution](Evolutions) ([French](Evolutions-fr)).

## Recommended anchor and signed inclination

The recommended anchor calculation uses the vertical load and the **magnitude** of the horizontal load immediately above the anchor, with the existing safety factor of 1.5: `Mwet = 1.5 × (V + 0.6 × |H|)`, where V and H are loads in kg-force. A negative inclination describes the line geometry; it must not subtract the horizontal load. The result is converted to dry mass using the anchor material density. This remains sizing guidance, not a seabed holding, sliding or overturning simulation.

## RC14: counter calibration by cable type

**Upcoming (Unreleased):** Changing Default applies its correction to every profile. Editing an individual profile resets Default to 0% and clears the other named corrections: enter each one explicitly, including 0%, before OK becomes available. New profiles inherit Default in global mode, or require a value in individual mode. Enter commits the field without closing the dialog. After Add profile, name it and choose it beside the exact cable reference in Cable assignments; the Excel library is unchanged.

Open **Configuration > Rope counter calibration…**, or **Edit measurement profiles…** in global configuration. The **Measurement profiles** tab provides **Parafil Kevlar**, **Rilsan-coated steel**, **Nylon** and **Dyneema**, plus **Default (unassigned)**. Add and rename profiles to accommodate other materials or measurement conditions; measure the coefficient with the actual cable and counter wheel. These are measurement profiles, not mechanical material properties.

Percentage and ratio stay synchronized: **-2.5% = 0.9750**. In global mode, new profiles inherit Default. In **Cable assignments**, explicitly associate each exact cable reference with its profile. No material is inferred from a name. Unassigned cables use the labelled Default profile.

**OK** stores a project copy and updates reusable templates for new projects. Existing snapshots are independent: changing templates never changes another open or saved project's ratios. Projects without a snapshot receive the current templates on first opening; save them to retain that copy. **Load saved calibration** explicitly replaces the dialog draft, while **Cancel** discards the draft. Reassign cables before removing a profile they use. Project calibration supports **Undo/Redo** and SQLite/JSON saves; undoing a project edit leaves reusable templates unchanged.

In report **Rope Markings**, each cable shows its profile and ratio. **Measured counter length = design length × profile ratio**, including cables without instruments. Counter marking distances from top/bottom use the same ratio; the tail rules remain unchanged. Calibration changes neither the simulation nor the scientific immersion targets.

![Counter measurement profiles — development after RC13](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-profiles-unreleased.png)

*Development after RC13 — editable profile list, with neutral example coefficients.*

![Cable assignments — development after RC13](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/rope-counter-assignments-unreleased.png)

*Development after RC13 — explicit cable-reference assignments; names shown are illustrative.*
