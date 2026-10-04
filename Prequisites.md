# Prerequisites

French version: [Prérequis](Prequisites-fr).

Packaged archives do not require Python, Conda or Git. Extract the files and keep the supplied library; see [Installation](Installation).

A desktop environment capable of running Qt is required. Use an archive matching your operating system and architecture. The source code remains private.

## Linux note

If Qt fails with an `xcb` platform-plugin error, reinstalling this package usually fixes the issue:

```bash
sudo apt-get install --reinstall libxcb-xinerama0
```
