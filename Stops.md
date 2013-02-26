Creates physical stops that the assigned wall can't move past.  Drag weight, piston, and compression arrow automatically make stops unless told not to.

<p>
Example:
```
{
    type: 'Stops', 
    attrs: {
        handle: 'misterStopper', 
        wallInfo: 'right', 
        stopPt: {vol: 5}, 
        draw: false
    }
}
```
</p>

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
Example: `wallInfo: 'wall-e'`
<br>
Example: `wallInfo: 2`
<br>

* ###Stop point: 
<ul>
<li>Sets where the stops are in height or volume</li>
<li>Required.</li>
<li>Choices: setting volume or height</li>
<li>Code: 'spotPt'. </li>
<li>Type: Object.  See example. </li>
</ul>
Example: `spotPt: {vol: 10}` // Puts the stop at 10 liters
<br>
Example: `spotPt: {height: 200} // 200 px above the bottom of the wall`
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