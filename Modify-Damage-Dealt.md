[[Power Type]]. Modifies how much **melee** damage the player deals.

Type ID: `origins:modify_damage_dealt`

**Fields:**

`damage_condition`, [[Damage Condition]], optional: _If set, the modifiers will only apply to damage which satisfies this condition._

`modifier`, [[Attribute Modifier]], optional: _If set, this modifier will apply to the damage amount._

`modifiers`, array of [[Attribute Modifier]]s, optional: _If set, these modifiers will apply to the damage amount._

`target_condition`, [[Entity Condition]], optional: _If set, the action will only be triggered when a target matching this condition is hit._
