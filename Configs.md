> [!WARNING]
> Configs are not yet implemented

## Fluid Blacklist

The `NONE` fluid is blacklisted by default and **cannot be removed**.  
Even if you delete the line containing it, it will remain on the blacklist.  

All other fluids, however, can be **freely added to or removed from** the blacklist according to your preferences.

---

## Custom Mappings

**Custom mappings** let you manually define how NTM fluids correspond to Forge fluids.  

Each mapping follows the format:
```
NTM fluid - Forge fluid
```

The left side specifies the NTM fluid ID, and the right side specifies the Forge fluid ID.

> [!TIP]
> You can find all NTM fluid IDs in the [Fluids.java](https://github.com/HbmMods/Hbm-s-Nuclear-Tech-GIT/blob/master/src/main/java/com/hbm/inventory/fluid/Fluids.java) file.  
>
> To view all Forge fluids registered in your game, use the `/dumpregistry` command provided by [BdLib](https://www.curseforge.com/minecraft/mc-mods/bdlib).

For example, the default mapping:
```
S:mappings <
  WATZ - mud_fluid
>
```


means that the NTM fluid **`WATZ`** will be converted to the Forge fluid **`mud_fluid`** and viceversa.

