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
  → mooring.app.mooring_design_simulator.main()
      → MainAppWindow
           → WorkspaceWidget
           → ProjectRepository
           → run_project_simulation()
                → simulation_project_adapter
                → simulation_preprocessor
                → simulation_solver
                → SimulationResultsWidget / report_service
```

Main entry points: `main.py`, `mooring/app/mooring_design_simulator.py`, `main_app_window.py`, `simulation_service.run_project_simulation()`.

## Simulation model

The solver in `simulation_solver.py` combines static equilibrium, rope discretisation, stretch coupling, anchor launch dynamics, backup analysis, and post-release recovery indicators.

### Static equilibrium under current

Each segment carries an inclination angle $`\alpha`$, resolved iteratively from the head of the line toward the anchor.

The signed horizontal current $`u`$ is projected onto the segment normal and tangent:

The frame uses horizontal $`x`$ and downward-positive $`y`$. Inclination $`\alpha`$ is measured from the downward vertical; the tangent is $`(\sin\alpha,\cos\alpha)`$ and the normal is $`(\cos\alpha,-\sin\alpha)`$. Drag components are forces in N; $`A`$ is the calculation piece’s projected area and $`\rho`$ is seawater density.

```math
\begin{aligned}
u_n &= u\cos\alpha, & u_t &= u\sin\alpha, \\
D_n &= \frac{1}{2}\rho C_n A\,u_n\lvert u_n\rvert, &
D_t &= \frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
\end{aligned}
```

Forces accumulate along the line:

```math
\begin{aligned}
F_{x,i} &= D_{n,i}\cos\alpha_i + D_{t,i}\sin\alpha_i + F_{x,i-1}, \\
F_{y,i} &= D_{t,i}\cos\alpha_i - D_{n,i}\sin\alpha_i + P_i + F_{y,i-1}.
\end{aligned}
```

$`P_i`$ is the piece’s signed submerged weight in N: positive downward, negative for net buoyancy.

V2 uses `atan2` for angle resolution, then folds the result back to the historical $`\arctan(F_x/F_y)`$ convention. Water density in static mode is `1025 kg/m³`; depth is positive downward.

V2 retains the force accumulation recurrence, but uses the signed projections $`u_n\lvert u_n\rvert`$ and $`u_t\lvert u_t\rvert`$ instead of historical velocity squares alone. Both contributions retain their direction, including profiles that reverse with depth. Under symmetric conditions, reversing the complete profile mirrors angles and horizontal displacements while preserving depths, tensions and ballast guidance. Before calculation, V2 prepares the data in a **preprocessing** module (`simulation_preprocessor`): resolving `auto` lengths, determining missing attachment positions, and recalculating rope and cable masses and areas from the resulting lengths. This module then produces **calculation pieces** (`solver_segments`), distinct from the segments defined in the project. Their subdivision is controlled by **Simulation max rope piece (m)**, explained below.

#### Tangential-force sign correction

The correction applies to the projected component itself: tangential drag uses $`u_t\lvert u_t\rvert`$ rather than $`u_t^2`$. Replacing the square with the absolute value alone would also be incorrect: the signed component must be multiplied by its absolute value.

```math
D_t^{\mathrm{old}}=\frac{1}{2}\rho C_t A\,u_t^2,
\qquad
D_t^{\mathrm{corrected}}=\frac{1}{2}\rho C_t A\,u_t\lvert u_t\rvert.
```

For example, with $`u_t=-0.2\,\mathrm{m\,s^{-1}}`$, squaring gives $`+0.04`$, whereas $`u_t\lvert u_t\rvert=-0.04`$. This retains the force direction. Even with positive global current $`u`$, a negative $`\sin\alpha`$ produces a negative tangential projection: using only the sign of $`u`$ is insufficient.

The same rule applies to the normal component $`u_n=u\cos\alpha`$. Each projection retains its own sign, including profiles that reverse direction with depth. The correction changes solver forces, not merely displayed coordinates.

### Seawater density: difference from V1

The original V1 used **1028 kg/m³ for static equilibrium**. V2 adopts a single standard value of **1025 kg/m³ (1.025 g/cm³)** throughout the calculation chain, with or without current. Earlier V2 versions still used 1028 kg/m³ for static equilibrium and 1025 kg/m³ for launch and recovery; this internal difference is removed.

The new value affects drag and dry/submerged mass conversions. It can therefore slightly change tensions, geometry under current and calculated anchor masses compared with earlier results. Submerged masses entered directly in the library remain library data. Run the simulation again to obtain results with this convention; existing projects are not automatically rewritten.

### Long-rope discretisation

In **Global configuration**, **Simulation max rope piece (m)** sets the maximum nominal length, before stretch, of rope or cable pieces used by the static solver. The default is **50 m**; an existing saved value is preserved.

A segment longer than this limit is divided into equal-length pieces: for example, a **120 m** cable with a **50 m** limit produces **three calculation pieces of 40 m**. Its mass and projected area are distributed between these pieces. The cable remains one segment in the project, and results are aggregated at that level for display and reports. This numerical subdivision therefore defines neither a physical cable cut nor a new design segment.

Shorter pieces allow a finer calculation of equilibrium along the cable but increase calculation time. Compare depths and tensions obtained with **50 m**, then **25 m** and **10 m**, to check that they stabilise and choose a suitable compromise for the mooring. **Summary** shows the value used for each simulation.

| | V1 | V2 |
| --- | --- | --- |
| Mechanism | Inline split in `simulate_window.py` (`l_max = 10`) | `simulation_preprocessor.py` builds `solver_segments` |
| Output | One row per split piece inside the solver loop | Physics on solver segments, aggregated back to user segments |

This makes discretisation visible in the pipeline and easier to test independently of the UI.

### Rope stretch

Stretch follows the legacy polynomial on breaking-load ratio:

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

V1 applied stretch once after static convergence and updated geometry without re-solving equilibrium.

V2 runs an outer coupling loop:

1. solve static equilibrium with current effective lengths;
2. compute rope stretch from converged tensions;
3. rebuild stretched lengths;
4. repeat until lengths stabilise.

This improves consistency between tension, stretch, and final geometry. If the coupling loop does not converge within the configured pass limit, the simulation reports a warning.

### Anchor launch dynamics

Launch uses a dedicated 1D model with quadratic drag:

```math
\begin{aligned}
\frac{\mathrm{d}V}{\mathrm{d}t} &= b-aV^2, \\
T_{\max,i} &= k_iV^2+T_i.
\end{aligned}
```

V1 estimated launch tensions from terminal fall speed. V2 integrates the deployment step by step with progressive immersion (`_run_launch_model`), which better reflects how drag builds as more of the line enters the water. Launch and recovery use the same seawater density as static equilibrium: **1025 kg/m³**.

### Anchor weight guidance

V2 exposes structured deployment guidance in the simulation summary and PDF:

| Label | Meaning |
| --- | --- |
| Min static anchor | Minimum wet weight to hold the line in static equilibrium |
| Min deployment anchor | Minimum weight compatible with positive launch drive |
| Recommended anchor | Visbeck / RunMoor operating weight with margin |
| Max structural anchor | Theoretical upper bound from breaking strength during launch |
| Selected anchor | Ballast entered in the project |

The recommended anchor calculation uses the vertical load and the **magnitude** of the horizontal load immediately above the anchor, with the existing safety factor of 1.5: $`M_{\mathrm{wet}} = 1.5\left(V+0.6\lvert H\rvert\right)`$, where V and H are loads in kg-force. A negative inclination describes the line geometry; it must not subtract the horizontal load. The result is converted to dry mass using the anchor material density. This remains sizing guidance, not a seabed holding, sliding or overturning simulation.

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

After the release is triggered, the calculation considers the recoverable part of the mooring, from the head of line down to and including the release. The release’s weight, contribution to inertial mass, and drag are therefore included in the ascent calculation. Ascent is calculated with the same vertical-motion integration method as launch, but with a net upward force when buoyancy is sufficient.

Horizontal head drift is estimated by integrating signed current at the depths traversed during ascent, using a trapezoidal average between successive times:

```math
\Delta x \approx \sum_k \frac{u(z_k)+u(z_{k+1})}{2}\,\Delta t_k.
```

Reversing current reverses drift. This displacement is measured along the model’s horizontal axis; it does not provide a geographical trajectory or arrival position. The calculation does not model separate geographical $`u(z)`$ and $`v(z)`$ components or solve horizontal motion of the whole mooring.

### Clamped instruments

**In V1**, an attached element and its supporting segment were stored together as a pair `[support, attached element]`, with a single attachment position. This model allowed **only one attached element per supporting segment**; it did not support several instruments at different positions on the same segment.

For static equilibrium, the solver summed the weights of the support and attached element, together with their drag contributions (coefficient × projected area). Line length and stretch remained those of the support: the instrument’s length was not added to the cable length. When the support was subdivided for calculation, the pair remained on the first piece; subsequent pieces contained only the support. The displayed instrument position was then determined from its attachment ratio along the full support length.

**In V2**, each clamped instrument remains a separate project segment, linked to its support by `support_segment_id`. **Several instruments can share the same rope or cable**, each with its own attachment ratio (`clamp_ratio`) or target depth (`target_depth_m`). Preprocessing determines the ratio from the target depth when needed.

For static equilibrium, each instrument is assigned to the **calculation piece corresponding to its position on the support**. Its wet weight and drag contributions are added to those of that piece. It is not an additional element in series along the line and does not add its length to the support length. Its chart position and simulated depth are calculated along the discretised support.

V2 therefore retains the principle of a load carried by its support, while adding multiple attachments and allocating loads according to each instrument’s position.

## Reporting

The PDF retains the main quantities from the V1 report, but **Δz** is signed immersion change rather than the former cumulative Dz. The screen table also distinguishes Design depth and Simulated depth and keeps Vertical distance from top as a separate quantity. See [report columns](Interface#pdf-segment-columns) and [screen columns](Interface#segments-table-columns).

Reports also include inventory, primary charts (mooring profile, backup, launch tension, launch speed), deployment/recovery summary rows, and rope marking tables.

**Rope marking** lists, for each rope segment, the distances from the top and from the bottom to each clamped instrument. As in the design view, marking restarts on every rope segment. When the first clamp on a segment sits near its upper end, a **configured tail margin (1 m by default for new configurations)** is applied: measurement does not start at the exact mechanical end (splice, shackle, termination hardware), but from a reference point below the rope top by the configured tail length.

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

- All calculations use a standard seawater density of **1025 kg/m³ (1.025 g/cm³)**: static equilibrium with or without current, launch, recovery and dry/submerged mass conversions.
- **Max structural anchor** is a theoretical upper bound based on breaking strength during launch, not an operational ballast recommendation.
- Recovery drift uses a signed scalar current profile along a fixed axis; separate geographical $`u(z)`$ and $`v(z)`$ components are not modelled.

## Model verification

Results depend on the project, library and settings. See [model conventions](Modelisation) for conventions and result interpretation. Results from an older version do not certify current results.

## Related pages

- [Modelisation](Modelisation) — functional concepts and workflow ([FR](Modelisation-fr))
- [Changelog](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md)
- [Known issues](Issues) ([FR](Issues-fr))

<!-- wiki-navigation -->

---

[← Previous : Modelisation](Modelisation) · [Contents](Home#choose-a-guide) · [Next : Component library →](Component-library)
