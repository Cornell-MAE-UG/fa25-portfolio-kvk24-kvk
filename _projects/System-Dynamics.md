---
layout: project
title: System Dynamics
description: Autonomous sailboat steering (MAE 3260 group project)
technologies: [MATLAB]
image: /assets/images/maxresdefault 1.jpg
imagealt: Autonomous sailboat with bright green sails on a lake
---

<style>
/* Show the project picture on the right on this page */
.project-image { float: right; margin: 10px 0 20px 25px; }
</style>

## Overview
For our MAE 3260 (System Dynamics) final project, my group (Sofia Savoia, Henry Ainscough, Kayla Palumbo and I) studied how a sailboat can steer itself. An autonomous sailboat can gather ocean data for months on wind power alone, but with no one at the helm its heading drifts: the sail pushes the bow toward the wind (weather helm), waves knock it around, and nothing corrects it.

We started from the published nonlinear model of the Vaimos sailboat robot (Clement, 2013). Holding boat speed constant and assuming small angles, we reduced its yaw equation to a first-order Nomoto steering model, G(s) = K / (s(Ts + 1)), with T ≈ 0.167 s and K ≈ 0.29 1/s. Sharing one model let each of us study a different part of the same boat:

- **Open-loop model (Kayla):** state-space and transfer-function forms, Bode plots at 0.5, 1.0 and 1.74 m/s, and rudder-step tests against the full nonlinear model.
- **Course-change autopilot (Henry):** a proportional controller for 30° turns with a ±25° rudder limit and a 0.5 s servo lag, plus a Routh analysis of the highest gain before the turn oscillates.
- **Disturbance rejection (Sofia):** P versus PI control against weather helm and wave disturbances.
- **Passive windvane self-steering (me):** a small wind vane linked to the rudder that steers the boat with no motor or battery.

### My part: windvane self-steering
I modeled the vane as a rotational mass-spring-damper in which the aerodynamic moment on the vane acts as the spring. Its stiffness grows with the square of the apparent wind speed, so the vane's natural frequency rises with wind speed while its damping ratio falls: the stronger the wind, the faster and less damped the vane becomes. With my first damping value (0.006 N·m·s), the damping ratio dropped to 0.10 at 5 m/s and gusts near 15 rad/s were amplified five times, so the vane would flutter and shake the rudder. I raised the damping to 0.02 N·m·s, which cut the strong-wind peak to about 1.6 while keeping the vane fast enough in light air.

I then put the vane in the steering loop with a linkage ratio of 1.2 (the same as the autopilot gain) and simulated a 30° course change in MATLAB at 1, 2 and 5 m/s of apparent wind. In every case the vane-steered boat settled in about 11 s with no overshoot, nearly matching the electric proportional autopilot.

## Key Takeaways
- **A simple model is great.** The linear Nomoto model was within 1.3% of the full nonlinear model for a 5° rudder step, but overpredicted the yaw rate by 6.5% for a 20° step because rudder drag slows the boat. Linear models work well for small corrections, less so for big turns.
- **Speed changes how strongly the boat steers, not how fast it responds.** Going from 0.5 to 1.74 m/s raised the rudder-to-heading gain by about 10.9 dB, while the 6 rad/s break frequency stayed the same.
- **Real actuators set the limits.** An ideal proportional autopilot asked for 36° of rudder, past the 25° stall limit. With the limit and servo lag included, it still made a 30° turn in 9.2 s with no overshoot. The servo lag is what caps the gain: by the Routh criterion, the turn starts to oscillate above a gain of about 27.6.
- **Integral action removes constant disturbances.** Weather helm acts like a 5.4° rudder offset. Proportional control leaves the boat about 4.5° off course, while PI control removes that error in about 25 s. At the roughly 1 rad/s wave frequency, P and PI performed about the same, and a 3° wave disturbance caused only about 0.9° of heading oscillation.
- **Passive control can match active control.** The vane's dynamics (3 to 15 rad/s) are much faster than the boat's dominant closed-loop pole (0.37 rad/s), so the boat barely notices them and the vane behaves like an almost ideal proportional gain, with no power use and no electronics to fail.
- **A windvane has real trade-offs.** With no integral action it shows the same 4.5° weather-helm offset as proportional control. It holds a fixed angle to the wind rather than a compass heading, so a wind shift changes the boat's course. In very light wind, the vane's moment can drop below pivot friction and it stops steering.
- **Damping has to work across the whole operating range.** Damping that suits strong wind overdamps the vane in light air, so the choice is a compromise, checked against the boat's slower dynamics.

## Full Report
{% assign report = "/assets/MAE 3260 Final Group Work_ Exploring a System of Interest 2.pdf" | relative_url | replace: " ", "%20" %}
<iframe src="{{ report }}" width="100%" height="800px" style="border: none;"></iframe>

[Open or download the full report (PDF)]({{ report }})
