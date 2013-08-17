Creates a one or two component liquid.  Optionally creates a phase diagram.  Species used in the liquid must have `hVap298` and `antoineCoeffs` specifies in their definitions.  The state of the liquid (temp, count, etc.) can be accessed using the wall handle `'liquid' + <liquid handle in capital camel case>`.

<p>
Example:
```
{
	type: 'Liquid',
	attrs:{
		wallInfo: 'wally', 
		handle: 'swishy', 
		tempInit: 400, 
		spcCounts: {spc1: 700, spc2: 700}, 
		actCoeffType: 'twoSfxMrg', 
		actCoeffInfo: {a: 3000}, 
		makePhaseDiagram: true,
		makeGasMarker: false,
		makeSystemFalse: false
	}
},
```
</p>

## Attributes

* ###Wall info: 
<ul>
<li>The handle of the wall the liquid belongs to.</li>
<li>Required.</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'wally'`
<br>

* ###Handle: 
<ul>
<li>What the liquid is referred to interally</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Initial temperature: 
<ul>
<li>The liquid's initial temperature.  Does not need to be the same at the gas's temperature.</li>
<li>Required.</li>
<li>Code: 'tempInit'. </li>
<li>Type: Number </li>
</ul>
Example: `wallInfo: 300`
<br>
Example: `wallInfo: 2`
<br>

* ###Species counts: 
<ul>
<li>Describes the molecules initially present.  Can have one or two species</li>
<li>Required</li>
<li>Code: 'spcCounts'. </li>
<li>Type: Number </li>
</ul>
Example: `spcCounts: {spc1: 300, spc2: 400}`
Example: `spcCounts: {spc1: 300}`
<br>

* ###Activity coefficient type: 
<ul>
<li>Sets the activity coefficient type.  Right now the only option is two-suffix margoules.</li>
<li>Required</li>
<li>Code: 'actCoeffType'. </li>
<li>Type: string</li>
<li>Options: 'twoSfxMrg', 'ideal'.</li>
</ul>
Example: `actCoeffType: 'twoSfxMrg'`
<br>

* ###Activity coefficient parameters: 
<ul>
<li>Sets the parameters for the activity coefficient.</li>
<li>Required if non-ideal</li>
<li>Code: 'actCoeffInfo'. </li>
</ul>
For two-suffix margoules: `actCoeffInfo: {a: 3000}`
<br>
For Val-laar: `actCoeffInfo: {spcNameA: 1.23, spcNameB: 4.56}`
<br>


* ###Make phase diagram: 
<ul>
<li>Sets if a phase diagram will be created.  The graph is accessible under curLevel.graphs.liquid + <liquid's handle></li>
<li>Optional</li>
<li>Defaults to: false</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makePhaseDiagram: true`
<br>

* ###Phase diagram primary key: 
<ul>
<li>Sets the phase diagram's primary key - 'light' or 'heavy'</li>
<li>Optional</li>
<li>Defaults to: 'heavy'</li>
<li>Code: 'primaryKey'. </li>
<li>Type: String</li>
</ul>
Example: `primaryKey: 'light'`
<br>

* ###Markers: 
<ul>
<li>This describes three attributes: gas, system, and liquid markers.  They are make<the type>Marker.  They default to true.  They go in the liquid attributes.</li>
<li>Optional</li>
</ul>
Example: `makeGasMarker: true`, `makeSystemMarker: true`, `makeLiquidMarker: false`
<br>

* ###Wall points to bind to:
<ul>
<li>Specified which wall point indexes on the wall the liquid binds to.  Defaults to the seconds to last and third to last points.  The order of the points does not matter.</li>
<li>Optional</li>
Example: `wallPts: [4, 5]

## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###Toggle phase change:
`curLevel.liquid<liquid Handle in capital camel case>.togglePhaseChange()`

* ###Enable phase change:
`curLevel.liquid<liquid Handle in capital camel case>.enablePhaseChange()`

* ###Disable phase change:
`curLevel.liquid<liquid Handle in capital camel case>.disablePhaseChange()`

* ###Add phase diagram:
`curLevel.liquid<liquid Handle in capital camel case>.makePhaseDiagram()`
<br>
Check that the phase diagram doesn't already exist first.  
* ###Add markers:
`curLevel.liquid<liquid Handle in capital camel case>.phaseDiagram.make<Liquid, System, or Gas>Marker()`