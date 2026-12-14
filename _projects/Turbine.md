---
layout: project
title: Wind Turbine Design
description: Report on the design of a wind turbine blade.
---

Our group designed a small wind turbine rotor with 6 in blades to maximize power at 5 m/s, which is near the peak (4.78 m/s) of the Weibull wind distribution we were given. The rotor also had to stay below 2,000 rpm and 2.0 W. We chose the SG6043 airfoil because its XFOIL polar at Re = 50,000 gave a lift-to-drag ratio of 39.7 at 8.75°, about 19% higher than the NACA 4412 we used in Lab 5. Using blade element theory, we set the twist at 16 stations so every section sat at 8.75°, for a design tip speed ratio of λ = 5.7 (about 1,800 rpm at 5 m/s). We kept the tapered chord from our Lab 5 blade because it had already printed well and survived testing.

We tested the rotor in the wind tunnel at 4, 5 and 6 m/s, loading it with an electromagnetic brake and logging torque and rotor speed to calculate shaft power. Peak power was 0.224, 0.537 and 1.482 W, giving power coefficients of 0.075, 0.092 and 0.152. At every wind speed, though, the peak fell at λ ≈ 3.9 to 4.3 instead of 5.7. At 5 m/s the rotor made its most power at 1,235 rpm, and at the 1,800 rpm design speed it produced only 0.296 W, about 55% of its peak. The 2.0 W limit was never reached, but the lightly loaded rotor went over 2,000 rpm at 5 and 6 m/s.

The most likely reason for the shift is that our airfoil data didn't match the flow the blades actually saw. The blade's chord Reynolds numbers were about 2.4 to 3.4 × 10⁴, roughly half the Re of the polar we designed with, so the real lift-to-drag ratio was lower. Extra drag hurts most at high blade speeds, which pushed the optimum to a lower tip speed ratio. Ignoring induction and reusing the Lab 5 chord likely added to the gap. In a second iteration we would choose the airfoil from polars at the blade's actual Reynolds number, design for λ ≈ 4 to 4.5 and size the chord for the SG6043. As a team, Lilly and Maggie handled the design calculations, Helen built the CAD model, and we finished all work on time.
