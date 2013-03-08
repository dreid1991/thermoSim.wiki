<p>
A command calls a function in an object with some specified arguments.  Commands can be part on [[scene data]], where they will be called when the scene loads, or in a [[state listener|State Listeners]], where they are called when the listener is satisfied.  Commands are always contained in a list.  This makes it so you can execute any number of commands on load or when a listener is satisfied.  Each command contains up to four aguments: The type of object you issuing a command to, the handle of the object, the command name, and a list of the arguments.  They are explained below.  
</p>
<p>
There are global commands and object-specific commands.  A global command is something that effects the entire scene, like turning on intermolecular forces.  An object-specific command is something that effects a particular object, like freezing a set of [[drag weights]].  Obj-specific commands require a `type` and `handle` which global commands do not.  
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