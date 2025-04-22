The Scan Report is created when the [[Scan]] has completed. The [[Command Center Interface]] of the [[Ship]] receives it and the [[Crew]] can read it out when the [[Crew#step-t-]] function is called.

### Flow

[[Scan Command]] to [[Scan]] to Scan Report

### Properties

#### source
    
RETURNS the source interface of the [[Command]]

#### environment
    
RETURNS a hash of the scan result of a [[Space Node]]

#### paths
    
RETURNS an array of the scan results of all the [[Space Path]]s

#### friendlies
    
RETURNS an array of the scan results of all the [[Ship]]s from the  same [[Player]] as the ship of the source of the [[Command]]

#### enemies

RETURNS an array of the scan results of all the [[Ship]]s from an other [[Player]] than the ship of the source of the [[Command]]