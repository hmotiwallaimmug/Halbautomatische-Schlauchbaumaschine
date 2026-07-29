# ImmuG Halbautomatische Schlauchbaumaschine

## Overview

This repository contains the complete automation project for the **ImmuG Halbautomatische Schlauchbaumaschine (Semi-Automatic Hose Building Machine)**.

The purpose of this repository is to provide centralized version control for all software, documentation, and configuration files related to the machine.

---

## Project Objectives

* Maintain version history of PLC and HMI software
* Store machine documentation and electrical references
* Track software modifications and improvements
* Enable collaboration between engineers
* Preserve backups of released machine versions
* Document commissioning and maintenance changes

---

## Repository Structure

```text
/
├── PLC/
│   ├── TIA Portal Project
│   ├── PLC Backups
│   └── Archive
│
├── HMI/
│   ├── WinCC Runtime
│   └── Screens
│
├── Drives/
│   ├── SEW Drive Parameters
│   ├── Startup Files
│   └── Documentation
│
├── Electrical/
│   ├── Wiring Diagrams
│   ├── IO Lists
│   └── Hardware Configuration
│
├── Documentation/
│   ├── Machine Manual
│   ├── Operating Instructions
│   ├── Commissioning Notes
│   └── Change Log
│
├── Images/
│
└── README.md
```

---

## Software

### PLC

* Siemens TIA Portal V19
* STEP 7 Professional

### HMI

* WinCC Runtime Professional

### Drives

* SEW-EURODRIVE Motion/Drive Configuration

---

## Hardware

* Siemens SIMATIC PLC
* Siemens HMI Panel
* SEW-EURODRIVE Servo Drives
* Distributed I/O

---

## Versioning

Version format:

```
Major.Minor.Revision
```

Example:

```
v1.0.0    Initial Release
v1.1.0    New Features
v1.1.1    Bug Fixes
v2.0.0    Major Machine Update
```

---

## Branch Strategy

* **main** – Stable production version
* **develop** – Ongoing development
* **feature/*** – New features
* **hotfix/*** – Emergency production fixes

---

## Commit Message Format

Examples:

```
Added new HMI alarm screen

Updated SEW drive parameters

Fixed conveyor homing sequence

Improved safety interlock logic

Adjusted recipe handling

Updated machine documentation
```

---

## Backup Policy

Before every major modification:

* Create a complete TIA Portal archive
* Export hardware configuration
* Backup HMI project
* Backup SEW drive parameters
* Tag the release in Git

---

## Documentation

Include whenever available:

* PLC Program
* HMI Project
* Hardware Configuration
* Electrical Drawings
* Machine Manual
* Network Configuration
* Drive Parameters
* Commissioning Reports
* Maintenance Notes

---

## Notes

This repository is intended for engineering, commissioning, maintenance, and future software development of the ImmuG Halbautomatische Schlauchbaumaschine.

Always validate software changes on a test system before deploying to production equipment.

---

## License

Internal engineering repository.

Unauthorized distribution or modification is prohibited without approval from the project owner.
