All scene data and text is parsed before being displayed.  There are some commands you can put in the data that will be interpreted.  The commands are 'img', 'eval', and 'get'.  They are invoked like functions are.  Examples below.  

#Get
Text [[quizzes|Quiz]] allow you to store user input.  The `get` command allows you to retrieve this input using the key it was stored with.  The user might input some silly data, so there are some parameters you can add to control if their data is actually used.  
<br>
A get command can be used in place of any number or embedded in any string in the scene data.  If you wanted to allow the user to set the number of a given molecule, you could substitute a `get` in for the count parameter.  The value could be stored with the key 'numMolecules'.
```
{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 'get(numMolecules, int, 200, 100, 300)', temp:150, returnTo: 'left', tag: 'left'},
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

#Evaluate
You might want to perform some math on a user inputted value.  Say you wanted the user to input a number of moles.  The above example could be changed into:
```
{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 'eval(get(numMoles, int, 200, 100, 300)*1000, 2, 2, .5, 3)', temp:150, returnTo: 'left', tag: 'left'},
```
This would feed the input value * 1000 into the simulation.  Note that there are 1000 molecules per mole in this simulation.  Any type of math can be done.  The <a href='http://www.w3schools.com/jsref/jsref_obj_math.asp'>Math</a> object is available.  
<br>
The arguments are explained in order below:
<br>
1. Statement to evaluate.  Can contain any number of `get`s and any math expression.
<br>
2. The number of decimal places.  Zero if integer.
<br>
3. The default value should an error occur (dividing by zero, for example).
<br>
4. The minimum value.
<br>
5. The maximum value.  

#Image
Allows you to add and format images.  Often used for inserting equations.  <br>
The example below will insert eq1.gif from the folder img/cvcp centered and separated by a line break.  The arguments are listed below.
<p>
Example:
```
'img(img/cvcp/eq1.gif, br, true)'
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