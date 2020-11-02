[[Power Type]]. Blocks the player from equipping items as armor (via right-click, from dispensing, and by dragging them over in the inventory). Does **NOT** support a `condition`, use [[Conditioned Restrict Armor]] instead if you need one.

Type ID: `origins:restrict_armor`

**Fields:**

`head`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the head slot._

`chest`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the chest slot._

`legs`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the legs slot._

`feet`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the feet slot._
