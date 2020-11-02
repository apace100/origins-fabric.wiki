[[Entity Action]]. Executes a [[Block Action]] at the position of the entity.

Type ID: `origins:block_action_at`

**Fields:**

`block_action`, [[Block Action]]: _The block action to execute._

**Example:**
```json
"entity_action": {
  "type": "origins:block_action_at",
  "block_action": {
    "type": "origins:set_block",
    "block": "minecraft:sand"
  }
}
```
This action will set the block at the position of the entity (usually at their feet) to a sand block.