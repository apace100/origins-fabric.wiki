[[Entity Action]]. Spawns another entity at the position of the target entity.

Type ID: `origins:spawn_entity`

**Fields:**

`entity_type`, string: _The ID of the entity type that will be spawned._

`tag`, string, optional: _When set, this NBT data will be applied to the new entity when it is spawned._

`entity_action`, [[Entity Action]], optional: _When set, this action will be executed on the new entity when it is spawned._

**Example:**
```json
"entity_action": {
  "type": "origins:spawn_entity",
  "entity_type": "minecraft:zombie",
  "tag": "{NoAI:1b,IsBaby:1,HandItems:[{id:\"minecraft:gold_block\",Count:1},{}]}"
}
```
This action will spawn a baby zombie holding a gold block at the position, without AI (will not move or act in any way).