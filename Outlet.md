Makes a gas outlet.  Configured like [[inlet|Inlet]].  

Outlets and inlets should clean up with the wall.  Re-adding them will add more points to the wall.  
<p>
Example:
```
{
    type: 'Outlet', 
    attrs: {
         handle: 'outty', 
         wallInfo: 'right',
         width: 40,
	 depth: 25,
         ptsIdxs: [3, 4],
         fracOffset: .2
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
Example: `handle: 'sirInny'`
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

* ### Point indexes:
<ul>
<li>Says which point indexes on the wall the inlet will go between</li>
<li>Required</li>
<li>Code: 'ptIdxs'</li>
<li>Type: Array</li>
<li>Format: [#, #]</li>
</ul>
Example: `ptIdxs: [1, 2]` //Would usually be the right side of a container
<br>

* ### Position along wall:
<ul>
<li>Gives the fraction from the first point to the second that the inlet is located at</li>
<li>Optional</li>
<li>Defaults to: .5</li>
<li>Code: 'fracOffset'</li>
<li>Type: Number</li>

</ul>
Example: `fracOffset: .2`
<br>


* ###Width: 
<ul>
<li>Sets the inlet width, in pixels.  Does not affect flow rate.</li>
<li>Optional</li>
<li>Defaults to: 30 px</li>
<li>Code: 'width'. </li>
<li>Type: Number </li>
</ul>
Example: `width: 50`
<br>

* ###Depth: 
<ul>
<li>Sets the inlet depth, in pixels.  Does not affect flow rate.</li>
<li>Optional</li>
<li>Defaults to: 20 px</li>
<li>Code: 'depth'. </li>
<li>Type: Number </li>
</ul>
Example: `width: 10`
<br>


## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
<li>Note: Just make the wall not an outlet, doesn't remove the points.</li>
</ul>
<br>

* ###