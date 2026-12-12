Welcome to a breakdown of a Donkey Kong Final Project for ECE 287: Digital Systems Design at Miami University in Oxford, OH.

## What is Donkey Kong (Game Overview) 

Donkey Kong is a classic arcade game released by Nintendo in 1981. The player controls Mario (originally called Jumpman), who climbs a construction site of steel girders to rescue Pauline from Donkey Kong at the top of the screen, while Donkey Kong throws barrels down at him. The main core game elements are:

1. **Platform and Ladder Movement:** Mario walks left and right along sloped girders (6), jumps, and climbs ladders. The only way up to the next girder is going up the ladder.
2. **Player's Goal:** Mario starts at the bottom of the screen and works his way to the very top to save his cat from Donkey Kong.
3. **Obstacles:** Barrels roll down the girders, fall off the edges, and sometimes roll down ladders. Mario coming into contact with a barrel will make him lose a life.
4. **Hammer Power-Up:** Grabbing the hammer lets Mario smash barrels for a short time (7 seconds), but he can't jump or climb while holding it. 
5. **Score System:** Mario earns points for jumping over barrels (+10) and smashing them (+100). Points show up on the 7-segment display. 
6. **Final Conditions:** The level is won when Mario reaches his cat, and the game-over end screen appears when Mario runs out of his three lives.   

**Finite State Machine**

The whole game is controlled by a "Main FSM" in the top module of the "vga_driver_to_frame_buf.v". It runs every frame, about 60 times a second, during the short clank time after the monitor finishes drawing the screen. Every frame follows the same steps:

1. **Wait:** Wait for the screen to finish a frame 
2. **Erase:** Paint the background over Mario, the hammer, and the barrels where they were last frame.  
3. **Move:** Check the buttons and collisions, then move Mario and the barrels. 
4. **Draw:** Draw the barrels, then Mario and the hammer on top, then the hearts.

Erasing everything first and drawing everything after means nothing leaves a trail or a hole in anything else.

- **SW0 (start/restart):** Reset everything, Mario goes back to the start, lives go back to 3, the score goes back to 0, and the level, including the girders, ladders, Donkey Kong, and the cta are drawn onto the frame before the game begins.
- **Mario driver:** Reads KEY0-KEY3 and decides Mario's move; walking, jumpung, gravity, and climbling ladders. It asks the girders/ladder logic whether there's a girder under him, a wall beside him, or a ladder he can climb. The hammer logic is picked up by walking into it and lasts 7 seconds, and while Mario holds it, he cannot jump or climb.
- **Barrels Logic:** Has its own FSM that the Main FSM hands control to twice each frame, once to erase the barrels and once to move and draw them. Each barrel rolls along girders, falls off the edges, bounces, and sometimes goes down ladders, using the girder logic to know where the girders are. It reports when a barrel hits Mario, when Mario jumps over one (+10), and when the hammer smashes one (+100). 
- **Game Logic:** Keeps track of lives, score, and win. A barrel hit costs a heart and sends Mario back to the start. Reaching the cat sets win. When lives reach 0 or Mario wins, the Main FSM switches to the end screen and holds it until SW0 restarts the game.
- **Drawing Path:** The sprite images and the YOU WIN / GAME OVER pictures give the pixel colors. The "write_port mux" lets only one part write at a time into the draw frame (120 x 160 pixels). The "frame driver" copies it into a "double buffer," and the "VGA driver" sends it to the monitor at 640 x 480, with each game pixel shown as 4 x4 blocks. 

<img width="1500" height="700" alt="Screenshot 2026-12-07 at 8 23 54 PM" src="https://github.com/user-attachments/assets/5f029f81-4cbb-4c34-8318-e63a78f61992" />
Figure A1. Overall Finite State Machine Diagram


## Mario Logic
Mario is controlled using the push buttons on the FPGA board. The buttons allow Mario to move left and right, jump, and climb ladders. His position is stored using bx and by, which represent his x and y coordinates on the screen.

The controls are: 
* KEY[0]: Move right
* KEY[1]: Move left
* KEY[2]: Jump
* KEY[3]: Climb up or down ladders

The buttons are active low, meaning a button is pressed when its value is 0.

Mario can move left and right across the girders. The game checks for collisions before allowing him to move, which prevents him from walking through walls or getting stuck inside the platforms. When Mario reaches a sloped section, he can move up or down to follow the shape of the girder.

**Jumping:** Mario can jump by pressing KEY[2] while standing on a girder. He moves upward for 8 frames, stays near the top for 6 frames, and then falls back down. Mario can still move left and right while jumping.

**Climbing:**: Matio can climb ladders using KEY[3]. He must be standing on the ground or already on a ladder to start climbing. The direction depends on where he is on the ladder. At the bottom, he climbs up, and at the top, he climbs down. In the middle, pressing the button again changes his direction.

Mario also changes which direction he faces depending on whether he is moving left or right. His sprite is flipped horizontally so that he faces the correct direction

**LED Indicators**
The red LEDs on the FPGA board are used to show Mario's position and help detect colisions during the game.

* LEDR[7:0]: Displays Mario's current x-coordinate (bx). As Mario moves left or right, the LEDs change to show his position
* LEDR[9]: Turns on when a barrel hits Mario (barrel_hit)
* LEDR[8]: Is always off

The LEDs were helpful during testing because they allowed us to see Mario's horizontal position and tell when a barrel collision happened. 

// LEDR9 = a barrel is touching Mario, LEDR7..0 = Mario's x
assign LEDR = {barrel_hit, 1'b0, bx};

[Mario Moving/LEDs Video] https://youtube.com/shorts/r979piO7Nz0

## Girders/Ladders Logic 

**Overview**
The girders.v module controls the platforms (girders) and ladders in the game. It also handles drawing the background and several game objects, including Donkey Kong, the barrels, and the cat.

The module has two main jobs:
* Drawing the level: Scans through the screen and determines what color each pixel should be
* Checking positions: Determines whether a coordinate is on a girder or ladder and helps Marion and the barrels interact with the level

The module also keeps track of which ladder Mario is near so the game knows when he can climb

**Module Inputs and Outputs**
The module receives the clock and reset signals, along with coordinates used to check the level. 

**Main inputs**
* clk and rst: Control the timing and rest of the module
* q_gx and q_gy: Coordinates used to check whether a pixel is on a girder or ladder
* m_bx and m_by: Marios position, used to determine whether he is near a ladder
* ROTAT_CW: Controls the direction used when converting screen coordinates

**Main outputs**
* wr_addr: Memory address of the pixel being drawn
* wr_data: Color of the pixel being drawn
* wr_en: Enables writing the pixel to memory
* done: Signals when the level has finished drawing
* q_hit: Indicates whether a coordinate is on a girder
* q_lad: Indicates whether a coordinate is on a ladder
* q_color: Returns the color of the pixel wanted
* lad_zone, lad_lx, lad_top, and lad_bot: Provide information about the ladder Mario is near
* lad_mid: Indicates whether Mario is within the climbable part of a ladder, not on an unclimable broken ladder

**Girder Detection**
The band function checks whether a pixel is within a girder's thickness. Each girder is 4 pixels tall. 

function band;
    input [7:0] gy;
    input [7:0] t;
    begin
        band = (gy >= t) && (gy <= t + 8'd3);
    end
endfunction

The is_girder function checks whether a coordinate belongs to one of the platforms. It used the x-coordinate to calculate the platform's y-position.

Since some platforms are slanted, their y-position changes depending on where the pixel is located. The function checks each platform and returns 1 if the coordinate is on a girder.

The GAP parameter controls the spacing used in some of the platform boundaries.


**Ladder Detection**
The module uses several localparam values to store the positions of the ladders.

Each ladder has:
* An x-coordinate (L*_X)
* An upper y-coordinate (L*_UT)
* A lower y-coordinate (L*LT)

The lad_px function checks whether a pixel belongs to a ladder. It checks the ladder's horizontal and vertical boundaries and determines whether the pixel should be part of the ladder's sides or rungs. 

The is_ladder function combines the checks for all the ladders and returns 1 if the coordinate is on a ladder.

Some ladders are broken, so they are drawn in separate sections rather than as one continuous ladder.


**Checking Coordinates and Pixel Colors**
The module uses three outputs to check individual coordinates:
* q_hit: Indicates whether the coordinate is on a girder
* q_lad: Indicates whether the coordinate is on a ladder
* q_color: Returns the color that should be displayed at that coordinate

The q_color assignment checks several objects in order:
1. Donkey Kong
2. Barrel
3. Cat
4. Girders
5. Ladders
6. Background 

The first object that contains a non-transparent pixel determines the color. If the coordinate does not contain any of these objects, the background color is used.

The module uses three image modules to get pixel colors:
* donkey_kong_image
* barrel_image
* cat_image

These modules provide the image data based on the row and column coordinates.

**Mario's Ladder Detection**

The in_lad function checks whether Mario is close enough to a ladder to climb it. It compares Mario's position with the ladder's x-coordinate and its upper and lower boundaries.

The always @(*) block checks each ladder to determine which one Mario is near.

If Mario is near a ladder, the module sets:
* lad_zone to 1
* lad_lx to the ladder's x-coordinate
* lad_top to the top of the climbable area
* lad_bot to the bottom of the climbable area

If Mario is not near a ladder, these values are set to zero, and lad_zone becomes 0.

The lad_full register looks between complete and broken ladders. Broken ladders have a shorter climbable section. 

The lad_mid output checks whether Mario is within the part of the ladder where climbing is allowed.

[Mario Using the Ladders:](https://youtube.com/shorts/xa1itDMSizU)

**Screen scanning and Coordinate Conversion**

The module also draws the entire level into memory when the game starts. 

The mx and my registers keep track of the current pixel being drawn.
* mx tracks the horizontal scan position
* my tracks the vertical scan position

The scan_gx and scan_gy wires convert these positions into the coordinates used by the game. 

The ROTATE_CW parameter determines how the coordinates are converted. This allows the level to be drawn in the correct orientation.

The module uses the same image modules and girder and ladder detection functions to determine the color of each scanned pixel. 


**Drawing the Level**
The final always block controls the drawing process using the clock and reset signals.

When the module is reset, the scan coordinates, memory address, and output signals are set to zero.

While done is 0, the module:
1. Gets the color of the current pixel from scan_color
2. Sends the pixel's memory address through wr_addr
3. Sends the pixel's color through wr_data
4. Enables writing with wr_en
5. Increments the memory address

Once my reaches 119, it resets to zero, and mx increases by one. This moves the scan to the next row.

The process continues until the memory address reaches 19200, which represents all 120 x 160 pixels.

At that point, wr_en is turned off and done is set to 1 to signal that the level has finished drawing. 
    




## Barrel Logic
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

[Barrels Moving](https://youtube.com/shorts/G4Wlr5M48DM)


## Score Logic 
The score system keeps track of points earned while playing the game. There are two ways to earn points
* +10 points: Mario jumps over a barrel
* +100 points: Mario uses the hammer to smash a barrel

The score_tick and smash_tick signals come from barrels.v. When either signal is activated, the score increases by the correct amount.

The score is stored using BCD (Binary Coded Decimal), with separate registers for the tens, hundreds, and thousands digits. This makes it easier to display the score on the FPGA's seven-segment displays.

The score is displayed on HEX3 through HEX0. The seg7 function converts each number into the correct seven-segment display pattern. The one digit is always zero because all points are awarded in increments of 10.

The maximum score is 9990. The score resets to 0000 when the game is reset. 

[Score on 7 segment display](https://youtube.com/shorts/oahN7j1BDhI?si=fY2_KdyfsO271-Wn)

## Hammer Logic

The hammer gives Mario a temporary way to destroy barrels instead of avoiding them. 

The hammer starts on the third girder at a set location. When Mario walks close enough to it, he automatically picks it up. The hammer then stays with Mario for 420 frames, which is approximately 7 seconds.

While Mario is holding the hammer:
* The hammer moves with Mario
* It switches between being held above his head and being swung in front of him
* The swing changes every 8 frames
* Any barrel that touches Mario or the hammer is destroyed and adds 100 points to the score
* Mario cannot jump or climb while holding the hammer

The ham_present register keeps track of whether the hammer is still waiting to be picked up. The ham_time register counts down how much time Mario has left to use it. The ham_x and ham_y wires determine where the hammer should be drawn.

After the timer runs out, the hammer disappears. If Mario loses a life or the game resets, the hammer returns to its original position.

if (ham_present &&
    ((bx > HAM_X) ? (bx - HAM_X) : (HAM_X - bx)) < 8'd6 &&
    ((by > HAM_Y) ? (by - HAM_Y) : (HAM_Y - by)) < 8'd6)
begin
    ham_present <= 1'b0;
    ham_time <= HAMMER_FRAMES;
end
else if (ham_time != 10'd0)
    ham_time <= ham_time - 10'd1;


[Hammer Moving](https://youtube.com/shorts/ZvvRXOCQmJs)

## Heart/Lives Logic

The game starts with three lives, which are displayed as three hearts in the top-right corner ofthe screen.

Whenever a barrel hits Mario, he loses one heart and is sent back to his starting position. The barrels are also cleared from the screen, and the hammer returns to its original position. 

The lives register keeps track of how many lives Mario has left. The barrel_hit signal from barrels.v tells the main module when Mario has been hit.

The respawn signal tells the barrels module to clear all active barrels after Mario loses a life.

The heart_image module provides the images used to draw each heart. The HEARTS state in the main FSM redraws all three heart positions after each frame. If Mario loses a life, the heart at the very right disappears first. 

When lives reaches zero, the game_over signal becomes active. The game then displays the Game Over screen and stops until the board is reset.


if (barrel_hit && !game_over)
begin
    lives <= lives - 2'd1;
    respawn <= 1'b1;
    bx <= START_X;
    by <= START_Y;* 
end

[Mario loses a heart](https://youtube.com/shorts/aRJLSuxrCV8?si=JUp5waBp3eoXte64)

## Debugging 

One of the biggest challenges in this project was getting all of the different parts of the game to work together. Mario, the barrels, girders, ladders, hammer, and the hearts all use the same screen and memory, so the timing and order of drawing were important.

Some of the main areas that required testing and debugging included:
* Collision detection: Making sure Mario could walk on platforms, climb ladders, jump, and land correctly
* Barrel Movement: Making sure barrels followed the girders, used ladders, and interacted correctly with Mario
* Screen drawing: Making sure Mario, the barrels, and the hammer were erased and redrawn in the correct order without leaving pixels behind
* Score and lives: Making sure points were only added when Mario jumped over or smashed a barrel,  and that losing a life correctly reset Mario's position
* Game ending: Making sure the correct screen appeared when Mario reached the cat or ran out of lives

The main FSM helped organize these operations by giving each part of the game its own state. The modules also had to take turns using the memory write and lookup connections so they would not interfere with each other. 



## Final Project/Conclusion 

The final project was a working Donkey Kong style game created using Verilog on the FPGA. The game included Mario movement, jumping, climbing ladders, moving barrels, a hammer, a scoring system, and three lives. 

The project brought together several different modules that each controlled a specific part of the game. The main module connected everything and used a finite state machine to control the order of operations. 

The goal of the game is to avoid the barrels, collect the hammer to smash them, and make it to the cat at the top of the screen. Mario can earn points by jumping over barrels or smashing them with the hammer. If Mario loses all three lives, the Game Over screen appears. Reaching the car displays the You Win screen.

Overall, this project helped us practice writing Verilog, designing finite state machines, working with VGA graphics, and connecting multiple modules to create a working game. 
Link the final demo/ picture  


