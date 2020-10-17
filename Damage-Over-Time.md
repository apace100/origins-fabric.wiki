[[Power Type]]. While this power is active, will deal damage to the player in regular intervals.

Type ID: `origins:damage_over_time`

**Fields:**

`interval`, int: _Duration of ticks to wait between the damage is applied._

`onset_delay`, int, default = `interval`: _How many ticks the power has to be active in order to apply the first damage._

`damage`, float: _How much damage will be dealt each interval._

`damage_easy`, float, default = `damage`: _How much damage will be dealt each interval on Easy difficulty._

`damage_source`, [[Damage Source]], optional: _If set, this is the damage source that will be used to deal the damage._

`protection_enchantment`, string, optional: _If set, the total amount of levels of this enchantment will be counted on the player's armor to increase the `onset_delay`._

`protection_effectiveness`, float, default = 1.0: _If `protection_enchantment` is set, this multiplier scales how effective it will be (1.0 = time the `onset_delay` is increased is the same as with Hydrophobia and Water Protection)._