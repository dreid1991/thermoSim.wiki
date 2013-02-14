Sets what values are displayed on readouts.  Can set on which readout the data is displayed.  
<br>
The readout main readout's handle is `'mainReadout'`.
Piston automatically create a readout located in the empty space just under the piston shaft.  Its handle is formatted as: `'pistonReadout' + pistonHandle`.  For example, a piston with a handle of 'pistony' would create a readout with a handle of `'pistonReadoutPistony'`.  Note that the handle is converted to capital camel case.  
<p>
Example:
```
readoutEntries: [
	{wallInfo: 'left', data:'tempSmooth', readout: 'mainReadout'},
	{wallInfo: 'left', data:'q', readout: 'mainReadout'},
	{wallInfo: 'right', data:'tempSmooth', readout: 'mainReadout'},
	{wallInfo: 'right', data:'q', readout: 'mainReadout'},
	{wallInfo: 'right', data:'work', readout: 'pistonReadoutPistonRight'}
	{wallInfo: 'right', data:'qArrowsRate', readout: undefined}
],
```
</p>
## Attributes
### Handle: 
<ul>
<li>Wall handle that the data is recorded for.</li>
<li>Required.</li>
<li>Code: 'wallInfo'. </li>
</ul>

### data: 
<ul>
<li>Type of data to record.  See all code in recordable data types below.</li>
<li>Required.</li>
<li>Code: 'data'. </li>
</ul>


### attrs: 
<ul>
<li>[[Molecule info]] object that sets what molecules the data is taken for.</li>
<li>This is **only** used for `vDist`, `moles`, and `frac`.
<li>Required for above data types.</li>
<li>Code: 'attrs'. </li>
</ul>

## All recordable data types followed by data type:
* Time, `time`
* Temperature, `temp`
* Internal pressure, `pInt`
* Volume, `vol`
* External pressure, `pExt`
* Work, `work`
* Q, `q`
* Mass (compressing the system), `mass`
* Velocity distribution of molecules with a specified [[molecule info|Molecule Info]], `vDist`
* Number of moles of gas with a specified [[molecule info|Molecule Info]], `moles`
* Mole fraction, number of molecules with a specified [[molecule info|Molecule Info]] over number of molecules with just that tag, or if there is no tag, total number of molecules, `frac`