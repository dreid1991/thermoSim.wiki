A draggable arrow used to expand or compress the system.  Moves at a constant speed.  System volume is fixed on arrival.

<p>
Example:
```
{
    type: 'CompArrow', 
    attrs: {
        handle: 'compArrow', 
        wallInfo: 'right', 
        speed: 2, 
        bounds: {y: {max: 400, min: 20}}
    }
}
```
</p>

##Attributes
* ### Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>
Example: `handle: 'compyT'`


* ###Clean up with: 
<ul>
<li>Sets when the object will be removed.  Can be removed with section or a prompt in the current section  Defaults to scene where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToRemoveWith</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'prompt1'`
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
Example: `wallInfo: 'aWallHandle'`

* ###Compression speed: 
<ul>
<li>Sets how quickly the wall moves to the new set point in pixels per turn.  1.5 -> ~ 1'' on the screen/sec</li>
<li>Optional</li>
<li>Defaults to: 1.5</li>
<li>Code: 'speed'. </li>
<li>Type: Number </li>
</ul>
<br>
Example: `speed: 1.4`

* ###Bounds: 
<ul>
<li>Sets bounds that the stops enforce.  If stops is false, this does nothing.</li>
<li>Optional</li>
<li>Defaults to: {y: {min: 30, max: 350}}</li>
<li>Code: 'bounds'. </li>
<li>Type: Object</li>
<li>Format: {y: {min: [minVal, px], max: [maxVal, px]}}</li>
<li>Note: There are only y bounds.  </li>
</ul>
<br>
Example: `bounds: {y: {min: 15, max: 400}}`
* ###[[Stops]]: 
<ul>
<li>Sets if the compression arrow makes its own stops.  The stops are placed at the max Y bound.  They stop the drag arrow from going past the set bounds.  </li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'stops'. </li>
<li>Type: Boolean</li>
</ul>
<br>
Example: `stop: false`
* ###Compression mode: 
<ul>
<li>Sets how the wall behaves when molecules hit it.</li>
<li>Optional</li>
<li>Choices: 'adiabatic', 'isothermal' **(make sure isothermal works)**</li>
<li>Defaults to: 'adiabatic'</li>
<li>Code: 'compMode'. </li>
<li>Type: String</li>
<li>Note: isothermal may not work.</li>
</ul>
<br>
Example: `compMode: isothermal`

## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###