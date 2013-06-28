This is a component of the [[Ship Interface]]. It controls the [[Ship]]'s [[Command Center]].

###Instance Methods

####queue( command )
    Queues a new [[Command]] onto the action queue. If this is not an actual
    [[Command]], raises a TypeError. See [[Queue Command]] for more information.

####clear_queue
    Clears the command queue

####current_command
    RETURNS the first [[Command]] in the queue
		
####next_command
    RETURNS the second [[Command]] in the queue

####report
    RETURNS the latests [[Command Report]]
		
####travel_command( x )
    This [[Command]] can only be invoked if you can reach x from your current
    location. If not, you will simply not move.

    RETURNS a [[Travel Command]] to [[Travel]] to a [[Space Node]] with x as id
			
####collect_command( x )
    This [[Command]] can only be invoked if there is [[Deuterium]] at your
    current location. If not, you will collect 0 for x steps.

    RETURNS a [[Collect Command]] to [[Collect Energy]] for x [[Step]]s
		
####transfer_command( x, y )
    This [[Command]] can only be invoked if you have x [[Energy]] and there is
    a [[Ship]] y at your location.

    RETURNS a [[Transfer Command]] to [[Transfer]] x [[Energy]] to [[Ship]] y
		
####scan_command
    RETURNS a [[Scan Command]] to [[Scan]] the current [[Space Node]]

####build_command( x )
    This [[Command]] can only be invoked if you are at a [[Planet]] and it holds
    a [[Factory]]. Additionally, x has to be [[Research]]ed. If not, you will
    simply not build it.

    RETURNS a [[Build Command]] to [[Build]] a [[Buildable]] with id x
		
####research_command( x )
    This [[Command]] can only be invoked if you are at a [[Planet]] and it holds
    a [[Laboratory]]. Additionally, x's parents in the [[TechTree]] has all
    to be [[Research]]ed. When you [[Build Ship]], these inherit the techtree. 
    Additionally, you can [[Encode Research in Communication]]. If not, you will
    simply not research it.

    RETURNS a [[Research Command]] to [[Research]] a [[Buildable]] with id x
	
####communicate_command( *data )
    Provide unlimited amount of data to [[Communicate]] to all ships in range.
    You can [[Encode Research in Communication]]. Remember that each byte costs
    energy and everyone receives your communication.

    RETURNS a [[Communicate Command]] to [[Communicate]] all data to [[Ship]]s in range
		
####attack_command( x )
    This [[Command]] can only be invoked if there is a [[Ship]] x at your 
    current location.

    RETURNS an [[Attack Command]] to [[Attack]] the [[Ship]] x