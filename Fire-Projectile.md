[[Power Type]]. An active power which fires one or more projectiles when the active power key is pressed.

Type ID: `origins:fire_projectile`

**Fields:**

`entity_type`, string: _The ID of the projectile entity type that will be fired._

`cooldown`, int: _The number of ticks the player has to wait between uses of this power._

`count`, int, default = 1: _The amount of projectiles to fire each use._

`speed`, float, default = 1.5: _The speed applied to the fired projectile._

`divergence`, float, default = 1.0: _How much each projectile fired is affected by random spread._

`sound`, string, optional: _When defined, this is the ID of the sound event that will be played when the power is used._

`hud_render`, [[Hud Render]]: _Specifies how and if a cooldown bar is rendered._

`tag`, string, optional: _NBT data of the entity._

`key`, [[Key]], default = "primary": _Which active key this power should respond to._