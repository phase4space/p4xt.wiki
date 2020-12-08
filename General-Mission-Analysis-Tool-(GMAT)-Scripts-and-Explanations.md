## LEO-to-GEO Model

Script location: https://github.com/phase4space/p4xt/blob/main/GMAT/ORIcubesat.script
Script resources: 
 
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