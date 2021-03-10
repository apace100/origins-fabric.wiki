[[Power Type]]. Executes an entity action on the player when the player kills another entity.

Type ID: `origins:self_action_on_kill`

**Fields:**

`entity_action`, [[Entity Action]]: _The action to execute on the player._

`damage_condition`, [[Damage Condition]], optional: _If set, the action will only execute when this damage condition is met._

`cooldown`, int: _Interval of ticks this power needs to recharge before the action can be executed again._

`hud_render`, [[Hud Render]], optional: _Determines how the cooldown of this power is visualized on the HUD._

`target_condition`, [[Entity Condition]], optional: _When this is set, the action will only be triggered when a target matching this condition is killed._