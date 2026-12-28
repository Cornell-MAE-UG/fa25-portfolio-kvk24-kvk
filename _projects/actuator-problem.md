---
layout: project
title: Actuator and Bar Sketch 
description: Class project with Sketch 
technologies: [Static analysis, mechanism design]
image: /assets/images/actuator-sketch.png
---

<style>
/* Show the project picture on the right on this page */
.project-image { float: right; margin: 10px 0 20px 25px; }
</style>

## Overview
For Statics and Mechanics of Solids, I designed a three-pin mechanism that lifts as much weight as possible within a 150 cm × 50 cm space. It uses one linear actuator from a supplier catalog and one rigid rod. The actuator's length is the only thing that moves, so the mechanism has a single degree of freedom.

## Approach
I placed the two ground pins 100 cm apart and joined a 70 cm rod to the actuator at the lifting point. At full stroke, the lifting point would rise to 592 mm, above the 500 mm limit, so the height of the space set the design rather than the actuator's reach. I found the geometry at the 500 mm limit, then used the method of joints at the lifting point to solve for the rod force and the load.

## Results
- **Lifting capacity:** 51.15 kN at full height, from an actuator rated at 35.8 kN
- **Force in the rod:** 36.5 kN in compression
- **Stroke used:** 310.5 mm of the 457.4 mm available

## Key Takeaway
The actuator and rod share the load, so the mechanism can hold more than the actuator's own rating. The limit on height came from the space, not the actuator.

## Full Solution
<iframe src="{{ "/assets/Portfolio-Sketch-2.pdf" | relative_url }}#view=FitH" title="Actuator and bar solution" width="100%" height="800px" style="border: 1px solid #d5d9e0;"></iframe>
