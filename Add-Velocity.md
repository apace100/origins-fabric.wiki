[[Entity Action]]. Adds velocity towards a specific direction.

Type ID: `origins:add_velocity`

**Fields:**

`x`, float, default = 0: _The amount of velocity to add on the x-axis._

`y`, float, default = 0: _The amount of velocity to add on the y-axis._

`z`, float, default = 0: _The amount of velocity to add on the z-axis._

`space`, string, default = "world": _The [[Space]] to perform the velocity addition in._

**Example:**
```json
"entity_action": {
  "type": "origins:add_velocity",
  "y": 2
}
```
Launches the entity upwards into the air.