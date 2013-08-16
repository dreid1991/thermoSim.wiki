<p>
Creates a cell.  The size, color, number of corners, starting molecules, and cell membrane permeability for each species can be specified.  The cell does not conserve energy, so the parent wall must be set to isothermal.  
</p>
<p>
The bounding point and vector describe a rectangle that contains the cell.  If the cell comes too close to the wall, no dots will be there to push it back, so it will get stuck against the wall.  The bounding rectangle prevents this if properly sized.
</p>
<p>
Notes on cell sizing:  There are two forces that maintain the cell's shape and prevent points from crossing each other.  There is an angular restoring force, which applies a force to bring each corner to its native angle.  There is also an compression restoring force.  The compression restoring force will push two points apart if they are less than 15 pixels apart.  This restoring force will create a minimum cell volume that depends on the number of points on the membrane.  
</p>
<p>
Example:
```
{
	type: 'Cell',
	attrs: {
		handle: 'squishy', 
		parentWallHandle: 'wally', 
		temp: 298, 
		pos: P(150, 150), 
		rad: 100, 
		dots: {spc1: 200, heavy: 50}, 
		boundingCorner: P(70, 70), 
		boundingVector: V(300, 350), 
		numCorners: 18, 
		col: Col(0, 150, 0),
		innerChanceTransport: {spc1: .7}, 
		outerChanceTransport: {spc1: .2}
	}
}
```
</p>

## Attributes
* ###Handle: 
<ul>
<li>What the cell is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'squishy'`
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

* ###Parent wall: 
<ul>
<li>Sets which wall the cell binds to.</li>
<li>Required.</li>
<li>Code: 'parentWall'. </li>
</ul>
Example: `parentWall: 'aWallHandle'`
<br>

* ###Initial temperature:
<ul>
<li>The initial temperature of molecules within the cell</li>
<li>Required</li>
<li>Code: 'temp'. </li>
<li>Type: Number</li>
</ul>
Example: `temp: 298`
<br>

* ###Position: 
<ul>
<li>Sets where the upper-left corner of the cell is located</li>
<li>Required</li>
<li>Code: 'pos'. </li>
<li>Type: Point</li>
</ul>
Example: `pos: P(300, 200)`
<br>

* ###Radius: 
<ul>
<li>Sets the cell's initial radius, in pixels</li>
<li>Required</li>
<li>Code: 'rad'. </li>
<li>Type: Number</li>
</ul>
Example: `rad: 100`
<br>

* ###Number of corners: 
<ul>
<li>Sets the number of corners that make up the cell's shape.  Note that the cell's minimum size scales with the number of points.</li>
<li>Optional</li>
<li>Defaults to: 8 </li>
<li>Code: 'numCorners'. </li>
<li>Type: Number</li>
</ul>
Example: `numCorners: 18`
<br>

* ###Corner point mass: 
<ul>
<li>Sets the mass of the points in simulation units.  </li>
<li>Optional</li>
<li>Defaults to: 700 </li>
<li>Code: 'nodeMass'. </li>
<li>Type: Number</li>
</ul>
Example: `nodeMass: 800`
<br>

* ###Initial molecules in cell: 
<ul>
<li>Describes which molecules start in the cell.</li>
<li>Required</li>
<li>Code: 'dots'. </li>
<li>Type: Object formatted as {spcName: #, spcName2: #}</li>
</ul>
Example: `dots: {spc1: 200, spc3: 100}`
<br>

* ###Bounding corner: 
<ul>
<li>Sets the upper-left corner of the bounding rectangle.  Should be inside the parent wall.</li>
<li>Required</li>
<li>Code: 'boundingCorner'. </li>
<li>Type: Point</li>
</ul>
Example: `boundingCorner: P(100, 100)`
<br>

* ###Bounding vector: 
<ul>
<li>Sets the width and height of the bounding rectangle.</li>
<li>Required</li>
<li>Code: 'boundingVector'. </li>
<li>Type: Vector</li>
</ul>
Example: `boundingVector: V(300, 250)`
<br>

* ###Cell membrane color: 
<ul>
<li>Sets the color of the cell membrane, in RGB.</li>
<li>Required</li>
<li>Code: 'col'. </li>
<li>Type: [[Color]]</li>
</ul>
Example: `col: Col(100, 200, 100)`
<br>

* ###Inner chance transport: 
<ul>
<li>Sets the chance that a dots crosses the membrane when it hits the inside.  The chance can be specified for each species.  Species that are not specified do not cross the membrane.  Chance scales from 0, never crossing, to 1, always crossing.</li>
<li>Optional.</li>
<li>Defaults to: Impermeable membrane</li>
<li>Code: 'innerChanceTransport'. </li>
<li>Type: Object formatted as {spcName: #, otherSpcName: #}</li>
</ul>
Example: `innerChanceTransport: {spc1: .2, spc2: .4}`
<br>

* ###Outerchance transport: 
<ul>
<li>Sets the chance that a dots crosses the membrane when it hits the outside.  The chance can be specified for each species.  Species that are not specified do not cross the membrane.  Chance scales from 0, never crossing, to 1, always crossing.</li>
<li>Optional.</li>
<li>Defaults to: Impermeable membrane</li>
<li>Code: 'outerChanceTransport'. </li>
<li>Type: Object formatted as {spcName: #, otherSpcName: #}</li>
</ul>
Example: `outerChanceTransport: {spc1: .2, spc2: .4}`
<br>

## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>