<p>
Branching allows you to set the path the user takes based on their input.  Prompts can optionally be given a `directions` attribute.  The `directions` are a function that return a snippet of code that sets where the simulation will go next.  If no directions are given, the simulation defaults to advancing.  
</p>
# Branch commands
## Advance
Advance navigates to the next scene.  If at the end of the section, it surfaces.  
### Arguments
None.
### Implementation
The function is called `advance`, the directions function must return `'advance()'`

## Surface
Surface goes up one level.  Arguments specify if it surfaces moving forwards or backwards and if it destroys the branch that is being surfaced from.
### Arguments
* 

