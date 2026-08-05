# ImmuG Halbautomatische Schlauchbaumaschine

## Overview

This repository contains the complete automation project for the **ImmuG Halbautomatische Schlauchbaumaschine (Semi-Automatic Hose Building Machine)**.

The repository serves as the central location for maintaining the machine software, documentation, electrical drawings, HMI screens, CAD files, and engineering resources throughout the machine lifecycle.

---

# Objectives

The purpose of this repository is to:

- Maintain version control of the PLC software
- Track engineering modifications
- Store machine documentation
- Preserve software backups
- Maintain electrical documentation
- Document optimization work
- Support commissioning and maintenance
- Simplify future machine development

---

# Repository Structure

```
ImmuG-Halbautomatische-Schlauchbaumaschine
│
├── Documentation/
│
├── Eplan/
│
├── HMI Screens/
│
├── Maschine Drawing STEP File/
│
├── Maschine Images/
│
├── TIA Project/
│
└── README.md
```

---

# Folder Description

## Documentation

Contains all engineering documentation related to the machine.

Examples:

- Machine documentation
- Operating instructions
- Commissioning reports
- Functional descriptions
- Optimization notes
- Maintenance procedures
- Change documentation

---

## Eplan

Contains all electrical engineering documentation.

Examples:

- Electrical schematics
- Wiring diagrams
- PLC hardware configuration
- Terminal plans
- I/O assignments
- Cabinet layouts

---

## HMI Screens

Contains Human Machine Interface resources.

Examples:

- WinCC screens
- Alarm screens
- Recipe pages
- Manual operation pages
- Diagnostic pages
- Navigation layouts

---

## Maschine Drawing STEP File

Contains mechanical CAD models of the machine.

Examples:

- STEP files
- Assembly models
- Mechanical layouts
- Machine components

These files are intended for mechanical reference and future engineering modifications.

---

## Maschine Images

Contains photographs of the complete machine.

Examples:

- Machine overview
- Control cabinet
- Pneumatic system
- Sensors
- Actuators
- Wiring
- Installation photos
- Commissioning photos

These images provide valuable documentation during troubleshooting and future maintenance.

---

## TIA Project

Contains the Siemens automation project.

Software:

- Siemens TIA Portal V19
- STEP 7 Professional
- WinCC Professional

Project contents include:

- PLC program
- Hardware configuration
- Device configuration
- HMI project
- Tag tables
- Technology objects
- PLC libraries
- Communication configuration

---

# Software

Engineering Software

- Siemens TIA Portal V19
- STEP 7 Professional
- WinCC Professional

---

# Hardware

Machine Components

- Siemens SIMATIC PLC
- Siemens HMI
- SEW-Eurodrive Servo Drives
- Distributed I/O
- Industrial Ethernet / PROFINET
- Pneumatic System
- Sensors
- Actuators

---

# Versioning

Version format

```
Major.Minor.Revision
```

Examples

```
v1.0.0
Initial Release

v1.0.1
Minor Bug Fixes

v1.1.0
New Machine Functions

v2.0.0
Major Machine Revision
```

---

# Engineering Workflow

For every engineering modification:

1. Backup the existing TIA Portal project.
2. Create a new software version.
3. Perform software modifications.
4. Test changes on the machine.
5. Validate machine functionality.
6. Document all modifications.
7. Commit the updated project.

---

# Commit Message Examples

```
Updated HMI alarm handling

Optimized cylinder sequence

Improved manual mode

Added sensor diagnostics

Modified PLC safety logic

Updated machine documentation

Updated electrical drawings

Added commissioning notes
```

---

# Backup Policy

Before any major modification:

- Backup TIA Portal Project
- Backup HMI Project
- Save project archive
- Preserve previous software version
- Document software changes

Never overwrite an existing validated project.

---

# Documentation Standards

Whenever possible, document:

- Purpose of modification
- Date
- Software version
- Engineer
- Machine status
- Test results
- Known limitations

---

# Engineering Notes

Always verify software changes before deployment.

Never modify the production software without creating a backup.

All software modifications should be traceable and documented.

---

# License

Internal Engineering Repository

This repository contains proprietary engineering information belonging to **ImmuG Rohr + Schlauch GmbH**.

Distribution, duplication, or modification outside authorized engineering activities is prohibited.
