Data type used to define a status effect with duration, amplifier, etc.

**Fields:**

`effect`, string: _ID of the status effect._

`duration`, int, default = 100: _Duration of the status effect in ticks._

`amplifier`, int, default = 0: _Amplifier of the status effect._

`is_ambient`, boolean, default = false: _Whether the effect counts as an ambient effect._

`show_particles`, boolean, default = true: _Whether the status effect will spawn particles on the player._

`show_icon`, boolean, default = true: _Whether the status effect will show an icon on the HUD._