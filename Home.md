# Mooring Design Simulator — Wiki

Mooring Design Simulator originated from the work of Arnaud Le Fur, then an engineering student, during a 2014 internship at Ifremer’s LOPS laboratory entitled “Développement et validation d’un logiciel de simulation de ligne de mouillage” (“Development and validation of software for simulating mooring lines”). The aim was to replace two MATLAB programs used by the oceanographic community: Runmoor and Mooring Design and Dynamics (MDD). With the original Python 2 and Qt4 version no longer maintainable and subject to certain limitations, we have resumed its development using Python 3.14 and PySide6.

In the late 1990s, the calculations needed to design a mooring were generally performed using MATLAB routines. Mooring diagrams could still be drawn by hand, as illustrated by the historical document below.

<p align="center">
  <a href="images/Pirata_10w.jpg"><img src="images/Pirata_10w.jpg" alt="Historical example of a PIRATA mooring deployment plan." width="420"></a>
</p>

<p align="center"><em>Historical example of a PIRATA mooring deployment plan.</em></p>

## Documentation

This wiki covers changes through **v2.1.0-RC16**.

Start with [Installation](Installation), then follow [Use the Application](UseApplication). The [interface guide](Interface) details constraints and views; [Modelisation](Modelisation) explains physical conventions and result interpretation.

![Design and scientific target on an FC4 instrument](images/design-scientific-target.png)

## Guides

| Need | Page |
| --- | --- |
| Requirements and installation | [Prerequisites](Prequisites), [Installation](Installation) |
| Build, simulate and prepare a mooring | [Use the Application](UseApplication) |
| Controls, constraints and scenarios | [Interface guide](Interface) |
| Extend the Excel library and its images | [Component library guide](Component-library) |
| Understand calculations and outputs | [Modelisation](Modelisation) |
| Compare V1 and V2 models | [V1 to V2 evolution](Evolutions) |
| Limitations and diagnosis | [Known issues](Issues) |
| Author and license | [Author](Author), [License](License) |

## History

Changes by version are recorded in the public MDS [CHANGELOG.md](https://github.com/jgrelet/MooringDesignSimulator/blob/main/CHANGELOG.md).

[Version française](Home-fr).
