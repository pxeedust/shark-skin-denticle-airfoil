# Shark Skin Denticle Airfoil Study

This repository contains geometry and setup files for a biomimetic airfoil study inspired by shark-skin denticles. The project combines denticle coordinate data, NACA airfoil coordinate sets, CAD exports, and an ANSYS Workbench setup for aerodynamic modelling.

## Contents

| Path | Description |
| --- | --- |
| `denticle_coordinates.txt` | 3D coordinate points for the denticle profile, in millimetres. |
| `NACA4410.txt` | Tabulated NACA 4410 coordinate data. |
| `NACA6410.txt` | Tabulated NACA 6410 coordinate data. |
| `NACA6412.txt` | Tabulated NACA 6412 coordinate data. |
| `NACA63_415.txt` | Tabulated NACA 63-415 coordinate data. |
| `NACA0012.geo` | Gmsh geometry definition for a NACA 0012 profile. |
| `*.xlsx` | Spreadsheet workbooks used to generate or inspect coordinate sets. |
| `*.SLDPRT`, `*.STEP`, `*.x_t` | SolidWorks and CAD exchange models for the airfoil geometries. |
| `NACA4410.wbpj` and `NACA4410_files/` | ANSYS Workbench project files for the NACA 4410 case. |

## Suggested Workflow

1. Review or edit airfoil coordinate data in the text files or spreadsheets.
2. Import the CAD exchange files into SolidWorks, ANSYS SpaceClaim/DesignModeler, or another compatible CAD tool.
3. Open `NACA4410.wbpj` in ANSYS Workbench 2024 R1 or later to inspect the existing fluid-flow project setup.
4. Regenerate meshes or solver outputs locally instead of committing generated cache files.

## Repository Notes

- Third-party reference PDFs are intentionally ignored by Git. Add links or formal citations instead of redistributing copyrighted papers or books.
- ANSYS and CAD binaries are included only where they describe the project setup or model geometry.
- Generated solver output, caches, autosaves, and temporary files should not be committed.
- No license has been selected yet. Add a `LICENSE` file before publishing if others should be allowed to reuse or modify the project.

## Tools Used

- SolidWorks for part modelling and CAD export.
- ANSYS Workbench 2024 R1 for the fluid-flow project setup.
- Gmsh-compatible `.geo` geometry for the NACA 0012 profile.
