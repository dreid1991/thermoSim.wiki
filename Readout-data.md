Sets what data is displayed in readouts.  Displayed data includes readout entries and arrows to show heat transfer.
<br>
The readout main readout's handle is `'mainReadout'`.
Pistons automatically create two readouts.  They sit on either side of the piston shaft and are called the `Right` and `Left` readouts.  Its handle is formatted as: `'pistonReadout' + pistonHandle` + 'Right' or 'Left'.  For example, a piston with a handle of 'pistony' would create a readout with a handle of `'pistonReadoutPistony'`.  Note that the handle is converted to capital camel case.  
<p>
Example:
```
dataReadouts: [
	{label: 'Temp: ', expr: 'tempSmooth("wally")', units: 'K', decPlaces: 3, handle: 'someTemp', readout: 'mainReadout'},
	{label: 'Vol: ', expr: 'vol("wally")', units: 'L', decPlaces: 3, handle: 'loopy', readout: 'mainReadout'}
	{label: 'fracRct: ', expr: 'frac("wally", {spcName: "spc1", tag: "wally"}) + frac("wally", {spcName: "spc2", tag: "wally"})', decPlaces: 2, handle: 'fractionReactants', readout: 'mainReadout'}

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
<li>Type: [[Evaluated expression|evaluated expressions]]</li>
</ul>

### Units: 
<ul>
<li>Units of the data displayed.</li>
<li>Optional</li>
<li>Code: 'units'. </li>
</ul>

### Decimal places: 
<ul>
<li>The digits after the decimal place</li>
<li>Optional</li>
<li>Defaults to: 1</li>
<li>Code: 'decPlaces'. </li>
</ul>
