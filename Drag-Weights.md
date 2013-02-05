Creates weights in bins that the user can drag onto containers.  This can be used alone or in conjunction with other compression objects like a [[piston | Piston]]
* Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* Clean up with: 
<ul>
<li>Sets if the object will be removed on leaving the current prompt or current section.  Defaults to scene type where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt'</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
<br>

* Wall info: 
<ul>
<li>Sets which wall the object binds to.  Can be the wall's handle or index.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
<br>

* Initial pressure: 
<ul>
<li>Sets the pressure applied by just the container.  This can be zero if used with something else that applies a pressure like the [piston | Piston].  </li>
<li>Optional</li>
<li>Defaults to: 1 bar</li>
<li>Code: 'pInit'. </li>
<li>Type: Number </li>
</ul>
<br>

* Weight definitions: 
<ul>
<li>Defines the weights available.</li>
<li>Required</li>
<li>Code: 'weightDefs'. </li>
<li>Type: Array</li>
<li>Format: [{count: (# weights), pressure: (pressure per weight, in bar)}, ...]</li>
</ul>
<br>

* Initial pressure: 
<ul>
<li>Sets the initial pressure of the piston in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'init'. </li>
<li>Type: Number </li>
</ul>
<br>

* Make slider: 
<ul>
<li>Sets if the piston will make a slider to change pressure</li>
<li>Optional</li>
<li>Defaults to: 15 bar</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
</ul>
<br>