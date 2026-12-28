---
layout: project
title: Torque Wrench
description: Horizontally indicating torque wrench (MAE 3270 design project)
technologies: [Fusion 360, ANSYS, MATLAB]
image: /assets/images/Screenshot 2026-12-28 at 6.48.55PM.png
imagealt: CAD model of the torque wrench
---

<style>
/* Show the project picture on the right on this page */
.project-image { float: right; margin: 10px 0 20px 25px; }
</style>

## Overview
For our Mechanics of Materials (MAE 3270) design project, we designed a 3/8 in drive, horizontally indicating torque wrench rated for 600 in-lbf. The handle works as a cantilever spring: it bends under load, and its deflection at the grip is read against an indicator bar. The design had to deflect at least 1.0 in at full torque while keeping safety factors of at least 2 against yield and crack growth, and 1.5 against fatigue.

We first analyzed the given baseline, an M42 steel handle, with hand calculations and FEM in ANSYS. It deflected only 0.42 in and had a crack-growth safety factor of 1.06, so it failed two requirements. Because the deflection at a given stress scales with 2σL²/(3Eh), the most sensitive wrench uses a material with a high allowable stress relative to its stiffness, and M42's low fracture toughness limited its usable stress to about 19 ksi.

Our redesign uses Ti-6Al-4V with a 0.375 in × 0.625 in handle section, which I modeled in Fusion 360. Its FEM deflection of 1.14 in agrees with the hand calculation within about 1%, and it meets every requirement, with safety factors of 2.78 (yield), 4.69 (crack growth) and 1.54 (fatigue) at the nominal 41 ksi handle stress. The new wrench is about 2.4 times as sensitive as the baseline and about 40% lighter, for roughly $0.70 more in material.

## Full Report
{% assign report = "/assets/MAE 3270 Design Project.pdf" | relative_url | replace: " ", "%20" %}
<iframe src="{{ report }}" width="100%" height="800px" style="border: none;"></iframe>

[Open or download the full report (PDF)]({{ report }})
