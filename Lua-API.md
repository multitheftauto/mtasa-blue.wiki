The Hitchiker's Guide to MTA's Lua API

## Table of Contents

1. [How to add a new Lua definition](#how-to-add-a-new-lua-definition)
2. [How to migrate to the "new" argument parser](#how-to-migrate-to-the-new-argument-parser)
3. [How to rename functions](#how-to-rename-functions)
4. [How to delete functions](#how-to-delete-functions)


## How to add a new Lua definition

When adding new Lua definitions, there are a few things you need to be aware of:

1. **You should always add your function to the [client/server function init list](https://github.com/multitheftauto/mtasa-blue/blob/1d84faec3e48a181971f11165bfc727e4c9f7327/Server/mods/deathmatch/logic/CResourceChecker.Data.h#L14-L24) (scroll down for the server list).**
1. Since 5 April 2020, in [#973](https://github.com/multitheftauto/mtasa-blue/pull/973), we introduced a new Lua argument parser. We recommend that all new code uses this "new" style of parsing Lua arguments.
1. Most existing code uses `CScriptArgReader`, which is an old-but-still-supported method of parsing arguments. The "new" argument parser does not work perfectly for every use case, and in those scenarios we accept the use of `CScriptArgReader`.

### The new way: `ArgumentParser`

- TODO: provide instructions and [examples](https://github.com/multitheftauto/mtasa-blue/blob/master/Shared/mods/deathmatch/logic/luadefs/CLuaCryptDefs.cpp) for `ArgumentParser`

### The old way: `CScriptArgReader`

Most existing code uses `CScriptArgReader`, which is an old-but-still-supported method of parsing arguments. The "new" argument parser does not work perfectly for every use case, and in those scenarios we accept the use of `CScriptArgReader`.

**Copy and paste warning: we error for bad types, now**

You may see some `m_pScriptDebugging->LogCustom(luaVM, argStream.GetFullErrorMessage());`. Use `luaL_error(luaVM, argStream.GetFullErrorMessage());` instead.

TODO: improve explanation - we use hard errors now, see [#821](https://github.com/multitheftauto/mtasa-blue/issues/821)

**Copy and paste warning: very old code performs compulsive checking**

Note that some _very_ old code that uses `CScriptArgReader` might compulsively check the validity of `pLuaMain`, `pResource`, or other arguments. There is no need to do this.

For example, [CLuaFunctionDefs::ExecuteCommandHandler](https://github.com/multitheftauto/mtasa-blue/blob/1d84faec3e48a181971f11165bfc727e4c9f7327/Server/mods/deathmatch/logic/lua/CLuaFunctionDefs.Server.cpp#L346-L348) grabs `pLuaMain` and doesn't use it anywhere — this is unnecessary!

## How to migrate to the "new" argument parser

TODO: this section needs to be written. basically, make sure you use `ArgumentParserWarn`.

## How to rename functions

Function renames are primarily a change in documentation—we don't [delete old functions](#how-to-delete-functions) when performing renames. If the syntax is changing, you often want to keep the original definition around (example 1). If just the name is changing, you can rename everything, but add an additional alias for the old function name (example 2).

1. If the new function requires a different syntax, don't rename any Lua definitions.

   If the new function is _just_ a rename, rename the Lua function definitions and add an alias with the old function name.
1. Make sure you add the new function to the init lists, [as mentioned above](#how-to-add-a-new-Lua-definition).
1. Add to the [server/client deprecated list](https://github.com/multitheftauto/mtasa-blue/blob/15b2ec72367c1a4226b5afebb7d38b113ca34022/Server/mods/deathmatch/logic/CResourceChecker.Data.h#L300-L315).
    - If the deprecation is a simple rename, set the `bRemoved` field to `false`. This allows MTA to automatically upgrade the script to use the new function.
    - If the function was removed and cannot be automatically upgraded (due to a change in syntax), set `bRemoved` to `true`. This tells MTA to **not** automatically upgrade the script. You can also include an extra note explaining how to migrate to the new function, [as shown here](https://github.com/multitheftauto/mtasa-blue/blob/15b2ec72367c1a4226b5afebb7d38b113ca34022/Server/mods/deathmatch/logic/CResourceChecker.Data.h#L478-L484).
    - If the old functions still work as expected, cannot be automatically upgraded, and you'd like to move people to the new functions... hold off on adding a deprecation entry. In [this example](https://github.com/multitheftauto/mtasa-blue/commit/f56d59850c8151585967736de6aa05b6250cb86d) (read [#289](https://github.com/multitheftauto/mtasa-blue/issues/289) too) we commented out this deprecation entry because it was too annoying.

      This means that servers do not have to immediately adopt new function names, thus allowing nightly servers to serve stable clients.

**Example 1:**

Jetpack renamed from [`givePedJetpack`](https://wiki.multitheftauto.com/wiki/GivePedJetPack) and [`removePedJetpack`](https://wiki.multitheftauto.com/wiki/RemovePedJetPack) to [`setPedWearingJetpack`](https://wiki.multitheftauto.com/wiki/SetPedWearingJetpack). We did not delete the original functions and we did not add a deprecation entry. (We did actually add the deprecation entry, but we later reverted it.)

TODO: make this section look better

**Example 2**

We used to have a function `setVehicleTurnVelocity(vehicle, velX, velY, velZ)`. Later, we extended this to support more than just vehicles, so we renamed this to `setElementAngularVelocity`.

1. We added entries to [`clientFunctionInitList` and `serverFunctionInitList`](https://github.com/multitheftauto/mtasa-blue/blob/15b2ec72367c1a4226b5afebb7d38b113ca34022/Server/mods/deathmatch/logic/CResourceChecker.Data.h#L290-L291).
1. We added entries to [`clientDeprecatedList` and `serverDeprecatedList`](https://github.com/multitheftauto/mtasa-blue/blob/15b2ec72367c1a4226b5afebb7d38b113ca34022/Server/mods/deathmatch/logic/CResourceChecker.Data.h#L441-L442). Because this is just a simple alias, the first field (`bRemoved`) is set to `false`.

## How to delete functions

It most cases you should _not_ delete functions. Here are some examples of when it's okay to actually delete functions:

1. The function was only introduced in a nightly, and did not make it into a Point Release.
   
   For example, if 1.5.7 released in January, and you added a new function in February, it's OK to delete that function any time before August, when 1.5.8 releases.
2. The original functionality is completely unusable.

   For example, `engineLoadIFP` was [introduced in 2010](https://wiki.multitheftauto.com/index.php?title=EngineLoadIFP&oldid=24675) and then [quickly removed](https://wiki.multitheftauto.com/index.php?title=EngineLoadIFP&diff=28500&oldid=24691) due to instability. Then this function was [re-introduced](https://wiki.multitheftauto.com/index.php?title=EngineLoadIFP&oldid=55366) with a new API eight years later.

   (This is perhaps a bad example, because this function never actually made it into a Point Release.)


**I really want to delete a function**

TOOD: also instructions on where to look for things to delete

Also, if the function _did not_ make it into a Point Release, follow the instructions [above](#how-to-rename-functions) on adding to the deprecation lists.