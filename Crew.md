This is your Crew class. There is no required base class. 
For a crew to show up on the `/crews` page when running the [[Server]], put the `class` inside the `module Crews` module.

### Instance Methods
This list of methods is required for each crew. Failing to implement on of these functions results in an error. The initializer is not required, but is allowed. It is called without arguments. You are allowed to derive from an other crew.

####identifier
    This should be a unique name for each version of the crew you create. For 
    example `My Basic Crew v1`. Don't use someone else his identifier, but 
    generally if you use your class name + version number you will be all right. 
    It is used in [[Space Generation]] to determine the `seed` of the universe.
    
    RETURNS a identifier shared by instances of the crew

####board( ship )
    This is called when your Crew boards a [[Ship]]. The ship argument holds the 
    [[Ship Interface]] of that ship. Store it and use it to invoke actions.

####step( t )
    This function is called each time the [[Ship]] is not busy. t is the [[Step]]
    value at the time of the invocation. This is where you do your brain and 
    invoke the [[Command Center Interface]] to [[Queue Command]]s

####event( data )
    When an [[Event]] occurs, this function is called.