This is a component of the [[Ship Interface]]. It controls the [[Ship]]'s [[Collector]].

### Instance Methods

#### power
    RETURNS the power of the collector
		
#### warmup
    When the [[Crew]] schedules a [[Collect Command]], the actual collecting won't start
    until this warmup time in [[Step]]s has passed.

    RETURNS the warmup time

#### efficiency
    The power of the device is only used for a certain percentage

    RETURNS the efficiency between 0 and 100
		