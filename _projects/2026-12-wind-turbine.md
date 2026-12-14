---
layout: project
title: Wind Turbine Blade Analysis
description:  
technologies: [MATLAB, Fusion 360, Miscosoft Excel, Ansys Fluent]
image: /assets/images/mae4272_cover.jpg
imagealt: 3D printed wind turbine.  
hidden: false
---
Our team designed, fabricated, and tested a three-inch bladed wind turbine to maximize mechanical power output under the specified wind conditions. The design was constrained by a maximum blade length of 6 inches, compatibility with a 1-inch radius hub, and limitations on torque, bending stress, and rotational speed. To determine the optimal blade geometry, we used MATLAB to evaluate 225 combinations of chord and pitch distributions while maintaining a NACA 4412 airfoil coss-section. The final design was selected based on the highest predicted mechanical power at 8~m/s while satisfying the modeled design constraints.

Wind tunnel testing was conducted at freestream velocities of 4, 5, 6, and 8 m/s. The highest measured mechanical power was increased from 0.074 W at 4 m/s to 2.046 W at 8 m/s. However, the experimental power output was consistently lower than the simulated predictions, with reductions ranging from 60.1\% to 88.5\% . At 8 m/s, maximum power occurred at approximately 2,520 RPM, exceeding the 2,000 RPM operating constraint. Potential sources of these discrepancies include mechanical friction, Reynolds number effects, and manufacturing variations. Overall, the results demonstrate the importance of accounting for mechanical losses and optimizing blade geometry under realistic operating conditions.


The full report can be downloaded [at this link]({{ "/assets/reports/2026-12-14-mae4272-report.pdf" | relative_url }}) in PDF format.
