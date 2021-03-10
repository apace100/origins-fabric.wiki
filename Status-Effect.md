[[Entity Condition]]. Checks whether the player has a specific status effect in a given amplifier and/or duration range.

Type ID: `origins:status_effect`

**Fields:**

`effect`, String: _ID of the status effect the player should have._

`min_amplifier`, int, default = 0: _The minimum amplifier the status effect should have in order to pass the check._

`max_amplifier`, int, default = 2147483647: _The maximum amplifier the status effect should have in order to pass the check._

`min_duration`, int, default = 0: _The minimum duration in ticks the status effect should have left in order to pass the check._

`max_duration`, int, default = 2147483647: _The maximum duration in ticks the status effect should have left in order to pass the check._
