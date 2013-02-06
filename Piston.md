Creates a piston on a given wall.  Pressure is variable.  Also creates a readout called 'pistonReadout' + handle.  The readout is located in the piston.
## Attributes

* ###Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Clean up with: 
<ul>
<li>Sets if the object will be removed on leaving the current prompt or current section.  Defaults to scene type where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt'</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Wall info: 
<ul>
<li>Sets which wall the object binds to.  Can be the wall's handle or index.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
<br>

* ###Minimum pressure: 
<ul>
<li>Sets the minimum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Maximum pressure: 
<ul>
<li>Sets the maximum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 15 bar</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Initial pressure: 
<ul>
<li>Sets the initial pressure of the piston in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'init'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Make slider: 
<ul>
<li>Sets if the piston will make a slider to change pressure</li>
<li>Optional</li>
<li>Defaults to: 15 bar</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
</ul>
<br>

## Commands
* Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>