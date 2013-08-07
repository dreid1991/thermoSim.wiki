<p>
Branching allows you to change the path the user takes based on their input or data.  Prompts can optionally be given a `directions` attribute.  The `directions` are a function that return a snippet of code that tells the simulation where to go next.  If no directions are given, the simulation defaults to advancing.  
</p>
## Advance
Advance navigates to the next scene.  If at the end of the section, it surfaces.  
### Arguments
None.
### Example<br>
```javascript
function() {
    return 'advance()'
}
```

## Surface
Surface goes up one level.  Arguments specify if it surfaces moving forwards or backwards and if it destroys the branch that is being surfaced from.
### Arguments
* Surfacing direction: True to surface forwards, false to surface backwards.  Defaults to true.
* Kill branch: True to kill the branch use is surfacing from, false to preserve. Defaults to false.


### Example<br>
```javascript
function() {
    return 'surface(false)'
}
```

## Section branching
Creates sections branch.  A sections branch does not inherit the parent scene.  The returned expression must specify the sections that will be branched.  Auxiliary sections must be stored in LevelData.auxSections

### Arguments
* List of sections to enter.
* A boolean to set whether this branch overwrites existing instances of this branch.  Defaults to false.

###Example<br>
The directions could look like:

 

`    function() { return 'branchSections(LevelData.auxSections.remedialHeatCapacity)' }`


These directions would begin the remedialHeatCapacity section.  Your LevelData would look like:

```javascript

LevelData = {
    mainSequence: [the main sequence's sections...],
    auxSections: {
        remedialHeatCapacity: [remedial heat capacity's sections.  Must be a list of sections.],
        theOtherAuxSections: [...]
    }
}
```

You could surface from this branch using directions in its prompts.

##Prompt branching
You can also splice prompt branches using directions.  They can be surfaced from.  Prompt branches can be spliced in before or after the current prompt has been cleaned up.  The functions for splicing in before and after cleanup are branchPromptsPreClean and branchPromptsPostClean, respectively.  Lists of prompts to branch to must stored as attributes in the LevelData.auxPrompts object.

### Arguments
* List of prompts from LevelData.auxPrompts
* A boolean to set whether this branch overwrites existing instances of this branch.  Defaults to false.

### Examples
To create a prompts branch that does not clean up the current prompt's scene data and overwrites existing branches, the directions could be

```javascript

function() {
    return 'branchPromptsPreClean(LevelData.auxPrompts.somePromptILike, true)'
}
```

If you wanted the current prompt to clean itself up before branching and not overwrite existing branches, you could instead write
```javascript

function() {
    return 'branchPromptsPostClean(LevelData.auxPrompts.somePromptILike)'
}
```

##More examples
The standard data getting functions are members of the `DataGetFuncs` object.  These functions makes use of them.  The functions are shown contained in a `prompt` object.

```javascript
{
  sceneData: undefined,
  text: 'mumblemumble',
  directions: function() {
    var temp = DataGetFuncs.temp('wally');
    var userAnswer = DataGetFuncs.get('answer1');
    if (fracDiff(userAnswer, temp) < .05) {
      return 'advance()';
    } else if (userAnswer < 200) {
      return 'branchSections(LevelData.auxSections.remedialHeatCapacity, true)';
    } else  {
      return 'branchPromptsPostClean(LevelData.auxPrompts.otherStuff, false)';
    }
  }
}
```

This example shows the `surface` function.

```javascript
{
  sceneData: undefined,
  text: 'mumblemumble',
  function() {
    var theyFiguredItOut = fracDiff(DataGetFuncs.get('answer2'), DataGetFuncs.pExt('wally')) < .05;
    var butWeWantToGoBackwards = DataGetFuncs.temp('otherWall') > 250;
    if (theyFiguredItOut && butWeWantToGoBackwards) {
      return 'surface(false)';
    } else if (theyFiguredItOut) }
      return 'surface(true)';
    }
    //if neither if there cases are true, it will default to advancing. 
  }
}
```