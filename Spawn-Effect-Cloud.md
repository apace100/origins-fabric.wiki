[[Entity Action]]. Spawns an effect cloud (as from a lingering potion) at the position of the entity.

Type ID: `origins:spawn_effect_cloud`

**Fields:**

`radius`, float, default = 3.0: _The radius of the cloud._

`radius_on_use`, float, default = -0.5: _How much the radius should change when an effect is applied._

`wait_time`, int, default = 10: _How many ticks to wait until the cloud takes effect._

`effect`, [[Status Effect Instance]], optional: _If set, this status effect will be applied by the cloud to entities inside of it._

`effects`, array of [[Status Effect Instance]]s, optional: _If set, these status effects will be applied by the cloud to entities inside of it._

**Example:**
```json
"entity_action": {
  "type": "origins:spawn_effect_cloud",
  "radius": 10.0,
  "wait_time": 40,
  "effect": {
    "effect": "minecraft:resistance",
    "amplifier": 3,
    "duration": 100
  }
}
```
This action spawns a large effect cloud, which provides a Resistance IV effect, at the entity position.