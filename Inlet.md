Makes a gas inlet on the specified wall.  The inlet can add any number of gases at any molar flow rates.  The flow rates of each flow can be controlled by optional sliders.
<br>
Note: If depth > 0, four new points will be spliced into the wall.  This could affect where things such as the heater or other flows are placed.  List things such as heaters (which between points 2 and 3 unless specified) first.

Outlets and inlets should clean up with the wall.  Re-adding them will add more points to the wall. 

<p>
Example:
```
{
	type: 'Inlet',
	attrs: {
		handle: 'inlet1',
		wallInfo: 'left',
		width: 40,
		depth: 25,
		temp: 298,
		makeTempSlider: true,
		tempMin: 100,
		tempMax: 400,
		flows: [{spcName: 'spc3', nDotMax: .05, handle: 'for3'}, {spcName: 'spc1', nDotMax: .05, handle: 'for1'}],
		sliders: [{flowHandles: ['for3'], handle: 'slidery1', fracOpen: 1, title: 'Red things'}, {flowHandles: ['for1'], handle: 'rootCanal', fracOpen: .5, title: 'White things'}],
		ptIdxs: [3,4],
		fracOffset: 0.5,
	}
},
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
Example: `handle: 'sirInny'`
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
<li>Sets which wall the object binds to.  Can be the wall's handle or index.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
Example: `wallInfo: 'wall-e'`
<br>
Example: `wallInfo: 2`
<br>

* ### Point indexes:
<ul>
<li>Says which point indexes on the wall the inlet will go between</li>
<li>Required</li>
<li>Code: 'ptIdxs'</li>
<li>Type: Array</li>
<li>Format: [#, #]</li>
</ul>
Example: `ptIdxs: [1, 2]` //Would usually be the right side of a container
<br>

* ### Position along wall:
<ul>
<li>Gives the fraction from the first point to the second that the inlet is located at</li>
<li>Optional</li>
<li>Defaults to: .5</li>
<li>Code: 'fracOffset'</li>
<li>Type: Number</li>

</ul>
Example: `fracOffset: .2`
<br>

* ### Gas flows:
<ul>
<li>Describes the inlet gas.</li>
<li>Required</li>
<li>Code: 'flows'</li>
<li>Type: Array</li>
<li>Format: [{(spcName: (theName), temp: (theTemp), nDotMax: (flow in moles/sec)} ...]</li>
</ul>
Example: `flows: [{spcName: 'spc3', temp: 200, nDotMax: .05}, {spcName: 'spc4', temp: 500, nDotMax: .01}]`
<br>



* ###Width: 
<ul>
<li>Sets the inlet width, in pixels.  Does not affect flow rate.</li>
<li>Optional</li>
<li>Defaults to: 30 px</li>
<li>Code: 'width'. </li>
<li>Type: Number </li>
</ul>
Example: `width: 50`
<br>

* ###Depth: 
<ul>
<li>Sets the inlet depth, in pixels.  Does not affect flow rate.</li>
<li>Optional</li>
<li>Defaults to: 20 px</li>
<li>Code: 'depth'. </li>
<li>Type: Number </li>
</ul>
Example: `width: 10`
<br>

* ###Initial fraction open: 
<ul>
<li>Sets the initial fraction that the inlet is open.</li>
<li>Optional</li>
<li>Defaults to: 1</li>
<li>Code: 'fracOpen'. </li>
<li>Type: Number </li>
</ul>
Example: `fracOpen: .5`
<br>

* ###Make slider: 
<ul>
<li>Sets if the inlet will have a slider to control flow rate.  The slider changes the fraction open the valve is.</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makeSlider: false`
<br>



## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
<li>Note: Just stops the flow, doesn't remove the points.</li>
</ul>
<br>

* ###