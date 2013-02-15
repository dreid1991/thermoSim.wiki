All scene data and text is parsed before being displayed.  There are some commands you can put in the data that will be interpreted.  The commands are 'img', 'eval', and 'get'.  They are invoked like functions are.  Examples below.  

#Get
Text [[quizzes|Quiz]] allow you to store user input.  The `get` command allows you to retrieve this input using the key it was stored with.  The user might input some silly data, so there are some parameters you can add to control if their data is actually used.  
<br>
A get command can be used in place of any number or embedded in any string in the scene data.  If you wanted to allow the user to set the number of a given molecule, you could substitute a `get` in for the count parameter.  The value could be stored with the key 'numMolecules'.
```
{type: 'spc3', pos: P(45,200), dims: V(200, 200), count: 'get(numMolecules, int, 200, 100, 300)', temp:150, returnTo: 'left', tag: 'left'},
```
Notice there are some other parameters in the `get`.  They are explained below.  
1. Key the value is stored under.
<br>
2. Type the value must be.  Non-int numbers are rounded into ints. If the type of the value and the specified value do not match, the default value is used.
<br>
3. The default value used if bad data or no data is entered.
<br>
4. The minimum value.  
<br>
5. The maximum value.  
<br>