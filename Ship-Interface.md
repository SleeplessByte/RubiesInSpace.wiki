This is the ship interface you can access through your [[Crew]]. Use this interface to read from and write to your ship.

### Instance Methods

####identifier
    RETURNS The unique identifier for this ship

####name
    See [[Ship Creation]] on how to provide the name
    
    RETURNS The (given) name of the ship

####position
    RETURNS The unique identifier of the current location

####data
    See [[Ship Creation]] on how to provide the data
   
    RETURNS The (given) data hash of the [[Ship]]

####energy
    See [[Collect Command]] on how to raise this number
    
    RETURNS The [[Energy]] level in points

####energy_capacity
    See [[Ship Upgrades]] and [[Upgrade Creation]] on how to raise this number
    
    RETURNS The maximimum [[Energy]] level in points

####energy_ratio
    See [[Collect Command]] on how to raise this number
    See [[Ship Upgrades]] and [[Upgrade Creation]] on how to raise this number
    
    RETURNS The [[Energy]]level as a ratio

####report
    RETURNS The last [[Command Report]]
	
####command_center
    RETURNS  The [[Command Center Interface]] of this ship