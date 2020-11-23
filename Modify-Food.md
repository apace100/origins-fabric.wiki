[[Power Type]]. Modifies the food level and saturation gain when a player eats specific food items and optionally allows executing an [[Entity Action]] on the eater.

Type ID: `origins:modify_food`

**Fields:**

`item_condition`, [[Item Condition]], optional: _If set, the modifiers will only apply to food items which satisfy this condition._

`food_modifier`, [[Attribute Modifier]], optional: _If set, this modifier will apply to the food amount gained by eating._

`food_modifiers`, array of [[Attribute Modifier]]s, optional: _If set, these modifiers will apply to the food amount gained by eating._

`saturation_modifier`, [[Attribute Modifier]], optional: _If set, this modifier will apply to the saturation gained by eating._

`saturation_modifiers`, array of [[Attribute Modifier]]s, optional: _If set, these modifiers will apply to the saturation gained by eating._

`entity_action`, [[Entity Action]], optional: _If set, this action will be executed on the entity eating this item._
