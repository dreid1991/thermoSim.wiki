Creates a piston on a given wall.  Pressure is variable.  Also creates a readout called 'pistonReadout' + handle.  The readout is located in the piston.

<p>
Example:
```
{
    type: 'Piston', 
    attrs: {
        handle: 'RightPiston', 
        wallInfo: 'right', 
        min: 2, 
        init: 3, 
        max:7, 
        makeSlider: false}}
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

* ###Minimum pressure: 
<ul>
<li>Sets the minimum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
</ul>
Example: `min: .5`
<br>

* ###Maximum pressure: 
<ul>
<li>Sets the maximum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 15 bar</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
</ul>
Example: `max: 5`
<br>

* ###Initial pressure: 
<ul>
<li>Sets the initial pressure of the piston in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'init'. </li>
<li>Type: Number </li>
</ul>
Example: `init: 2`
<br>

* ###Make slider: 
<ul>
<li>Sets if the piston will make a slider to change pressure</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makeSlider: false`
<br>

* ### [[Compression mode]]
<ul>
<li>Set if the wall motion is damped or not.</li>
<li>Optional</li>
<li>Defaults to: 'cpAdiabaticDamped'</li>
<li>Code: 'compMode'</li>
<li>Type: String</li>
<li>Options: 'cpAdiabaticDamped', 'cpAdiabatic'</li>
</ul>
Example: `compMode: 'cpAdiabaticDamped'`
<br>

## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###