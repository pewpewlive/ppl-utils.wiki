The lua `math` library is only available for meshes and sound effects.
It is not available when creating levels because the functions it offer are often for dealing with floating point numbers.

The official lua website has the [documentation](https://www.lua.org/manual/5.3/manual.html#6.7) for the math library.

The only absent API is `randomseed` (the RNG is already seeded with a good seed).
If you need a predictable random sequence, use your own RNG implemented in lua.

For convenience, here's the list of available functions:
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