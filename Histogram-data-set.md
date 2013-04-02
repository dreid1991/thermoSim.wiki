Data sets for [[histograms|Graphs]].  Can only have one set.  Only supports velocity distribution data.

<p>
Example:
```
sets:[
	{barCol: Col(150, 0, 0), data: "vDist('wally', {spcName: 'spc1', tag: 'wally'})"}
				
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
<li>The data to place in bins.</li>
<li>Required.</li>
<li>Code: 'data'. </li>
<li>Type: [[Evaluated expression]]. </li>
</ul>
Example: `data: "vDist('wally', {spcName: 'spc1', tag: 'wally'})"}`
<br>
