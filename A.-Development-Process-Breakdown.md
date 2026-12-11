Welcome to a breakdown of a Donkey Kong Final Project ECE 287: Digital Systems Design at Miami University in Oxford, OH.

## What is Donkey Kong (Game Overview) 
Include our overall game FSM

## Mario File 
expalined 
upload video 
(maybe include LED lights or have a separate section)

## Girders/ ladders file 
upload imahe

## barrels File explained? donkey Kong 
The barrels.v module controls the barrels in Donkey Kong. It is responsible for creating barrels, moving them across the platforms, handling collisions with Mario, and drawing and erasing the barrels on the screen.

The module can have up to six barrels on the screen at once. Each barrel has its own set of registers that store its position, movement direction, state, and type. 

The barrel system uses a Finite State Machine (FSM) to control when barrels are erased, checked for collisions, moved, and drawn.

**Barrel Registers**
Each barrel has its own set of registers. These registers allow multiple barrels to move independently of one another. 

**Register     Purpose**
* b_on:         Determines whether the barrel is active
* b_x:          Stores the barrel's horizontal position
* b_y:          Stores the barrel's vertical position
* b_st:         Stores the barrel's current movement state
* b_dir:        Determines whether the barrel moves left or right
* b_bnc:        Tracks the barrel's bouncing animation
* b_fall:       Tracks how far the barrel has fallen
* b_tgt:        Stores the destination of a ladder
* b_type:       Stores the barrel type
* b_under:      Tracks whether a barrel passed underneath Mario during a jump

The arrays store information for all six barrel slots. The FSM uses the variable i to select which barrel it is currently working on.





upload video 
## hammer explained 
upload video 

## Heart files
upload video 


## Debugging 

## Final Project/Conclusion 



