Data sets for [[scatter plots|Graphs]].  Can plot multiple sets.  

<p>
Example:
```
sets:[
	{address:'interalPressure', label:'P Int', pointCol:Col(255,50,50), flashCol:Col(255,200,200),
	 data:{x: 'vol("right")', y: "pInt('right')"}, trace: true, fillInPts: true, fillInPtsMin: 5},
	{address:'externalPRessure', label:'P Ext', pointCol:Col(0, 255,50), flashCol:Col(255,200,200),
	 data:{x: "vol('right')", y: 'pExt("right")'}, trace: true, fillInPts: true, fillInPtsMin: 5}
				
]
```
</p>

## Attributes

* ###Handle: 
<ul>
<li>What the set is called.  Used for removing or hiding.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Legend label: 
<ul>
<li>Text that appear in the legend</li>
<li>Required.</li>
<li>Code: 'label'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Point color: 
<ul>
<li>Point color, in RGB</li>
<li>Required.</li>
<li>Code: 'pointCol'. </li>
<li>Type: [[Color]]. </li>
</ul>
<br>

* ###Flash color: 
<ul>
<li>Color that the point flashes when added, in RGB</li>
<li>Required.</li>
<li>Code: 'pointCol'. </li>
<li>Type: [[Color]]. </li>
</ul>
<br>

* ###Data: 
<ul>
<li>X and Y data.  </li>
<li>Required.</li>
<li>Code: 'data'. </li>
<li>Type: Object with x and y attributes.  X and y values are [[evaluated|evaluated expressions]]. </li>
</ul>
Example: `data: {x: "work('wally')", y: "pExt('wally')"}`
<br>

* ###Trace: 
<ul>
<li>Sets if there is a line tracing the data</li>
<li>Optional.</li>
<li>Defaults to: false</li>
<li>Code: 'trace'. </li>
<li>Type: Boolean. </li>
</ul>

* ###Add intermediate points: 
<ul>
<li>If true, data points that aren't normally graphed but lie off the line connecting the current point and the last are plotted.</li>
<li>Optional.</li>
<li>Defaults to: false</li>
<li>Code: 'fillInPts'. </li>
<li>Type: Boolean. </li>
</ul>
<br>
* ###Intermediate points distance threshold: 
<ul>
<li>The distance intermediate points must be from the connecting line to be added.</li>
<li>Optional.</li>
<li>Defaults to: 5 (only applies if fillInPts is true)</li>
<li>Code: 'fillInPtsMin'. </li>
<li>Type: Number. </li>
</ul>
<br>