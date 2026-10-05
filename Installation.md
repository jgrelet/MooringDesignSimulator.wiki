# Installation

French version: [Installation (français)](Installation-fr).

## Binary installation

Choose a compatible archive from the files attached to the required GitHub release:

[Download the mooringDesignSimulator-v2 binaries](https://1drv.ms/f/c/be92ea594b94cdce/IgAfXMAZMKe4RaSl96BxX8dJAYGNgDWp-cUukze5fb-j1Eg?e=F0Br07)

Download the archive for the target operating system, extract it into a working folder, then run the supplied executable.

Keep the executable together with the `library/` and `examples/` folders.

**Upgrading from v2.0.12** : replace the `library/` folder, then use **Library → Reload current library**.

**Examples** : open `examples/demo/FC1.mooring.sqlite3` or import the V1 scripts `examples/demo/Luckyscale.py` / `examples/demo/Microrio.py` (see [How to use the application](UseApplication)).

## Installation and first use

See the [detailed instructions](https://github.com/jgrelet/MooringDesignSimulator/blob/main/INSTALLATION.md). This public repository contains documentation; the application source is maintained in a private repository.

## Preserve a V1 library during migration

Keep a copy of custom V1 libraries. V2 ships `library/Library-v2.xls` and `Library-v2.sqlite3`. For a recognized legacy library, use the offered conversion to a separate file; preserve its original. Incompatible formats are rejected. See [Usage](UseApplication).

## Verify the download (SHA-256)

If the release provides `mooringDesignSimulator-release.zip.sha256`, download it beside the ZIP before extracting the archive. In PowerShell, compare the two digests:

```powershell
Get-FileHash .\mooringDesignSimulator-release.zip -Algorithm SHA256
Get-Content .\mooringDesignSimulator-release.zip.sha256
```

They must match (ignoring letter case). On Linux, use `sha256sum -c mooringDesignSimulator-release.zip.sha256`; on macOS, use `shasum -a 256 -c mooringDesignSimulator-release.zip.sha256`.

After extraction, check `mooringDesignSimulator.exe` against `mooringDesignSimulator.exe.sha256` in the same way. The separate release asset `SHA256SUMS-<version>.txt` lists the executable, ZIP and changelog digests.

Obtain the checksums from the official release. A SHA-256 digest verifies file integrity against that reference; it is not a digital publisher signature.
