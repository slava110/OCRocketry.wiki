# Info
**Component name:** `warpcontroller`<br>

**Warning:** Warp controller should be placed on station. Otherwise you will get error `not_on_station` everywhere!
# Signals
- `warpStarted(address: string, destination: number)`<br>
Emmited when station in warp.<br>
**Parameters:**<br>
 `destination` - warp destination, dimension ID

- `warpFinished(address: string, destination: number)`<br>
Emmited when station in warp.<br>
**Parameters:**<br>
 `destination` - warp destination, dimension ID

# Methods

- `setDestination(destination: number)`<br>
Set warp destination for warp controller.<br>
**Parameters:**<br>
 `destination` - warp destination, dimension ID
- `setDestination(destination: number)`<br>
**Returns:**<br>
`true` if destination set successfully, `false, <reason>` if something went wrong

- `getDestination():number`<br>
Get current warp destination.<br>
**Returns:**<br>
Destination dimension id if executed successfully, `null, <reason>` if something went wrong

- `getTravelCost():number`<br>
Get warp cost (in points) to current destination.<br>
**Returns:**<br>
Travel cost if executed successfully, `null, <reason>` if something went wrong

- `warp()`<br>
Begin warp.<br>
**Returns:**<br>
`true` if warping, `false, <reason>` if something went wrong<br>
**Possible errors:**<br>
`no_usable_warpcores` if there's no warp core which can be used for warp<br>
`no_fuel` if not enough fuel in warp core<br>
`no_required_artifacts` if not found artifacts required for warp in warp controller

- `isInWarp()`<br>
Check if station is in warp currently.<br>
**Returns:**<br>
`true` if warping, `false` if not, `null, <reason>` if something went wrong

- `currentPlanet():number`<br>
Get current planet where station is located.<br>
**Returns:**<br>
`true` if warping, `false` if not, `null, <reason>` if something went wrong<br>
**Possible errors:**<br>
`in_warp` if station is currently in warp