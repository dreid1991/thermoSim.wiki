<p>
Branching allows you to change the path the user takes based on their input.  Prompts can optionally be given a `directions` attribute.  The `directions` are a function that return a snippet of code that tells the simulation where to go next.  If no directions are given, the simulation defaults to advancing.  
</p>
## Advance
Advance navigates to the next scene.  If at the end of the section, it surfaces.  
### Arguments
None.
### Example<br>
```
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
```
function() {
    return 'surface(false)'
}
```

## Section branching
Creates sections branch.  A sections branch does not inherit the parent scene.  The returned expression must specify the sections that will be branched.  Auxiliary sections should be stored in LevelData.auxSections

### Arguments
* List of sections to enter.

###Example<br>
The directions could look like:

 ```
function() {
    return 'branchSections(LevelData.auxSections.remedialHeatCapacity)'
}
```

These directions would begin the `remedialHeatCapacity` section.  Your `LevelData` would look like:


```
LevelData = {
    mainSequence: [the main sequence's sections...],
    auxSections: {
        remedialHeatCapacity: [remedial heat capacity's sections.  Must be a list.],
        theOtherAuxSections: [...]
    }
}
```

You could `surface` from this branch using directions in its prompts.

##Prompt branching
Branch prompts splice specified prompts into the current section.  They can be surfaced from.  Prompt branches can be spliced in before or after the current prompt has been cleaned up.  The functions for splicing in before and after cleanup are `branchPromptsPreClean` and `branchPromptsPostClean`, respectively. 