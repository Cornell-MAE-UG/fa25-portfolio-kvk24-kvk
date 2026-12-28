---
layout: project 
title: Heat Transfer Device 
description: Thermodynamics Portfolio Problem 2025 and Extra Credit
technologies: [Heat exchanger testing, thermodynamic analysis]
image: /assets/images/HeatTransferDevice.png
---

<style>
/* Show the project picture on the right on this page */
.project-image { float: right; margin: 10px 0 20px 25px; }
</style>

## Overview
For my Thermodynamics class, I tested a small water-to-water heat exchanger and used what I learned to analyze an industrial one, the Alfa Laval T2. In both, hot and cold water flow through separate channels and never mix. The heat passes through the metal between them.

## Approach
In the lab, my group pumped heated and chilled water through the exchanger and recorded the temperatures going in and out. We compared parallel flow, where both streams run the same way, with counterflow, where they run in opposite directions. We also tried a hotter inlet and a restricted hot-water tube. I then applied mass, energy and entropy balances to the T2 at assumed operating conditions and predicted how cutting its hot-water flow would change its performance.

## Results
- **Parallel flow:** hot water cooled from 43.1°C to 27.3°C, and cold water warmed from 4.0°C to 23.6°C
- **Counterflow:** hot water cooled from 43.1°C to 23.0°C, and cold water warmed from 6.3°C to 28.1°C
- **Alfa Laval T2:** about 26 kW of heat transfer at the assumed conditions
- **Reduced hot-water flow:** cutting it from 0.25 to 0.12 kg/s would lower heat transfer to about 19 kW

## Key Takeaway
In counterflow, the cold water left 5.1°C warmer than the hot water did. Parallel flow can't do that, because the two streams can only approach the same temperature. Changing only the flow direction can recover more heat from the same device.

## Full Solution
<iframe src="{{ "/assets/Heat-Exchanger-Portfolio-2.pdf" | relative_url }}#view=FitH" title="Heat exchanger solution" width="100%" height="800px" style="border: 1px solid #d5d9e0;"></iframe>
