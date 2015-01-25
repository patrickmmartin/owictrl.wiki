# dotPlan

The robot arm is 5 axes of fun, though it does not have sensors, so any project would only be a bit of fun to implement some fancy movements automatically.

# movement

## motors
The motor terminology is
* M1 grabber open/close
* M2 wrist pitch
* M3 elbow pitch 
* M4 shoulder pitch
* M5 base direction

## motion types
M2 - M4 have identical gearing and similar distances to the fulcrums so synchronised motions (which are possible) can lead to quite effective linear travel up/down with just full on.
Hence, some canned moves could be easily put together on top of the primitives of off / forwards / backwards. 

### base motion types
* gripper open/close
* wrist pitch up/down
* elbow pitch up/down
* shoulder pitch up/down
* base clockwise / anticlockwise

### synchronised motion types
* fairly steady up/down gripper motion - M2 + M3 moving in opposite directions
* fairly steady backwards/forwards gripper motion - M3 + M4 moving in opposite directions
* gripper pitch up/down motion - M2 + M4 moving in opposite directions
 
## other thoughts on movement
### speed control - sending small pulses
This seems to work, although it may make a terrible noise.
The more useful application might be to provide differential drive to different axes when complex multi-axis moves are made - or alternatively to seek to a new position with all motors completing at the same time.
## reset - for emergencies see
    sudo ./stoparm.py
## position dependent motion (would need speed control?) for smoother motion?
## should the high-level moves be specified in terms of angle traversed over time
This would allow the drive pulses to be calculated in terms of a given mark-space ratio for all the axes to be sent to the axes.
If a pulse is intended to be a guaranteed angular traversal, then it would be most important for the total number of pulses to be as per calculated - i.e. guaranteed delivery versus guaranteed latency.
Also, to avoid "kinks" the quantum should be small enough to be a fraction of a degree.

## Usage improvements
* Currently armdemo.py has to be run under sudo, which I'd like to understand how to avoid
* Windows support?
