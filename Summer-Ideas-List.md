# Code Structure
* Consider Non-static members for subsystems
* Consider type of raw pointers.
* Consider setpoint class (e.g. arm vs wrist ownership)
* Way to differentiate between practice robot and real robot. For example using RoboRio MAC address
* Develop method for dynamic command group updates
* Consider making each subsystems responsible for monitoring own buttons in periodic
* Clean up talon mappings and other constants (make consistent)

# Vision
* Pull bitmap out of camera direct from process pipeline instead of thru ffmpg
* Consider using UDP instead of network tables for vision (carson)
* Could integrate NT Receiver into Process Pipeline
* Odroid instead of beaglebone
* OpenCV take advantage using SIMD
* Change in location
* Build way to measure our latency
* Vision: solve PNP on beagle bone (coordinate mapping of screen to real life)

# Tele-Op
* Tele - op should use sensors
* Robot movement code register listener to network tables - double buffered

# COB
* COB - Use HTML and CSS
* COB - build an example of ideal way to implement a component
* COB - embed live video

# Other
* Button board breakout board
* Get FIRST lanyards
