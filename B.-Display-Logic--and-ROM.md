# Images used for each Game Element 

All of the images were drawn as pixel art in Piskel at their real size, 8x8 or 16x16 pixels, exported as PNG files, and then turned into Verilog with a Python script. The script reads each pixel and writes a module with a case statement that returns the pixel's 24-bit color. Background pixels transparent, white, or black, depending on the image are marked see-through, so the girders and ladders show around the sprite. 

## Mario 

Mario is an 8x8 sprite stored in "mario_sprite.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in the top module "vga_driver_to_frame_buf.v" (Figure B1). Each frame, the main FSM draws Mario one pixel per clock using a counter "cnt, 0-63" that walks through his 8x8 box:

1. **Erase:** Writes the background color over Mario's positions, so he doesn't leave a trail. 

<img width="540" height="146" alt="Screenshot 2026-12-11 220643" src="https://github.com/user-attachments/assets/427b7183-aa0a-4a7c-8f91-86c8f7b3eac2" />

Figure B1. Instance of Mario in the top module

We created many different Mario designs in Piskel. Below are the ones we were deciding between when creating our official Mario character:

<img width="600" height="500" alt="IMG_2853" src="https://github.com/user-attachments/assets/cfe180fb-bcec-4078-9134-ffd584c1a183" />

Figure B2. First Mario character drawing 
<img width="600" height="500" alt="IMG_2863" src="https://github.com/user-attachments/assets/3cda3dc6-9aa8-4403-807a-12b966c32b74" />

Figure B3. Second Mario character drawing (Our Final design) 

## Donkey Kong 

Donkey Kong is a 16x16 sprite stored in "donkey_kong_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. He doesn't move, so he isn't drawn by the main FSM. Instead, he is instantiated twice in "girders.v" (Figure B4). Donkey Kong sits on the top girder at x= 16-31, y= 28-43 ("DK_X", "DK_Y).

1. **dk_scan:** Used when the level is drawn after reset, to paint Donkey Kong into the frame along with the girders and ladders. 
2. **dk_q:** Used to repaint Donkey Kong whenever Mario or a barrel passes in front of him and is erased, so no hole is behind 

Figure B4. Instance of Mario in girders.v
We created many different Donkey Kong designs in Piskel. Below are the ones we were deciding between when creating our official Donkey Kong character:
Figure B5. First Donkey Kong drawing
Figure B6. Second Donkey Kong drawing (Final Design) 

## Barrel 

The rolling barrel is an 8x8 sprite stored in "barrel_side_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in "barrels.v" (Figure B7). Each frame, the barrel module draws every active barrel one pixel per clock using a counter ("p", 0-63) that walks through the barrel's 8x8 box. While a barrel is rolling, the image is flipped upside down every 4 frames so it looks like it's spinning. 

Figure B7. Instance of barrel in barrels.v

Figure B8. Design of a barrel 

## Barrel Stack

The barrel stack is 

The barrel stack is a 16x16 sprite of 4 barrels stored in "barrel_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in "barrels.v" (Figure B9). "bs_scan" draws it when the level is drawn after reset, and the "bs_q" repaints it when Mario or a barrel passes in front of it. It sits next to Donkey Kong at x= 0-15, y= 28-43 ("BS_X", "BS_Y).

Figure B9. Instance of barrel stack in girders.v

Figure B10. Design of a barrel stack

## Hammer

The hammer is an 8x8 sprite stored in "hammer_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in the top module "vga_driver_to_frame_buf.v" (Figure B11). Each frame, the main FSM erases the hammer from its last position "HAM_ERASE" and draws it at its new position "HAM_DRAW", one pixel per clock using "cnt" (0-630. When Mario swings it out in front of him, "hm_row" and "hm_col" turn the image 90 degrees so the hammer's head points the way he's facing. 

Figure B11. Instance of the hammer in the top module

Figure B12. Design of the hammer

## Hearts

The heart is an 8x8 sprite stored in "heart_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated once in the top module "vga_driver_to_frame_buf.v" (Figure B13) and used for all 3 hearts. Each frame, the "HEARTS" state redraws the 3 heart spots at the top right of the screen using a counter (`hcnt`, 0–191). Each heart that Mario still has is drawn, and each lost heart is drawn as background. 

Figure B13. Instance of the heart in the top module

Figure B14. Design of the heart

## Cat

The cat is an 8x8 sprite stored in "cat_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is he goal of the game; when Mario touches it, the YOU WIN screen appears. Like Donkey Kong, it doesn't move, so it is instantiated twice in "girders.v" (Figure B.15). "cat_scan" draws it when the level is drawn after reset, and the "cat_q" repaints it when Mario walks in front of it. It sits on the very top girder at x = 52-59, y= 16-23 ("CAT_X", "CAT_Y").

Figure B15. Instance of cat in girders,v

Figure B16. Cat Image

# ROM Usage 

The YOU WIN and GAME OVER screens are full 120X160 pictures, too big for a case statement. Each pixel was snapped to one of the picture's few colors and saved as a small color number in a ".hex" file, which ROM loads with "$readmemh".

## YOU WIN Screen
upload video 

## GAME OVER Screens

upload video 