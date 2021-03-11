A data type used in powers which have the possibility for displaying a cooldown / resource bar in the HUD.

**Fields:**

`should_render`, boolean, default = true: _Whether the bar should actually be visible._

`sprite_location`, string, default = "origins:textures/gui/resource_bar.png": _The path to the file in the resource pack which contains what the bar looks like. See [[List of resource bar files]] for a list of files included by default in the mod._

`bar_index`, int, default = 0: _The indexed position of the bar on the sprite to use._

`condition`, [[Entity Condition]], optional: _If set (and `should_render` is true), the bar will only display when the entity with the power fulfills this condition._