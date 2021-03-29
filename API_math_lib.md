The lua `math` lib is only available for meshes and sound effects.
It is not available when creating levels because the functions it offer are often non-deterministic.

The only absent API is `randomseed` (the RNG is already seeded with a good seed).
If you need a predictable random sequence, use your own RNG in lua.

Here's the full list of available functions:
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