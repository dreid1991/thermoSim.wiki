The data that describes the physical setup.  Example below links.

## Attributes

* ###type: 
<ul>
<li>'section' or 'prompt'</li>
</ul>

<br>

* ###[[Walls]]

<br>
* ### [[Dots]]
<br>



* ###[[Objects]]
<br>
* ###[[Records]]
<br>
* ###[[Readout Entries]]
<br>
* ###[[Graphs]]
<br>
* ###[[Reactions]]

<p>
Example:
```
{
	type: 'section',
	walls: [{pts:[P(40,190), P(255,190), P(255,425), P(40,425)], handler:'staticAdiabatic', handle:'left', bounds:undefined, vol:5, border: {type: 'std', col: Col(155, 155, 155)}},
			{pts:[P(295,190), P(510,190), P(510,425), P(295,425)], handler:'staticAdiabatic', handle:'right', bounds:{yMin:50, yMax:275}, vol:5, border: {type: 'std', yMin: 50, col:Col(155, 155, 155), width:5}}
	],

	//borders should be option in wall
	dots: [	{type: 'spc1', pos: P(45,200), dims: V(200, 200), count: 3/*50*/, temp:150, returnTo: 'left', tag: 'left'},
			{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 2/*50*/, temp:150, returnTo: 'left', tag: 'left'},
			{type: 'spc1', pos: P(300,200), dims: V(200, 200), count: 'get(foo, int, 350, 1, 1000)', temp:150, returnTo: 'right', tag: 'right'},
			{type: 'spc3', pos: P(300,200), dims: V(200, 200), count: 'eval(get(nummy, float, .25, .001, 2)*1000, 0, 250, 10, 500)', temp:150, returnTo: 'right', tag: 'right'}
	],
	objs: [
		{type: 'Piston', attrs: {handle: 'RightPiston', wallInfo: 'right', min:'get(goo, float, 2, 1, 1000)', init:'get(goo, float, 2, 1, 1000)', max:7, makeSlider:false}},
		{type: 'Heater', attrs: {handle: 'heaterRight', wallInfo: 'right'}},
		{type: 'Inlet', attrs: {handle: 'inny', wallInfo: 'left', ptIdxs: [3, 4], fracOffset: .3, makeSlider: true, flows: [{spcName: 'spc1', nDotMax: .0001, temp: 300, tag: 'left'}, {spcName: 'spc3', nDotMax: .02, temp: 50, tag: 'left'}]}},
		{type: 'Outlet', attrs: {handle: 'outty', wallInfo: 'left', ptIdxs: [0, 1], fracOffset: .3}}
	],
	records: [
		{wallInfo: 'right', data: 'moles', attrs: {spcName: 'spc1', tag: 'right'}},
		{wallInfo: 'right', data: 'frac', attrs: {spcName: 'spc1', tag: 'right'}},
		{wallInfo: 'right', data: 'vDist', attrs: {spcName: 'spc1', tag: 'right'}}
	],
	readoutEntries: [
		{wallInfo: 'left', data:'tempSmooth', readout: 'mainReadout'},
		{wallInfo: 'left', data:'q', readout: 'mainReadout'},
		{wallInfo: 'right', data:'tempSmooth', readout: 'mainReadout'},
		{wallInfo: 'right', data:'q', readout: 'mainReadout'},
		{wallInfo: 'right', data:'qArrowsRate', readout: undefined}
	],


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
	rxns: [
		{handle: 'decomp', rctA: 'spc1', hRxn: -2, activeE: 8.72, prods: {spc6: 1}},
		{handle: 'decomp2', rctA: 'spc6', hRxn: 2, activeE: 10.72, prods: {spc1: 1}}
		
	]
}
```
</p>