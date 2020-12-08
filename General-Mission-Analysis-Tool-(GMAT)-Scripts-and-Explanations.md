GMAT stands for General Mission Analysis Tool. This is an open source framework from NASA that allows high-fidelity mission planning. Find more information about this tool here:

https://opensource.gsfc.nasa.gov/projects/GMAT/index.php

## LEO-to-GEO Model

Script location: https://github.com/phase4space/p4xt/blob/main/GMAT/ORIcubesat.script

Script resources: 
https://github.com/phase4space/p4xt/blob/main/GMAT/SolarCel.jpg
https://github.com/phase4space/p4xt/blob/main/GMAT/Steel.jpg
https://github.com/phase4space/p4xt/blob/main/GMAT/ori_cubesat.3ds
 
### from Achim Vollhardt

## Introduction

26 October 2020

Dear all,

I have designed an initial GMAT script for a 6U (=6kg) cubesat with an
initial orbit matching the JCSAT-18  GTO from the Dec 2019 SpaceX launch.

First burn is a apogee raising maneuver to GTO+300 km (direct to
graveyard), required delta-v ca. 384 m/s

Second burn is to reduce the inclination to zero, required delta-v 1002 m/s.

Third and final burn is for circularization, required delta-v is 851 m/s.

Total required delta-v = 2237 m/s.

-------------------------------
HOWEVER:

The script currently uses impulsive (instantaneous) burns. For finite
burns, expect some additional cosine losses as the burn times will be
huge due to the low thrust and the maneuvers have to be spread out over
multiple passes.

1.25mN for 6 kg results in 2.1E-4 m/s2

This would result in 21 days (!) of burn time just for the first maneuver..

So clearly, this script does not fully represent what is
required. Much more likely a slow (weeks, if not months) spiraling up to
the destination orbit is required with multiple passes through the Van
Allen belts.


## LEO-to-GEO Model with Electric Propulsion

Script location: https://github.com/phase4space/p4xt/blob/main/GMAT/ORIcubesat_electric.script

Script resources: 
https://github.com/phase4space/p4xt/blob/main/GMAT/SolarCel.jpg
https://github.com/phase4space/p4xt/blob/main/GMAT/Steel.jpg
https://github.com/phase4space/p4xt/blob/main/GMAT/ori_cubesat.3ds
 
### from Achim Vollhardt

## Introduction

29 October 2020

Achim prepared a new GMAT simulation and the situation with this electric
thruster looks challenging.

Assuming the JCSAT-18 GTO (which actually did not have neither close to
zero inclination nor apogee near GSO), it would take about 74 days of
continuous thrust to lift the orbit from a 20300x272 km orbit to a
36000x9600 km orbit. Comparing this to other fully electric comsats
which lifted from GTO to GSO, this seems plausible given the
weight to thrust ratio.

But this also means (given an average orbital period of 35000 seconds or
10h, you would have on the order of 160-180 orbits which all cross the
inner Van Allen belt, depending on the orbital geometry possibly even at
apogee (so spending lot of time there).

Energy budget with things like eclipses and non-optimum orientation
(thrust vector vs. sun vector) would increase the transit times of course.