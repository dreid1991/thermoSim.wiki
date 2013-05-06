Defines the graphs that appear in the scene.  There can be up to two.  They populate the slots on the right in the order they appear in this list.  There are scatter and histogram graphs.  Currently only velocity distributions can be plotted in the histogram.  All other [[data types|Recorded data]] can be displayed in the scatter plot.   Graph axes automatically adjust to fit data.
<p>
Example:
```
graphs: [
	{type: 'Scatter', handle:'pVSvLeft', xLabel:"P Int.", yLabel:"Temp (K)", axesInit:{x:{min:6, step:2}, y:{min:0, step:50}},
		sets:[
			{handle:'interalPressure', label:'P Int', pointCol:Col(255,50,50), flashCol:Col(255,200,200),
			 data:{x: 'vol("right")', y: "pInt('right')"}, trace: true, fillInPts: true, fillInPtsMin: 5},
			{handle:'externalPRessure', label:'P Ext', pointCol:Col(0, 255,50), flashCol:Col(255,200,200),
			 data:{x: "vol('right')", y: 'pExt("right")'}, trace: true, fillInPts: true, fillInPtsMin: 5}
				
]
				
		]
	},
	{type: 'Hist', handle: 'histy', xLabel: 'Velocities', yLabel: 'Count', axesInit: {x: {min: 0, step: 10}, y: {min:0, step: 10}},
		sets: [
			{handle: 'dist', barCol: Col(150, 0, 0), data: "vDist('wally', {spcName: 'spc1', tag: 'wally'})"}
		]
	}
],
```
</p>

## Loading graphs
Graphs are automatically saved.  Graphs are loaded by specifying the loaded graph's handle in the graph scene data, like so:
```
graphs: [
	{type: 'load', handle: 'theOneIWantToLoad'}
]
```
You can add new sets to a loaded graph by specifying them just like you would when creating the graph.  
```
graphs: [
	{type: 'load', handle: 'theOneIWantToLoad',
	sets:[
		{handle:'pExt2', label:'pExt2', pointCol:Col(50,200,50), flashCol:Col(255,200,200), 
		data:{x: vol("theWall")', y: 'pExt("theWall")'}, trace: true, fillInPts: true, fillInPtsMin: 5}
	]}
]
```
Like all scene data object, you can set the `cleanUpWith` for the loaded graph.  It behaves like a span object.  

## Attributes

* ###Handle: 
<ul>
<li>What the graph is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Type: 
<ul>
<li>What type of graph you're creating</li>
<li>Required.</li>
<li>Code: 'type'. </li>
<li>Type: String. </li>
<li>Options: `'Scatter'` or `'Hist'`</li>
</ul>
<br>

* ###X label: 
<ul>
<li>The x axis label</li>
<li>Required.</li>
<li>Code: 'xLabel'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Y label: 
<ul>
<li>The y axis label</li>
<li>Required.</li>
<li>Code: 'yLabel'. </li>
<li>Type: String. </li>
</ul>
<br>



* ###Initial axes values: 
<ul>
<li>An object that sets the initial axes values in terms of a minimum value and a step size per gridline.</li>
<li>Required.</li>
<li>Code: 'axesInit'. </li>
<li>Type: Object. </li>
<li>Format: axesInit: {x: {min: (val), step: (val)}, y: {min: (val), step: (val)}}</li>
<li>Example: `axesInit: {x: {min: 100, step: 30}, y: {min: 3, step: 2}}`</li>
</ul>
<br>

* ###Data sets: 
<ul>
<li>The data sets shown on the graph.  Histograms only accept one data set.  </li>
<li>Required.</li>
<li>Code: 'sets'. </li>
<li>Type: Array. </li>
<li>For scatter, see [[Scatter data set]].  For histogram, see [[Histogram data set]]</li>
</ul>
<br>

## Commands
Graphs can be accessed under `curLevel.graphs.[graphHandle]`.  
<br>

###Disable:
<ul>
<li>Stops the graph from displaying new points</li>
<li>Example: `curLevel.graphs.pVSv.disable()`</li>
</ul> 
<br>
###Enable:
<ul>
<li>Stops the graph from displaying new points</li>
<li>Arguments: [Boolean to set if a new point is added when enabled.  Defaults to false]</li>
<li>Example: `curLevel.graphs.pVSv.enable(true)`</li>
</ul> 