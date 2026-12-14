---
layout: project
title: Wind Turbine Blade Design
description: Designed, 3D printed and wind tunnel tested blades for a small wind turbine (MAE 4272, Cornell, Fall 2026). 
---

## Project Overview

My team of three designed, 3D printed and wind tunnel tested blades for a small wind turbine. The goal was to get the most power at a wind speed of 5 m/s, which is close to the most common speed in the wind conditions we were given. The rotor also had to stay under 2,000 rpm, blades were limited to 6 in, and power was capped at 2.0 W.

## Design Process

We compared airfoil shapes using XFOIL data and chose the SG6043, a wind turbine airfoil with about 19% more lift per unit drag than the NACA 4412 we had used in an earlier lab. We then used blade element theory to twist the blade so that each of its 16 stations met the wind at the airfoil's most efficient angle, targeting 1,800 rpm at 5 m/s. To reduce print risk, we kept a proven tapered chord from a previous lab blade. The final geometry was modeled in CAD and 3D printed.

![CAD model of the twisted, tapered SG6043 blade](/assets/images/blade-cad.png)
*CAD model of the twisted, tapered SG6043 blade.*

## Testing and Results

We tested the rotor at 4, 5 and 6 m/s, slowing it in steps with an electromagnetic brake and recording torque and speed to build power curves. The rotor produced up to 1.48 W. At the 5 m/s design speed, though, its power peaked at 1,235 rpm instead of 1,800 rpm. We traced the gap to Reynolds number. The small blades operated at about half the Reynolds number of the airfoil data we designed with, so drag was higher than predicted and the best operating point moved to a lower speed. A next version would select the airfoil from data at the blade's real operating conditions and design for a lower rotor speed.

![Measured power vs. rotor speed at 4, 5 and 6 m/s](/assets/images/power-curves.png)
*Measured power vs. rotor speed at three wind speeds. The peaks sit well below the 1,800 rpm design point.*

## My Contribution

I worked with a teammate on the design calculations, including airfoil selection and the blade element spreadsheet that set the blade's twist. I helped run the wind tunnel tests and analyzed the test data and wrote some of the final report, including the Reynolds number analysis that explained why the design underperformed.
