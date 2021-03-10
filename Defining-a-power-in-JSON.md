Powers can now be defined in JSON files (since v0.4.0)!

That means you can change and add powers via data packs.

In order for the game to load powers, they have to go in the correct path of the data pack. The full path of a power file should look like this: `data/<namespace>/powers/<power_id>.json`.

By default, a power JSON only has a few fields:

`type`, string: _The most important field. ID of a power type, defining how this power behaves and which other fields are required. See [[List of power types]] for a list of which values this field may take._

`hidden`, boolean, default = false: _If set to true, this power will not show up in the list of powers an origin has._

`loading_priority`, integer, default = 0: _Powers with higher loading priority override powers registered under the same ID with a lower loading priority. Use a value greater than 0 if you want to override powers added by the mod itself._

`name`, string, optional: _When defined, this is the translation key (or literal text) that will be used as the name of the power, instead of the default generated one._

`description`, string, optional: _When defined, this is the translation key (or literal text) that will be used as the description of the power, instead of the default generated one._

`condition`, [[Entity Condition]], optional: _Most power types (except those where stated otherwise) support an entity condition which the player needs to fulfill in order for the power to be active._

For all other fields which define more specific functionality of a power, you will have to look at the wiki page corresponding to the power type you want to use.