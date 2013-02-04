A draggable arrow used to expand or compress the system.  Moves at a constant speed.  System volume is fixed on arrival.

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

* Compression speed: 
<ul>
<li>Sets how quickly the wall moves to the new set point in pixels per turn.  1.5 -> ~ 1'' on the screen/sec</li>
<li>Optional</li>
<li>Defaults to: 1.5</li>
<li>Code: 'speed'. </li>
<li>Type: Number </li>
</ul>
<br>

* Bounds: 
<ul>
<li>Sets bounds that the stops enforce.  If stops is false, this does nothing.</li>
<li>Optional</li>
<li>Defaults to: {y: {min: 30, max: 350}}</li>
<li>Code: 'bounds'. </li>
<li>Type: Object</li>
<li>Format: {y: {min: [minVal, px], max: [maxVal, px]}}</li>
</ul>
<br>

* [[Stops]]: 
<ul>
<li>Stops the drag arrow from going past the set bounds</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'stops'. </li>
<li>Type: Boolean</li>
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