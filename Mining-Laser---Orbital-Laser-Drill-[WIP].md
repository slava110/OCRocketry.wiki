# Info
**Component name:** `mininglaser`<br>

# Methods

- `getCoords()`<br>
Get mining coords.<br>
**Returns:**<br>
`number, number` laser target coordinates

- `setCoords(x: number, z: number)`<br>
Set mining coords<br>
**Parameters:**<br>
 `x` - target X<br>
 `z` - target Z<br>
**Returns:**<br>
`true` if laser coordinates set successfully, `false, <reason>` if something went wrong

- `isRunning():boolean`<br>
Check if laser is running right now.<br>
**Returns:**<br>
`true` if laser is running, `false` if not

- `isFinished():boolean`<br>
Check if laser has finished mining.<br>
**Returns:**<br>
`true` if laser has finished mining, `false` if not

- `getMode():string`<br>
Get current laser mode.<br>
**Returns:**<br>
Current laser mode. Possible modes are: `single`, `line_x`, `line_z`, `spiral`

- `setMode(mode:string)`<br>
Set laser mode.<br>
**Parameters:**<br>
 `mode` - laser mode. Possible modes are: `single`, `line_x`, `line_z`, `spiral`<br>
**Returns:**<br>
`true` if laser mode set successfully, `false, <reason>` if something went wrong