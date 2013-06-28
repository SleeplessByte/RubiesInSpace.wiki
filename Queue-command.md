Each step your [[Crew]] is allowed to Queue [[Command]]s through the [Command Center](Command Center Interface) or your [[Ship]]'s [Interface](Ship Interface). Each [[Step]] that your ship is not busy executing one of the [[Command]]s, the step function of your [Crew#step](Crew#step-t-) function.

Queue the command by invoking the [[Command Center Interface#queue-command-]] function.

### When?
    After each [[Command]], your ship will not be busy. This means that even though you 
    can queue multiple commands at once, you will get control after each command. Use 
    the [[Command-Center-Interface#next_command]] method to check if there is something 
    queued.

### Commands
The [[Command]]s that you can queue are
- [Attack](Attack-Command)
- [Build](Build-Command)
- [Collect](Collect-Command)
- [Communicate](Communicate-Command)
- [Research](Research-Command)
- [Scan](Scan-Command)
- [Transfer](Transfer-Command)
- [Travel](Travel Command)
