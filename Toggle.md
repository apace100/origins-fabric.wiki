[[Power Type]]. Defines a power which can be toggled on and off with the active power key. Can be used by coders with a `PowerTypeReference` to provide functionality, or by other powers with a [[Power Active]] condition.

Type ID: `origins:toggle`

**Fields:**

`active_by_default`, boolean, default = true: _Whether this power starts in the on or off state._

`key`, [[Key]], default = "primary": _Which active key this power should respond to._