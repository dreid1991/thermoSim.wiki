<p>
A command is a piece of [[evaluated code | evaluated expressions]].  They can be used to add, modify, or remove anything in the simulation.  Commands are always found in lists, making it easier to preform multiple actions.  A command can call any function and run any code.  A few useful techniques are shown below.  
</p>

##Example:
```
cmmds: [
	{type: 'DragWeights', handle: 'draggy', cmmd: 'dropAllOntoPiston', args: ['instant']},
        {cmmd: 'attract'}
]
```
## Attributes
* ###Type: 
<ul>
<li>The type of object you are issuing a command to.  Use type `walls` and the wall's handle to issue a command to a particular wall.  If you are issuing a global command such at `attract` or `attractStop`, no type or handle is necessary.</li>
<li>Required to specify an object.</li>
<li>Code: 'type'. </li>
<li>Type: String. </li>
</ul>
Example: `type: 'DragWeights'`
<br>

* ###Handle: 
<ul>
<li>The handle of object you are issuing a command to.  If you are issuing a global command such at `attract` or `attractStop`, no type or handle is necessary.</li>
<li>Required to specify an object.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `handle: 'losDragWeights'`
<br>

* ###Command: 
<ul>
<li>The command you want to issue.</li>
<li>Required.</li>
<li>Code: 'handle'. </li>
<li>Type: String. </li>
</ul>
Example: `cmmd: 'dropAllOntoPiston'`
<br>

* ###Arguments: 
<ul>
<li>A list of the arguments for the command.</li>
<li>Code: 'args'. </li>
<li>Type: List. </li>
</ul>
Example: `args: ['instant']`
<br>