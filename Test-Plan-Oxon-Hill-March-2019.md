FRC 623 Test Plan                    Date:               Release: 
1.	1 Setup
a.	Have operator of STOP (space bar) ready and at the keyboard
b.	Hardware
i.	Limit switches plugged in
1.	Arm - Upper-(at shoulder, outer single 3pin connector)
2.	Arm - Lower -(at shoulder, inner single 3pin connector)
3.	Wrist – Upper – (on top of wrist – 3 pin connector)
4.	Wrist – Lower – (on bottom of wrist – 3 pin connector)
5.	Wrist Talon(21) – both 3pin connectors into through PigTail
6.	Arm Talon(13) – both 3pin connectors into through PigTail
7.	Climb limit switch – plugged in both ends
ii.	Fresh Battery
iii.	BeagleBone Plugged in
iv.	Video streaming Cameras plugged in – 1 power cord and 1 ethernet connector 
v.	Vision Camera – 1power cord -1 USB cable to BeagleBone
vi.	Arduino – powered and plugged into the roborio
vii.	Handles on robot to help move easily by hand
viii.	ButtonBoard Plugged into Driver’s Station
ix.	JoyStick plugged in
x.	Vacuum plugged in, all hoses connected and secure
c.	Software
i.	BeagleBone On
ii.	Roborio on
iii.	623OxonHillRelease1.X  -  Labeled code ready to build and deploy
iv.	Arduina code running
v.	Cameras On
vi.	COB booted and running
vii.	2nd operator to Always be ready to push the ENTER (stop) key
2.	Wheelbase
a.	Forward, backward, left right
b.	Turn
c.	Move sideways


3.	Climb
a.	Push and hold UP button
b.	Drive forward
c.	When robot is over platform (and hooked) push DOWN button for X seconds
4.	Vacuum
a.	Test cargo/hatch switch put to cargo
b.	Test cargo/hatch switch put to hatch mode
c.	Pick up cargo/hatch see COB turn from blue to red

5.	Forks (Hatch)
a.	Pick up hatch from floor
b.	Placement of hatch on Cargo-Ship
c.	Placement of hatch on Rocket-Ship
d.	Center Cargo for pickup by arm
6.	Cargo
a.	Pick up from floor with arm (with help of forks)
b.	Pick up from human station
c.	Deposit in cargo-ship side
d.	Deposit in cargo-ship front
e.	Deposit in Rocket low
f.	Deposit in Rocket medium
g.	Deposit in Rocket High
7.	Over-ride
a.	Manual over-ride of Arm
b.	Manual over-ride of Wrist
c.	Manual over-ride of Fork
8.	Orientation
a.	Field
b.	Robot
9.	Hatch
a.	Pick up from human station
b.	Drive over Hatch to catch with hooks then pick up
c.	Deposit on cargo-ship side
d.	Deposit on cargo-ship front
e.	Deposit on Rocket low
f.	Deposit on Rocket medium
g.	Deposit on Rocket High


10.	 Vision
a.	Reduce size of objects to detect (to be seen from start position)
b.	Identify middle target, align (left right) and approach (close in to x” from target)
c.	Video display on COB

11.	 Cob
a.	Display Arm orientation correctly
b.	Show Robot orientation correctly
c.	Show <C> figure as hatch or cargo mode
d.	Show red rectangles as centered on robot
e.	Show green reflector rectangles as accurately portrayed on COB screen
f.	Red/Blue signal if vacuum senses cargo/hatch pickup (4.c above)
12.	Automatic score using vision
a.	Button1 - Push Hatch on target w/ 1 button push from up to 5’ away w/ 20 degrees off center
b.	Button 2 - Put Cargo in goal with 1 button push from 8’ away with 20 degrees off center
c.	Button 3 - Use Fork to approach target with Hatch, push to target, lift & release from velcro, back up
d.	Button 4 - Pick up Hatch from Human Player Station with arm/wrist, back up 1 foot
