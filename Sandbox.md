Creates a bin that sand can be added to or removed from with buttons.  Initial values and bounds are set as pressures rather than masses.

<p>
Example:
```
{
    type: 'Sandbox', 
    attrs: {
        handle: 'sandy', 
        wallInfo: 'right', 
        min: 2, 
        init: 3, 
        max:7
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
Example: `handle: 'misterBox'`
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
Example: `wallInfo: 'theWall'`

<br>

* ###Minimum pressure: 
<ul>
<li>Sets the minimum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 0.5 bar</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
</ul>
Example: `min: .5`
<br>

* ###Maximum pressure: 
<ul>
<li>Sets the maximum pressure the sandbox will apply in bar.</li>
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

* ### [[Compression mode]]
<ul>
<li>Set if the wall motion is damped or not.</li>
<li>Optional</li>
<li>Defaults to: cpAdiabaticDamped</li>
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