# Info
**Component name:** `orientationcontroller`<br>

**Warning:** Orientation controller should be placed on station. Otherwise you will get error `not_on_station` everywhere!
# Methods

- `currentVelocity():number, number, number`<br>
Get current station velocity (X, Y, Z).<br>
**Returns:**<br>
Current X,Y,Z velocity, `null, <reason>` if something went wrong

- `setTargetVelocity(targetVelocityX:number, targetVelocityY:number, targetVelocityZ:number)`<br>
Set target velocity<br>
**Parameters:**<br>
 `targetVelocityX` - target X velocity
 `targetVelocityY` - target Y velocity
 `targetVelocityZ` - target Z velocity
**Returns:**<br>
`true` if gravity set successfully, `false, <reason>` if something went wrong