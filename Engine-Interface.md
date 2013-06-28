This is a component of the [[Ship Interface]]. It controls the [[Ship]]'s [[Engine]].

###Instance Methods

####power
    RETURNS the power of the collector
		
####warmup
    When the [[Crew]] schedules a [[Travel Command]], the actual travelling won't start
    until this warm-up time in [[Step]]s has passed. During the warm-up the [[Ship]] may
    be attacked, as it is actually still at the [[Space Node]].

    RETURNS the warm-up time

####cooldown
    When the [[Ship]] has arrived at a new [[Space Node]] as result of a [[Travel Command]], 
    the engine needs to cooldown before a new [[Command]] can be invoked. During the 
    cool-down the [[Ship]] may be attacked, as it is actually already at the [[Space Node]].

    RETURNS the cool-down time
		