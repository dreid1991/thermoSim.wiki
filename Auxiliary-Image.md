Places an image in one of the one of the auxiliary slots.  Image source, handle, and slot number can be specified.  The image in centered.  Large images will be scaled down with constant aspect ratio.

<p>
Example:
```
{
    type: 'AuxImage', 
    attrs: {
        handle: 'monaLisa', 
        imgFunc: 'img(images/someImg.gif)',
        slotNum: 1
    }
}
```
</p>

## Attributes

* ###Image: 
<ul>
<li>Sets the image.  This uses the `img` function as shown in [[interpreted expressions]].  Centering and line breaks in `img` will not be interpreted.  The path is relative to the `html` file.</li>
<li>Required</li>
<li>Code: 'imgFunc'. </li>
<li>Type: [[Interpreted expression | Interpreted expressions]] </li>
</ul>
Example: `imgFunc: img(someFoler/anotherFolder/theImage.png)`
<br>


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
<li>Sets when the object will be removed.  Can be removed with section or a prompt in the current section  Defaults to scene where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt' + idxToRemoveWith</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
Example: `cleanUpWith: 'prompt1'`
<br>

* ###Slot number: 
<ul>
<li>Sets which of the two auxiliary slots the image fills.  The options are 0 (first) and 1 (second).  If not specified, it will fill the first empty slot.</li>
<li>Optional.</li>
<li>Choices: 0, 1</li>
<li>Code: 'slotNum'. </li>
<li>Type: int </li>
</ul>
Example: `slotNum: 1`
<br>


## Commands



* ###Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>

* ###