[[Entity Action]]. Executes a command with the entity as the source (i.e. `@s` will select the entity itself).

Type ID: `origins:execute_command`

**Fields:**

`command`, string: _The command to execute (from the perspective of the entity!)._

`permission_level`, int, default = 4: _The permission level to use for the command. 0 is a "survival player", anything higher emulates some form of operator. See [Minecraft Wiki (op-permission-level)](https://minecraft.gamepedia.com/Server.properties#op-permission-level) for details._

**Example:**
```json
"entity_action": {
  "type": "origins:execute_command",
  "command": "give @s minecraft:dirt 64",
  "permission_level": 4
}
```
This action gives the entity a stack of dirt.