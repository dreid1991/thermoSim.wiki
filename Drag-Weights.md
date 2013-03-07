Creates weights in bins that the user can drag onto containers.  This can be used alone or in conjunction with other compression objects like a [[piston | Piston]].
<p>
Example:
```
{
    type: 'DragWeights', 
    attrs: {
        handle: 'draggy',
        wallInfo: 'right', 
        weightDefs: [{count:2, pressure:2}, {count: 4, pressure: .5}], 
        weightScalar: 70, 
        displayText: true, 
        pInit: 0, 
        compMode: 'cPAdiabaticDamped', 
        pistonOffset: V(130,-41)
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
Example: `handle: 'sirDragWeight'`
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
<li>Type: String or int. </li>
</ul>
Example: `wallInfo: 'thatOneWallHandle'`
<br>
Example: `wallInfo: 0` (the index)
<br>

* ###Initial pressure: 
<ul>
<li>Sets the pressure applied by just the container.  This can be zero if used with something else that applies a pressure like the [piston | Piston].  </li>
<li>Optional</li>
<li>Defaults to: 1 bar</li>
<li>Code: 'pInit'. </li>
<li>Type: Number </li>
</ul>
Example: `pInit: 2`
<br>

* ###Weight definitions: 
<ul>
<li>Defines the weights available.</li>
<li>Required</li>
<li>Code: 'weightDefs'. </li>
<li>Type: Array</li>
<li>Format: [{count: (# weights), pressure: (pressure per weight, in bar)}, ...]</li>
</ul>
Example: `weightDefs: [{count: 4, pressure: 1}, {count: 8, pressure .5}]`
<br>

* ###Display text: 
<ul>
<li>Sets whether the pressure per block is displayed above each bin</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'displayText'. </li>
<li>Type: Boolean</li>
</ul>
Example: `displayText: false`
<br>

* ###Bin height: 
<ul>
<li>Sets how tall the bins are, in pixels</li>
<li>Optional</li>
<li>Defaults to: 45 px</li>
<li>Code: 'binHeaight'. </li>
<li>Type: Number </li>
</ul>
Example: `binHeight: 80`
<br>


* ###Weight specific volume: 
<ul>
<li>Specific volume for the weights.  Higher number -> less dense.</li>
<li>Optional</li>
<li>Defaults to: 70</li>
<li>Code: 'weightScalar'. </li>
<li>Type: Number </li>
</ul>
Example: `weightScalar: 50`
<br>

* ###Weight movement speed: 
<ul>
<li>Sets how quickly the weights move between bins.</li>
<li>Optional</li>
<li>Defaults to: 20 px/turn</li>
<li>Code: 'moveSpeed'. </li>
<li>Type: Number </li>
</ul>
Example: `moveSpeed: 30`
<br>

* ###Bin y coordinate: 
<ul>
<li>Sets the y coordinate for the bottom of the bins.</li>
<li>Optional</li>
<li>Defaults to: Canvas height - 15 px</li>
<li>Code: 'binY'. </li>
<li>Type: Number </li>
</ul>
Example: `binY: 400`
<br>

* ###Block color: 
<ul>
<li>Sets the color of the blocks</li>
<li>Optional</li>
<li>Defaults to: Col(225, 165, 75)</li>
<li>Code: 'blockCol'. </li>
<li>Type: [[Color]] </li>
</ul>
Example: `blockCol: Col(0, 200, 200)`
<br>

* ###Bin color: 
<ul>
<li>Sets the color of the bins</li>
<li>Optional</li>
<li>Defaults to: Col(150, 150, 150)</li>
<li>Code: 'binCol'. </li>
<li>Type: [[Color]] </li>
</ul>
Example: `binCol: Col(200, 200, 0)`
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

* ###Freeze: 
<ul>
<li>Freezes the object.  Weights cannot be added or removed when frozen.</li>
<li>Code: 'freeze'. </li>
</ul>
<br>

* ###Unfreeze: 
<ul>
<li>Unfreezes the object.  Weights can be added or removed.</li>
<li>Code: 'unfreeze'. </li>
</ul>
<br>

* ###Drop all onto piston: 
<ul>
<li>Moves all the weights onto the piston.  If `'instant'` argument is send, weights move instantly.  If not, they fly at normal speed. </li>
<li>Command: 'dropAllOntoPiston'. </li>
<li>Args: `'instant'`</li>
</ul>
Example: `{type: 'DragWeights', handle: 'weighty', cmmd: 'dropAllOntoPiston', args: ['instant']}`
<br>

* ###Drop all into bins: 
<ul>
<li>Moves all the weights into the bins.  If `'instant'` argument is send, weights move instantly.  If not, they fly at normal speed. </li>
<li>Command: 'dropAllIntoBins'. </li>
<li>Args: `'instant'`</li>
</ul>
Example: `{type: 'DragWeights', handle: 'weighty', cmmd: 'dropAllIntoBins'}`
<br>