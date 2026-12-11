# TJS-Quotes
Quoting app

## Frame 2D (`frame.html`)
Standalone 2D frame analysis page (direct stiffness method, linear elastic, first order).
Draw nodes and members, set supports and pinned member ends, add load cases and
AS/NZS 1170.0 combinations, and view bending moment, shear, axial and deflected shape
diagrams with reactions. Steel library sections (UB, UC, PFC, SHS) are checked to AS 4100:2020
(section and member capacity in bending, compression, shear and combined actions), with
per-member restraint segments and effective length factors. MGP10, MGP12, F17 and LVL timber sections
are checked to AS 1720.1:2010 (k1 per load case, k12 stability, j2 creep on long-term deflection). The Report button builds a
printable calculation report (download as .html, or print to PDF). Section values are typical
catalogue data; verify against current manufacturer tables.

## Frame 3D (`frame3d.html`)

A 3D space frame analysis page, a companion to Frame 2D (which is unchanged). It runs in any browser with no build step.

- Direct stiffness method with 6 degrees of freedom per node: axial, biaxial bending, shear and torsion, member roll angle and pinned member ends. A node lying on a member is connected to it automatically, and the member is still designed as one span.
- Orbit, pan and zoom view with 3D, front, side and plan presets. Diagrams for major and minor moment, shear, axial force and torsion, plus the deflected shape and a colour map of design ratios.
- AS 1720.1 timber and AS 4100 steel checks, extended to biaxial bending by adding the major- and minor-axis ratios. Torsion is reported but not checked.
- SLS deflection relative to each span's chord, with j2 creep for long-term timber combinations.
- A printable or downloadable calculation report.
- Includes a pergola preset built from the "Pergola beam model" drawing: a 10.7 m front, the right side running 8.15 m back, and rafters bearing on the boundary wall.
