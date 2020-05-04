# Info
**Component name:** `planetselector`<br>

**Warning:** A bit outdated code<br>
**Warning 2:** On space station it will still set warp controller destination, keep that in mind!

# Signals
- `planetSelected(address: string, planetId: number)`<br>
Emmited when new planet selected.<br>
**Parameters:**<br>
 `planetId` - selected planet, dimension ID

# Methods

- `currentPlanet():number`<br>
Get currently selected planet.<br>
**Returns:**<br>
Selected planet id or `-2147483647` if station is in warp or something went wrong

- `selectPlanet(planetId: number)`<br>
Select planet manually.<br>
**Warning:** Not tested<br>
**Parameters:**<br>
 `planetId` - planet to select, dimension ID