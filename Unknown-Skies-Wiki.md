# Compatibility Guide
This page details the various compatibility features offered by Unknown Skies. For any questions feel free to ask me on the [forum](https://fractalsoftworks.com/forum/index.php?topic=29876.0) or DM me on Discord.

## Adding Backgrounds
Adding additional system background using the Unknown Skies framework is really simple. In `data/config/modSettings.json`, you need to have the following:
```json
{
    "unknownSkies": {
        "backgrounds": {
            "[FILE PATH]": "[AGE]",
        }
    }
}
```
- `[FILE PATH]` indicates the path to your background (e. g. `graphics/backgrounds/background1.jpg`),
- `[AGE]` indicates which systems types your background can be applied to. The available options are: `YOUNG`, `AVERAGE`, `OLD`,  `YOUNGAVERAGE`,  `AVERAGEOLD` and `ALL`;

Additionally, if your `[FILE PATH]` ends with `n.jpg`, then that background will only be applied to nebula systems.

## Adding Planets To The Special Planets/Conditions Pool
If your mod adds custom planet types you might want to add them to the pools of available planets for special and unique conditions. In `data/config/modSettings.json`, you need to have the following:
```json
{
    "unknownSkies": {
        "[LIST TYPE]": [
            "[PLANET TYPE]",
        ],
    }
}
```
 - `[LIST TYPE]` indicates in which list the planet will be added to. The available options are:
	 - `crystal_types` for `US_crystals`,
	 - `spore_type` for `US_mind` and `US_magnetic`,
	 - `shroom_type` for `US_shrooms` and `US_storm`,
	 - `virus_type` for `US_virus`,
	 - `cryosanctum_type` for `US_cryosanctum`,
	 - `artificial_type` for `US_artificial`,
	 - `fluorescent_type` for `US_fluorescent`,
	 - `sakura_type` for `US_sakura`;
 - `[PLANET TYPE]` which is simply your planet's type ID;

### NOTES:
- These lists only affect procgen planets. If your planet is always manually placed (e. g. a faction homeworld) then you don't need to worry about this,
- A planet should only ever be in at most one of these lists to avoid problems (with the exception of `crystal_types` which does allow for planets to be present in other lists as well);

# The System Fixer, Tags and MemKeys
On a new game, Unknown Skies will iterate through all non procgen systems using the `fixSystem(StarSystemAPI system, boolean removeHyceanRuins, boolean removeFloatingContinent)` method (with `removeHyceanRuins` and `removeFloatingContinent` set to `true`). It's important to understand how this method works to understand how and when to use the appropriate tags/memKeys.

## The `fixSystem()` loop
Firstly the system is checked for either the `US_skipSystem` tag or the `$US_skipSystem` memKey and is skipped entirely if either one is present. Otherwise every planet and star in the system is checked individually.

Each planet/star is checked for the `US_skipPlanet` tag or the `$US_skipPlanet` memKey and is skipped entirely if either one is present.

For stars, the `$US_starVariant` memKey is checked and changes are made accordingly (below is a reference to each effect).

For planets, various effects are applied based on the planet type:
- `US_purple` receives organics according to its unique weight pool,
- `US_burnt` receives `irradiated`,
- `US_dust` receives `thin_atmosphere`,
- `US_lifelessArid`, `US_lifeless`, `US_crimson` and `US_crimsonB` lose `inimical_biosphere` if present,
- `US_water` and `US_waterB` receive `US_hybrid`,
- `US_waterHycean` has all of its conditions regenerated using a dedicated manager,
	- Depending on `removeHyceanRuins` (`true` by default) it will also have all of its ruins removed;

Note that these effects **WILL OVERRIDE EXISTING CONDITIONS** if present (for information on how to avoid this, read below).

If a planet has `US_floating` then, depending on `removeFloatingContinent` (`true` by default), it will either have its condition removed or the appropriate ruins will generate.

Finally, after every planet and star has been checked, the system will be marked with the `US_skipSystem` tag to avoid being run through again (this practically only affects cases where `fixSystem()` is called manually by other mods).

## Skip Tags/MemKeys
As mentioned, there are two tags and two memKeys (that can be used interchangeably) to avoid certain planets from being affected by `fixSystem()`:
- `US_skipSystem`/`$US_skipSystem` will prevent a system from being checked altogether. This is useful for a fully manually created system but should not be used if your system has random planets (e. g. if `addOrbitingEntities()` is used).

- `US_skipPlanet`/`$US_skipPlanet` will prevent an individual planet or star from being checked. This is useful to prevent any of the above mentioned planet tweaks (e. g. generating/overriding organics on `US_purple`). Note that, due to `US_waterHycean`'s unique generation system, it is strongly advised to not apply this tag/memKey to such planet unless all of its conditions are manually generated.

## Star Variant MemKey
If you want to easily swap a star to an Unknown Skies variant you can use the `$US_starVariant` memKey. It stores an integer value and works as follow:
- If the value is `1`, `2` or `3` then the star will be swapped to its respective variant if one is present. You can look at a reference for the star variants [here](../blob/master/data/config/settings.json). If no variant is present then the star remains with its vanilla variant,
- If the value is `-1` then a random variant is picked from the available ones (including the vanilla variant);