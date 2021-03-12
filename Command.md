[[Entity Condition]]. Compares the result of a command to a specified value.

Type ID: `origins:command`

**Fields:**

`command`, string: _Command to run._

`comparison`, [[Comparison]]: _How to compare the command's result to the specified value._

`compare_to`, int: _Which value to compare the command's result to._

`permission_level`, int, default = 4: _The permission level to use for the command. 0 is a "survival player", anything higher emulates some form of operator. See [Minecraft Wiki (op-permission-level)](https://minecraft.gamepedia.com/Server.properties#op-permission-level) for details._

**Example:**

```json
"condition": {
    "type": "origins:command",
    "command": "execute if entity @e[distance=..3,type=creeper,nbt={powered:1b}]",
    "comparison": ">",
    "compare_to": 1
}
```
The command counts the number of supercharged creepers in a 3 block radius from the entity, and the condition returns true if there at least 2.