[[Power Type]]. An active power which launches the player into the air.

Type ID: `origins:launch`

**Fields:**

`cooldown`, int: _Cooldown duration in ticks._

`speed`, float: _The speed applied to the player in the upwards direction._

`sound`, string, optional: _When defined, this is the ID of the sound event that will be played when the power is used._

`hud_render`, [[Hud Render]]: _Specifies how and if a cooldown bar is rendered._

`key`, [[Key]], default = "primary": _Which active key this power should respond to._