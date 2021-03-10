[[Power Type]]. Executes an entity action on the player when the player uses the active power keybind (default: G).

Type ID: `origins:action_on_block_break`

**Fields:**

`entity_action`, [[Entity Action]]: _The action to execute on the player._

`block_action`, [[Block Action]]: _The action to execute on the block._

`block_condition`, [[Block Condition]], optional: _When set, the actions will only trigger when this block condition is met._

`only_when_harvested`, boolean, default = true: _If this is true, the actions will only execute when the player succeeds in harvesting the block (e.g. they will not trigger when stone is broken by hand)._