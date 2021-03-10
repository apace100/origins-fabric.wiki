[[Entity Condition]]. Checks the value of a [[Resource (Power Type)]] or a power with a cooldown (using the remaining ticks as the value).

Type ID: `origins:resource`

**Fields:**

`resource`, string: _ID of the power type that defines the resource. Must be a [[Resource (Power Type)]] which exists on the player._

`comparison`, [[Comparison]]: _How the resource should be compared to the specified value._

`compare_to`, int: _Which value the resource should be compared to._