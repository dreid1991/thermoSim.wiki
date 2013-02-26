Places an image in one of the one of the auxiliary slots.  Image source, handle, and slot number can be specified.  The image in centered.  Large images will be scaled down with constant aspect ratio.

<p>
Example:
```
{
    type: 'AuxPicture', 
    attrs: {
        handle: 'monaLisa', 
        imgFunc: 'img(images/someImg.gif)',
        slotNum: 1
    }
}
```
</p>

## Attributes

* ###Handle: 
<ul>
<li>What the image is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'theScream'`
<br>

* ###Clean up with: 
<ul>
<li>Sets if the object will be removed on leaving the current prompt or current section.  Defaults to scene type where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToCleanWith</li>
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

* ###Minimum pressure: 
<ul>
<li>Sets the minimum pressure the piston will go to in bar.</li>
<li>Optional</li>
<li>Defaults to: 2 bar</li>
<li>Code: 'min'. </li>
<li>Type: Number </li>
</ul>
Example: `min: .5`
<br>

* ###Maximum pressure: 
<ul>
<li>Sets the maximum pressure the piston will go to in bar.</li>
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

* ###Make slider: 
<ul>
<li>Sets if the piston will make a slider to change pressure</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Boolean</li>
</ul>
Example: `makeSlider: false`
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

* ###