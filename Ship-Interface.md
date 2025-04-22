This is the ship interface you can access through your [[Crew]]. Use this interface to read from and write to your [[Ship]]. 

### Components
The interface has some components:
- `command_center` The [[Command Center Interface]] of this ship
- `engine` The [[Engine Interface]] of this ship
- `reactor` The [[Reactor Interface]] of this ship
- `scanner` The [[Scanner Interface]] of this ship
- `collector` The [[Collector Interface]] of this ship
- `weapons_rack` The [[Weapons Rack Interface]] of this ship

### Instance Methods

#### identifier
    
RETURNS The unique identifier for this ship

#### name
    
See [[Ship Creation]] on how to provide the name
    
RETURNS The (given) name of the ship

#### position
    
RETURNS The unique identifier of the current location

#### data
    
See [[Ship Creation]] on how to provide the data
   
RETURNS The (given) data hash of the [[Ship]]

#### energy
    
See [[Collect Command]] on how to raise this number
    
RETURNS The [[Energy]] level in points

#### energy_capacity
    
See [[Ship Upgrades]] and [[Upgrade Creation]] on how to raise this number
    
RETURNS The maximimum [[Energy]] level in points

#### energy_ratio
    
See [[Collect Command]] on how to raise this number
See [[Ship Upgrades]] and [[Upgrade Creation]] on how to raise this number
    
RETURNS The [[Energy]]level as a ratio

#### report
    
RETURNS The last [[Command Report]]
	
#### command_center
    
RETURNS  The [[Command Center Interface]] of this ship

#### engine
    
RETURNS  The [[Engine Interface]] of this ship

#### reactor
    
RETURNS  The [[Reactor Interface]] of this ship

#### scanner
    
RETURNS  The [[Scanner Interface]] of this ship

#### collector
    
RETURNS  The [[Collector Interface]] of this ship

#### weapons_rack
    
RETURNS  The [[Weapons Rack Interface]] of this ship