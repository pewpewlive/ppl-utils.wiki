Only a subset of the standard Lua libraries are available in PewPew Live:
The string library, the table library, and (for meshes and sound effects only) the math library.

# String library

The library exposes the following functions:
* `byte`
* `char`
* `dump`
* `find`
* `format`
* `gmatch`
* `gsub`
* `len
* `lower`
* `match`
* `rep`
* `reverse`
* `sub`
* `upper`
* `pack`
* `packsize`
* `unpack`

The official lua website has the [documentation](https://www.lua.org/manual/5.3/manual.html#6.7) for the string library.

# Table library

# Math library

The lua `math` library is only available for meshes and sound effects.
It is not available when creating levels because the functions it offer are often for dealing with floating point numbers.

The library exposes the functions:
* `abs`
* `acos`
* `asin`
* `atan`
* `ceil`
* `cos`
* `deg`
* `exp`
* `tointeger`
* `floor`
* `fmod`
* `ult`
* `log`
* `max`
* `min`
* `modf`
* `rad`
* `random`
* `sin`
* `sincos`
* `sqrt`
* `tan`
* `type`

and the constants:
* `pi`
* `huge`
* `maxinteger`
* `mininteger`

The only absent API is `randomseed` (the RNG is already seeded with a good seed).
If you need a predictable random sequence, use your own RNG implemented in lua.

The official lua website has the [documentation](https://www.lua.org/manual/5.3/manual.html#6.7) for the math library.