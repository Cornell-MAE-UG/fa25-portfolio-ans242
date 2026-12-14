---
layout: project
title: "Wind Turbine Blade Design Project"
subtitle: "AKA: The Art of the Angle of Attack"
date: 2026-12-08
image: assets/images/windBlades.jpeg
tags: [blades, design, testing]
---

<div style="display: flex; gap: 10px; justify-content: center; align-items: flex-start;">
  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/windBlade.png"
         alt="Final blade CAD model"
         class="project-image"
         style="width:100%;">
  </figure>

  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/windBladeTwist.png"
         alt="Final blade CAD showing the twist"
         class="project-image"
         style="width:100%;">
  </figure>
</div>
<p style="text-align:center; font-size: 0.85em; color: #777; margin-top: 0;">
  Figure 1: Blade CAD
</p>

In MAE 4272 at Cornell, my team of four designed the blades for a small wind turbine. The rotor had three blades, each no longer than 6 inches, mounted on a 1 inch hub and printed in Accura 25. It ran at one fixed speed, capped at 2000 rpm, in wind that follows a Weibull distribution with a mean of about 4.59 m/s. That meant the goal wasn't peak power at one wind speed. We needed to maximize expected power across the whole range, and we judged ourselves on power output, power coefficient, and how closely the wind tunnel matched our predictions.

We anchored the design to the mean wind speed and chose a NACA 4412 airfoil for its lift at low Reynolds numbers. We used the full 6 inches to maximize swept area. The heart of the work was a MATLAB blade-element model: we split the blade into 30 elements, guessed an angle of attack, Reynolds number, and lift and drag for each, solved for chord and pitch, then checked the resulting Reynolds number against the guess and repeated until they agreed. That loop pushed our angle of attack from a starting 6° to 9.75°, and it showed that low Reynolds numbers demand much higher angles, which set the twist along the span. A structural check set the taper and confirmed the safety factor against the printed material's 90 MPa flexural limit. The model predicted a peak at 1400 rpm and a tip-speed ratio of 5.7.

<figure style="width:60%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/windBladeThumbnail.jpeg"
       alt="Test setup in the MAE wind tunnel"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Figure 2: Test setup in the MAE wind tunnel
  </figcaption>
</figure>

We tested the printed rotor in the wind tunnel at four speeds between 3.5 and 5.0 m/s, with a pitot tube confirming the actual values. At each speed, we recorded the free-spin rpm, then raised the brake current in small steps until the rotor stalled, logging rpm, torque, and power along the way. In MATLAB, we turned that data into tip-speed ratio and power coefficient. The blade peaked at about 0.26 W and a power coefficient of about 3.5%, with torque and power staying under the brake's limits. However, the best performance came near 1200 rpm and a tip-speed ratio of 4.7 to 5.1, below our prediction. We think the model was too optimistic: it assumed negligible losses and two-dimensional airfoil behavior, which is a stretch for a small blade at low Reynolds numbers. For a second iteration, I'd use the measured optimum as the new design point and add losses to the model. With only four wind speeds, we also couldn't verify performance across the full distribution.

<figure style="width:70%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/TorqueVRPM.png"
       alt="Power coefficient vs. tip-speed ratio at four wind speeds"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Figure 3: Power coefficient vs. tip-speed ratio at four wind speeds
  </figcaption>
</figure>

My main contribution was the testing. I designed the run procedure (set the tunnel speed, record free-spin, step the brake to stall) and chose the four test speeds. I helped analyze the data and generate the torque, power, and power coefficient plots in MATLAB, presented our approach for assessment, and wrote the performance-assessment and conclusion sections of our final report. Throughout this project, I gained hands-on experience with experimental design, wind tunnel testing, and LabVIEW data acquisition, and got to see firsthand how important it is to compare theoretical predictions with experimental results and understand where discrepancies come from.