Positive  Use Cases
* be able to move around the field using field orientation
* be able to move around the field using robot orientation
* be able to control both cargo and hatches
* be able to place all forms of field elements at all designated levels on the rocket and cargo ship
* be able to move using a camera in sandstorm (robot-oriented)
* be able to dismount from level 2 in sandstorm
* be able to place hatches on the cargo ship in sandstorm
* be able to place cargo ..... in sandstorm????
* be able to climb to level 3 in endgame
* be able to align autonomously with scoring areas using the vision targets
* be able to pick up cargo and hatches from the ground and from designated pickup areas
* be able to use manual override to control the arm and wrist if autonomous/vision or alignment fail
* be able to use front fork to stabilize cargo before pickup

Negative Use Cases
* be able to stop a climb and restart the climb
* other????

Questions....
Are we providing the ability to place cargo and hatch panels both by set point and free driver movement?  If so, those should be seperate use cases.</br>
There need to be requirements stating that the driver CANNOT maneuver each of the elements beyond the limits that we define.
There should be requirements about feedback that we are giving the driver.  Such as "Driver (or autonomous???? I am not sure yet) will have a visual indication of when there is pressure on the arm and thus the hatch panel can be released"
We just learned tonight that there will be a sensor that can tell us when the suction cups have suction pressure (have latched onto cargo/panel).  We may be adding an LED light to give feedback to the drive team, or code to COB, or code to robot.... not sure yet.  Once decided, needs to be encorporated into the use cases.