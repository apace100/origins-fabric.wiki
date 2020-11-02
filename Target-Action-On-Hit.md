[[Power Type]]. Executes an entity action on every entity that is hit by the player.

Type ID: `origins:target_action_on_hit`

**Fields:**

`entity_action`, [[Entity Action]]: _The action to execute on the target._

`damage_condition`, [[Damage Condition]], optional: _If set, the action will only trigger when this condition holds for the damage that was dealt by the player._

`cooldown`, int: _Interval of ticks this power needs to recharge before the action can be executed again._

`hud_render`, [[Hud Render]], optional: _If set, the cooldown of this power is visualized on the HUD in the specified way._
