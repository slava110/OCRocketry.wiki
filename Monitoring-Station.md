# Info
**Component name:** `monitoringstation`<br>

# Methods

- `prepareLaunch()`<br>
Begin launch cooldown.<br>
**Returns:**<br>
`true` if rocket launched successfully, `false, <reason>` if something went wrong<br>
**Possible errors:**<br>
`rocket_not_found` if there's no rocket linked to this monitoring station<br>

- `launch()`<br>
Launch rocket without cooldown.<br>
**Returns:**<br>
`true` if rocket launched successfully, `false, <reason>` if something went wrong<br>
**Possible errors:**<br>
`rocket_not_found` if there's no rocket linked to this monitoring station<br>

- `deconstruct()`<br>
Deconstruct rocket.<br>
**Returns:**<br>
`true` if rocket deconstructed successfully, `false, <reason>` if something went wrong<br>
**Possible errors:**<br>
`rocket_not_found` if there's no rocket linked to this monitoring station<br>

- `getMissionProgress():number`<br>
Get mission progress.<br>
**Returns:**<br>
Mission progress or null if no mission started

- `getMissionRemainingTime():number`<br>
Get mission remaining time.<br>
**Returns:**<br>
Mission remaining time or null if no mission started

- `getRocketHeight():number`<br>
Get rocket height.<br>
**Returns:**<br>
Current rocket height or null if rocket not found

- `getRocketThrust():number`<br>
Get rocket thrust.<br>
**Returns:**<br>
Rocket thrust or null if rocket not found

- `getRocketWeight():number`<br>
Get rocket weight.<br>
**Returns:**<br>
Rocket weight or null if rocket not found

- `getDrillingPower():number`<br>
Get rocket drilling power.<br>
**Returns:**<br>
Rocket drilling power or null if rocket not found

- `getAcceleration():number`<br>
Get rocket acceleration.<br>
**Returns:**<br>
Rocket acceleration or null if rocket not found

- `getFuelAmount():number`<br>
Get rocket fuel amount.<br>
**Returns:**<br>
Rocket fuel amount or null if rocket not found

- `getFuelCapacity():number`<br>
Get rocket fuel capacity.<br>
**Returns:**<br>
Rocket fuel capacity or null if rocket not found

- `getFuelRate():number`<br>
Get rocket fuel consumption rate.<br>
**Returns:**<br>
Rocket fuel consumption rate or null if rocket not found

- `hasSeat():boolean`<br>
Check if rocket has seat.<br>
**Returns:**<br>
`true` if seat found, `false` if not