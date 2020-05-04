# Info
**Component name:** `altitudecontroller`<br>

**Warning:** Altitude controller should be placed on station. Otherwise you will get error `not_on_station` everywhere!
# Methods

- `currentAltitude():number`<br>
Get current station altitude.<br>
**Returns:**<br>
Current station altitude, `null, <reason>` if something went wrong

- `setTargetAltitude(targetAltitude: number)`<br>
Set target station altitude<br>
**Parameters:**<br>
 `targetAltitude` - target altitude
**Returns:**<br>
`true` if altitude set successfully, `false, <reason>` if something went wrong