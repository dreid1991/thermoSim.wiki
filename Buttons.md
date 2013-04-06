Creates buttons that are placed in [[button groups]].  The buttons take a handle, label, and a list of [[expressions|evaluated expressions]] to be evaluated on clicking.  Buttons can be manipulated through the [[button manager]].  `Buttons` is a [[scene data]] attribute. 

<p>
Example:
```
buttons: [
	{groupHandle: 'heaterState', handle: 'on', label: 'On', isDown: true, exprs: ['curLevel.heaterHeaty.enable()']},
	{groupHandle: 'heaterState', handle: 'off', label: 'Off', exprs: ['curLevel.heaterHeaty.disable()']},
	{groupHandle: 'tempControl', handle: 'adiabatic', label: 'Adiabatic', exprs: ['walls.wally.isothermalStop()']},
	{groupHandle: 'tempControl', handle: 'isothermal', isDown: true, label: 'Isothermal', exprs: ['walls.wally.isothermalInit()']},
	{groupHandle: 'rxnControl', handle: 'rxn1On', label: 'Forward on', exprs: ['collide.enableRxn("rxn1")']},
	{groupHandle: 'rxnControl', handle: 'rxn1Off', label: 'Forward off', exprs: ['collide.disableRxn("rxn1")']},
	{groupHandle: 'rxnControl', handle: 'rxn2On', label: 'Backward on', exprs: ['collide.enableRxn("rxn2")']},
	{groupHandle: 'rxnControl', handle: 'rxn2Off', label: 'Backward off', exprs: ['collide.disableRxn("rxn2")']},
]

```
</p>

## Attributes

* ###Handle: 
<ul>
<li>What the buttonis called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'heaterOff'`
<br>

* ###Group handle: 
<ul>
<li>The handle of the [[group|button groups]] the button will be placed in</li>
<li>Required.</li>
<li>Code: 'groupHandle'. </li>
<li>Type: String. </li>
</ul>
Example: `groupHandle: 'heaterControl'`
<br>

* ###Label: 
<ul>
<li>The text of the button</li>
<li>Required.</li>
<li>Code: 'label'. </li>
<li>Type: String. </li>
</ul>
Example: `label: 'Off'`
<br>

* ###Starts down: 
<ul>
<li>Sets if the button is switched down.  If radio, only one can be switched down.</li>
<li>Optional</li>
<li>Default to: false. </li>
<li>Code: 'isDown'. </li>
<li>Type: Boolean. </li>
</ul>
Example: `isDown: true`
<br>

* ###Expressions:
<ul>
<li>The expressions to be evaluated on click.</li>
<li>Required.</li>
<li>Code: 'exprs'. </li>
<li>Type: List of code in strings.</li>
</ul>
Example: `exprs: ['curLevel.heaterHeaty.disable()', 'curLevel.heaterLamp.disable()']`
<br>


* ###Preferred index: 
<ul>
<li>Sets the index of the button in its groups.  Lower (down to zero) means higher.</li>
<li>Optional</li>
<li>Defaults to: Its index in the group list</li>
<li>Code: 'prefIdx'. </li>
<li>Type: Integer </li>
</ul>
Example: `prefIdx: 1`
<br>

* ###Clean up with: 
<ul>
<li>Sets when the button will be removed.  Can be removed with section or a prompt in the current section  Defaults to scene where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToRemoveWith</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'prompt1'`
<br>