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


* ### Tracer color:
<ul>
<li>Sets the line's color</li>
<li>Optional</li>
<li>Default to: Col(175, 175, 175)</li>
<li>Code: 'col'</li>
<li>Type: [[Color]]</li>

</ul>
Example: `col: Col(150, 200, 200)`
<br>



* ###Lifespan: 
<ul>
<li>Sets how many seconds the tracer lasts.</li>
<li>Optional</li>
<li>Defaults to: 5 sec</li>
<li>Code: 'lifespan'. </li>
<li>Type: Number </li>
</ul>
Example: `lifespan: 10`
<br>

* ###[[Molecule info]]: 
<ul>
<li>Sets what type of dot is traced.  Can have `idx` attribute as well to specify a dot.  If not idx is provided, a random dot from the set is selected.</li>
<li>Optional</li>
<li>Defaults to: random dot</li>
<li>Code: 'info'. </li>
<li>Type: object </li>
</ul>
Example: `info: {spcName: 'spc1', tag: 'right', idx: 0}`
<br>



## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
<li>Note: Removes the trace.</li>
</ul>
<br>

* ###