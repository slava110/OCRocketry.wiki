# Info
**Component name:** `atmospheredetector`<br>

# Methods

- `getAtmosphereType(side: number):string`<br>
Get atmosphere type. You can use OpenComputers `sides` here.<br>
**Parameters:**<br>
 `side` - block side, you can use number or OpenComputers `sides`<br>
**Returns:**<br>
String with atmosphere name

- `isBreathable(side: number):boolean`<br>
Check if atmosphere is breathable. You can use OpenComputers `sides` here.<br>
**Parameters:**<br>
 `side` - block side, you can use number or OpenComputers `sides`<br>
**Returns:**<br>
`true` if breathable, `false` if not

- `allowsCombustion(side: number):boolean`<br>
Check if atmosphere allows combustion. You can use OpenComputers `sides` here.<br>
**Parameters:**<br>
 `side` - block side, you can use number or OpenComputers `sides`<br>
**Returns:**<br>
`true` if allows combustion, `false` if not