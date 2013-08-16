Objects interact with the system and molecules within it.  
**Change: `cleanUpWith` now goes outside of the `attrs` object.  See example below. cleanUpWith inside the attrs objs is supported for now.**
* [[Drag Weights]]
* [[Piston]]
* [[Heater]]
* [[Sandbox]]
* [[Liquid]]
* [[Cell]]
* [[Compression Arrow]]
* [[Temperature Changer]]
* [[RMS Changer]]
* [[Stops]]
* [[Clamps]]
* [[Triggers]]
* [[Inlet]]
* [[Outlet]]
* [[Tracer]]
* [[Auxiliary Image]]
* [[Activation energy species changer]]
<p>
Example:
This `objs` creates puts a heater in wall `'left'` and wall `'right'`, and a piston and drag weights on wall `'right'`.  Adding the piston and drag weights make `'right'` into a constant pressure container. 
```
objs: [
	{type: 'Piston', 
	attrs: {
		handle: 'RightPiston', 
		wallInfo: 'right', 
		min: 2, 
		init: 5, 
		max: 7, 
		makeSlider:false
		}
	},
	{type: 'Heater', 
	attrs: {
		handle: 'heaterLeft', 
		wallInfo: 'left'
		}
	},
	{type: 'Heater', 
	attrs: {
		handle: 'heaterRight', 
		wallInfo: 'right'
		}
	},
	{type: 'DragWeights', 
	cleanUpWith: 'prompt2',
	attrs: {
		wallInfo: 'right', 
		weightDefs:[{count:2, pressure:2}, {count: 4, pressure: .5}], 
		weightScalar:70, 
		displayText:true, 
		pInit:0, 
		pistonOffset:V(130,-41)
		}
	}
]
```
</p>