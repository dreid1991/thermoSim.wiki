A list of the reactions happening in this scene.  Note that mass and energy conservation are not enforced.  You must assign the appropriate products and enthalpies of reaction to do so.  Complex reaction (>2 reactants) must be broken into smaller steps since the simulation only detects 2-body collisions.  Energies such a enthalpy of reaction and activation are in kJ/mol.  You can convert from kJ/mol to dot temperature by multiplying by 80.2 (see attribute for details).  This goes in the [[scene data|Scene Data]] object. 
<p>
Example:
This will create the following autocatalytic reaction:<br>
spc1 -> spc6<br>
spc6 -> spc3<br>
spc1 + spc3 -> 2 * spc2 + spc4
<p>
```
rxns: [
	{handle: 'decomp', rctA: 'spc1', hRxn: -2, activeE: 9, prods: {spc6: 1}},
	{handle: 'decomp2', rctA: 'spc6', hRxn: 0, activeE: 10, prods: {spc3: 1}},
	{handle: 'recomb', rctA: 'spc1', rctB: 'spc3', hRxn: -4, activeE: 7, prods: {spc2: 2, spc4: 1}}
	
]
```
</p>

## Attributes

* ###Handle: 
<ul>
<li>What the reaction is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'someReaction'`
<br>


* ###Reactant A: 
<ul>
<li>The [[name|Species Definitions]] of the first reactant</li>
<li>Required.</li>
<li>Code: 'rctA'. </li>
<li>Type: String </li>
</ul>
Example: `rctA: 'spc1'`
<br>


* ###Reactant B:
<ul>
<li>The second reactant.  If a decomposition reaction, do not include.</li>
<li>Optional.</li>
<li>Code: 'rctB'. </li>
<li>Type: String </li>
</ul>
Example: `rctB: 'spc6'`
<br>



* ###Enthalpy of reaction: 
<ul>
<li>Enthalpy of reaction in kJ/mol.</li>
<li>Required</li>
<li>Code: 'hRxn' </li>
<li>Type: Number </li>
<li>Note: Multiply kJ/mol by 80.2 to convert to temperature.  This will be the (negative) temperature change for one of gas.  It may be easier to picture what is a reasonable number this way.</li>
</ul>
Example: `hRxn: -2`
<br>

* ###Activation energy: 
<ul>
<li>Activation energy of reaction in kJ/mol.</li>
<li>Required</li>
<li>Code: 'activeE' </li>
<li>Type: Number </li>
<li>Note: Multiply kJ/mol by 80.2 to convert to temperature.  This will be the required energy of collision in kelvin.  It may be easier to picture what is a reasonable number this way.</li>
</ul>
Example: `activeE: 7`
<br>

* ###Products: 
<ul>
<li>What the reaction produces</li>
<li>Required</li>
<li>Code: 'prods'. </li>
<li>Type: Object </li>
<li>Format: {(spcName): (number), ...}
</ul>
Example: `prods: {spc1: 4, spc2: 1}'`
<br>

