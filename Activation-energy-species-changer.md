Makes molecules switch between two species when they cross an activation energy.  This **cannot** be used at the same time as recording the number of collisions.  To make it appear as if the molecules just change color, make them switch between two species with everything the same except the color.  The activation energy is in units of kJ/mol and is the kinetic energy only.  eThresh = cv*TThresh 
<p>
Example: 
```
{
	type: 'ActivationEnergyPair',
	attrs: {spcNameLow: 'spcCold', spcNameHigh: 'spcHot', activationEnergy: 12}
},
```
</p>
## Attributes

* ###Low energy species name: 
<ul>
<li>The name of the low energy species.</li>
<li>Required.</li>
<li>Code: 'spcNameLow'. </li>
<li>Type: String</li>
</ul>
<br>

* ###High energy species name: 
<ul>
<li>The name of the high energy species.</li>
<li>Required.</li>
<li>Code: 'spcNameHigh'. </li>
<li>Type: String</li>
</ul>

<br>

* ###Activation energy: 
<ul>
<li>The energy required to be the high energy species in kJ/mol of kinetic energy.</li>
<li>Required.</li>
<li>Code: 'activationEnergy'. </li>
<li>Type: Number</li>
</ul>
<br>
