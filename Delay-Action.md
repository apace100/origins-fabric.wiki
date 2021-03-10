~~Usable as any action.~~ _Currently only available as an entity action._ Executes an action after a specified amount of ticks have passed.

Type ID: `origins:delay`

**Fields:**

`action`, [[Actions]]: _The action to execute with a delay._

`ticks`, int: _The delay in ticks before the action is executed._

**Example:**
```json
"entity_action": {
    "type": "origins:delay",
    "ticks": 20,
    "action": {
      "type": "origins:apply_effect",
      "effect": {
        "effect": "minecraft:speed",
        "amplifier": 1,
        "duration": 80
      }
    }
}
```

This action will apply a speed effect after 1 second.


**Notes:**

Depending on the action type, a different condition type is expected:
* [[Entity Action]] -> [[Entity Condition]]
* [[Block Action]] -> [[Block Condition]]
* [[Item Action]] -> [[Item Condition]]