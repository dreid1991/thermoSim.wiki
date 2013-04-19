A list of the groups of dots in the scene.  Dots in a group are placed randomly in a rectangle defined by their position and a dimensions vector.  This goes in the [[scene data|Scene Data]] object.
<p>
Example:
```
dots: [	
	{spcName: 'spc1', pos: P(45,200), dims: V(200, 200), count: 350, temp: 150, returnTo: 'left', tag: 'left', cleanUpWith: 'prompt0'},
	{spcName: 'spc3', pos: P(45,200), dims: V(200, 200), count: 250, temp: 150, returnTo: 'left', tag: 'left'},
	{spcName: 'spc1', pos: P(300,200), dims: V(200, 200), count: 350, temp: 150, returnTo: 'right', tag: 'right'},
	{spcName: 'spc3', pos: P(300,200), dims: V(200, 200), count: 250, temp: 150, returnTo: 'right', tag: 'right'}
],
```
</p>

## Attributes

* ###Species name: 
<ul>
<li>The species name as defined in the species definitions.</li>
<li>Required.</li>
<li>Code: 'spcName'. </li>
<li>Type: String. </li>
</ul>
Example: `spcName: 'spc1'`
<br>

* ###Position: 
<ul>
<li>The upper-left corner of the rectangle where the dots are populated in pixels</li>
<li>Required.</li>
<li>Code: 'pos'. </li>
<li>Type: [[Point]] </li>
</ul>
Example: `pos: P(45, 45)`
<br>


* ###Dimensions:
<ul>
<li>Dimensions of the populate rectangle.</li>
<li>Required.</li>
<li>Code: 'dims'</li>
<li>Type: [[Vector]]</li>

</ul>
Example: `dims: V(100, 400)`
<br>



* ###Number of dots: 
<ul>
<li>The number of dots.  1000 dots is one mole of gas.  </li>
<li>Required</li>
<li>Code: 'count' </li>
<li>Type: Integer </li>
</ul>
Example: `count: 600`
<br>

* ###Temperature: 
<ul>
<li>Sets the initial temperature of the dots in Kelvin</li>
<li>Required</li>
<li>Code: 'temp'. </li>
<li>Type: Number </li>
</ul>
Example: `temp: 300`
<br>

* ###Return to: 
<ul>
<li>The wall handle of the wall the dot will be returned to if it escapes (it happens, the collision isn't perfect)</li>
<li>Required</li>
<li>Code: 'returnTo'. </li>
<li>Type: String </li>
</ul>
Example: `returnTo: 'left'`
<br>

* ###Tag: 
<ul>
<li>A tag used for grouping the dots for data collection.  Should *always* be the wall the dots belong to.  This is redundant with `returnTo`, but I haven't had reason to change or remove it yet.</li>
<li>Required</li>
<li>Code: 'tag'. </li>
<li>Type: String </li>
</ul>
Example: `tag: 'left'`
<br>

* ###Clean up with: 
<ul>
<li>Sets the later bound of the dots</li>
<li>Optional</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String </li>
<li>Defaults to: current setup type</li>
Example: `cleanUpWith: 'section'`
<br>