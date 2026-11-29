# Installation

French version: [Installation (français)](Installation-fr).

Both **Python / PySide6** and **Rust / mds-gui** are cross-platform: **Windows, Linux and macOS**. Download availability is separate from this compatibility; macOS binaries are built on request.

## Binary installation

Download the latest available version from GitHub or the Google Drive:

- [GitHub releases](https://github.com/jgrelet/MooringDesignSimulator/releases)
- [Google Drive](https://drive.google.com/drive/folders/1sHDrq_eoT6s5SJP03hzDAy8EkFaeUe5Z?usp=sharing)

Download the archive for the target operating system, extract it into a working folder, then run the supplied executable.

| System | Distributed archive |
| --- | --- |
| Windows amd64 | `mooringDesignSimulator-windows-amd64.zip` |
| Linux amd64 | `mooringDesignSimulator-linux-amd64.tar.gz` |
| Linux arm64 | `mooringDesignSimulator-linux-arm64.tar.gz` |

Current downloads do not include a macOS binary. Match the machine architecture as well as the operating system.

Keep the executable together with the `library/` and `examples/` folders.

For an existing Windows installation, the release also provides **mooringDesignSimulator.exe** separately: close the application, verify its SHA-256, then replace the executable in the installed folder. Keep the existing library and resources; extracting the ZIP is unnecessary for this update. Use the complete archive for a first installation.

**Examples** : open `examples/demo/FC1.mooring.sqlite3` or import the V1 text projects `examples/demo/Luckyscale.py` / `examples/demo/Microrio.py` (see [How to use the application](UseApplication)).

The Python application also includes an optional native numerical engine. Select **Rust (experimental)** in Global configuration to use it; Python remains the default. This needs no separate Rust installation and uses the same library and SQLite projects.

## Updating MDS on Windows and Linux

The client with built-in official channels checks for updates at startup.
**Help > Check for Updates...** also starts a manual check. No URL, API key
file or signing key is requested.

The check and its result identify the channel and its source. The version
displayed during a check is the one already installed.

1. In **Configuration > Set global configuration**, select **Update channel**
   when needed. **Stable** receives public GitHub releases and **Testers**
   receives candidates from the MDS Google Drive folder.
2. Accept the offered update. MDS downloads the complete package and verifies
   its signature and hash. Intermediate versions can be skipped. Network
   failures do not change your selected channel.
3. If the library differs, choose **Replace**, **Create a copy** or **Keep
   current library**. Copies include the associated images.
4. Follow progress and the project-saving prompts. MDS installs the files,
   restarts and offers to show release notes. **Help > Changelogs...** also
   opens them.

Automatic installation supports Windows amd64 and Linux amd64/arm64 in a
folder writable by the user. For protected installations, download the full
archive and follow your administrator’s procedure. On macOS, download and
replace the appropriate distribution manually.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-channel-preferences.png" alt="Global configuration with the update channel selector." width="385"></p>
<p align="center"><em>Global configuration with the update channel selector.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-check-testers.png" alt="Update check showing the Testers source and the installed version." width="580"></p>
<p align="center"><em>Update check showing the Testers source and the installed version.</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/update-result-stable.png" alt="Result identifying the Stable source after the progress window has closed." width="400"></p>
<p align="center"><em>Result identifying the Stable source after the progress window has closed.</em></p>

### Older installations

Older trial-channel clients still request the Google Drive URL, API key file
and signing public key `.pub` to receive the transition client. The private
signing key remains exclusively with the maintainer. After the new channel
is validated, old official settings are retired automatically. A fresh
installation of the new client uses its built-in addresses and public key.

## Rust application

With an existing Python installation, simply **copy the Rust binary into the same folder**, beside `library/`. It uses the same `library/Library-v2.xls`, images in `library/Pictures/` and SQLite `*.mooring.sqlite3` projects; no project conversion is required. Keep a project copy when comparing the two applications to avoid overwriting your work.

1. Download the matching Rust binary: [Windows amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-windows-amd64.exe), [Linux amd64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-linux-amd64) or [Linux arm64](https://github.com/jgrelet/MooringDesignSimulator/releases/download/v2.1.0-RC16/mds-gui-linux-arm64). macOS binaries are supplied on request.
2. Close the application before replacing its binary. Keep the complete `library/` folder; for a first installation, also obtain the library and images from the distribution.
3. Start the Rust binary, then open an existing SQLite project. On Linux or macOS, make the file executable if necessary with `chmod +x <binary>`.

Neither Rust, Python nor Conda needs to be installed. The applications have separate executables; see [What’s new](Whats-new) for Rust validation status. File compatibility does not imply identical controls and features in both interfaces.

## Installation and first use

See the [detailed instructions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION.md).

## Preserve a V1 library during migration

Keep a copy of custom V1 libraries. V2 uses `library/Library-v2.xls` and generates its `Library-v2.xls.sqlite3` cache on loading. Explicit XLSX sources use a separate `.xlsx.sqlite3` cache. For a recognized legacy library, use the offered conversion to a separate file; preserve its original. Incompatible formats are rejected. See [Usage](UseApplication).

## Verify the download (SHA-256)

Download the single `SHA256SUMS-<version>.txt` manifest
beside the archives. No individual `.sha256` file is required. In PowerShell,
compare the archive digest with the line for its exact filename in the manifest,
ignoring letter case:

```powershell
Get-FileHash .\mooringDesignSimulator-windows-amd64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS-<version>.txt
```

Replace `<version>` with the downloaded version. On Linux, use
`sha256sum -c SHA256SUMS-<version>.txt`; on macOS, use
`shasum -a 256 -c SHA256SUMS-<version>.txt`. These commands check every entry:
download all listed files or compare only the line for your archive. The GitHub
manifest covers the platform archives, standalone executable and delivery documents.

Obtain the checksums from the official release. A SHA-256 digest verifies file integrity against that reference; it is not a digital publisher signature.


## Update diagnostics

Use **Help > View Console...** or **Ctrl+Shift+L** for live diagnostics. **Help > Changelogs...** opens the Markdown release notes viewer. The update procedure above applies to the official channel client; older trial clients need their existing configuration for the transition.

<p align="center"><img src="images/help-console-changelog.png" alt="Help menu with update checks, console and release notes." width="300"></p>
<p align="center"><em>Help menu with update checks, console and release notes.</em></p>

<!-- wiki-navigation -->

---

[← Previous : Prerequisites](Prequisites) · [Contents](Home#choose-a-guide) · [Next : How to use →](UseApplication)
