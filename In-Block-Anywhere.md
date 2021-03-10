[[Entity Condition]]. Checks whether the entity is overlapping with a block anywhere.

Type ID: `origins:in_block_anywhere`

**Fields:**

`block_condition`, [[Block Condition]]: _The block condition which blocks need to fulfill in order to count for this power._

`comparison`, [[Comparison]], default = ">=": _How the number of blocks which overlap and fulfill `block_condition` should be compared to the specified value._

`compare_to`, int, default = 1: _The value to compare the number to._