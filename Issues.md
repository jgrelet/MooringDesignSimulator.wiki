# Known issues and limitations

French version: [Problèmes connus et limites](Issues-fr).

This page helps distinguish **expected behaviour**, **known software limits**, and what is **not supported** in the current release. It complements [How to use the application](UseApplication) and [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

To report a problem not listed here: [GitHub issues](https://github.com/jgrelet/MooringDesignSimulator/issues).

---

## Expected behaviour (not bugs)

| Situation | Explanation |
| --- | --- |
| Simulation results marked stale | Any project edit (segments, depths, current, ballast, …) **invalidates** the last run. Start *Simulate → Start simulation* again. |
| **Orange** target depth on a clamped instrument | After a layout change, the stored depth may still lie inside the support rope but **needs review**. This is intentional: the application no longer changes these values silently. Revalidate target depth in the inspector. |
| One **auto** rope per depth interval | Several intervals may each contain one auto rope. A second auto rope in the same interval is rejected with a warning. |
| **Auto** rope becomes **fixed** | Once two known depths bound one auto rope, its length is calculated and fixed. It cannot return to auto mode. |
| **ajustable** rope after saving | The ajustable role persists through simulation, save, and reopen for later anchor-depth revisions. |
| PDF export blocked | The embedded preview does not lock the exported file. If another application locks the chosen destination, close that file or save the preview under another name. |

---

## Known limitations

### Design view

- **Compared depths** : Design depth and Simulated depth describe the upper segment end or clamp attachment before and after simulation. See [Modelisation](Modelisation).
- **Several auto ropes in one interval**: no distribution rule exists, so the editor rejects this choice. Add a fixed-depth reference between the ropes or use a fixed length.

### Import and library

- **V1 projects**: an imported auto length becomes fixed only when its depth interval is bounded and unambiguous. Review geometry after import.
- **Masses**: import auto-detects V1/V2 sign conventions; mixed or manually corrected projects can yield inconsistent results — check inventory and submerged masses.
- **NetCDF current profiles**: import recognises common variable names; unusual files may need a prior CSV/TXT export.
- **Version upgrade**: after upgrading from v2.0.12, new library terminals appear only after *Library → Reload current library* (and replacing the `library/` folder if needed).

### Shipped examples

Use the supplied examples to get started:

- `examples/test-1.mooring.sqlite3` — open directly ;
- `luckyscale_2021_dyneema.py` and `MICROMOORING2021_atalante.py` — open for **V1 import**.

Legacy example `.mooring.sqlite3` files from older archives **without project metadata** will not open — use the files above.

---

## Out of scope in the current release

| Topic | Detail |
| --- | --- |
| Full time-domain dynamics | **Static** solver under current + simplified **launch** and **recovery** models — no full 3D hydrodynamic time simulation. |
| Vector current vs depth | Current is treated as **scalar** along the line; separate `u(z)` / `v(z)` components are not supported. |
| macOS | On first launch, the system may block a downloaded app: right-click → *Open*, then confirm (see [Installation](Installation)). |

---

## Where to read more

| Need | Page |
| --- | --- |
| Day-to-day usage | [How to use the application](UseApplication) |
| Latest changes | [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) |
| Physics and solver | [Modelisation](Modelisation), [V1 to V2 evolution](Evolutions) |
| In-app help | *Help → Help Content* menu |

For contributors: the source repository holds more detailed technical notes (`docs/`), maintained alongside the code.
