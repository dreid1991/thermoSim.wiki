Sets what values are recorded.  Values are recorded every turn.  
<br>
The following data are recorded automatically:
* Time
* Temperature
* Internal pressure
* Volume

Adding a constant pressure compressor such as the [[piston|Piston]] or [[drag weights|Drag Weights]] starts the recording of:
* External pressure
* Work

Adding a [[heater|Heater]] starts the recording of 
* Q

<p>
Example:
```
dataRecord: [
	{wallInfo: 'right', data: 'moles', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'frac', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'vDist', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'mass'}
],
```
</p>
## Attributes
### Handle: 
<ul>
<li>Wall handle that the data is recorded for.</li>
<li>Required if by wall.</li>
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
* Collision frequency - just `{data: 'collisions'}`
* Volume, `vol`
* External pressure, `pExt`
* Work, `work`
* Q, `q`
* Enthalpy, `enthalpy`
* Internal energy, `internalEnergy`
* Mass (compressing the system), `mass`
* Velocity distribution of molecules with a specified [[molecule info|Molecule Info]], `vDist`
* Number of moles of gas with a specified [[molecule info|Molecule Info]], `moles`
* Mole fraction, number of molecules with a specified [[molecule info|Molecule Info]] over number of molecules with just that tag, or if there is no tag, total number of molecules, `frac`