<p>
Creates a cell.  The size, color, number of corners, starting molecules, and cell membrane permeability for each species can be specified.  The cell does not conserve energy, so the parent wall must be set to isothermal.  
</p>
<p>
The bounding point and vector describe a rectangle that contains the cell.  If the cell comes too close to the wall, no dots will be there to push it back, so it will get stuck against the wall.  The bounding rectangle prevents this if properly sized.
</p>
<p>
Notes on cell sizing:  There are two forces that maintain the cell's shape and prevent points from crossing each other.  There is an angular restoring force, which applies a force to bring each corner to its native angle.  There is also an compression restoring force.  The compression restoring force will push two points apart if they are less than 15 pixels apart.  This restoring force will create a minimum cell volume that depends on the number of points on the membrane.  
</p>
<p>
Example:
```
{
	type: 'Cell',
	attrs: {
		pos: P(150, 150), 
		rad: 100, 
		handle: 'squishy', 
		parentWallHandle: 'wally', 
		temp: 298, 
		dots: {spc1: 200, heavy: 50}, 
		boundingCorner: P(70, 70), 
		boundingVector: V(300, 350), 
		numCorners: 18, col: Col(0, 150, 0),
		innerChanceTransport: {spc1: .7}, 
		outerChanceTransport: {spc1: .2}
	}
}
```
</p>

## Attributes
* ###Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'squishy'`
<br>

* ###Clean up with: 
<ul>
<li>Sets when the object will be removed.  Can be removed with section or a prompt in the current section  Defaults to scene where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToRemoveWith</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'prompt1'`
<br>

* ###Wall info: 
<ul>
<li>Sets which wall the object binds to.  Q is automatically recorded for that wall.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
Example: `wallInfo: 'aWallHandle'`
<br>
Example: `wallInfo: 0`
<br>

* ###Liquid handle:
<ul>
<li>The handle of the liquid the heater will bind to.</li>
<li>Required to heat liquid</li>
<li>Code: 'liquidHandle'. </li>
<li>Type: String</li>
</ul>
Example: `liquidHandle: 'swishy'`
<br>

* ###Position: 
<ul>
<li>Sets where the upper-left corner of the heater is located</li>
<li>Optional</li>
<li>Defaults to: Centered on the bottom of the specified wall</li>
<li>Code: 'pos'. </li>
<li>Type: [[Point]]</li>
</ul>
Example: `pos: P(300, 200)`
<br>

* ###Dimensions: 
<ul>
<li>Sets the heater's coil dimensions, with dx being the length, dy being the height</li>
<li>Optional</li>
<li>Defaults to: V(100, 40)</li>
<li>Code: 'dims'. </li>
<li>Type: [[Vector]]</li>
</ul>
Example: `dims: V(80, 40)`
<br>

* ###Rotation: 
<ul>
<li>Sets the heater's angle, in radians</li>
<li>Optional</li>
<li>Defaults to: 0 (coils facing up)</li>
<li>Code: 'rotation'. </li>
<li>Type: Number</li>
</ul>
Example: `rotation: Math.PI/2`
<br>


* ###Make slider: 
<ul>
<li>Sets if the heater will make a slider to change its temperature</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makeSlider: false`
<br>

* ###Initial temperature: 
<ul>
<li>Sets the initial temperature of the heater</li>
<li>Optional</li>
<li>Defaults to: 0</li>
<li>Code: 'temp'. </li>
<li>Type: Number </li>
</ul>
Example: `temp: 5`
<br>

* ###Maximum temperature magnitude: 
<ul>
<li>Sets the maximum and minimum temperature the heater can reach</li>
<li>Optional</li>
<li>Defaults to: 1</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
</ul>
Example: `max: 2`
<br>

* ###Default color: 
<ul>
<li>Sets the color at temp = 0</li>
<li>Optional</li>
<li>Defaults to: Col(100, 100, 100)</li>
<li>Code: 'colDefault'. </li>
<li>Type: [[Color]]</li>
</ul>
Example: `colDefault: Col(100, 200, 100)`
<br>

* ###Hot color: 
<ul>
<li>Sets the color at temp = max</li>
<li>Optional</li>
<li>Defaults to: Col(200, 0, 0)</li>
<li>Code: 'colMax'. </li>
<li>Type: [[Color]]</li>
</ul>
Example: `colMax: Col(255, 100, 100)`
<br>

* ###Cold color: 
<ul>
<li>Sets the color at temp = min</li>
<li>Optional</li>
<li>Defaults to: Col(0, 0, 200)</li>
<li>Code: 'colMin'. </li>
<li>Type: [[Color]]</li>
</ul>
Example: `colMax: Col(100, 100, 255)`
<br>

## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###Enable
<ul>
<li>Enables the heater</li>
<li>Function: 'enable'</li>
</ul>
Example: `'curLevel.heaterSpace.enable()'`
<br>

* ###Disable
<ul>
<li>Disables the heater</li>
<li>Function: 'disable'</li>
</ul>
Example: `'curLevel.heaterSpace.disable()'`
<br>