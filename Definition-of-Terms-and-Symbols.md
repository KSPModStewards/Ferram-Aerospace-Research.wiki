# Terms and Symbols
Below is a list of the terms and symbols used in Ferram Aerospace Research (FAR), with a general description of each. A more in-depth discussion of flight dynamics can be found on [wikipedia](https://en.wikipedia.org/wiki/Flight_dynamics_(fixed-wing_aircraft)).

## Coordinate System
FAR uses a standard airplane coordinate system, with an origin at the aircraft center of mass, a X (Roll) axis coming out of the nose of the aircraft, a Y (Pitch) axis coming out of the right wing, and a Z (Yaw) axis coming out of the bottom of the aircraft.

![](http://i1323.photobucket.com/albums/u593/DresCroffgrin/FAR%20Guide%20Pictures/CoordinateSystem_zps92a69327.png)

## General Flight Condition Terms
* M: Mach Number
   - The vehicle's current velocity divided by the local speed of sound
* α: Angle of Attack
   - The angle between the mean chord of the wing and the free-stream velocity
* β: Sideslip Angle
   - The angle between the center line of the airplane or rocket and the free-stream velocity in the lateral plane
* u: Forward Velocity
* w: Vertical Velocity
* v: Lateral Velocity / Total Velocity
   - 'v' is used to denote the lateral velocity and the total velocity (the magnitude of the vector formed with the u, v, and w components). To determine what 'v' represents at any given time, one must use context. In FAR, however, 'v' usually refers to total velocity, and instances where lateral velocity is required are usually handled with β.
* q: Pitch Rate
* p: Roll Rate
* r: Yaw Rate
* L: Lift / Rolling Moment
   - The symbol 'L' is used to represent both lift and rolling moment. To determine what 'L' represents at any given time, one must use context. For longitudinal performance, 'L' typically represents lift. For lateral performance, 'L' typically represents rolling moment.
* D: Drag
* Y: Sideforce
* M: Pitching Moment
* N: Yawing Moment
* X: Net force in the X-direction
* Y: Net force in the Y-direction
* Z: Net force in the Z-direction

## Coefficients

* C<sub>L</sub>: [Lift Coefficient](https://en.wikipedia.org/wiki/Lift_coefficient)
* C<sub>D</sub>: [Drag Coefficient](https://en.wikipedia.org/wiki/Drag_coefficient)
* C<sub>M</sub>: [Pitching Moment Coefficient](https://en.wikipedia.org/wiki/Pitching_moment)
* C<sub>Y</sub>: Side Force Coefficient
* C<sub>l</sub>: Rolling Moment Coefficient
* C<sub>N</sub>: Yawing Moment Coefficient

## [Stability Derivatives](https://en.wikipedia.org/wiki/Stability_derivatives)
### Longitudinal Derivatives:
* Z<sub>w</sub>: How Z-force changes with vertical speed
* X<sub>w</sub>: How X-force changes with vertical speed
* M<sub>w</sub>: How pitching moment changes with vertical speed
* Z<sub>u</sub>: How Z-force changes with forward speed
* X<sub>u</sub>: How X-force changes with forward speed
* M<sub>u</sub>: How pitching moment changes with forward speed
* Z<sub>q</sub>: How Z-force changes with pitch rate
* X<sub>q</sub>: How X-force changes with pitch rate
* M<sub>q</sub>: How pitching moment changes with pitch rate
* Z<sub>δe</sub>: How Z-force changes with elevator deflection
* X<sub>δe</sub>: How X-force changes with elevator deflection
* M<sub>δe</sub>: How pitching moment changes with elevator deflection

### Lateral Derivatives:
* Y<sub>β</sub>: How sideforce changes with sideslip
* L<sub>β</sub>: How rolling moment changes with sideslip
* N<sub>β</sub>: How yawing moment changes with sideslip
* Y<sub>p</sub>: How sideforce changes with roll rate
* L<sub>p</sub>: How rolling moment changes with roll rate
* N<sub>p</sub>: How yawing moment changes with roll rate
* Y<sub>r</sub>: How sideforce changes with yaw rate
* L<sub>r</sub>: How rolling moment changes with yaw rate
* N<sub>r</sub>: How yawing moment changes with yaw rate