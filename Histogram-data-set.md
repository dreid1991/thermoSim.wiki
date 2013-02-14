Data sets for [[histograms|Graphs]].  Can only have one set.  Only supports velocity distribution data.

<p>
Example:
```
sets:[
	{barCol: Col(150, 0, 0), data: {x: {wallInfo: 'right', data: 'vDist', attrs: {tag: 'right', spcName: 'spc1'}}}}
				
]
```
</p>

## Attributes

* ###Barcolor: 
<ul>
<li>Bar color, in RGB</li>
<li>Required.</li>
<li>Code: 'barCol'. </li>
<li>Type: [[Color]]. </li>
</ul>
<br>

* ###Data: 
<ul>
<li>The data to place in bins.  Formatted exactly like data in [[recorded data|Recorded data]]</li>
<li>Required.</li>
<li>Code: 'data'. </li>
<li>Type: [[Color]]. </li>
</ul>
Example: `data: {x: {wallInfo: 'left', data: 'vol'}}`
<br>

