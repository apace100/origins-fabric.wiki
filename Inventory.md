[[Power Type]]. An active power which opens a 9-slot inventory which may or may not persist over deaths.

Type ID: `origins:inventory`

**Fields:**

`name`, string, default = "container.inventory": _The translation key or literal text to use as the display name for the inventory._

`drop_on_death`, boolean, default = false: _When this is set to true, the player will drop the items in the inventory on death (vanishing items will vanish!)._

`drop_on_death_filter`, [[Item Condition]], optional: _If this is set, only item stacks matching this condition will be dropped on death._

`key`, [[Key]], default = "primary": _Which active key this power should respond to._