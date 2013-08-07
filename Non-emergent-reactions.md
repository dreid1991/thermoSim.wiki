Non-emergent reaction are first or second order reactions whose kinetics are based on macroscopic descriptors.  They are described in a list in the [[scene data|sceneData]].  The sum of molecules on each side must be 1 or 2.  Reverse reactions are added automatically.  See [[reactions]] for comparison between emergent and non-emergent reactions.  
 
<p>
Example:
The code below will create the following reaction: <br>
2 spc1 -> spc2 + spc3<br>
2 spc1 -> spc4

<p>
```
nonEmergentRxns: [
	{handle: 'rxn1', rcts: [{spcName: 'spc1', count: 2}], prods: [{spcName: 'spc2', count: 1}, {spcName: 'spc3', count: 1}], preExpForward: 10, activeEForward: 200},
	{handle: 'rxn2', rcts: [{spcName: 'spc1', count: 2}], prods: [{spcName: 'spc4', count: 1}], preExpForward: 1, activeEForward: 300}
	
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


* ###Reactants: 
<ul>
<li>Describes the molecules consumed in the reaction.  Reaction must consume one or two molecules.  Formatted as list of {spcName: 'theName', count: #} objects.</li>
<li>Required.</li>
<li>Code: 'rcts'. </li>
<li>Type: List of objects</li>
</ul>
Example: `rcts: [{spcName: 'spc1', count: 1}, {spcName: 'spc2', count: 1}]`
<br>


* ###Products:
<ul>
<li>Described the molecules produced in the reaction.  Reaction must produce one or two molecules.  Formatted as list of  {spcName: 'theName', count: #} objects</li>
<li>Required.</li>
<li>Code: 'prods'. </li>
<li>Type: List of objects</li>
</ul>
Example: `prods: [{spcName: 'spc1', count: 1}, {spcName: 'spc2', count: 1}]`
<br>



* ###Activation energy: 
<ul>
<li>Activation energy of the forward reaction in kJ/mol.</li>
<li>Required</li>
<li>Code: 'activeE' </li>
<li>Type: Number </li>

</ul>
Example: `activeE: 7`
<br>

* ###Pre-exponential constant:
<ul>
<li>Pre-exponential constant for the Arrhenius equation in units of L^n/(mol^m sec).</li>
<li>Required</li>
<li>Code: 'preExpForward'</li>
<li>Type: Number</li>
</ul>
Example: `preExpForward: 1`
<br>

## Commands

* ###Enable:
<ul>
<li>Enables the reaction.  If the reaction is already enabled, does nothing.</li>
<li>Format: `collide.rxnHandlerNonEmergent.enableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerNonEmergent.enableRxn('combustionRxn')`

* ###Disable:
<ul>
<li>Disables the reaction.  If the reaction is already disabled, does nothing.</li>
<li>Format: `collide.rxnHandlerNonEmergent.disableRxn(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerNonEmergent.disableRxn('combustionRxn')`

* ###Check if enabled:
<ul>
<li>Checks if the specified reaction is enabled.  Returns true if enabled, false is disabled or the reaction does not exist.</li>
<li>Format: `collide.rxnHandlerNonEmergent.rxnIsEnabled(<RXN HANDLE>)`</li>
</ul>
Example: `collide.rxnHandlerNonEmergent.rxnIsEnabled('combustionRxn')`