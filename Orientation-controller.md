# Info
**Component name:** `orientationcontroller`<br>

**Warning:** Orientation controller should be placed on station. Otherwise you will get error `not_on_station` everywhere!
# Methods

- `currentVelocityX():number`<br>
Get current X velocity.<br>
**Returns:**<br>
Current X velocity, `null, <reason>` if something went wrong

- `currentVelocityY():number`<br>
Get current Y velocity.<br>
**Returns:**<br>
Current Y velocity, `null, <reason>` if something went wrong

- `currentVelocityZ():number`<br>
Get current Z velocity.<br>
**Returns:**<br>
Current Z velocity, `null, <reason>` if something went wrong

- `setTargetVelocity(targetVelocityX:number, targetVelocityY:number, targetVelocityZ:number)`<br>
Set target velocity<br>
**Parameters:**<br>
 `targetVelocityX` - target X velocity
 `targetVelocityY` - target Y velocity
 `targetVelocityZ` - target Z velocity
**Returns:**<br>
`true` if gravity set successfully, `false, <reason>` if something went wrong