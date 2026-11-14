# Installation

French version: [Installation (français)](Installation-fr).

## Binary installation

Download the latest available version from GitHub or the OneDrive mirror:

- [GitHub releases](https://github.com/jgrelet/MooringDesignSimulator/releases)
- [OneDrive mirror](https://1drv.ms/f/c/be92ea594b94cdce/IgAfXMAZMKe4RaSl96BxX8dJAfWHU9u-r8ky-FK3yJPCdiw?e=hUyrJx)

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
