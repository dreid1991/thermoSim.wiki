Sets what data is displayed.  Displayed data includes readout entries and arrows to show heat transfer.
<br>
The readout main readout's handle is `'mainReadout'`.
Piston automatically create a readout located in the empty space just under the piston shaft.  Its handle is formatted as: `'pistonReadout' + pistonHandle`.  For example, a piston with a handle of 'pistony' would create a readout with a handle of `'pistonReadoutPistony'`.  Note that the handle is converted to capital camel case.  
<p>
Example:
```
dataDisplay: [
	{wallInfo: 'left', data:'tempSmooth', readout: 'mainReadout'},
	{wallInfo: 'left', data:'q', readout: 'mainReadout'},
	{wallInfo: 'right', data:'tempSmooth', readout: 'mainReadout'},
	{wallInfo: 'right', data:'q', readout: 'mainReadout'},
	{wallInfo: 'right', data:'moles', attrs: {spcName: 'spc1', tag: 'right'}, readout: 'pistonReadoutPistonRight'}
	{wallInfo: 'right', data:'qArrowsRate', readout: undefined}
],
```
</p>
## Attributes
### Handle: 
<ul>
<li>Set which wall's data is used.</li>
<li>Required.</li>
<li>Code: 'wallInfo'. </li>
</ul>

### Data type: 
<ul>
<li>Type of data to display.  See below for all displaying methods.</li>
<li>Required.</li>
<li>Code: 'data'. </li>
</ul>


### Attributes: 
<ul>
<li>[[Molecule info]] object that sets what molecules the data is taken for.</li>
<li>This is **only** used for `vDist`, `moles`, and `frac`.
<li>Required for above data types.</li>
<li>Code: 'attrs'. </li>
</ul>

### Readout: 
<ul>
<li>The readout the data is displayed in.  This is not used for heat arrows.  </li>
<li>Code: 'readout'. </li>
<li>Required</li>
</ul>

## All displayable data types followed by data type:
* Time, `time`
* Temperature, `temp`
* Temperature smooth.  Displays the average of the past few temperature values to reduce noise. `tempSmooth`
* Internal pressure, `pInt`
* Volume, `vol`
* External pressure, `pExt`
* Work, `work`
* Q, `q`
* Mass (compressing the system), `mass`
* Velocity distribution of molecules with a specified [[molecule info|Molecule Info]], `vDist`
* Number of moles of gas with a specified [[molecule info|Molecule Info]], `moles`
* Mole fraction, number of molecules with a specified [[molecule info|Molecule Info]] over number of molecules with just that tag, or if there is no tag, total number of molecules, `frac`
* Rate heat arrows. Arrows that show the rate of heat transfer, `qArrowsRate`
* Amount heat arrows. Arrows that show the total amount of heat transfer, `qArrowsAmmt`