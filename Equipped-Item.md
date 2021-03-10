[[Entity Condition]]. Checks whether the player has an item equipped in a specific slot which matches a provided item condition.

Type ID: `origins:equipped_item`

**Fields:**

`equipment_slot`, string: _Which equipped item to check. One of: "mainhand", "offhand", "head", "chest", "legs", "feet"._

`item_condition`, [[Item Condition]]: _Which condition will be applied to the item in the specified slot._

**Example:**

```json
"condition": {
  "type": "origins:equipped_item",
  "equipment_slot": "mainhand",
  "item_condition": {
    "type": "origins:harvest_level",
    "comparison": ">=",
    "compare_to": 2
  }
}
```
This condition checks whether the player is holding a tool or weapon of iron material or better in the mainhand (as defined per the harvest level).