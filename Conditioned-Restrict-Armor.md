[[Power Type]]. Blocks the player from equipping items as armor (via right-click, from dispensing, and by dragging them over in the inventory). May depend on a condition, use [[Restrict Armor]] if you are not adding a `condition` (except the item conditions, of course).

Type ID: `origins:conditioned_restrict_armor`

**Fields:**

`head`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the head slot._

`chest`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the chest slot._

`legs`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the legs slot._

`feet`, [[Item Condition]], optional: _If set, items which satisfy this condition can not be equipped in the feet slot._

`tick_rate`, int, default = 80: _The frequency (in ticks) with which to check the condition. Lower values mean the condition changes are detected more quickly, but this comes at a potentially huge performance cost._