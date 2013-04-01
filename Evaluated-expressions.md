<p>
You can embed javascript code in your text or scene data.  These expressions are used in [[state listeners]], [[displaying data|displayed data]], [[graphs]], issuing commands, getting and evaluating (doing math on) student responses, and inserting images.  The code you write is evaluated like any line of code, meaning you can call _any_ function with these expressions.
</p>
<p>
A list of the functions that deal with data and response handling is shown below.  The code of the functions is shown further down.  The functions for manipulating walls are objects are described in [[SOMETHING]]
</p>
<p>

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
		for (i=0; i<numVals; i++) {
			sum += src[init + i];
		}
		return sum / numVals;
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
		var src = walls[wallHandle].getDataSrc('mass', args);
		return src[src.length - 1];
	},
	frac: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('frac', args);
		return src[src.length - 1];
	},
	time: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('time', args);
		return src[src.length - 1];
	},
	work: function(wallHandle, args) {
		var src = walls[wallHandle].getDataSrc('work', args);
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
			return {attrs: {src: [path]}};
		} else {
			var imgHTML = templater.img({attrs: {src: [path]}});
			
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