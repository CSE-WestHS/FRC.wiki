**Link for the 2023 Changes**
[https://docs.wpilib.org/en/latest/docs/yearly-overview/yearly-changelog.html](https://docs.wpilib.org/en/latest/docs/yearly-overview/yearly-changelog.html)

The things that will break our current code functionality: 

* Differential drive now needs to be inverted to drive normally

**Info to be aware of:**
* We now are required to use VS code 2022.
* We now need to use Gradle 7.5.1
**For Command-Based Programming:**

Command based programming has new HID class (like CommandXboxController) that use the old trigger class

There is no more Button class, all Button Methods are renamed in Trigger. 
*  onTrue (replaces whenActive and whenPressed): schedule on rising edge.

* whileTrue (replaces whileActiveOnce): schedule on rising edge, cancel on falling edge.

* toggleOnTrue (replaces toggleWhenActive): on rising edge, schedule if unscheduled and cancel if scheduled.

* There are no more cancelWhenActive and  whileActiveContinouslymethods