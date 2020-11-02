A data type used in power JSON definitions (mostly inside [[Actions]]) to define how to deal damage to an entity.

**Fields:**

`name`, string: _The name of the damage source. Controls death message as well as other interactions (like an ID!)._

`bypasses_armor`, boolean, default = false: _When true, armor values are not taken into account when calculating the actual damage amount taken._

`fire`, boolean, default = false: _When true, the damage will be considered fire damage._

`unblockable`, boolean, default = false: _When true, the damage will be unblockable (not reduced by resistance effects or protection enchantments)._

`magic`, boolean, default = false: _When true, the damage will be considered magic damage._

`out_of_world`, boolean, default = false: _When true, the damage will be considered "out of world" damage, i.e. damage from falling into the void._

Consider [[List of vanilla damage source names]] when picking a name for the damage source.
