The ship class holds the [[Crew]] and is the main component on which all the actions are invoked. It can't be directly accessed by the [[Crew]]. They can only use the [Interface](Ship Interface) for the ship.

###Components
The components for the ship can also only be accessed through their interface.
- [Command Center](Command Center Interface)
- [Engine](Engine Interface)
- [Reactor](Reactor Interface)
- [Scanner](Scanner Interface)
- [Collector](Collector Interface)
- [WeaponsRack](Weapons Rack Interface)

###[[Scan]] Result
- `:owner` The owner identifier of the ship
- later this will have more based on tech