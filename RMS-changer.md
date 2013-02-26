Creates as slider that changes the selected molecules' RMS to the slider's value.  The initial value of the slider is the selected dots' RMS.   The speeds in this may not be correlated correctly.  If someone needs to use this, let me know and I'll make sure it works.
<p>
Example:
```
{
    type: 'RMSChanger', 
    attrs: {
        handle: 'changer1', 
        info: {tag: 'left'} 
//will change the RMS of all dots with tag left.  
//I could add a spcName and then it would only change RMS of dots of that species with that tag. 
        min: 2, 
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

* ###Minimum RMS: 
<ul>
<li>Sets the minimum RMS the slider will go to in px/turn.</li>
<li>Optional</li>
<li>Defaults to: 1 px/turn</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
<li>Note: This must be greater than zero.  A temperature of zero will break the simulation.</li>
</ul>
Example: `min: 2`
<br>



* ###Maximum RMS: 
<ul>
<li>Sets the maximum RMS the slider will go to in px/turn.</li>
<li>Optional</li>
<li>Defaults to: 15 px/turn</li>
<li>Code: 'max'. </li>
<li>Type: Number </li>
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