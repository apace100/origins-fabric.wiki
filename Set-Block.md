[[Block Action]]. Overwrites the block at the targeted position with the default state of another one.

Type ID: `origins:set_block`

**Fields:**

`block`, string: _The ID of the block to place._

**Example:**
```json
"block_action": {
  "type": "origins:set_block",
  "block": "minecraft:coal_ore"
}
```
This action sets the block at the position of the action to a coal ore.