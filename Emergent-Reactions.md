A list of the emergent reactions in the scene.  Note that mass conservation is not enforced.  You must assign the appropriate products to do so.  Reactions must have two reactants, but can have any number of products.  Enthalpy of reaction isdetermined from species enthalpies of formation and heat capacities.  Entropy of reaction is determined from species entropies of formation.  You can convert from kJ/mol to dot temperature by multiplying by 80.2 (see activation energy attribute for details).  This goes in the [[scene data|Scene Data]] object. 
<p>
Note that reverse emergent reactions are not automatically added.
</p>
<p>
Example:
The code below will create the following reaction: <br>
spc1 + spc1-> spc6 + spc6 + spc6<br>
spc6 + spc6-> spc3 + spc3<br>
spc1 + spc3 -> spc2 + spc4
<p>
```
rxnsEmergent: [
	{handle: 'decomp', rctA: 'spc1', rctB: 'spc1', activeE: 9, prods: {spc6: 3}},
	{handle: 'decomp2', rctA: 'spc6', rctB: 'spc1', activeE: 10, prods: {spc3: 2}},
	{handle: 'recomb', rctA: 'spc1', rctB: 'spc3', activeE: 7, prods: {spc2: 1, spc4: 1}}
	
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
<li>The name of the first reactant</li>
<li>Required.</li>
<li>Code: 'rctA'. </li>
<li>Type: String </li>
</ul>
Example: `rctA: 'spc1'`
<br>


* ###Reactant B:
<ul>
<li>The second reactant. </li>
<li>Required.</li>
<li>Code: 'rctB'. </li>
<li>Type: String </li>
</ul>
Example: `rctB: 'spc6'`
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

## Commands

* ###Enable:
<ul>
<li>Enables the reaction.  If the reaction is already enabled, does nothing.</li>
<li>Format: `collide.rxnHandlerEmergent.enableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerEmergent.enableRxn('combustionRxn')`

* ###Disable:
<ul>
<li>Disables the reaction.  If the reaction is already disabled, does nothing.</li>
<li>Format: `collide.rxnHandlerEmergent.disableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerEmergent.disableRxn('combustionRxn')`

* ###Check if enabled:
<ul>
<li>Checks if the specified reaction is enabled.  Returns true if enabled, false is disabled or the reaction does not exist.</li>
<li>Format: `collide.rxnHandlerEmergent.rxnIsEnabled(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerEmergent.rxnIsEnabled('combustionRxn')`