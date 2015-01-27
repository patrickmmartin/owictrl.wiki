# Movement

## Specifying moves

Moves consist of a set of (total angle, duration) tuples for each motor.

    initialise start time
    initialise  position track  
    loop:
      
      while all position track fields have not hit target
      update current time
      for each motor:
         update current position from elapsed time 
         if current motor delta < pro rata specified delta:
            set output to motor bit
      output motor moves to device

## Composing more complex moves
  Any more complex moves can be constructed from those primitives, so a list that is processed sequentially will do
      wait 1 quantum 
     


