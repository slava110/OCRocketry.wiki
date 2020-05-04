# Info
**Component name:** `gravitycontroller`<br>

**Warning:** Altitude controller should be placed on station. Otherwise you will get error `not_on_station` everywhere!
# Methods

- `currentGravity():number`<br>
Get current gravity multipiler.<br>
**Returns:**<br>
Current gravity multipiler, `null, <reason>` if something went wrong

- `setTargetGravity(targetGravity: number)`<br>
Set target station altitude<br>
**Parameters:**<br>
 `targetGravity` - target gravity
**Returns:**<br>
`true` if gravity set successfully, `false, <reason>` if something went wrong