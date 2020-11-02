Usable as any action. Executes the provided action only with a given random chance.

Type ID: `origins:chance`

**Fields:**

`action`, [[Actions]]: _The action which might be executed._

`chance`, float: _The chance that the action will execute, from 0 to 1. (E.g. 0.1 means 10% chance, 0.95 means 95% chance)_

**Example:**
```json
"entity_action": {
  "type": "origins:chance",
  "action": {
    "type": "origins:set_on_fire",
    "duration": 5
  },
  "chance": 0.4
}
```

This action has a 40% chance to set the player on fire for 5 seconds.