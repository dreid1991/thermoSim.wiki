Sets up triggers that fire when a specified conditions is met.  Unless otherwise specified, all triggers must be met to advance.  A condition is met when the evaluated expression returns true.  If it is not, they cannot advance and an alert is fired.  The trigger can be set so that it checks constantly or only when the user clicks 'next'.  If it checks constantly, the trigger will be satisfied once the condition has been met once.  If it checks when they click 'next', the trigger must be satisfied on the click. 
<br>
Triggers are formatted as: The data set I selected is [comparison type] to a value.   
<p>
Example: 
```
triggers: [
	{handle: 'bicycle', expr: 'fracDiff(temp("berlin"), 250) < .05', alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:'conditions'},
	{handle: 'door', expr: 'fracDiff(temp("china"), 250), <.05', alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:'conditions'},
	{handle: 'freezeOnPlaceLeft', expr: 'pExt("berlin") == 4', satisfyCmmds: ['curLevel.dragWeightsBerlin.freeze()'], requiredFor: false},
	{handle: 'freezeOnPlaceRight', expr: 'pExt("china") == 4', satisfyCmmds: ['curLevel.dragWeightsChina.freeze()'], requiredFor: 'now'}
]
```
</p>
## Attributes

* ###Handle: 
<ul>
<li>The handle for the trigger. </li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String</li>
</ul>
<br>

* ###Required for: 
<ul>
<li>Sets if the trigger must be satisfied to advance and if so, when it is required</li>
<li>Optional.</li>
<li>Defaults to: 'now'</li>
<li>Code: 'requiredFor'. </li>
<li>Type: Boolean or string</li>
<li>Options: `false` means it is not required.  `'now'` mean it is required for the prompt or section the user is in.  `'prompt2'` (or any number) means is it required for that number prompt.  `'section'` means it is required for the section.
</ul>

<br>

* ###Evaluated expression: 
<ul>
<li>The code that is evaluated each time the conditions are checked.  Data can be gotten using the functions listed in [[evaluated expressions]].  </li>
<li>Required.</li>
<li>Code: 'expr'. </li>
<li>Type: Code</li>
</ul>
<br>

Examples: 
```
expr: "fracDiff(vol('theWall') - vol('theHeater'), 10) < .05" 
//Returns true if the volume of the wall minus the volume of the heater is within 5% of 10 liters.
```
```
expr: "pExt('wall1') == pExt('wall2')" 
//Returns true if the external pressures of walls 1 and 2 are equal.
```
```
expr: "temp('wall1') > 250 && q('wall1') < 5" 
//Returns true if wall1 is hotter than 250 K _and _less than 5 kJ heat has been added.  Maybe you want them to heat it efficiently. 
```
```
expr: "pExt('wall1') >= 2 || pExt('wall2') >= 2" 
//Returns true if wall1 _or_ wall2 has an external pressure of at least 2 bar.  
```
* ###Check on: 
<ul>
<li>Sets if the condition is checked constantly or only on attempted advance.</li>
<li>Optional.</li>
<li>Code: 'checkOn'. </li>
<li>Defaults to: constant checking</li>
<li>Type: String</li>
<li>Options: No entry for constantly, 'conditions' for checking on attempted advance.</li>
</ul>
<br>

* ###Alert if unsatisfied: 
<ul>
<li>Sets the text of the alert if conditions not met on advance</li>
<li>Required.</li>
<li>Code: 'message'. </li>
<li>Type: String</li>
</ul>
<br>

* ###Alert priority: 
<ul>
<li>Sets the priority of the trigger's alert.  Unsatisfied triggers with higher alert priorities will have their message displayed over triggers with lower priorities.  A higher number means higher priority.</li>
<li>Optional.</li>
<li>Defaults to: 0</li>
<li>Code: 'priority'. </li>
<li>Type: Number</li>
</ul>
<br>

* ###Command at satisfy: 
<ul>
<li>A list of list of [[evaluated expressions]]</li>
<li>Optional.</li>
<li>Code: 'satisfyCmmds'. </li>
<li>Type: List of code.</li>
</ul>
<br>

* ###Store at satisfy: 
<ul>
<li>A list of values to store on satisfy</li>
<li>Optional.</li>
<li>Code: 'satisfyStore'. </li>
<li>Type: List</li>
</ul>
Example: 
```
satisfyStore: [{storeAs: 'pDiff', expr: "pExt('wall1') - pExt('wall2')"}, {storeAs: '2xTemp', expr: "2 * temp('wall1')"}]
```
<br>