Origins are defined in JSON files. Let's use these to create a fictional new origin, a _Supermorph_, for our [data pack](https://minecraft.gamepedia.com/Data_Pack) which we call _OriginSuperPack_. We'd like this Origin to be a bit overpowered: Metamorphs are immune to fire, have elytra-flight and can teleport with ender pearls. Their only drawback is that they need a bed at a high altitude, just like Avians. This would be a JSON file which would accomplish that:

```json
{
	"powers": [
		"origins:fire_immunity",
		"origins:elytra",
		"origins:throw_ender_pearl",
		"origins:fresh_air"
	],
	"icon": "minecraft:slimeball",
	"order": 4,
	"impact": 1
}
```

This is the JSON file defining our new _Supermorph_ origin. We put it in `data/originsuperpack/origins/supermorph.json`. In general, the file location should be as follows: `data/<namespace>/origins/<path>.json`. You can also use the namespace `origins` and the name of an existing origin, such as `avian`, in order to override the origin defined by the default mod: `data/origins/origins/avian.json`.

When you put the file in the correct file structure of a data pack and put it into a world (either when you create the world, or after the world is loaded drag it into the world's `datapacks` folder), the new origin should appear in the list with the icon of a slimeball.

However, the origin still doesn't display a correct name or description. For that, you'd need to add a [resource pack](https://minecraft.gamepedia.com/Resource_Pack) as well, with a translation for the language you're playing in (probably `en_us.json`):
```json
{
	"origin.originsuperpack.supermorph.name": "Supermorph",
	"origin.originsuperpack.supermorph.description": "The Supermorphs are crazy origins which I created for a tutorial!"
}
```

***

Here's a description of every key the Origin JSON format:

`icon`, string: _The item ID of the item to use as the icon for this origin in the origin screen._

`impact`, integer: _The impact value of the origin, where 0 = none, 1 = low, 2 = medium, 3 = high._

`order`, integer: _In the origin screen, origins are sorted first by impact, and second by this order value, where lower values come first._

`powers`, array of strings: _IDs of powers which this origin should have. Refer to [[List of powers]] for the power IDs._

`loading_priority`, integer, default = 0: _Origins with higher loading priority override origins registered under the same ID with a lower loading priority. Use a value greater than 0 if you want to override origins added by the mod itself._

`unchoosable`, boolean, default = false: _If this is set to true, the origin will not be shown in the origin selection screen and cannot be chosen._

`upgrade`, Upgrade object, optional: _Defines an origin this origin will change into when an advancement is reached by the player. (Requires v0.3.0 or later)_


An Upgrade JSON object has the following keys:

`condition`, string: _ID of the advancement which is required for this upgrade to trigger._

`origin`, string: _ID of the origin to upgrade to._

`announcement`, string: _Translation key or literal text which will be displayed for aplayer who acquires this upgrade._

