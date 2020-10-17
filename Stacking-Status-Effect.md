[[Power Type]]. While this power is active, it will gain a stack twice a second. When reaching more than 0 stacks, the player will receive the provided status effects. While this power is inactive, it will lose two stacks per second.

Type ID: `origins:stacking_status_effect`

**Fields:**

`min_stacks`, int: _The minimum number of stacks. Negative numbers are allowed._

`max_stacks`, int: _The maximum number of stacks._

`duration_per_stack`, int: _When the status effects are applied, their duration will be `stacks * duration_per_stack` in ticks._

`effect`, [[Status Effect (Data Type)]], optional: _If set, this status effect will be applied by this power._

`effects`, array of [[Status Effect (Data Type)]], optional: _If set, these status effects will be applied by this power._
