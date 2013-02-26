Creates as slider that changes the selected molecules' temperature to the slider's value.  The initial value of the slider is the selected dots' current temperature.

<p>
Example:
```
{
    type: 'TempChanger', 
    attrs: {
        handle: 'changer1', 
        info: {spcName: 'spc1', tag: 'right'} 
//will change the temp of all spc1 dots with tag left.  
        min: 200, 
        max: 700,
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

* ###Minimum temperature: 
<ul>
<li>Sets the minimum temperature the slider will go to in Kelvin.</li>
<li>Optional</li>
<li>Defaults to: 100 K</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
<li>Note: This must be greater than zero.  A temperature of zero will break the simulation.</li>
</ul>
Example: `min: 30`
<br>



* ###Maximum temperature: 
<ul>
<li>Sets the maximum temperature the slider will go to in Kelvin.</li>
<li>Optional</li>
<li>Defaults to: 1500 K</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
<li>Note: Molecules above about 1500 K temp to escape the container.</li>
</ul>
Example: `min: 30`
<br>

* ###[[Molecule information]]: 
<ul>
<li>Sets which molecules' temperature is changes.</li>
<li>Optional</li>
<li>Defaults to: all molecules affected</li>
<li>Code: 'info'. </li>
<li>Type: Object </li>
<li>Format: {spcName: (name), tag: (tag)}
</ul>
Example: `{spcName: 'spc1', tag: 'right'}`
<br>

* ###Slider position: 
<ul>
<li>Sets the position of the slider</li>
<li>Required</li>
<li>Code: 'sliderPos'. </li>
<li>Type: String </li>
<li>Options: 'left', 'right', 'center'</li>
</ul>
Example: `sliderPos: 'center'`
<br>


## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###