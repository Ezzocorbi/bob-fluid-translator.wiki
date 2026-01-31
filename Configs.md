
## Fluid Blacklist

Fluids listed in the blacklist are **excluded from automatic Forge fluid registration**.

At startup, the mod performs the following steps:

1. Reads all fluids defined by NTM  
2. For each NTM fluid, the mod attempts to register a corresponding Forge fluid
3. Skips registration if the fluid is present in the blacklist  

If a fluid is blacklisted, **no Forge fluid will be generated for it**.

---

## Custom Mappings

**Custom mappings** allow you to manually define how NTM fluids map to Forge fluids, overriding the automatic behavior.

Each entry uses the following format:
```
NTM_fluid_ID=forge_fluid_ID
```

- The **key** is the NTM fluid ID  
- The **value** is the Forge fluid ID  

> [!TIP]
> You can find all NTM fluid IDs in  
> [`Fluids.java`](https://github.com/HbmMods/Hbm-s-Nuclear-Tech-GIT/blob/master/src/main/java/com/hbm/inventory/fluid/Fluids.java)  
>
> To list all Forge fluids currently registered in your game, use the `/dumpregistry` command from  
> [BdLib](https://www.curseforge.com/minecraft/mc-mods/bdlib).

Techical detail:
- if another mod already registered a Forge fluid with ID `forge_fluid_ID`, boblfuidtranslator will associate the supplied NTM fluid with said Forge fluid
- if no other mod registered a Forge fluid with ID `forge_fluid_ID`, boblfuidtranslator will
	1. register a new Forge fluid with the specified ID
	2. associate the supplied NTM fluid with the new Forge fluid

### Example: when automatic mapping is not enough
```
    S:mappings <
        WATZ=mud_fluid
     >
```

This mapping causes the NTM fluid **`WATZ`** to be associated with the Forge fluid **`mud_fluid`**.

This mapping is required for Watz fluid to be associated with poisonous mud because the algorithm behind automatic mapping is not smart enough to figure out this edge case.

> [!TIP]
>
> If you play with [NTM Space](https://github.com/JameH2/Hbm-s-Nuclear-Tech-GIT), you might want to add this mapping for Potassium Permanganate
>
> ```
>     S:mappings <
>         KMnO4=kmno4
>      >
> ```

---

## Forge Fluid ID Suffix

This section is the related to the config `suffix`:
```
# Suffix used for automatically generated Forge fluid IDs.
    # Set to empty string for better mod compatibility.
    # Default value "_fluid" is kept for backward compatibility with
    # older versions of this mod, to avoid breaking existing worlds. [default: _fluid]
    S:suffix=_fluid
```

When the mod automatically creates Forge fluids from NTM fluids, it must generate a **Forge fluid ID**.  
This ID is derived from the NTM fluid name, with an optional **suffix** appended.

### Backward compatibility

The default value `_fluid` is intentionally preserved to avoid breaking existing worlds.  
Changing the suffix in an existing save may cause previously registered Forge fluids to no longer match their original IDs, potentially leading to missing fluids, broken blocks, or invalid containers.

For this reason, it is **not recommended to change the suffix mid-playthrough**.

> [!NOTE]
> Older versions of the mod appended the suffix by default for [balance reasons](https://github.com/Ezzocorbi/bob-fluid-translator/wiki/Fluid-ID-suffix), but you can choose to remove it if you're starting a new playthrough and prefer mod compatibility over strict balance.
