Welcome to a breakdown of a Donkey Kong Final Project ECE 287: Digital Systems Design at Miami University in Oxford, OH.

## What is Donkey Kong (Game Overview) 
Include our overall game FSM

## Mario File 
expalined 
upload video 
(maybe include LED lights or have a separate section)

## Girders/ ladders file 

**Overview**
The girders.v module controls the platforms (girders) and ladders in the game. It also handles drawing the background and several game objects, including Donkey Kong, the barrels, and the cat.

The module has two main jobs:
* Drawing the level: Scans through the screen and determines what color each pixel should be
* Checking positions: Determines whether a coordinate is on a girder or ladder and helps Marion and the barrels interact with the level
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


**Barrel Types**
There are three barrel types used in the game

**Type     Behavior**
T1:  Drops vertically from Donkey Kong to the bottom platform, then rolls left
T2:  Normal Barrel. Rolls, can take ladders, and disappears if it lands too far below Mario
T3:  Similar to T2, but does not disappear when it lands below Mario

The new_type wire determines which type of barrel will spawn.

A 16-bit Linear Feedback Shift Register (LFSR) generates changing values that are used to make barrel spawning and ladder decisions somewhat random.

**Barrel Movement**
Each barrel has four possible movement states. These states determine how its position changes.

**ROLL**
When a barrel is on a platform, it moves one pixel horizontally per frame.
* b_dir determines whether it moves left or right
* The barrel follows the slope of the platform
* If it reaches a ladder, it has a 1 in 4 chance of taking it
* If it reaches the edge of a platform, it changes to the FALL state
* After a real landing, it bounces before continuing to roll

**FALL**
When a barrel is no longer on a platform, it falls vertically.

The b_fall register tracks how far it has fallen so the system can tell the difference between following the slope of a girder and falling off a platform. 

If the barrel lands after falling at least BIG_FALL pixels, it changes directions and starts bouncing. 

**LADDER**
When a barrel takes a ladder, it moves straight down through the girders.

The b_tgt register stores the vertical position where the barrel should reach the next girder. Once it reaches that position, it returns to the ROLL state and changes directions.

**DROP**
The DROP state makes a barrel fall straight down through the girders. 

Type 1 barrels use this state when they first spawn in the game. Once they reach the bottom girder, they change to ROLL and move left.

Other barrels can enter this state if they land too far below Mario. They continue falling until they leave the screen.




upload video 
## hammer explained 
upload video 

## Heart files
upload video 


## Debugging 

## Final Project/Conclusion 



