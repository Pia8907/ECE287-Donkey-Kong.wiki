# ECE-287-Donkey-Kong-Final-Project Wiki
Welcome to the ECE-287-Donkey-Kong-Final-Project wiki!

For our final project, we made a Donkey Kong-style game using the DE1-SoC FPGA board. The main goal of the game is for the player to guide Mario from the bottom of the screen up the girders and ladders to reach the cat at the top, without getting hit by the barrels Donkey Kong throws down.

This project uses VGA display (on a monitor turned sideways), finite state machines, girder and ladder collision, jumping and climbing, rolling barrels with random paths, a hammer power-up, lives/hearts, a score on the 7-segment displays, win and game over screens, and different sprites/images using ROM and .hex files.

Please refer to the page sidebar for any needed resources and/or explanation of our implementation of this game.

## Project Overview
This game was built for ECE 287: Digital Systems Design.

Some of the main parts of the project include:

* VGA display output
*
*
*
*


The project runs on the DE1-SoC FPGA board and displays the game through a VGA monitor.


## What is the objective?
The objective of our game is not difficult but fairly simple. The player controls Mario and tries to climb from the bottom of the screen to the top while avoiding barrels that Donkey Kong throws down. Mario starts at the bottom left on the lowest girder and has to walk along the sloped girder, climb the ladders, and jump over barrels to reach his lovely cat at the very top girder.

If Mario gets hit by a barrel, he loses a heart and gets sent back to the start. Mario has three hearts, and when he loses all of them, the GAME OVER screen appears. If Mario reaches the cat, the YOU WIN screen immediately appears. On the journey to get to the cat, Mario can grab the hammer in the third girder to smash the barrels for a few seconds, and he earns points for jumping over barrels (+10) and smashing them (+100). 

The game keeps track of Mario, the barrels, and the current state of the game through the top module "vga_driver_to_frame_buf.v", the barrel module "barrels.v", and the game logic.     

## How the project is organized
This wiki is split into different pages based on the main parts of the project.

* Development Process Breakdown: Talks about how the project was built, including the VGA system, movement, collisions, each file, and the debugging process.
* Display Logic and ROM: Explains how we drew our images and used small sprites to implement them in our VGA. Also explains how we used ROM and .mif files for the You_WIN and GAME_Over Screen.
* How to Rebuild in Quartus: Explains to our peers how to rebuild our game in Quartus
* Demo Videos: Contains videos/visuals showing the game working.
* Citation: Includes outside references, resources, and Artificial Intelligence that helped us create our project.


## Basic controls

* Key 0 - Move right
* Key 1 - Move left
* Key 2 - Jump 
* Key 3 - Climb. Press it at the bottom of a ladder to go up, at the top to go down, and mid-ladder to reverse direction.
* SW 0 - Start/Restart. Flip it up to start; flip it down and back up to restart.



## Notes
lkjdljd;d;
