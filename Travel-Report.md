The Travel Report is created when the [[Travel]] has completed. The [[Command Center Interface]] of the [[Ship]] receives it and the [[Crew]] can read it out when the [[Crew#step-t-]] function is called.

### Flow
[[Travel Command]] to [[Travel]] to Travel Report

### Properties

#### source
    
RETURNS the source interface of the [[Command]]

#### distance
    
RETURNS the distance travelled. Equals the [[Space Path]] distance.

#### duration
    
RETURNS the [[Step]]s it took

#### depletion
    
RETURN the amount of [[Energy]] used