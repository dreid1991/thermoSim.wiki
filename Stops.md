Creates physical stops that the assigned wall can't move past.  Drag weight, piston, and compression arrow automatically make stops unless told not to.
## Attributes

* ###Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'stoppy'`
<br>

* ###Clean up with: 
<ul>
<li>Sets if the object will be removed on leaving the current prompt or current section.  Defaults to scene type where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt'</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'section'`
<br>

* ###Wall info: 
<ul>
<li>Sets which wall the object binds to.  Can be the wall's handle or index.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
Example: `wallInfo: 'wall-e'`
<br>
Example: `wallInfo: 2`
<br>



* ###Draw: 
<ul>
<li>Sets whether the stops will be drawn or not.</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'draw'. </li>
<li>Type: Boolean</li>
</ul>
Example: `draw: false`
<br>

## Commands
* Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>