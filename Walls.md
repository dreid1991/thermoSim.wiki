A list of the walls in the system.  The attributes shown below must be specified for each wall in the list.



Makes a line that follows a specified dot.  Lifespan and color can be specified.  If the molecule being traced is removed, it selects another based on the `info`.
<p>
Example:
```
{
    type: 'Tracer', 
    attrs: {
         handle: 'tracy', 
         info: {spcName: 'spc2', tag: 'right'},
         col: Col(255, 182, 193),
		 lifespan: 6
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
Example: `handle: 'tracerBullet'`
<br>

* ###Points: 
<ul>
<li>Sets the points for the wall.  If you want to use a compressor, the upper-left corner must be the first point.  Walls only reflect on the side clockwise from their vector to the next point.  Dots approaching from the other side will pass through. </li>
<li>Required.</li>
<li>Code: 'pts'. </li>
<li>Type: Array of [[points|Point]]. </li>
</ul>
Example: `pts:[P(40,190), P(255,190), P(255,425), P(40,425)]`
<br>


* ### Handler:
<ul>
<li>Sets if the container is adiabatic or isothermal.  If isothermal, a temperature must be specified in `temp`.</li>
<li>Required.</li>
<li>Code: 'handler'</li>
<li>Choices: `'staticAdiabatic'`, `'isothermal'`</li>
<li>Type: String</li>

</ul>
Example: `handler: 'staticAdiabatic`
<br>



* ###Bounds: 
<ul>
<li>Sets what points the wall cannot move past (in pixels).  Used if the wall is mobile.</li>
<li>Optional</li>
<li>Defaults to: `{yMin:30, yMax: 435}`</li>
<li>Code: 'bounds'. </li>
<li>Type: Object </li>
</ul>
Example: `bounds: {yMin: 20, yMax: 300}`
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

* ###Initial fraction open: 
<ul>
<li>Sets the initial fraction that the inlet is open.</li>
<li>Optional</li>
<li>Defaults to: 1</li>
<li>Code: 'fracOpen'. </li>
<li>Type: Number </li>
</ul>
Example: `fracOpen: .5`
<br>

* ###Make slider: 
<ul>
<li>Sets if the inlet will have a slider to control flow rate.  The slider changes the fraction open the valve is.</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makeSlider: false`
<br>



## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
<li>Note: Just stops the flow, doesn't remove the points.</li>
</ul>
<br>

* ###