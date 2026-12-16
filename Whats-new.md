# What’s new

[Français](Whats-new-fr) · [Home](Home) · [How to use](UseApplication) · [Advanced features](Interface)

## Covered version: 2.1.0-RC24

## 2.1.0-RC24 — Standard and Advanced summaries

This candidate is distributed for user testing on Windows amd64 through the Preview channel (Google Drive). GitHub and Linux package publication is deferred to January. See [installation and updates](Installation).

- Standard shows the essential values for reviewing results. Advanced is shared by No current and Current scenarios, including newly calculated scenarios and detached views.
- Advanced reveals the complementary solver results, with each convergence diagnostic on a separate line. Values are left aligned.
- Anchor loads are expressed in newtons: resultant and vertical/horizontal component magnitudes, available with both Python and Rust engines. These loads do not include a seabed holding margin.
- PDF reports present Standard followed by complementary Advanced values without duplicate results. See [results and reports](Interface).
- The library guide explains component image creation, PNG transparency and connection-axis alignment.

## 2.1.0-RC23 — Windows and Linux release candidate

Windows amd64, Linux amd64 and Linux arm64 packages are available for manual installation. Portable automatic updates are implemented on Linux with the same library choices and recovery workflow as Windows; native Linux update qualification remains pending. See [installation and updates](Installation).

- The Testers channel is renamed **Preview** in configuration and update messages. Existing preferences and signed update packages remain valid. The new label is included in this release.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-channel-preview.png" alt="Global configuration with Preview selected." width="385"></p>
<p align="center"><em>Global configuration with Preview selected.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-check-preview.png" alt="Update check identifying Preview and its Google Drive source." width="580"></p>
<p align="center"><em>Update check identifying Preview and its Google Drive source.</em></p>


- Automatic startup update checks keep the normal cursor. After an update, the release-notes prompt waits for the background check to finish. This correction is included in this release.

## Upcoming library features

- Open **Library > Edit library** to add, duplicate or edit any loaded component in a dedicated window. **Show library** remains the browser for consultation and mooring insertion. The compact **Add new component**, **Duplicate component** and **Edit component** buttons open a form with physical units and image preview. **Save** stores the component revision and **Cancel** discards the draft. **Delete component** removes the selected entry after confirmation, retaining its historical resources for existing moorings. An Excel source opens directly in the editor through an internal SQLite working copy. Filename selection belongs to **Save library as…**. **Save library as…** saves all loaded components and images in native SQLite, retaining identities and history, or exports their current values to Excel `.xlsx`. Keep the sibling `images` folder with the saved file when sharing. Exported image references are relative. Saving a native library makes that saved file active. Existing component entries retain their identities when an Excel export is reopened. Saved project values are preserved. Public catalogue downloading and contribution exchange remain under development.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-editor.png" alt="Dedicated library editor with grouped component controls and native SQLite or Excel saving." width="1000"></a></p>
<p align="center"><em>Dedicated library editor with grouped component controls and native SQLite or Excel saving.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/personal-component-editor.png" alt="Component form with instrument characteristics and image preview" width="570"></a></p>
<p align="center"><em>Component form populated from the Microcat library entry, with physical units and image preview.</em></p>

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/library-saved-design.png" alt="Design view after saving a portable library, with component artwork retained." width="1200"></a></p>
<p align="center"><em>Design view after saving a portable library, with component artwork retained.</em></p>

## 2.1.0-RC22 — Windows release candidate

The refreshed Windows transition client includes built-in Testers (Google Drive) and Stable (GitHub) channels. New installations need no URL or key files. Checks identify their source and installed version; update preparation stays responsive, and completed workspaces are cleaned automatically. Use the complete package for a fresh installation. See [the update procedure](Installation#updating-mds-on-windows-and-linux). The Linux installer remains under native qualification and macOS auto-update is deferred.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-progress.png" alt="Update download with transferred size and percentage." width="580"></p>
<p align="center"><em>Update download with transferred size and percentage.</em></p>

Windows signed ZIP update for testing on the MDS Google Drive channel.

- Windows also exposes **Check for Updates...** when running from source with **task run**. This reports the available version. Installation uses the compiled MDS application.

- MDS protects Google Drive API keys with Windows DPAPI. Plaintext and file-based settings migrate automatically. Help > View Console exposes Ctrl+Shift+L, and Help > Changelogs opens a dedicated Markdown viewer offered after an automatic update. Supported installations can skip intermediate releases and install the latest signed full ZIP after confirmation.

<p align="center"><img src="images/help-console-changelog.png" alt="Help menu with the console shortcut and release notes." width="300"></p>
<p align="center"><em>Help menu with the console shortcut and release notes.</em></p>

<p align="center"><img src="images/changelog-viewer.png" alt="Dedicated Markdown release notes viewer." width="850"></p>
<p align="center"><em>Dedicated Markdown release notes viewer.</em></p>

## 2.1.0-RC21 — Windows release candidate

The maintainer confirmed the signed ZIP update from RC20 to RC21 on a second PC. New Windows distributions are available from the MDS Google Drive folder.

- Signed ZIP updates install the application, documents and bundled library with its images. When the library differs, choose **Replace**, **Create a copy** or **Keep current library**. A copy is installed in a separate versioned folder beside the executable and can be opened with **Library > Load new library**. Existing demo projects and libraries stored elsewhere are preserved. Failed installation or startup restores replaced files.

<p align="center"><img src="images/portable-update-library-choice.png" alt="Library update choices before installing the signed package." width="430"></p>
<p align="center"><em>Library update choices before installing the signed package.</em></p>

- On first use, **Help > Check for Updates...** opens Google Drive update setup. Enter the shared folder link and select the local API key file and trusted public signing key.

## 2.1.0-RC20 — Windows test candidate

Local Windows candidate for testing, distributed through the maintainer’s OneDrive.

- The refreshed Windows build supports signed updates from a shared Google Drive folder. Use **Help > Check for Updates...** with the folder link, local API key file and trusted public signing key. **Check for Updates...** applies the update after the usual save prompts.

- Both PDF exports add **Simulation** for the up-to-date result in the selected tab, or the no-current reference from other tabs. Both documents identify the scenario and elongation.
- The status bar shows the opened file path, including the original V1 source before saving. The first V1 save suggests the source filename without its extension. **Help > View Logs...** opens a separate MDS window at the last line of the current log. **Ctrl+Shift+L** opens the live MDS console, including in the windowed build. This shortcut is listed under **Help > Keyboard shortcuts**.
- Save SQLite moorings with a single `.mooring.sqlite3` extension. Older `.sqlite3` moorings are saved under the standard extension.

<p align="center"><a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/pdf-simulation-source.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/pdf-simulation-source.png" alt="Simulation report options with the no-current scenario selected." width="490"></a></p>
<p align="center"><em>Simulation report options with the no-current scenario selected.</em></p>

## 2.1.0-RC19 — Windows test candidate

Local Windows candidate for testing. GitHub publication is deferred; the public README still links to the latest published downloads.

- Continue V1 imports despite missing or ambiguous catalogue names, then list skipped segments by original position and reason. Missing supports also skip their clamps, and missing bottom components do not transfer ballast to earlier segments. Review the incomplete design before simulation.

- Restore import of old V1 moorings using the historical **1 Rain train** anchor name with the current **Rain train** entry. V1 export uses the required historical name. Other numeric names and genuinely missing components retain their existing checks.

- The supplied component library now defaults to **Library-v2.xlsx**; explicit XLS loading remains available. The four supplied SQLite demos reference that workbook portably, without a developer-specific cache path. Their design, preparation and saved results are preserved.

- Generated Excel library caches move to local application storage. Excel remains the reference; share the workbook and its images without SQLite caches. Existing adjacent databases are preserved. See the [component library guide](Component-library).

- PDF export remembers the last folder across sessions and shares it between reports and A3 Deployment Sheets. On A3 sheets, short component images scale with the text rows to reduce gaps between segments.

- Set the font, size and style of the A3 Deployment Sheet diagram. The sheet remembers these settings and prints depths in the same dark text as component names. The diagram shows operational depths and cable lengths without design locks or immersion target annotations.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/deployment-sheet-font-options.png" alt="Deployment Sheet dialog with font, size and style settings" width="490"></a>
</p>
<p align="center"><em>Deployment Sheet dialog with font, size and style settings</em></p>

- Show the full path to the active library and use the last workbook selected successfully as the startup default. See the [component library guide](Component-library).
- Choose the cable end for Design clamp distances. **FT** means From Top and **FB** means From Bottom. Report and Deployment Sheet diagrams inherit the reference selected in Design when opened and spell it out. Changing the sheet column layout retains this choice. See [clamped instruments](UseApplication#clamped-instruments).
- Warn when inserting an anchor without a positive dry mass and keep the PDF summary focused on physical results.

- Design report results include elastic cable elongation, as in simulation; the Design diagram remains nominal. See [reports](Interface#reports-and-deployment-sheet).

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
