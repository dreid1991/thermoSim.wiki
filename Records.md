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
records: [
	{wallInfo: 'right', data: 'moles', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'frac', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'vDist', attrs: {spcName: 'spc1', tag: 'right'}},
	{wallInfo: 'right', data: 'mass'}
],
```
</p>

List of all recordable data types:
* Time
* Temperature
* Internal pressure
* Volume
* External pressure
* Work
* Q
* Mass (compressing the system)
* Velocity distribution of molecules with a specified [[molecule info|Molecule Info]].
* Number of moles of gas with a specified [[molecule info|Molecule Info]].
* Mole fraction, number of molecules with a specified [[molecule info|Molecule Info]] over number of molecules with just that tag, or if there is no tag, total number of molecules.