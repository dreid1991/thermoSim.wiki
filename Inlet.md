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
<li>Format: [{(spcName: (theName), nDotMax: (flow in moles/sec), handle: (theHandle)} ...]</li>
</ul>
Example: `flows: [{spcName: 'spc3', nDotMax: .05, handle: 'gasLeak'}, {spcName: 'spc4', nDotMax: .01, handle: 'ether'}]`
<br>

* ###Flow group sliders: 
<ul>
<li>Describes the sliders that control the flow rates of each flow.  Each slider can be bound to multiple flows.  </li>
<li>Optional.  No sliders created if no value is given.</li>
<li>Code: 'sliders'. </li>
<li>Format: [{flowHandles: [list of flow handles to bind to], fracOpen: (frac open bounds flows start at), title: (title of slider)}... ] </li>
</ul>
Example: `sliders:  [{flowHandles: ['for3'], handle: 'slidery1', fracOpen: 1, title: 'Red things'}, {flowHandles: ['for1'], handle: 'rootCanal', fracOpen: .5, title: 'White things'}]`
<br>

* ###Make temperature slider: 
<ul>
<li>Sets if a slider to control inlet temperature is made</li>
<li>Optional, defaults to false</li>
<li>Code: 'makeTempSlider'. </li>
<li>Type: Boolean </li>
</ul>
Example: `makeTempSlider: true`
<br>



* ###Initial temperature: 
<ul>
<li>Sets the initial temperature of all flows.</li>
<li>Required</li>
<li>Code: 'temp'. </li>
<li>Type: Number </li>
</ul>
Example: `temp: 300`
<br>

* ###Minimum temperature: 
<ul>
<li>Sets the temperature slider's minimum value.</li>
<li>Required if making temperature slider</li>
<li>Code: 'tempMin'. </li>
<li>Type: Number </li>
</ul>
Example: `tempMin: 300`
<br>

* ###Maximum temperature: 
<ul>
<li>Sets the temperature slider's maximum value.</li>
<li>Required if making temperature slider</li>
<li>Code: 'tempMax'. </li>
<li>Type: Number </li>
</ul>
Example: `tempMax: 300`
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



## Commands

* ###Enable slider: 
<ul>
<li>Disables slider by handle</li>
<li>Code: 'enableSlider'. </li>
<li>Note: Just stops the flow, doesn't remove the points.</li>
</ul>
Example: `curLevel.inletInlet1.enableSlider('thatOneSliderHandle')`
<br>

* ###Enable slider: 
<ul>
<li>Enables slider by handle.  Use handle `'temp'` to address the temperature slider</li>
<li>Code: 'enableSlider'. </li>
</ul>
Example: `curLevel.inletInlet1.enableSlider('thatOneSliderHandle')`
<br>

* ###Disable slider: 
<ul>
<li>Disables slider by handle.  Use handle `'temp'` to address the temperature slider</li>
<li>Code: 'disableSlider'. </li>
</ul>
Example: `curLevel.inletInlet1.disableSlider('thatOneSliderHandle')`
<br>

* ###Set fraction open: 
<ul>
<li>Sets slider value</li>
<li>Code: 'setFracOpen'. </li>
<li>Note: Disables the specified slider</li>
</ul>
Example: `curLevel.inletInlet1.setFracOpen('thatOneSliderHandle', .4)`
<br>

* ###Set inlet temperature: 
<ul>
<li>Sets inlet temperature</li>
<li>Code: 'setTemp'. </li>
</ul>
Example: `curLevel.inletInlet1.setTemp(300)`
<br>

* ###