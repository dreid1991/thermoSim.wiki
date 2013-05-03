<p>
Branching allows you to set the path the user takes based on their input.  Prompts can optionally be given a `directions` attribute.  The `directions` are a function that return a snippet of code that sets where the simulation will go next.  If no directions are given, the simulation defaults to advancing.  
</p>
# Branch commands
## Advance
Advance navigates to the next scene.  If at the end of the section, it surfaces.  
### Arguments
None.
### Example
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
##Example
 ```
function() {
    return 'surface(false)'
}
```

## Creates sections branch.  A sections branch does not inherit the parent scene.  The returned expression must specify the sections that will be branched.  Auxiliary sections should be stored in LevelData.auxSections
Surface goes up one level.  Arguments specify if it surfaces moving forwards or backwards and if it destroys the branch that is being surfaced from.
### Arguments
* Surfacing direction: True to surface forwards, false to surface backwards.  Defaults to true.
* Kill branch: True to kill the branch use is surfacing from, false to preserve. Defaults to false.
##Example
 ```
function() {
    return 'surface(false)'
}
```