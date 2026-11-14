# Known issues and limitations

[Version française](Issues-fr). Fixes and changes by version are recorded in the public [CHANGELOG.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md). This page explains current limitations and useful checks before reporting a problem.

## Behaviours to understand

| Situation | Explanation and action |
| --- | --- |
| Stale results or Preparation | Editing Design, current or physical settings invalidates affected calculations. Rerun simulation or **Adjust rope lengths**; an older preparation remains visible but cannot be exported as valid preparation. |
| Depth differs from **Scientific target** | The target is an objective, not an imposed simulated depth. Commit the field, then calculate preparation in the intended scenario. A different current may produce a different immersion. |
| A clamped instrument requires review | Check its original support's limits and length. The application does not silently transfer the instrument to a different cable. |
| **Apply** disabled in preparation | Read residuals and the diagnostic below the tables. **Minimum reached** identifies a cable at its numerical bound; review its staged lock and the next cable. **Locked interval** identifies a span without an adjustable cable. Cables reserved for bathymetry adjustment remain excluded. A numerical bound is not a validated mechanical length. |
| No “initial” suffix in Segments lengths | **Static length** shows the current nominal length. Initial-reference comparisons belong to the Preparation tables. |
| Dry mass absent from a tooltip | Components use supplied submerged masses or buoyancies. Only anchors expose dry mass, converted to submerged mass using their density. |
| `.xls.sqlite3` or `.xlsx.sqlite3` files | These are generated library caches. Edit the Excel source and reload it, rather than editing the cache. |
| PDF destination locked | Close it in the external reader or save under another name. The embedded preview does not lock exported PDFs. |

## Design and preparation limitations

- Only one **auto** cable is allowed in each interval between depth references. Use a fixed length or add a reference to separate intervals. A resolved auto length becomes fixed.
- Only one cable has the **ajustable** role. Locked lengths remain protected; preparation does not automatically unlock them.
- Clamped instruments remain on their original support. Adjustment can require several cable intervals; a cable above an instrument does not provide an independent adjustment below it.
- Accuracy depends on cable discretisation, rounding and convergence. Check the summary and immersion tolerance; compare several **Simulation max rope piece (m)** settings for a sensitive line.

## Physical limitations

- The model is static and planar, with elastic elongation and signed horizontal current on a fixed axis. Profiles reversing with depth are supported; under symmetric conditions, reversing current mirrors horizontal geometry while preserving depths and tensions.
- Independent geographical $`u(z)`$ and $`v(z)`$ components, 3D geometry and full time-domain dynamics are not supported. Imported speed magnitudes alone do not define a geographical bearing.
- Launch/recovery estimates and anchor recommendations do not replace a dynamic or seabed-holding study: sliding, overturning and sediment holding capacity are not calculated.

## Imports and component library

- Review names, dimensions, submerged masses and pictures after library edits or V1 import. An approximate instrument dry mass must not replace a known submerged mass.
- V1 export supports at most one clamped instrument per support; review compatibility warnings and V1 library matches. V1 can skip components absent from its own library.
- NetCDF import recognises common conventions. For an unrecognised file, prepare CSV/TXT depth and speed data with verified units.
- Excel formulas require results saved by Excel or LibreOffice. Error cells and missing evaluated formula results are rejected.

## Report a problem

Include the version shown by **Help > About**, exact steps, current scenario, a reproducible project and a screenshot of the affected window. Use **Help > View Logs** and remove sensitive information before sharing logs. Report through the [public repository issues](https://github.com/jgrelet/MooringDesignSimulator/issues).

See [Use the Application](UseApplication), [Advanced features](Interface), [Modelisation](Modelisation) and [Component library guide](Component-library).

<!-- wiki-navigation -->

---

[← Previous : Component library](Component-library) · [Contents](Home#choose-a-guide) · [Next : Author →](Author)
