
# Why the suffix exists (balance considerations)

The [suffix](https://github.com/Ezzocorbi/bob-fluid-translator/wiki/Configs#forge-fluid-id-suffix) exists primarily for **game balance reasons**, not just technical compatibility.

Many mods register common fluids such as steam (oil, etc.) and allow them to be produced in large quantities at a low cost.  
If NTM fluids were automatically mapped to those same Forge fluid IDs, this would allow **easy cross-mod exploitation**.

For example:

-   another mod might generate large amounts of `steam` very cheaply
    
-   NTM machinery can convert steam into energy
    
-   as a result, NTM’s progression and balance would be bypassed entirely
    

To prevent this, the mod **intentionally separates its Forge fluids from those registered by other mods** by appending a suffix to their IDs.  
This ensures that fluids originating from NTM remain **isolated** as an attempt to preserve the intended progression of the mod.


## Compatibility trade-off

Players who intentionally want full cross-mod interoperability can remove the suffix by setting it to an empty string like this:

```
    S:suffix=
```

Doing so will:

-   allow NTM fluids to merge with commonly used Forge fluids
    
-   enable machines from different mods to freely exchange fluids
    
-   potentially break NTM’s progression
    

This choice is left to the player, depending on whether **balance** or **compatibility** is more important for their modpack.

## Backward compatibility
The default value `_fluid` is intentionally preserved to avoid breaking existing worlds.
Changing the suffix in an existing save may cause previously registered Forge fluids to no longer match their original IDs, potentially leading to missing fluids, broken blocks, or invalid containers.

For this reason, it is not recommended to change the suffix mid-playthrough.