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
