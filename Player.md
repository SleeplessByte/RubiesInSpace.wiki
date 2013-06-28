The Player is a wrapper for the [[Crew]] and their execution. It holds all the [[Ship]]s and the [[Crew]]s of a single player. During each [[Step]] the player will run the step function of the [[Crew]]s aboard each [[Ship]] as long as:

- The [[Ship]] is alive
- The [[Ship]] is not busy

If the [[Crew]] chooses to [[Queue Command]], the first in the command queue will be returned.

