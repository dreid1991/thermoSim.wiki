Watches a data set.  If the specified condition is met, the user can advance.  If it is not, they cannot advance and an alert is fired.  The listener can be set so that it checks constantly or only when the user clicks 'next'.  If it checks constantly, the listener will be satisfied once the condition has been met once.  If it checks when they click 'next', the listener must be satisfied on the click. 
<br>
Listeners are formatted as: The data set I selected is [comparison type] to avalue.   
<p>
Example: 
```
listeners: [
	{handle: 'bicycle', expr: 'fracDiff(temp("berlin"), 250) < .05', alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:'conditions'},
	{handle: 'door', expr: 'fracDiff(temp("china"), 250), <.05', alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:'conditions'},
	{handle: 'freezeOnPlaceLeft', expr: 'pExt("berlin") == 4', satisfyCmmds: ['curLevel.dragWeightsBerlin.freeze()']},
	{handle: 'freezeOnPlaceRight', expr: 'pExt("china") == 4', satisfyCmmds: ['curLevel.dragWeightsChina.freeze()']},
]
```
</p>
## Attributes

* ###Data set: 
<ul>
<li>The data set that is checked</li>
<li>Required.</li>
<li>Code: 'dataSet'. </li>
<li>Type: Object.  Formatted exactly like [[recorded data|Recorded data]]</li>
</ul>
<br>

* ###Comparison type: 
<ul>
<li>The lists's last value 'is' (comparison type) some value</li>
<li>Required.</li>
<li>Code: 'is'. </li>
<li>Type: String</li>
<li>Options: 'equalTo', 'lessThan', 'greaterThan', 'notEqualTo'</li>
</ul>
<br>

* ###Check against: 
<ul>
<li>Value to check against</li>
<li>Required.</li>
<li>Code: 'checkVal'. </li>
<li>Type: Number</li>
</ul>
<br>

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
<li>Code: 'alertUnstatisfied'. </li>
<li>Type: String</li>
</ul>
<br>

* ###Alert priority: 
<ul>
<li>Sets the priority of the listener's alert.  Unsatisfied listeners with higher alert priorities will have their message displayed over listeners with lower priorities.  A higher number means higher priority.</li>
<li>Optional.</li>
<li>Defaults to: 0</li>
<li>Code: 'priorityUnsatisfied'. </li>
<li>Type: Number</li>
</ul>
<br>

* ###Command at satisfy: 
<ul>
<li>A list of commands that are executed on satisfy.  See [[commands]] for example.</li>
<li>Optional.</li>
<li>Code: 'satisfyCmmds'. </li>
<li>Type: [[Commands]]</li>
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
satisfyStore: [{storeAs: 'val1', data: {wallInfo: 'wally', data: 'temp'}}, 
{storeAs: 'val2', data: {wallInfo: 'wally', data: 'moles', attrs: {spcName: 'spc1', tag: 'wally'}}]
```
<br>