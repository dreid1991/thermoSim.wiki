Sets what data is displayed in readouts.  Displayed data includes readout entries and arrows to show heat transfer.
<br>
The readout main readout's handle is `'mainReadout'`.
Pistons automatically create a readout located in the empty space just under the piston shaft.  Its handle is formatted as: `'pistonReadout' + pistonHandle`.  For example, a piston with a handle of 'pistony' would create a readout with a handle of `'pistonReadoutPistony'`.  Note that the handle is converted to capital camel case.  
<p>
Example:
```
dataReadouts: [
	{label: 'Temp: ', expr: 'tempSmooth("wally")', units: 'K', sigFigs: 3, handle: 'someTemp', readout: 'mainReadout'},
	{label: 'Vol: ', expr: 'vol("wally")', units: 'L', sigFigs: 3, handle: 'loopy', readout: 'mainReadout'}
	{label: 'fracRct: ', expr: 'frac("wally", {spcName: "spc1", tag: "wally"}) + frac("wally", {spcName: "spc2", tag: "wally"})', sigFigs: 2, handle: 'fractionReactants', readout: 'mainReadout'}

],
```
</p>
## Attributes

### Handle: 
<ul>
<li>What the entry is referred to internally</li>
<li>Required</li>
<li>Code: 'handle'. </li>
</ul>

### Readout: 
<ul>
<li>The readout the data is displayed in.</li>
<li>Required</li>
<li>Code: 'readout'. </li>
</ul>

### Label: 
<ul>
<li>Sets what label is displayed</li>
<li>Required.</li>
<li>Code: 'label'. </li>
</ul>

### Evaluated expression: 
<ul>
<li>Sets the expression used to get data.</li>
<li>Required.</li>
<li>Code: 'expr'. </li>
<li>Type: [[Evaluated expression]]</li>
</ul>

### Units: 
<ul>
<li>Units of the data displayed.</li>
<li>Optional</li>
<li>Code: 'units'. </li>
</ul>

### Significant figures: 
<ul>
<li>The number of significant figures</li>
<li>Required</li>
<li>Code: 'sigFigs'. </li>
</ul>

