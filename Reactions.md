A list of the reactions happening in this scene.  Note that mass conservation is not enforced.  You must assign the appropriate products to do so.  Complex reaction (>2 reactants) must be broken into smaller steps since the simulation only detects 2-body collisions.  Enthalpies of reaction are determined from species enthalpies of formation and heat capacities.  Extropies of reaction are determined from species entropies of formation.  You can convert from kJ/mol to dot temperature by multiplying by 80.2 (see attribute for details).  This goes in the [[scene data|Scene Data]] object. 
<p>
Example:
This will create the following autocatalytic reaction:  Actually, it's not autocatalytic, but whatever.<br>
spc1 + spc1-> spc6 + spc6<br>
spc6 + spc6-> spc3 + spc3<br>
spc1 + spc3 -> spc2 + spc4
<p>
```
rxns: [
	{handle: 'decomp', rctA: 'spc1', rctB: 'spc1', activeE: 9, prods: {spc6: 2}},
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
<li>The [[name|Species Definitions]] of the first reactant</li>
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
<li>Format: `collide.enableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.enableRxn('combustionRxn')`

* ###Disable:
<ul>
<li>Disables the reaction.  If the reaction is already disabled, does nothing.</li>
<li>Format: `collide.disableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.disableRxn('combustionRxn')`

* ###Check if enabled:
<ul>
<li>Checks if the specified reaction is enabled.  Returns true if enabled, false is disabled or the reaction does not exist.</li>
<li>Format: `collide.rxnIsEnabled(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnIsEnabled('combustionRxn')`