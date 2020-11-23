[[Power Type]]. Defines a resource/cooldown/timer for the player. Basically holds a persistent integer value which can be modified by the [[Change Resource]] action and checked with the [[Resource (Condition)]] player condition.

Type ID: `origins:resource`

**Fields:**

`min`, int: _The minimum value of the resource._

`max`, int: _The maximum value of the resource._

`start_value`, int, optional (default = `min`): _The value of the resource when the player first chooses an origin with this power._

`hud_render`, [[Hud Render]]: _Specifies how and if the resource is displayed with a bar on the HUD._