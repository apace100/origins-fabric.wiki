[[Power Type]]. Applies one or more attribute modifiers, which may depend on a `condition` (use [[Attribute]] if you are not using a `condition`).

Type ID: `origins:conditioned_attribute`

**Fields:**

`modifier`, [[Attributed Attribute Modifier]], optional: _If specified, this modifier will be applied to its corresponding attribute._

`modifiers`, array of [[Attributed Attribute Modifier]]s, optional: _If specified, these modifiers will be applied to their corresponding attributes._

`tick_rate`, int, default = 20: _The frequency (in ticks) with which to check the condition. Lower values mean the condition changes are detected more quickly, but this comes at a potentially huge performance cost._