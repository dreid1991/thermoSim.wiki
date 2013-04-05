Defines the button groups to be added with a [[scene data]].  The title, order, and handle of button groups can be specified.  Button groups can hold any number of buttons (assuming they fit on the page).  This is a scene data attribute.  Button groups can be manipulated through the [[button manager]]. 

<p>
Example:
```
buttonGroups: [
	{handle: 'heaterState', label: 'Heater', prefIdx: 1},
	{handle: 'tempControl', label: 'Temp control'},
	{handle: 'rxnControl', label: 'Rxn control'}
]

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

* ###Preferred index: 
<ul>
<li>Sets the index in the group holder the group is placed.  Lower (down to zero) means higher.</li>
<li>Optional</li>
<li>Defaults to: Its index in the group list</li>
<li>Code: 'prefIdx'. </li>
<li>Type: Integer </li>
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

