A space is a string which defines which coordinate system is used for directions, currently it's only used in [[Add Velocity]].
This means a space defines what "y" and "z" mean.

* `world`: _The axes are global, "y" is always the up-down axis._
* `local`: _The axes are recalculated such that "z" is always the direction the entity is facing. Keep in mind that there are several orientations in which this is the case, thus "y" and "x" might not behave the way you'd expect._
* `velocity`: _The axes are recalculated such that "z" points towards the direction of the current velocity of the entity. They are also scaled to match the velocity._
* `velocity_normalized`: _Same as `velocity`, however the axes are normalized._
* `velocity_horizontal`: _Same as `velocity`, however the upwards velocity is set to 0._
* `velocity_horizontal_normalized`: _Same as `velocity_horizontal`, however the axes are normalized._