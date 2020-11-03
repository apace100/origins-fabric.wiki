[[Player Condition]]. Checks whether the player is on a block that matches a specified block condition. Note that the player needs to be standing or walking on the block for this condition to be fulfilled.

Type ID: `origins:on_block`

**Fields:**

`block_condition`, [[Block Condition]]: _The block condition which is applied to the block right below the player's feet._

**Example:**

```json
"condition": {
  "type": "origins:on_block",
  "block_condition": {
    "type": "origins:block",
    "block": "minecraft:grass"
  }
}
```
This condition applied to a power will make sure it's only active while the player is on grass.