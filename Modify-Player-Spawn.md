[[Power Type]]. Moves the player's spawn to another dimension and/or to a structure.

Type ID: `origins:modify_player_spawn`

**Fields:**

`dimension`, string: _ID of the dimension the player should spawn in. Vanilla dimensions are `minecraft:overworld`, `minecraft:the_nether` and `minecraft:the_end`, but IDs of custom/modded dimensions should also work._

`structure`, string, optional: _ID of the structure the player should spawn in. Keep in mind that the structure needs to generate in the specified dimension!_

**Example:**

```json
{
  "type": "origins:modify_player_spawn",
  "dimension": "minecraft:the_end",
  "structure": "minecraft:endcity"
}
```
With this power, players will spawn in the End at an End City. Keep in mind that structure location is costly and it might take one or two seconds before the player gets teleported there when choosing this power. I will look into improving performance in the future.