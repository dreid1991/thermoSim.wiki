Creates a set of clamps that stop the wall when a clamp is reached.  Used in conjunction with constant pressure compressions such as the [[drag weights|Drag Weights]] or [[piston|Piston]].  The wall is clamped at its initial position.  When the active clamp is released, any but the releasing clamp will catch the wall when it passes.  

For example, I could have a wall with an initial y value of 30 px and I could make a clamp at a y value of 200 px.  The wall would be clamps when the simulation loaded.  When the user clicks 'release', the wall will be free to move with constant pressure and will only be clamped if it reaches 200 px.  At that point, it can be released again and will only be clamped if the wall reaches 30 px. 

<p>
Example:
```
{
    type: 'Clamps', 
    attrs: {
        handle: 'scaryClamps', 
        wallInfo: 'right', 
        clamps: [{vol: 15}, {y: 200}, {vol: 12}]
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
Example: `handle: 'theHugePiston'`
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
<li>Sets which wall the object binds to.  Can be the wall's handle or index.  This wall should have a constant pressure compressor.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
Example: `wallInfo: 'wall-e'`
<br>
Example: `wallInfo: 2`
<br>



* ###Clamps: 
<ul>
<li>Sets what clamps are made</li>
<li>Required</li>
<li>Code: 'clamps'. </li>
<li>Type: Array</li>
<li>Format: [{(volume (L) or y (in px)): (val), ...}]</li>
</ul>
Example: `clamps: [{vol: 15}, {y: 200}, {vol: 12}]`
Creates clamps at 15 liters, 200 pixels, and 12 liters in addition to the initial y position.  Any number of clamps can be made, mixing volume and y values.  Y is the y value relative to the origin (upper left corner of the canvas).
<br>


## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###