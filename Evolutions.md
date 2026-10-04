# V1 to V2 evolution

This page describes how **Mooring Design Simulator v2** extends the legacy V1 application: architecture, simulation model, reporting, and operational outputs. It is written for contributors and advanced users who need to understand what changed in the physics pipeline and in the user-facing results.

French version: [Évolutions V1 → V2 (français)](Evolutions-fr).

## Scope and references

V2 keeps the static mooring formulation used in V1 (`simulation_solver.py` is explicitly derived from the legacy equations). The historical stage report by Arnaud Le Fur documents an intermediate state of V1; the maintained reference for behaviour comparison is the current V1 code in the `Mooring-simulator` repository plus the technical notes in the main repo:

- [Modelisation](Modelisation) — conventions and result interpretation

## Application structure

V2 is organised around four layers:

1. **UI (PySide6)** — design workspace, segment editor, simulation results, PDF export
2. **Project persistence** — SQLite projects (`*.mooring.sqlite3`), JSON import/export, legacy V1 `.py` import
3. **Component library** — Excel source with SQLite cache
4. **Simulation pipeline** — adapter → preprocessor → solver → UI and report rendering

```text
main.py
  → mooring_simulator.main()
      → MainAppWindow
           → WorkspaceWidget
           → ProjectRepository
           → run_project_simulation()
                → simulation_project_adapter
                → simulation_preprocessor
                → simulation_solver
                → SimulationResultsWidget / report_service
```

Main entry points: `main.py`, `mooring_simulator.py`, `main_app_window.py`, `simulation_service.run_project_simulation()`.

## Simulation model

The solver in `simulation_solver.py` combines static equilibrium, rope discretisation, stretch coupling, anchor launch dynamics, backup analysis, and post-release recovery indicators.

### Static equilibrium under current

Each segment carries an inclination angle `α`, resolved iteratively from the head of the line toward the anchor.

Drag uses the legacy normal/tangential form:

```text
Tn = 0.5 * rho * Cn * S * (V * cos(alpha))^2
Tt = 0.5 * rho * Ct * S * (V * sin(alpha))^2
```

Forces accumulate along the line:

```text
Fx = Tn * cos(alpha) + Tt * sin(alpha) + Fx[i-1]
Fy = Tt * cos(alpha) - Tn * sin(alpha) + P[i] + Fy[i-1]
```

V2 uses `atan2` for angle resolution, then folds the result back to the historical `atan(Fx/Fy)` convention. Water density in static mode is `1028 kg/m³`; depth is positive downward.

Compared with V1, the recurrence and drag formulation are the same. V2 adds explicit depth-mode handling, preprocessor normalisation, and a cleaner separation between user segments and internal `solver_segments`.

### Long-rope discretisation

Long ropes are split into pieces of at most 50 m by default, using the **Simulation max rope piece** setting. Existing saved settings are preserved; compare 25 m and 10 m to check convergence. Summary shows the value actually used.

| | V1 | V2 |
| --- | --- | --- |
| Mechanism | Inline split in `simulate_window.py` (`l_max = 10`) | `simulation_preprocessor.py` builds `solver_segments` |
| Output | One row per split piece inside the solver loop | Physics on solver segments, aggregated back to user segments |

This makes discretisation visible in the pipeline and easier to test independently of the UI.

### Rope stretch

Stretch follows the legacy polynomial on breaking-load ratio:

```text
ratio = (100 / g) * (F / F_breaking)
epsilon = (a1 * ratio^2 + a2 * ratio + a3) / 100
L_stretched = L * (1 + epsilon)
```

V1 applied stretch once after static convergence and updated geometry without re-solving equilibrium.

V2 runs an outer coupling loop:

1. solve static equilibrium with current effective lengths;
2. compute rope stretch from converged tensions;
3. rebuild stretched lengths;
4. repeat until lengths stabilise.

This improves consistency between tension, stretch, and final geometry. If the coupling loop does not converge within the configured pass limit, the simulation reports a warning.

### Anchor launch dynamics

Launch uses a dedicated 1D model with quadratic drag:

```text
dV/dt = b - a * V^2
T_max(i) = k_i * V^2 + T_i
```

V1 estimated launch tensions from terminal fall speed. V2 integrates the deployment step by step with progressive immersion (`_run_launch_model`), which better reflects how drag builds as more of the line enters the water. Launch water density remains `1025 kg/m³`, matching legacy V1 behaviour; static calculations use `1028 kg/m³`.

### Anchor weight guidance

V2 exposes structured deployment guidance in the simulation summary and PDF:

| Label | Meaning |
| --- | --- |
| Min static anchor | Minimum wet weight to hold the line in static equilibrium |
| Min deployment anchor | Minimum weight compatible with positive launch drive |
| Recommended anchor | Visbeck / RunMoor operating weight with margin |
| Max structural anchor | Theoretical upper bound from breaking strength during launch |
| Selected anchor | Ballast entered in the project |

The UI warns when the selected anchor is below the deployment or recommended value, or above the structural limit. The internal field `safe_anchor_weight_kg` is retained for compatibility and matches the recommended value.

### Backup profile

For each rupture point above the release, V2 computes the remaining buoyancy of the recoverable upper branch. The chart uses remaining buoyancy (N) on the x-axis and rupture depth (m) on the y-axis. Positive values indicate that the upper part can still rise; negative values indicate a non-recoverable branch.

V2 limits the profile to the recoverable section above the release, which matches operational recovery analysis.

### Recovery after release

V2 adds post-release indicators that were not part of the historical V1 report set:

| Output | Description |
| --- | --- |
| Head arrival time | Time for the head of line to reach the surface after release |
| Head ascent average speed | Mean ascent speed over that interval |
| Head surface drift | Horizontal drift estimated from the current profile during ascent |
| Last float arrival time | Time for the deepest recoverable float to reach the surface |
| Head Ascent Speed chart | Speed vs time during ascent |

The ascent model reuses the same 1D vertical integrator as launch. It considers the recoverable branch up to the release, uses net upward buoyancy as drive force, and applies scalar current interpolation for drift. It does not model vector currents or horizontal line dynamics.

### Clamped instruments

In V1, clamped pairs were solved as combined drag/weight entries in the main loop.

In V2:

- clamped instruments are attached through `support_segment_id` and `clamp_ratio` or `target_depth_m`;
- the preprocessor can infer a clamp ratio from target depth;
- wet weight and projected area are carried by the supporting rope segment in `_build_effective_segments`;
- chart and report positions are interpolated along the support with `_clamped_segment_chart_points`, including on discretised rope pieces.

The physical effect on the main line is equivalent; the implementation is simpler and aligns with the segment editor model.

## Reporting

The Segments tab and the PDF segment table expose the same eleven columns as V1:

Component, Static Length, Depth, Tension, Angle, Dx, Dz, Buoy, Weight, Launch Tension %, Length Stretched.

Reports also include inventory, primary charts (mooring profile, backup, launch tension, launch speed), deployment/recovery summary rows, and rope marking tables.

**Rope marking** lists, for each rope segment, the distances from the top and from the bottom to each clamped instrument. As in the design view, marking restarts on every rope segment. When the first clamp on a segment sits near its upper end, a **2.6 m tail margin** is applied: measurement does not start at the exact mechanical end (splice, shackle, termination hardware), but from a reference point 2.6 m below the rope top.

## Main V2 improvements over V1

| Area | V2 enhancement |
| --- | --- |
| Projects | SQLite persistence, JSON exchange, reopen with environment profile |
| Library | Cached SQLite library for faster reload |
| Current profile | Manual edit, CSV/TXT/NetCDF import, persisted in project |
| Simulation pipeline | Explicit adapter / preprocessor / solver / reporting modules |
| Rope physics | `solver_segments` consumed by the solver; stretch coupling loop |
| Launch | Progressive immersion model separate from static results |
| Anchor guidance | Min static, min deployment, recommended, max structural, warnings |
| Recovery | Ascent time, drift, last-float arrival, dedicated chart |
| UX | Mooring figure, rope markings, `Not recoverable` when ascent is impossible |
| Import | Legacy V1 `.py` projects converted through `legacy_v1_import.py` |

## Model assumptions and limitations

- Static calculations use a seawater density of 1028 kg/m³; the legacy launch/recovery transit model uses 1025 kg/m³.
- **Max structural anchor** is a theoretical upper bound based on breaking strength during launch, not an operational ballast recommendation.
- Recovery drift is estimated from a scalar current-speed profile during ascent; the calculation does not model separate horizontal components `u(z)` and `v(z)` or their direction.

## Model verification

Results depend on the project, library and settings. See [model conventions](Modelisation) for conventions and result interpretation. Results from an older version do not certify current results.

## Related pages

- [Modelisation](Modelisation) — functional concepts and workflow ([FR](Modelisation-fr))
- [Changelog](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md)
- [Known issues](Issues) ([FR](Issues-fr))
