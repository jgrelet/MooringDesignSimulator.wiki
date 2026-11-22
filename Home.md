# Mooring Design Simulator — Wiki

Mooring Design Simulator originated from the work of Arnaud Le Fur, then an engineering student, during a 2014 internship at Ifremer’s **Laboratoire d’Océanographie Physique et Spatiale** [(LOPS)](https://www.umr-lops.fr/) entitled “Développement et validation d’un logiciel de simulation de ligne de mouillage” (“Development and validation of software for simulating mooring lines”). The aim was to replace two MATLAB programs used by the oceanographic community: Runmoor and Mooring Design and Dynamics (MDD). With the original Python 2 and Qt4 version no longer maintainable and subject to certain limitations, we have resumed its development using Python 3.14 and PySide6.

In the late 1990s, the calculations needed to design a mooring were generally performed using MATLAB routines. Mooring diagrams could still be drawn by hand, as illustrated by the historical document below.

<p align="center">
  <a href="images/Pirata_10w.jpg"><img src="https://raw.githubusercontent.com/wiki/jgrelet/MooringDesignSimulator/images/Pirata_10w.jpg" alt="Historical example of a PIRATA mooring deployment plan." width="420"></a>
</p>

<p align="center"><em>Historical example of a PIRATA mooring deployment plan.</em></p>

## Two applications and a shared solver core

Mooring Design Simulator includes two separate applications, both of which are cross-platform (**Windows, Linux and macOS**):

- **The Python / PySide6 application**, which serves as the reference for the features and workflows described in this guide.
- **The Rust / mds-gui port**, a native application that tracks changes in the Python version. It uses the same component library and SQLite `*.mooring.sqlite3` project files; however some interface elements and controls may differ.

**mds-core** is the experimental solver (computation engine) written in Rust and shared by both applications. It is a *crate*, the Rust equivalent of a library: it performs numerical calculations and is not a third application. The Python application can use this engine instead of its own Python solver. See [What’s new](Whats-new) for availability and [Advanced features](Interface#solver-engine) for engine selection.

To test the Rust application in an existing installation, add its binary beside the `library/` folder; neither Rust nor Python needs to be installed. Available binaries depend on platform and architecture; macOS builds are made on request. See [Installation](Installation#rust-application).

## Choose a guide

Start with Installation, then How to use. Advanced features covers calculations and documents; Modelisation explains physical conventions.

| Need | Page |
| --- | --- |
| Discover additions and the covered version | [What’s new](Whats-new) |
| Install or replace the binary | [Prerequisites](Prequisites), [Installation](Installation) |
| Learn the interface and build a line | [How to use](UseApplication) |
| Configure the solver, adjust cables and read results | [Advanced features](Interface) |
| Edit components and their images | [Component library guide](Component-library) |
| Understand physical conventions | [Modelisation](Modelisation) |
| Compare V1/V2 models and formats | [V1 to V2 evolution](Evolutions) |
| Diagnose a difficulty | [Known issues](Issues) |
| Author and licence | [Author](Author), [License](License) |

[Documentation française](Home-fr).

<!-- wiki-navigation -->

---

[← Previous : License](License) · [Contents](Home#choose-a-guide) · [Next : What’s new →](Whats-new)
