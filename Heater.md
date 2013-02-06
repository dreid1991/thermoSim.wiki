Creates a heater to heat or cool the system.  Automatically records Q for assigned wall.  The heater's temperature is relative.  On impact, the heater changes the dot's temperature by the heater's temperature.  If the temperature is zero, it will have no effect.  Positive temperatures add energy and negative temperatures remove.  
## Attributes
* ###Handle: 
<ul>
<li>What the object is called internally.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Clean up with: 
<ul>
<li>Sets if the object will be removed on leaving the current prompt or current section.  Defaults to scene type where object is created.</li>
<li>Optional.</li>
<li>Choices: 'section', 'prompt'</li>
<li>Code: 'cleanUpWith'. </li>
<li>Type: String. </li>
</ul>
<br>

* ###Wall info: 
<ul>
<li>Sets which wall the object binds to.  Q is automatically recorded for that wall.</li>
<li>Required.</li>
<li>Choices: wall's handle, wall's index</li>
<li>Code: 'wallInfo'. </li>
<li>Type: String or int </li>
</ul>
<br>

* ###Position: 
<ul>
<li>Sets where the upper-left corner of the heater is located</li>
<li>Optional</li>
<li>Defaults to: Centered on the bottom of the specified wall</li>
<li>Code: 'pos'. </li>
<li>Type: [[Point]]</li>
</ul>
<br>

* ###Dimensions: 
<ul>
<li>Sets the heater's coil dimensions, with dx being the length, dy being the height</li>
<li>Optional</li>
<li>Defaults to: V(100, 40)</li>
<li>Code: 'dims'. </li>
<li>Type: [[Vector]]</li>
</ul>
<br>

* ###Rotation: 
<ul>
<li>Sets the heater's angle, in radians</li>
<li>Optional</li>
<li>Defaults to: 0 (coils facing up)</li>
<li>Code: 'rotation'. </li>
<li>Type: Number</li>
</ul>
<br>


* ###Make slider: 
<ul>
<li>Sets if the heater will make a slider to change its temperature</li>
<li>Optional</li>
<li>Defaults to: true</li>
<li>Code: 'makeSlider'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Initial temperature: 
<ul>
<li>Sets the initial temperature of the heater</li>
<li>Optional</li>
<li>Defaults to: 0</li>
<li>Code: 'temp'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Maximum temperature magnitude: 
<ul>
<li>Sets the maximum and minimum temperature the heater can reach</li>
<li>Optional</li>
<li>Defaults to: 35</li>
<li>Code: 'temp'. </li>
<li>Type: Number </li>
</ul>
<br>

* ###Default color: 
<ul>
<li>Sets the color at temp = 0</li>
<li>Optional</li>
<li>Defaults to: Col(100, 100, 100)</li>
<li>Code: 'colDefault'. </li>
<li>Type: [[Color]]</li>
</ul>
<br>

* ###Hot color: 
<ul>
<li>Sets the color at temp = max</li>
<li>Optional</li>
<li>Defaults to: Col(200, 0, 0)</li>
<li>Code: 'colMax'. </li>
<li>Type: [[Color]]</li>
</ul>
<br>

* ###Cold color: 
<ul>
<li>Sets the color at temp = min</li>
<li>Optional</li>
<li>Defaults to: Col(0, 0, 200)</li>
<li>Code: 'colMin'. </li>
<li>Type: [[Color]]</li>
</ul>
<br>

## Commands
* Remove: 
<ul>
<li>Removes the object</li>
<li>Code: 'remove'. </li>
</ul>
<br>