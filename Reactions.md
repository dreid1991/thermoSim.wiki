<p>
There are two reaction handlers, emergent and non-emergent.  In the emergent reaction handler, equilibrium is established based on the probabilities of molecules reacting on collision.  In the non-emergent reaction handler, equilibrium is established based on macroscopic kinetics.  
</p>
<p>
Emergent and non-emergent reactions should not be used in the same scene.  If there is overlap in the reacting pairs, the simulation will not behave correctly.  
</p>
<p>
Neither handler will deal with every case.  Some of their advantages and disadvantages are explained below.  
</p>


### [[Emergent|Emergent reactions]]
When two molecules collide in an emergent reaction, a probability of reaction is calculated based on the energy of collision, the activation energy, and the entropy of reaction.  The probability function is designed so only molecules with enough energy might react, so the reaction should look right.  All emergent reactions proceed by second order kinetics because they are based on binary collisions.  Emergent reactions will be sensitive to local temperature changes because the chance of reaction depends only on the energy of impact.  The rate or reaction cannot be directly controlled, but it can be predictably changed using the activation energy and entropy of reaction.  Each emergent entry describes only the behavior of that colliding pair.  Reverse reactions are not added automatically.  

### [[Non-emergent|Non-emergent reactions]]
The non-emergent reaction handler works by calculating the rates of each reaction, and reacting the appropriate number of molecules.  Rates are calculated based on arrhenius rate parameters and equilibrium data, so rates can be directly controlled.  Non-emergent reactions are assumed to be elementary, so the rate order is the stoichiometric coefficient.  Energy of collision does not affect chance of reaction in non-emergent reactions, so the reaction may look odd.  Reverse reactions _are_ added automatically in non-emergent reactions.