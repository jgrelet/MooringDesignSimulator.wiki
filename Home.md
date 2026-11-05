# Mooring Design Simulator v2 Wiki

Mooring Design Simulator originated from the work of Arnaud Le Fur, then an engineering student, during a 2014 internship at Ifremer’s LOPS laboratory entitled “Développement et validation d’un logiciel de simulation de ligne de mouillage” (“Development and validation of software for simulating mooring lines”). The aim was to replace two MATLAB programs used by the oceanographic community: Runmoor and Mooring Design and Dynamics (MDD). With the original Python 2 and Qt4 version no longer maintainable and subject to certain limitations, we have resumed its development using Python 3.14 and PySide6.

> **Upcoming after RC15:** The editable **Conception** tab is renamed **Design**, including return-to-editing commands and report source choices. **Design depth** in Segments remains the nominal start depth (or clamped attachment depth) captured from the selected geometry when simulation runs; **Simulated depth** includes stretch and current-induced inclination. A validated Preparation adopts its geometry into Design. Existing versioned screenshots may still show the former tab name.

## v2.1.0-RC15 documentation

This wiki covers changes through **v2.1.0-RC15**. Start with the [interface guide](Interface), then see [Usage](UseApplication) and [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md). RC15 is a test candidate; available archives are listed on [GitHub Releases](https://github.com/jgrelet/MooringDesignSimulator/releases).

### A user interface for simultaneously designing and simulating one or more subsurface oceanographic moorings

- **Rope preparation**: adopt validated cable lengths and clamp positions as the editable working Design, preserve scientific immersion targets and initial-length comparisons, and recalculate every open current scenario with its own profile. Results identify their geometry source; Undo restores the full previous design.
- **Excel libraries**: load XLS or XLSX sources with the same V2 validation and separate caches.
- **Explicit constraints**: impose or free each position, protect prepared lengths and apply proposed corrections. Padlocks identify constraints; a dedicated colour still distinguishes the `ajustable` cable.
- **Several open moorings**: independent tabs, reordering, renaming and session restoration; each mooring keeps its own settings and history.
- **Duplication and clipboard**: duplicate a complete mooring or transfer segment groups with their clamped instruments; Ctrl+A selects the whole line.
- **Simulation comparisons**: a **No current** reference and **Current 1**, **Current 2**, etc., each with its matching read-only simulated plan. Undock results to explore charts alongside the diagram.
- **Result exploration**: interactive hover, table-linked selection, nominal/simulated depth and immersion change Δz; recovery analysis following breakage.
- **Presentation and workshop**: persistent one/two-column layout, PDF preview with non-printing chapter navigation, chapter selection and fillable field-work forms in reports and A3 sheets.

French version: [Accueil (français)](Home-fr).

`Mooring Design Simulator v2` is a Python/Qt desktop application used to design static oceanographic moorings, manage a component library, run simulations, visualize results, and generate PDF reports.

This wiki has been refreshed to match the current V2 application renamed as MooringDesignSimulator.

![RC13 design view](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-designer-rc13.png)

<p align="center"><em>RC13 — Two-column design, instrument library, component editor and simulation tabs.</em></p>

![Simulation results without current or with current](https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/mooring-simulation-results-rc8.png)

<p align="center"><em>Simulation results without current or with current.</em></p>

## What is new in the current V2 application

- Real project persistence in `*.mooring.sqlite3` instead of the former lightweight placeholder flow.
- A dedicated design workspace with a graphical mooring view, component palette, segment editor, zoom, drag-and-drop, and contextual actions.
- Library loading through an Excel source plus a local SQLite cache for faster reuse.
- Editable environmental current profiles with manual entry, `CSV/TXT` import/export, and `NetCDF` import.
- Import/export of projects in the legacy V1 format (`.py` files).
- A full simulation pipeline: project adapter, preprocessing, static solver, charts, summary tables, and report generation.
- Richer reports with dedicated sections for summary, segments, inventory, charts, deployment/recovery data, and rope markings.
- A documented overview of V1→V2 solver and product changes in [V1 to V2 evolution](Evolutions) ([français](Evolutions-fr)).

## Quick links

| English | Français |
| --- | --- |
| [Prerequisites](Prequisites) | [Prérequis](Prequisites-fr) |
| [Installation](Installation) | [Installation](Installation-fr) |
| [How to use the application](UseApplication) | [Utilisation](UseApplication-fr) |
| [Interface guide](Interface) | [Guide de l'interface](Interface-fr) |
| [Modelisation](Modelisation) | [Modélisation](Modelisation-fr) |
| [V1 to V2 evolution](Evolutions) | [Évolutions V1→V2](Evolutions-fr) |
| [Using icons and resources](Resources) | [Icônes et ressources](Resources-fr) |
| [Revision history](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) | [Historique des révisions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) |
| [Known issues](Issues) | [Problèmes connus](Issues-fr) |
| [About the author](Author) | [Auteur](Author-fr) |
| [License](License) | [Licence](License-fr) |

## Additional guides

- [Excel component library](Component-library) ([Français](Component-library-fr)).
- [Installation and first use](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION.md).

## Revision history

See [CHANGELOG.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md) for the list of changes by version.
