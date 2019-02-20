Note: network table data can be found [here](https://github.com/CougarProgramming623/COB-2019/blob/carson/Paths.md)

## COB Cougar Optic Board - Requirements
* Added real vision input
  - requires new camera to be set up and working
* Added optimal contour positioning on view
* Overlay actual camera feed, contours, and projected renderings 

#### Extras
* Re-calibrate the navx when the robot visual is clicked


#### Bugs that need to be fixed
* Throws lots of connect errors when using a local network - try and find the initial connection attempt?
   - Not an urgent problem, as
       - a: It doesn't impact normal use with the robot
       - b: It doesn't impact normal operation with a localhost server
    - Also, it appears to be an `undefined` exception, which is generally very hard to fix inside of a library
* Robot rotation isn't accurate
   - problem with navx, look into it during testing

#### Completed tasks
* Added COB.bat which opens the cob
* memozize sine/cosine (https://www.npmjs.com/package/memoizee) and integrate into existing code
* make the view salable to make size changes 25x faster
* Make every element fit together nicely
* Display the wrist and it's data: A smaller picture next to the arm. On the arm canvas?
    - Display Vacuum motor On or Off
    - Display vacuum Hatch / Cargo
* ~~Display location of robot on field (replica on screen): figure out how to get the position. Encoders~~ Not planned
* Show direction robot is heading: set up on c++ with navx
* Display Arm and Wrist position
* get vision addresses from vision team
* draw vision on the cob
* Display time left
* Display color
* Add fancy connection page
 

