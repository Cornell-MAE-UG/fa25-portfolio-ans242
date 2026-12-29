---
layout: project
title: "Compact Wind Tunnel Thrust Rig for RC Propulsion Testing"
subtitle: "AKA: A Lot of Engineering for a Little Propeller"
date: 2026-12-29
image: assets/images/fig04_cad_side_view.png
tags: [thrust, testing, wind tunnel]
---



<figure style="width:70%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/fig11_rig_at_tunnel_exit.png"
       alt="Thrust rig in the exit of the wind tunnel"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Figure 1: The rig mounted at the exit of the Burgundy Blue wind tunnel
  </figcaption>
</figure>

This was my Cornell mechanical and aerospace engineering senior design project, completed in the Fall of 2026. This was a solo project, advised by Professor Perrine Pepiot.

On the bench, the motor and propeller I tested pushed about 870 g. In a 15 m/s airstream, the same setup pushed about 570 g, a drop of 34%. That gap is why I built this rig. Design Build Fly teams have to choose motors and propellers before the plane ever flies, and a static thrust test can't tell you how much thrust disappears once the aircraft is moving.

The rig sits in the exit of Cornell's Burgundy Blue wind tunnel, a 12 in by 12 in opening, and measures propellers from 7 to 9 in across 0 to 15 m/s. The hard part was making sure the load cell saw thrust and nothing else. My first idea held the motor from a load cell on a heavy base, which meant the cell also carried the motor's weight. Hanging the motor from a linear rail fixed that: the rail takes the weight and side loads, and a bar-type load cell is the only thing restraining the motor along the thrust axis. Axial load cells sensitive enough for this range were too expensive, so I switched to a bending-beam cell that cost about $10. Put simply, it reads thrust directly, with none of the pivot-arm conversion our team's old wooden rig needs.

<div style="display: flex; gap: 10px; justify-content: center; align-items: flex-start;">
  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/fig03_cad_isometric_labeled.png"
         alt="Labeled CAD of the thrust rig"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      Figure 2: Rig CAD. The motor hangs from a linear rail carriage, and the load cell is the only restraint along the thrust axis
    </figcaption>
  </figure>

  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/fig07d_fea_factor_of_safety.png"
         alt="FEA of the motor backplate"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      Figure 3: Fusion FEA of the motor backplate, with a minimum factor of safety of about 18
    </figcaption>
  </figure>
</div>

Most of the rig is 3D printed in PETG. FEA in Fusion gave the motor backplate a factor of safety of 18, and hand calculations agreed, so a metal rig wasn't worth the weight, cost, or machining time. I calibrated the load cell over three runs from 25 to 2000 g, estimated the thrust uncertainty at ±0.37 N, and processed the data in MATLAB. Static thrust came in 4.1% below my estimate, within that uncertainty. Six of my seven performance objectives were fully met. I only had time to test one propeller, so the full 7 to 9 in range is still unverified, and next up is built-in height adjustment, more propellers, and a no-propeller run to separate out drag on the mount.

<figure style="width:70%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/fig14_wiring_diagram.png"
       alt="Wiring diagram for the thrust rig"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Figure 4: Wiring diagram. The battery runs through a 30 A fuse to the ESC and motor, and an Omega reader displays the load cell output
  </figcaption>
</figure>

<figure style="width:70%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/fig16_thrust_vs_throttle.png"
       alt="Thrust vs. throttle setting at each tunnel airspeed"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Figure 5: Measured thrust vs. throttle setting at each tunnel airspeed, from 0 to 15 m/s
  </figcaption>
</figure>

**Tools and skills:** Fusion (CAD and FEA), 3D printing, MATLAB, load cell calibration and uncertainty analysis, ESC/LiPo wiring, wind tunnel testing.

<div class="resume-download" style="text-align:center; margin-top: 20px;">
  <a href="{{ site.baseurl }}/assets/files/Senior_Design_Report_Alex_Shuey.pdf"
     class="download-button"
     download>
    Download the Full Report (PDF)
  </a>
</div>
