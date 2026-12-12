---
layout: project
title: "Wind Turbine Blade Design Project"
subtitle: "AKA: The Art of the Angle of Attack"
date: 2026-12-08
image: assets/images/windBlades.jpeg
tags: [blades, design, testing]
---

### Project Overview
This project was part of MAE 4272 (Fluids and Heat Transfer Laboratory) at Cornell, where my team of four was asked to design the blades for a small-scale wind turbine. The blades had to be no longer than 6 inches from root to tip and fit a standard 1 inch radius hub. The turbine ran at one fixed angular velocity that our team chose, capped at 2000 rpm. It also had to work in wind that follows a Weibull distribution (k = 5, c = 5), which has a mean of about 4.59 m/s. We designed a NACA 4412 blade with twist and taper using an iterative blade-element method, checked its structure, modeled it in CAD, and then tested a printed blade in the wind tunnel.

The goal was to maximize expected power across that wind distribution, not just at one speed. We used the mean wind speed as our design point and judged success by power output, power coefficient, and how well the wind tunnel results matched our predictions. The blade fit the size constraints and stayed within the brake's torque limit, producing a peak of about 0.26 W and a power coefficient of about 3.5%. It performed best at a lower RPM and tip-speed ratio than the model predicted (about 1200 RPM and a TSR near 5, vs. 1400 RPM and 5.7), which pointed us to what to change in a second design iteration.

<p align="center">
  <img src="{{ site.baseurl }}/assets/images/finalBlade.jpeg" width="70%" alt="Final blade design">
</p>

---

### Design Process
Within the given requirements of a three-blade rotor printed in Accura 25, our team started from the project objective: maximize expected power across a realistic wind distribution, within a 6 in blade length, a 2 in axial depth, and a brake limited to 3.5 N·cm, 2000 RPM and 2 W. We anchored the design to the mean wind speed of the Weibull distribution (4.59 m/s) and hypothesized that a blade with twist and chord taper, holding the angle of attack near its optimum along the span, would outperform an untwisted, constant-chord blade. From there we picked an airfoil, ran an iterative aerodynamic model in MATLAB to get the blade geometry, checked that geometry structurally, and finalized it in Fusion 360 for printing.

**Key Decisions**
Airfoil: We chose a NACA 4412. Its camber gives favorable lift at the low Reynolds numbers this blade operates in, and its geometry is widely available and easy to model.
Blade length: We used the full 6 in, the maximum allowed. This maximizes swept area within the dimensional constraints.
Twist and chord: We derived these from the aerodynamic calculations instead of choosing them by hand. We started from TSR = 5.81 and an angle of attack of 6°, treating both as starting values to be iterated.
Taper: The structural analysis determined it, mainly to confirm an adequate factor of safety against the 90 MPa flexural limit of the printed material (Accura 25).
Number of blades and manufacturing: The project specified three blades and 3D printing in Accura 25, so these were given requirements and not design choices. We focused our design effort on the airfoil, twist, chord and taper, and used the material's 90 MPa flexural limit as the structural constraint on the taper.

**Modeling & Analysis**
We used MATLAB to implement a blade-element approach. We divided the blade into 30 elements of equal width so that the aerodynamic conditions could vary along the span. For each element we selected an angle of attack, Reynolds number, lift coefficient and drag coefficient. The governing equations then gave the relative wind, relative wind angle, pitch angle and chord length. That geometry gave a new local Reynolds number, which we compared with the assumed one. We updated the coefficients and angle of attack and repeated the loop until it converged. A plot of angle of attack against Reynolds number showed that low Reynolds numbers need a much higher angle of attack. We used this to benchmark the pitch angle, and therefore the twist, of each cross-section. We then used a MATLAB structural analysis to set the blade's taper and confirm the factor of safety against the 90 MPa flexural limit of the printed material. We modeled the final geometry in Fusion 360 for printing. The model predicted a performance peak at λ = 5.7, α = 9.75° and 1400 RPM.

**Iterations**
Our main iteration happened inside the model. We repeated the Reynolds-number loop until the assumed and calculated values agreed, and that moved the angle of attack from the starting 6° to the 9.75° in the final design. Testing showed a gap between prediction and measurement. The measured optimum was about 1200 RPM and TSR of 4.7–5.1, compared with the predicted 1400 RPM and TSR of 5.7. This gap drives our proposed second iteration. We would use the measured optimum as the new design point, reevaluate the angle of attack, chord distribution and twist, and add aerodynamic and mechanical losses to the model.


<div style="display: flex; gap: 10px; justify-content: center; align-items: flex-start;">
  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/windBlade.png"
         alt="Blade CAD model"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      CAD model
    </figcaption>
  </figure>

  <figure style="width:48%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/windBladeTwist.png"
         alt="Blade design iterations"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      CAD model showing twist
    </figcaption>
  </figure>
</div>

---

### Testing Summary
**Test Setup**  
We tested the three-blade rotor in the MAE wind tunnel at four tunnel settings: 3.5, 4.0, 4.5 and 5.0 m/s. A pitot tube upstream of the rotor measured the actual speeds, which were 3.49, 4.08, 4.47 and 5.03 m/s. The rotor drove a dissipative brake, and we controlled the load by setting the brake current. A LabVIEW setup converted the torque brake's voltage output to torque using a calibration curve, and rotor speed was measured with a tachometer and logged into LabVIEW. At each speed we first recorded the free-spin rotor speed with no load. We then raised the brake current in steps of about 1–2 mA until the rotor stalled at 0 RPM, logging rotor speed, torque, power and brake current at each step. Free-spin speeds ran from 1,360 RPM at 3.49 m/s to 2,160 RPM at 5.03 m/s, and stall occurred at 28.0 to 46.6 mA.

**Data Analyzed**
At each load step we logged rotor speed (RPM), torque (oz-in), power (W) and brake current (mA). We processed the data in MATLAB, converting RPM to angular speed (ω = 2π·RPM/60), and used the measured wind speed to calculate the tip-speed ratio (λ = ωR/U) and power coefficient (C_p = P / ½ρAU³). We used these to plot torque vs. RPM, power vs. RPM and C_p vs. λ for all four speeds. We then compared the measured optimal wind speed, RPM and tip-speed ratio against the design predictions (4.59 m/s, 1400 RPM, λ = 5.7). We also checked the measured torque, power and speed against the brake limits.

**Results**
The blade reached a peak measured power of about 0.26 W, at 5.03 m/s, and a maximum C_p of about 3.5%, at 4.47 m/s. Torque fell steadily with RPM at every speed, as expected for a loaded rotor, and power peaked at an intermediate RPM. At the design wind speed (4.47 m/s measured), the peak-power point was near 1200 RPM, below the predicted 1400 RPM. The optimal tip-speed ratio was about 4.7–5.1, below the predicted 5.7. The blade met the dimensional constraints, and measured torque and power stayed under the brake's limits. We tested only four speeds, so we could not verify maximum expected power across the whole wind distribution.

We attribute the gap between prediction and measurement mainly to two things. First, the model assumed negligible losses and two-dimensional airfoil behavior, which is optimistic for a small blade at low Reynolds numbers. Second, we had trouble starting the rotation at low wind speeds, and the 5.03 m/s data showed a small dip in torque and power.

<figure style="width:60%; margin:0 auto; text-align:center;">
  <img src="{{ site.baseurl }}/assets/images/windBladeThumbnail.jpeg"
       alt="Test setup"
       class="project-image"
       style="width:100%;">
  <figcaption style="font-size: 0.85em; color: #777;">
    Test setup
  </figcaption>
</figure>

<div style="display: flex; gap: 10px; justify-content: center; align-items: flex-start;">
  <figure style="width:32%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/TorqueVPower.png"
         alt="Torque vs. RPM at four wind speeds"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      Torque vs. RPM
    </figcaption>
  </figure>

  <figure style="width:32%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/PwrVRPM.png"
         alt="Power vs. RPM at four wind speeds"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      Power vs. RPM
    </figcaption>
  </figure>

  <figure style="width:32%; text-align:center;">
    <img src="{{ site.baseurl }}/assets/images/TorqueVRPM.png"
         alt="Power coefficient vs. tip-speed ratio at four wind speeds"
         class="project-image"
         style="width:100%;">
    <figcaption style="font-size: 0.85em; color: #777;">
      Power coefficient vs. tip-speed ratio
    </figcaption>
  </figure>
</div>

---

### My Contribution
I developed our testing method for the wind-tunnel experiments. I defined the run procedure of setting each tunnel speed, recording free-spin RPM, then stepping up the brake current to stall while logging RPM, torque and power. I also chose the four test speeds (3.5, 4.0, 4.5 and 5.0 m/s). I assisted with analyzing our data, converting the measurements into tip-speed ratio and power coefficient, and I helped generate the torque-vs-RPM, power-vs-RPM and C_p-vs-TSR plots in MATLAB. I also presented our approach for assessment, and I wrote the performance-assessment and conclusion sections of our final report. Through this project I gained hands-on experience with experimental test design, wind-tunnel testing, and LabVIEW data acquisition. I also practiced comparing measured performance against a design model.
