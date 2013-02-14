Example:
```
graphs: [
	{type: 'Scatter', handle:'pVSvLeft', xLabel:"P Int.", yLabel:"Temp (K)", axesInit:{x:{min:6, step:2}, y:{min:0, step:50}},
		sets:[
			{address:'temp', label:'Temp', pointCol:Col(255,50,50), flashCol:Col(255,200,200),
			 data:{x: {wallInfo: 'left', data: 'pInt'}, y: {wallInfo: 'left', data: 'temp'}}, trace: false, fillInPts: false, fillInPtsMin: 5}
				
		]
	},
	{type: 'Hist', handle: 'histy', xLabel: 'Velocities', yLabel: 'Count', axesInit: {x: {min: 0, step: 10}, y: {min:0, step: 10}},
		sets: [
			{barCol: Col(150, 0, 0), data: {x: {wallInfo: 'right', data: 'vDist', attrs: {tag: 'right', spcName: 'spc1'}}}}
		]
	}
],
```
