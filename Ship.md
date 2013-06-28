The ship class holds the [[Crew]] and is the main component on which all the actions are invoked. It can't be directly accessed by the [[Crew]]. They can only use the [Interface](Ship Interface) for the ship.

###Components
The components for the ship can also only be accessed through their interface.
- [[Command Center]] ([interface](Command Center Interface))
- [[Collector]] ([interface](Collector Interface))
- [[Engine]] ([interface](Engine Interface))
- [[Reactor]] ([interface](Reactor Interface))
- [[Scanner]] ([interface](Scanner Interface))
- [[Weapons Rack]] ([interface](Weapons Rack Interface))

###[[Scan]] Result
- `:owner` The owner identifier of the ship
- later this will have more based on tech