[[Player Condition]]. Checks how high a specific fluid is at the player. A fluid height of 0 means the player is not touching the fluid.

Type ID: `origins:fluid_height`

**Fields:**

`fluid`, string: _ID of the fluid tag of which the height should be checked. Most important examples: `minecraft:water` and `minecraft:lava`._

`comparison`, [[Comparison]]: _How the fluid height should be compared to the specified value._

`compare_to`, float: _Which value the fluid height should be compared to._