# What’s new

[Français](Whats-new-fr) · [Home](Home) · [How to use](UseApplication) · [Advanced features](Interface)

## Upcoming corrections

- Create personal components from the library panel with **New personal component**, prepare a copy with **Duplicate to personal library**, and revise a personal row with **Edit personal component**. The form shows the family's physical units and an image preview. **Save** validates the draft and copies its image into the personal library. **Cancel** discards the draft. Personal components remain available alongside loaded workbooks, and editing them preserves values already saved in projects. Public catalogue downloading and contribution exchange remain under development.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png" alt="Personal component form with instrument characteristics and image preview" width="570"></a></p>
<p align="center"><em>Personal component form populated from the Microcat library entry, with physical units and image preview.</em></p>

- PDF export remembers the last folder across sessions and shares it between reports and A3 Deployment Sheets. On A3 sheets, short component images scale with the text rows to reduce gaps between segments.

- Set the font, size and style of the A3 Deployment Sheet diagram. The sheet remembers these settings and prints depths in the same dark text as component names. The diagram shows operational depths and cable lengths without design locks or immersion target annotations.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png" alt="Deployment Sheet dialog with font, size and style settings" width="490"></a>
</p>
<p align="center"><em>Deployment Sheet dialog with font, size and style settings</em></p>


- Show the full path to the active library and use the last workbook selected successfully as the startup default. See the [component library guide](Component-library).
- Choose the cable end for Design clamp distances. **FT** means From Top and **FB** means From Bottom. Report and Deployment Sheet diagrams spell out the reference. See [clamped instruments](UseApplication#clamped-instruments).
- Warn when inserting an anchor without a positive dry mass and keep the PDF summary focused on physical results.

- Design report results include elastic cable elongation, as in simulation; the Design diagram remains nominal. See [reports](Interface#reports-and-deployment-sheet).

## Covered version: 2.1.0-RC18

This summary presents distributed features and links to practical instructions. The [full history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) remains in the changelog.

## 2.1.0-RC18

- **Help > About** identifies the selected numerical engine and the embedded Rust build. See [solver engine](Interface#solver-engine).
- Optional **Rust (experimental)** numerical engine in the Python interface, included in packaged binaries. Python remains the default. The choice covers simulation, reports and cable preparation. See [solver engine](Interface#solver-engine).
- Reports explicitly identify the absence of a non-zero environmental current profile. See [reports](Interface#reports-and-deployment-sheet).

[Download the test candidate](https://github.com/jgrelet/MooringDesignSimulator/releases/tag/v2.1.0-RC18). Python remains the default; select Rust explicitly in Global configuration.

## Previously distributed features — 2.1.0-RC17

### Build and edit faster

- F1, F2 and F4–F8 open help, save, terminals, simulation, adjustment and documents. **Help > Keyboard shortcuts…** summarises them. See [commands](UseApplication#main-keyboard-shortcuts).
- **F4** completes selected cable ends, remembers the terminal and junction choice for the session, and avoids duplicate connections. See [terminal insertion](UseApplication#complete-cable-ends).
- The context menu provides Move up/down and group flip, visual scale, replacement and locking. Mixed selections retain appropriate copying and deletion actions. See [selection and group actions](UseApplication#selection-and-group-actions).

### Clarify constraints and prepare cables

- **Depth constraint** distinguishes Free, Impose this depth and Scientific target; mode changes apply directly. Lengths and depths display one decimal without reducing calculation precision. See [constraints](UseApplication#3-define-lengths-and-constraints).
- Individual and global nominal corrections respect locks and compensation direction, with a batch preview and Undo/Redo. See [corrections](Interface#constraints-and-corrections).
- Preparation searches neighbouring lengths after rounding, validates complete equilibrium and explains conversion of depth locks into blue scientific targets. See [adjustment](Interface#adjust-rope-lengths).

### Identify instruments and read documents

- **(clamped)** identifies attached instruments. Imposed depths stay synchronised with their support; selection frames each instrument individually. Unclamp removes it like Delete and remains undoable. See [clamped instruments](UseApplication#clamped-instruments).
- Tables and reports order clamps from top to bottom below their support. Preparation and document images use the loaded library. See [results](Interface#solver-settings-and-reading-results) and [reports](Interface#reports-and-deployment-sheet).
- The report legend explains each column on its own line, including **Δz**, distinct from vertical distance from the top.

## Another interface: mds-gui

An experimental Rust rewrite, **mds-gui**, supports Windows, Linux and macOS. It aims to accelerate calculations and simplify installation. Its interface follows Python V2, but validation is ongoing and features may differ. Place its binary in the same folder to reuse library and example files. This wiki describes the Python application.

## History

The functional summary above and its guide links remain within the wiki and its contents navigation. The [complete changelog](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) retains the detailed history in the public repository; that link leaves the wiki.

## Next versions

Features not yet distributed will be announced here with their status. Guides describe available behaviour; see also [Unreleased in the changelog](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md#unreleased).


<!-- wiki-navigation -->

---

[← Previous : Home](Home) · [Contents](Home#choose-a-guide) · [Next : Prerequisites →](Prequisites)
