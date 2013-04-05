The button manager controls adding and removing of [[buttons]] and [[button groups]].  Its functions are described below.

## Public functions

* ###Add button group: 
<ul>
<li>Adds a button group.</li>
<li>Declaration: `addGroup: function(handle, label, prefIdx, cleanUpWith)`</li>
<li>prefIdx and cleanUpWith are optional</li>
</ul>
Example: `buttonManager.addGroup('theHandle', 'theLabel', 0)`
<br>

* ###Add button: 
<ul>
<li>Adds a button.</li>
<li>Declaration: `addButton: function(groupHandle, handle, label, exprs, prefIdx, cleanUpWith)`</li>
<li>prefIdx and cleanUpWith are optional</li>
</ul>
Example: `buttonManager.addGroup('theGroupHandle', 'theButtonHandle', 'theLabel', ['collide.enableRxn("decomp")'])`
<br>

* ###Remove button group: 
<ul>
<li>Removes a button group</li>
<li>Declaration: `removeGroup: function(groupHandle)`</li>
</ul>
Example: `buttonManager.removeGroup('theGroupHandle')`
<br>

* ###Remove button: 
<ul>
<li>Removes a button group</li>
<li>Declaration: `removeButton: function(groupHandle, buttonHandle)`</li>
</ul>
Example: `buttonManager.removeButton('theGroupHandle', 'theButtonHandle')`
<br>