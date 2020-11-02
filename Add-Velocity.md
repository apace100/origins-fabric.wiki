[[Entity Action]]. Adds velocity towards a specific direction.

Type ID: `origins:add_velocity`

**Fields:**

`x`, float, default = 0: _The amount of velocity to add on the x-axis._

`y`, float, default = 0: _The amount of velocity to add on the y-axis._

`z`, float, default = 0: _The amount of velocity to add on the z-axis._

`space`, string, default = "world": _When set to `world`, the axes are global, mostly useful because "y" is always the up-down-axis. When set to `local`, the axes are rotated so that the z-axis is the player's look direction. Mostly useful because "z" can be used to launch the player forwards or backwards of the direction they are looking._

**Example:**
```json
"entity_action": {
  "type": "origins:add_velocity",
  "y": 2,
}
```
Launches the entity upwards into the air.