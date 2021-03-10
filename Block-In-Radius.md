[[Entity Condition]]. Checks whether the player has a specified number of blocks blocks that match a specified block condition in a specified radius. The radius originates at the player's lower body block position.

Type ID: `origins:block_in_radius`

**Fields:**

`block_condition`, [[Block Condition]]: _The block condition which is applied to the block at the player's feet._

`radius`, int: _The radius to check blocks in._

`shape`, string (either "cube" or "star"), default = "cube": _Whether to check in a cube- or a star-shaped form._

`comparison`, [[Comparison]], default = ">=": _How the number of blocks in the radius which fulfill `block_condition` should be compared to the specified value._

`compare_to`, int, default = 1: _The value to compare the number to._