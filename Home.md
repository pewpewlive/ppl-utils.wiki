This community-maintained wiki holds the resources useful for creating custom levels for PewPew Live.

Levels are created by writing Lua code. If you are new to programming or new to Lua, a good first step is to start with the [[Beginner]] guide.

If you are already familiar with programming, a good approach is to first look at the examples (for example, the [simple_level]) to get a feeling of how a level is made, and then come back to the wiki to get more precise information about the various aspect of level creation.

# Level structure

A level is a directory that contains a [manifest](API_manifest) and Lua files. The Lua files fall in three categories:
* Files that describes [graphics](API_meshes).
* Files that describe [sounds](API_sounds).
* Files that describe the behavior of the level. They make use of the [pewpew](API_pewpew_lib) and [fmath](API_fmath_lib) libraries, which require an understanding of the [types](API_types) used.

# Recommended Lua Style guide

When writing code, it is recommended to follow [LuaRocks's style guide], but using 2 space
indentation to be consistent with the rest of PewPew's codebase.

# Publishing process

Once you've created a level and that you've thoroughly tested it, tell JF about it on the [Discord chat room] and he will review the level and afterwards publish it.
A more automatic process may be set in place later, depending on the demand.

[simple_level]: https://github.com/jyaif/ppl-utils/blob/d32dbec8a171c9bcc0f800dcd864f175c42c34fd/content/levels/simple_level/
[LuaRocks's style guide]: https://github.com/luarocks/lua-style-guide
[Discord chat room]: https://discord.gg/YvGd2pF