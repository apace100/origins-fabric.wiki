[[Power Type]]. Allows players to climb. 

Note: Keep in mind that the climbing is performed _always_ while this power is active. Thus, a condition which checks for a horizontal collision is required for the player to have the usual climbing effect.

Type ID: `origins:climbing`

`allow_holding`, boolean, default = true: _With this set to true, the player is able to hold onto what they are currently climbing by sneaking._

**Example:**

```json
{
  "type": "origins:climbing",
  "condition": {
    "type": "origins:collided_horizontally"
  },
  "allow_holding": true
}
```
This power will allow players to climb by walking against blocks, similar to the climbing of ladders.