Defines the button groups to be added with a [[scene data]].  The title, order, and handle of button groups can be specified.  Button groups can hold any number of buttons (assuming they fit on the page).  You can set whether the group behaves as a set of radio, toggleable, or as simply clickable buttons.  Which buttons start as toggled down is defined in the [[buttons]].  This is a scene data attribute.  Button groups can be manipulated through the [[button manager]]. 

<p>
Example:
```
				buttonGroups: [
					{handle: 'heaterState', label: 'Heater', prefIdx: 1, isRadio: true, cleanUpWith: 'prompt1', 
						buttons: [
							{handle: 'on', label: 'On', isDown: true, exprs: ['curLevel.heaterHeaty.enable()']},
							{handle: 'off', label: 'Off', exprs: ['curLevel.heaterHeaty.disable()']}
						]
					},
					{handle: 'tempControl', label: 'Temp control', isRadio: true,
						buttons: [
							{handle: 'adiabatic', label: 'Adiabatic', exprs: ['walls.wally.isothermalStop()']},
							{handle: 'isothermal', label: 'Isothermal', exprs: ['walls.wally.isothermalInit()']}			
						]
					},
					{handle: 'rxnControl', label: 'Rxn control', isToggle: true,
						buttons: [
							{handle: 'rxn1On', label: 'Forward on', exprs: ['collide.enableRxn("rxn1")']},
							{handle: 'rxn1Off', label: 'Forward off', exprs: ['collide.disableRxn("rxn1")']},
							{handle: 'rxn2On', label: 'Backward on', exprs: ['collide.enableRxn("rxn2")']},
							{handle: 'rxn2Off', label: 'Backward off', exprs: ['collide.disableRxn("rxn2")']}
						]
					}
				],

```
</p>

## Attributes

* ###Handle: 
<ul>
<li>What the group is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'heaterControl'`
<br>

* ###Label: 
<ul>
<li>What the group is labeled on the page</li>
<li>Required.</li>
<li>Code: 'label'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'Heater'`
<br>

* ###Is radio group: 
<ul>
<li>Sets if the button group behaves as a set of radio buttons.  This will overrule being set to toggleable if both are set to true.</li>
<li>Optional</li>
<li>Defaults to: false</li>
<li>Code: 'isRadio'. </li>
<li>Type: Boolean</li>
</ul>
Example: `isRadio: true`
<br>

* ###Is toggleable group: 
<ul>
<li>Sets if the button groups behave as toggleable.</li>
<li>Optional</li>
<li>Defaults to: false</li>
<li>Code: 'isToggle'. </li>
<li>Type: Boolean</li>
</ul>
Example: `isToggle: true`
<br>

* ###Label: 
<ul>
<li>What the group is labeled on the page</li>
<li>Required.</li>
<li>Code: 'label'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'Heater'`
<br>

* ###Buttons: 
<ul>
<li>Defines the buttons in the group</li>
<li>Required</li>
See [[buttons]]
</ul>
Example: `prefIdx: 3`
<br>

* ###Clean up with: 
<ul>
<li>Sets when the groupwill be removed.  Can be removed with section or a prompt in the current section  Defaults to scene where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToRemoveWith</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'prompt1'`
<br>