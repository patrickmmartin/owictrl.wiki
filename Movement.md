# Movement

## Specfifying moves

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
      wait 1 quantum 
     


