Objects interact with the system and molecules within it.  
<p>
* [[Drag Weights]]
* [[Piston]]
* [[Heater]]
* [[Sandbox]]
* [[Compression Arrow]]
* [[Temperature Changer]]
* [[RMS Changer]]
* [[Stops]]
* [[Clamps]]
* [[Inlet]]
* [[Outlet]]
* [[Tracer]]
</p>
<p>
Example:
This `objs` creates puts a heater in wall `'left'` and wall `'right'`, and a piston and drag weights on wall `'right'`.  Adding the piston and drag weights make `'right'` into a constant pressure container. 
```
objs: [
	{type: 'Piston', 
	attrs: {
		handle: 'RightPiston', 
		wallInfo: 'right', 
		min:'get(goo, float, 2, 1, 1000)', 
		init:'get(goo, float, 2, 1, 1000)', 
		max:7, 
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