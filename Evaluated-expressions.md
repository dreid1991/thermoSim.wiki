<p>
You can embed javascript code in your text or scene data.  These expressions are used in [[state listeners]], [[displaying data|displayed data]], [[graphs]], issuing commands, getting and evaluating (doing math on) student responses, and inserting images.  The code you write is evaluated like any line of code, meaning you can call _any_ function with these expressions.
</p>
<p>
A list of the functions that deal with data and response handling is shown below.  The code of the functions is shown further down.  The functions for manipulating walls are objects are described in [[commands]]
</p>



### Get
Text [[quizzes|Quiz]] allow you to store user input.  The `get` command allows you to retrieve this input using the key it was stored with.  The user might input some silly data, so there are some parameters you can add to control if their data is actually used.  
<br>
A get command can be used in place of any number or embedded in any string in the scene data.  If you wanted to allow the user to set the number of a given molecule, you could substitute a `get` in for the count parameter.  The value could be stored with the key 'numMolecules'.
```
{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 'get("numMolecules", "int", 200, 100, 300)', temp:150, returnTo: 'left', tag: 'left'},
```
Notice there are some other parameters in the `get`.  They are explained in order below.  
1. Key the value is stored under.
<br>
2. Type the value must be.  Options include `int`, `float`, and `string` for integers, decimal numbers, and text.  Non-int numbers are rounded into ints. If the type of the value and the specified value do not match, the default value is used.
<br>
3. The default value used if bad data or no data is entered.
<br>
4. The minimum value. <br>
5. The maximum value.  
<br>

### Evaluate
You might want to perform some math on a user inputted value.  Say you wanted the user to input a number of moles.  The above example could be changed into:
```
{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 'eval(get("numMoles", "int", 200, 100, 300)*1000)', temp:150, returnTo: 'left', tag: 'left'},
```

Note: Eval only needs to be used when doing math in scene data or text where the expression must be flagged for evaluation.  If it is an expression meant for evaluation like in a state listener, it is automatically evaluated.

This would feed the input value * 1000 into the simulation.  Note that there are 1000 molecules per mole in this simulation.  Any type of math can be done.  The <a href='http://www.w3schools.com/jsref/jsref_obj_math.asp'>Math</a> object is available.  



### Image
Allows you to add and format images.  Often used for inserting equations.  <br>
The example below will insert eq1.gif from the folder img/cvcp centered and separated by a line break.  The arguments are listed below.
<p>
Example:
```
'img("img/cvcp/eq1.gif", "br", true)'
```
</p>
1. Image path, relative to the html file loaded.
<br>
2. Line break type: br for line break, p for paragraph break, nothing for no break.
<br>
3. Center.  true to center, false to not.  
<p>
Arguments 2 and 3 are optional.  They default to no line break and not centered.
</p>

###Temperature (smooth): 
<ul>
<li>Gets the temperature of wall with specified handle. Averages the last half-second's data points to reduce noise.</li>
</ul>
Example: `tempSmooth('ofChina')`
<br>

###Temperature: 
<ul>
<li>Gets the temperature of wall with specified handle</li>
</ul>
Example: `temp('berlin')`
<br>

###Collision frequency: 
<ul>
<li>Gets the collision frequency.  This takes no arguments.</li>
</ul>
Example: `collisions()`
<br>

###Internal pressure: 
<ul>
<li>Gets the internal pressure of wall with specified handle</li>
</ul>
Example: `pInt('jericho')`
<br>

###External pressure: 
<ul>
<li>Gets the volume of wall with specified handle.</li>
</ul>
Example: `pExt('USMexico')`
<br>

###Volume: 
<ul>
<li>Gets the external pressure of wall with specified handle.</li>
</ul>
Example: `vol('fishTank') - vol('fish')`
<br>

Follow this pattern for the rest of the functions.  `Args` for mole fraction and others is formatted as `{spcName: "theName", tag: "theTag"}`

```
DataGetFuncs = {
	tempSmooth: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('temp');
		var numVals = Math.min(15, src.length);
		var init = src.length - numVals;
		var sum = 0;
		for (var i=0; i<numVals; i++) {
			sum += src[init + i];
		}
		return sum / numVals;
	},
	collisions: function() {
		var src = collide.hitsPerTurn;
		var numVals = Math.min(15, src.length);
		var init = src.length - numVals;
		var sum = 0;
		for (var i=0; i<numVals; i++) {
			sum += src[init + i];
		}
		return sum * 1000 / numVals / updateInterval;
	},
	temp: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('temp');
		return src[src.length - 1];
	},
	pInt: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('pInt');
		return src[src.length - 1];
	},
	pExt: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('pExt');
		return src[src.length - 1];
	},
	vol: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('vol');
		return src[src.length - 1];
	},
	q: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('q');
		return src[src.length - 1];
	},
	mass: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('mass');
		return src[src.length - 1];
	},
	moles: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('moles', args);
		return src[src.length - 1];
	},
	frac: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('frac', args);
		return src[src.length - 1];
	},
	time: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('time');
		return src[src.length - 1];
	},
	work: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('work');
		return src[src.length - 1];
	},
	enthalpy: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('enthalpy');
		return src[src.length - 1];
	},
	internalEnergy: function(wallHandle) {
		var src = walls[wallHandle].getDataSrc('internalEnergy');
		return src[src.length - 1];
	},
	vDist: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('vDist', args);
		return src[src.length - 1];
	},
	get: function(idStr, type, defaultVal, min, max) {
		var gotten = getStore(idStr);
		var val;
		var isNum = type == 'int' || type == 'float';
		if (gotten) {
			if (type == 'int') {
				val = Math.round(parseFloat(gotten));
			} else if (type == 'float') {
				val = parseFloat(gotten);
			} else if (type == 'string') {
				val = gotten.sanitize();
			} else if (Number(gotten) == gotten) {
				val = Number(gotten);
			} else {
				val = gotten;
			}
			
			if (isNum) {
				max = max === undefined || isNaN(max) ? val : max;
				min = min === undefined || isNaN(min) ? val : min;
				val = bound(val, min, max)
			}
		}
		if (val === undefined || (isNum && isNaN(val))) {
			val = defaultVal;
		}
		return val;
	},

	img: function(path, breakStyle, center, asObj) {
		if (asObj) {
			//HEY - as obj currently only return image, no p, br, or centering.  
			//It is they way because of AuxPicture.  Look into that before making changes here
			return {attrs: {src: [window.IMGPATHPREFIX + path]}};
	
		} else {
			var imgHTML = templater.img({attrs: {src: [window.IMGPATHPREFIX + path]}});
			
			if (center) {
				imgHTML = templater.center({innerHTML: imgHTML});
			}
			if (breakStyle == 'br') {
				imgHTML = templater.br() + imgHTML + templater.br();
			} else if (breakStyle == 'p') {
				imgHTML = templater.p({innerHTML: imgHTML});
			}
			return imgHTML;	
		}	
	}
}
```