# Info
**Component name:** `biomescanner`<br>

**Warning:** Biome scanner should be placed on station. Otherwise you will get error `not_on_station`!
# Methods

- `scan(withModId: optBoolean):table`<br>
Scan planet underneath space station.<br>
**Parameters:**<br>
 `withModId` - return biome names with modIds, optional (by default set to false)<br>
**Returns:**<br>
Table (string array) with all biomes if scanned successfully or `null, <reason>` if something went wrong