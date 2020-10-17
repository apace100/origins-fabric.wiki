[[Power Type]]. Lets the player move through solid blocks.

Type ID: `origins:phasing`

**Fields:**

`block_condition`, [[Block Condition]], optional: _If set, the player will only be able to move through these blocks (or not be able to move through these, depending on what `blacklist` is set to)._

`blacklist`, boolean, default = false: _If set to true, the `block_condition` will define which blocks the player can NOT move through._

`render_type`, string: _Either "remove_blocks" or "blindness" - defines how the phasing will look. Blindness does not work fully yet._

`view_distance`, float: _How far the player can look through walls while phasing. Does not work fully yet._
