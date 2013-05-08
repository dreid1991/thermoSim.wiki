A list of the walls in the scene.  This goes in the [[scene data|Scene Data]] object.
<p>
Example:
```
	walls: [
		{pts:[P(40,190), P(255,190), P(255,425), P(40,425)], handler:'staticAdiabatic', handle:'left', bounds: undefined, vol:5, border: {type: 'wrap'}},
		{pts:[P(295,190), P(510,190), P(510,425), P(295,425)], handler:'staticAdiabatic', handle:'right', bounds: {yMin:50, yMax:275}, vol:5, border: {type: 'open', yMin: 50, col: Col(155, 155, 155), thickness:5}}
	],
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
Example: `handle: 'wall-e'`
<br>

* ###Clean up with: 
<ul>
<li>Sets the later bound of the walls</li>
<li>Optional</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String </li>
<li>Defaults to: current setup type</li>
Example: `cleanUpWith: 'prompt3'`
<br>

* ###Points: 
<ul>
<li>Sets the points for the wall.  If you want to use a compressor, the upper-left corner must be the first point.  Walls only reflect on the side clockwise from their vector to the next point.  Dots approaching from the other side will pass through. </li>
<li>Required.</li>
<li>Code: 'pts'. </li>
<li>Type: Array of [[points|Point]]. </li>
</ul>
Example: `pts:[P(40,190), P(255,190), P(255,425), P(40,425)]`
<br>


* ### Handler:
<ul>
<li>Sets if the container is adiabatic or isothermal.  If isothermal, a temperature must be specified in `temp`.</li>
<li>Required.</li>
<li>Code: 'handler'</li>
<li>Choices: `'staticAdiabatic'`, `'cVIsothermal'`</li>
<li>Type: String</li>

</ul>
Example: `handler: 'staticAdiabatic`
<br>



* ###Bounds: 
<ul>
<li>Sets what points the wall cannot move past (in pixels).  Used if the wall is mobile.</li>
<li>Optional</li>
<li>Defaults to: `{yMin:30, yMax: 435}`</li>
<li>Code: 'bounds'. </li>
<li>Type: Object </li>
</ul>
Example: `bounds: {yMin: 20, yMax: 300}`
<br>

* ###Hit mode: 
<ul>
<li>Sets what happens when a dot hits the walls.  Includes an arrow that says the dot's change in velocity (`arrowDV`), an arrow that says the dot's speed (`arrowSpd`), and the `std` hit mode.</li>
<li>Optional</li>
<li>Defaults to: 'std'</li>
<li>Options: `arrowSpd`, `arrowDV`, `std`.</li>
<li>Code: 'hitMode'. </li>
<li>Type: String</li>
</ul>
Example: `hitMode: 'arrowSpd' `
<br>

* ###Border: 
<ul>
<li>Describes the walls' border.  Can set the border's type, color, and thickness.  The types are `open` and `wrap`.  Open is open at the top and its yMin can be specified.</li>
<li>Optional</li>
<li>Defaults: width: 5px, Col: Slightly darker than the wall, yMin: the top of the wall</li>
<li>Code: 'border'. </li>
<li>Type: Object</li>
</ul>
Example: `border: {type: 'open', yMin: 20, col: Col(200, 100, 100), width: 5}`
<br>
Example: `border: {type: 'wrap', width: 10}`
<br>

* ###Volume: 
<ul>
<li>Adjusts the top two points of a rectangular container to make the system be the specified volume.  Easier than converting from square pixels to liters yourself.</li>
<li>Optional</li>
<li>Code: 'vol'. </li>
<li>Type: Number </li>
</ul>
Example: `vol: 5 //System volume will be 5 liters.  This overrides given wall coordinates.`
<br>

* ###Close wall: 
<ul>
<li>Sets if the wall is closed automatically (make a line from the last point to the first)</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'close'. </li>
<li>Type: Boolean</li>
</ul>
Example: `close: false`
<br>

* ###Temperature: 
<ul>
<li>Sets the temperature of the wall</li>
<li>Required if isothermal</li>
<li>Code: 'temp'. </li>
<li>Type: Number</li>
<li>Temperature that the wall is held at if isothermal.</li>
</ul>
Example: `temp: 300`
<br>


* ###Isothermal rate: 
<ul>
<li>A rate multiplier.  Sets how quickly the wall brings the system to the set temperature.  Standard is 1.</li>
<li>Optional</li>
<li>Code: 'isothermalRate'. </li>
<li>Type: Number</li>
</ul>
Example: `isothermalRate: 2`
<br>


## Commands



* ###Reset work: 
<ul>
<li>Sets to work to zero.  </li>
<li>Cmmd: 'resetWork'. </li>
</ul>
Example: `{type: 'wall', handle: 'theHandle', cmmd: 'resetWork'}`
<br>

* ###Reset q: 
<ul>
<li>Sets to heat added to zero.  </li>
<li>Cmmd: 'resetQ'. </li>
</ul>
<br>

* ###Enable isothermal:
<ul>
<li>Sets the wall to isothermal. Optionally send a number or 'current' to set the new isothermal temperature.  Sending 'current' will hold the wall at its current temperature.  The wall must be specified as isothermal in the scene data first.</li>
<li>Cmmd: 'isothermalInit(123)' or 'isothermalInit('current')</li>

</ul>
<br>

* ###Disable isothermal:
<ul>
<li>Sets the wall to adiabatic. </li>
<li>Cmmd: 'isothermalStop()'. </li>
</ul>
<br>