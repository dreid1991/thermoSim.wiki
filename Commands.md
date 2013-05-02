<p>
A command is a piece of [[evaluated code | evaluated expressions]].  Commands can be used to add, modify, or remove anything in the simulation.  Commands are always found in lists, making it easier to preform multiple actions.  A command can call any function and run any code.  A few useful techniques are shown below.  
</p>

##Scene data commands
Scene data commands can be input in three ways: As spans, as points, or as strings.
<p>
Spans have a spawn, remove, and cleanUpWith attribute.  Spawn is the expression that adds executes the command.  Remove is the expression that undoes it.  As example is shown below.
<br>
</p>
`{type: 'span', spawn: 'walls.wally.isothermalInit()', remove: 'walls.wally.isothermalStop()', cleanUpWith: 'prompt1'}`
<p>
Point commands have can have a `once` and `oneWay` attribute.  `oneWay` is a boolean that sets if the command only fires when moving forward in the simulation. `once` is a boolean that sets if the command once fires once.  An example is shown below.  `oneWay` defaults to `true` and `once` defaults to `false`. 
<br>
</p>
`{type: 'point', spawn: 'walls.wally.isothermalInit()', oneWay: false}`
<p>
Commands can also be entered as strings.  These are treated as one-way point commands.
<br>
</p>
Example: `'walls.wally.isothermalStop()'`




##Affecting objects
The objects in a scene are stored in the `curLevel` variable.  Each object is stored under the key formatted at [type] + [handle] with the entire expression converted to camel case.  For example, a drag weight named `'heavy'` can be addressed with `curLevel.dragWeightsHeavy`.  A piston named Hubert can be addressed with `curLevel.pistonHubert`.  All objects have a `remove` function that can be called.  To remove Hubert, the command would be `'curLevel.pistonHubert.remove()'`.  Drag weights have a `freeze` and `unfreeze` function that disables and enables the weights.  More details will be added as these functions are standardized.  

##Affecting walls
Walls are stored in the `walls` variable.  A wall can be addressed using its handle.  The address of a wall with a handle of `'wall1'` can be addressed with `walls.wall`.
Functions that affect a wall are listed below:

###Remove:
Removes the wall.  
<br>
Example: `'walls.remove('wall1')'`

###Add wall:
Adds a wall.  Requires attributes as described in wall scene data.
<br>
Example: `'walls.addWall({... attributes ...})'`

```
cmmds: [
	'curLevel.attract()', 'if (time("Berlin") == 1991) {walls.Berlin.remove()}'
]
```

<br>