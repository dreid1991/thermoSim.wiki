Describes the buttons that are placed in a [[button groups]].  The buttons take a handle, label, and a list of [[expressions|evaluated expressions]] to be evaluated on clicking.  Buttons can be manipulated through the [[button manager]].  `Buttons` is a [[scene data]] attribute. 

<p>
The example is a sample `button` attribute of a [[button group |Button groups]].
Example:
```
buttons: [
	{handle: 'on', label: 'On', isDown: true, exprs: ['curLevel.heaterHeaty.enable()']},
	{handle: 'off', label: 'Off', exprs: ['curLevel.heaterHeaty.disable()']},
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