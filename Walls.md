Makes a line that follows a specified dot.  Lifespan and color can be specified.  If the molecule being traced is removed, it selects another based on the `info`.
<p>
Example:
```
	walls: [
		{pts:[P(40,190), P(255,190), P(255,425), P(40,425)], handler:'staticAdiabatic', handle:'left', bounds: undefined, vol:5, border: {type: 'std', col: Col(155, 155, 155)}},
		{pts:[P(295,190), P(510,190), P(510,425), P(295,425)], handler:'staticAdiabatic', handle:'right', bounds: {yMin:50, yMax:275}, vol:5, border: {type: 'std', yMin: 50, col: Col(155, 155, 155), width:5}}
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
Example: `handle: 'tracerBullet'`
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
<li>Choices: `'staticAdiabatic'`, `'isothermal'`</li>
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

* ###Volume: 
<ul>
<li>Adjusts the top two points of a rectangular container to make the system be the specified volume.  Easier than converting from square pixels to liters yourself.</li>
<li>Optional</li>
<li>Code: 'vol'. </li>
<li>Type: Number </li>
</ul>
Example: `vol: 5 //System volume will be 5 liters.  This overrides given wall coordinates.`
<br>

* ###Border: 
<ul>
<li>Sets if the wall has a border</li>
<li>Optional</li>
<li>Defaults: Color: grey, yMin: container max, thickness: 5</li>
<li>Code: 'border'. </li>
<li>Type: Object </li>
<li>Format: {type: (only 'std' right now), Col: [[Color]], yMin: (min y pt in px), border: (border thickness in px)}</li>
<li>Note: Right now `'std'` is the only type of border.  It is a three-sided border that goes up to the point yMin.  If no yMin is given, it goes to the top of the wall.  Going to add a 'wrap' border at some point.</li>
</ul>
Example: `border: {type: 'std', col: Col(150, 150, 150), yMin: 50, border: 5}`
<br>
