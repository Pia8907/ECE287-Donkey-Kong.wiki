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
<img width="419" height="94" alt="Screenshot 2026-12-12 023019" src="https://github.com/user-attachments/assets/b88bd0bf-b4e2-470a-8ee1-45af0cff44c7" />

Figure B4. Instance of Donkey Kong in girders.v

We created many different Donkey Kong designs in Piskel. Below are the ones we were deciding between when creating our official Donkey Kong character:

<img width="600" height="500" alt="IMG_2911" src="https://github.com/user-attachments/assets/da6ce134-6240-45d7-a9ab-e428ed3172e3" />

Figure B5. First Donkey Kong drawing

<img width="600" height="500" alt="IMG_2914" src="https://github.com/user-attachments/assets/3a41897a-e232-423d-b0fb-d3db6ec7499c" />

Figure B6. Second Donkey Kong drawing (Final Design) 

## Barrel 

The rolling barrel is an 8x8 sprite stored in "barrel_side_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in "barrels.v" (Figure B7). Each frame, the barrel module draws every active barrel one pixel per clock using a counter ("p", 0-63) that walks through the barrel's 8x8 box. While a barrel is rolling, the image is flipped upside down every 4 frames so it looks like it's spinning. 

<img width="356" height="97" alt="Screenshot 2026-12-12 023845" src="https://github.com/user-attachments/assets/d544dc8d-64db-49e2-882b-11e107511177" />

Figure B7. Instance of a barrel in barrels.v

<img width="367" height="393" alt="IMG_3325" src="https://github.com/user-attachments/assets/a4590430-702e-4a1d-9b1f-d75ec1667603" />

Figure B8. Design of a barrel 

## Barrel Stack

The barrel stack is a 16x16 sprite of 4 barrels stored in "barrel_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in "barrels.v" (Figure B9). "bs_scan" draws it when the level is drawn after reset, and the "bs_q" repaints it when Mario or a barrel passes in front of it. It sits next to Donkey Kong at x= 0-15, y= 28-43 ("BS_X", "BS_Y).

<img width="337" height="95" alt="Screenshot 2026-12-12 024106" src="https://github.com/user-attachments/assets/1b526316-494f-4459-8476-100c7d693a1a" />

Figure B9. Instance of barrel stack in girders.v
<img width="600" height="500" alt="IMG_2917" src="https://github.com/user-attachments/assets/7c127ab7-539a-463a-99e6-716d7bb033bc" />

Figure B10. Design of a barrel stack

## Hammer

The hammer is an 8x8 sprite stored in "hammer_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in the top module "vga_driver_to_frame_buf.v" (Figure B11). Each frame, the main FSM erases the hammer from its last position "HAM_ERASE" and draws it at its new position "HAM_DRAW", one pixel per clock using "cnt" (0-630. When Mario swings it out in front of him, "hm_row" and "hm_col" turn the image 90 degrees so the hammer's head points the way he's facing. 

<img width="307" height="90" alt="Screenshot 2026-12-12 024300" src="https://github.com/user-attachments/assets/e01e2082-accf-48b0-a386-55631f21613b" />

Figure B11. Instance of the hammer in the top module
<img width="600" height="500" alt="IMG_3008" src="https://github.com/user-attachments/assets/f9b8f5e2-7125-49b9-8327-ec81336f031a" />

Figure B12. Design of the hammer

## Hearts

The heart is an 8x8 sprite stored in "heart_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated once in the top module "vga_driver_to_frame_buf.v" (Figure B13) and used for all 3 hearts. Each frame, the "HEARTS" state redraws the 3 heart spots at the top right of the screen using a counter (`hcnt`, 0–191). Each heart that Mario still has is drawn, and each lost heart is drawn as background. 

<img width="263" height="91" alt="Screenshot 2026-12-12 024531" src="https://github.com/user-attachments/assets/634dc48f-0410-4cb5-a8eb-ab1db3baab98" />

Figure B13. Instance of the heart in the top module
<img width="600" height="500" alt="IMG_3004" src="https://github.com/user-attachments/assets/86e737a6-0232-4948-a33b-27b726793eaf" />

Figure B14. Design of the heart

## Cat

The cat is an 8x8 sprite stored in "cat_image.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is he goal of the game; when Mario touches it, the YOU WIN screen appears. Like Donkey Kong, it doesn't move, so it is instantiated twice in "girders.v" (Figure B.15). "cat_scan" draws it when the level is drawn after reset, and the "cat_q" repaints it when Mario walks in front of it. It sits on the very top girder at x = 52-59, y= 16-23 ("CAT_X", "CAT_Y").

<img width="290" height="94" alt="Screenshot 2026-12-12 024702" src="https://github.com/user-attachments/assets/e4b212bf-5a49-4b7d-9eb6-0ead2136dbfd" />

Figure B15. Instance of cat in girders,v

<img width="401" height="470" alt="IMG_3322" src="https://github.com/user-attachments/assets/7ccd0949-d98d-4a44-b5e5-f4ba0044eb46" />

Figure B16. Cat Image

# ROM Usage 

The YOU WIN and GAME OVER screens are full 120 x 160 pictures; we drew them in Piskel as well. They were too big for a case statement. Each pixel was snapped to one of the picture's few colors and saved as a small color number in a ".hex" file, which ROM loads with "$readmemh".

## YOU WIN Screen

When Mario reaches the cat at the top of the level, the whole screen is replaced with a full 120x160 **YOU WIN** picture, and the game stops on that screen until it is restarted with SW0.

### How the picture is stored

The picture is 19,200 pixels, too big for a case statement, so it is stored in a **ROM** "you_win_image.v". It only uses 5 colors: brown, gold, black, red, and white, so each pixel is saved as a 3-bit color number in "you_win.hex". The ROM loads the file with "$readmemh" and turns each color number back into a 24-bit color with a small case statement. The pixels are stored in the same order as the frame memory, already rotated for the sideways monitor. The YOU WIN ROM is instantiated in the top module "vga_driver_to_frame_buf.v"(Figure B.17). 

<img width="462" height="80" alt="Screenshot 2026-12-12 030015" src="https://github.com/user-attachments/assets/1244747a-d234-47ca-9855-448e20c10a0c" />

Figure B17. Instance in top module

### Where it is activated 

1. Reaching the cat sets "won" and the ERASE state. Once per frame, the game checks whether Mario is within 6 pixels of the cat. If he is, "won" is set to 1:

<img width="551" height="65" alt="Screenshot 2026-12-12 030214" src="https://github.com/user-attachments/assets/72efd407-d0e4-4b74-a1a5-dc9818d94360" />

Figure B18. Win check in the ERASE state

2. The FSM goes to the end screen WAIT_FRAME state. At the start of the next frame, if "won: is 1, the main FSM goes to END_DRAW instead of continuing the game: 

<img width="372" height="59" alt="Screenshot 2026-12-12 030346" src="https://github.com/user-attachments/assets/368f47e3-4f1b-4615-8cf7-002cd38412a3" />

Figure B19. Switching to the end screen in WAIT_FRAME

3. The picture is copied to the screen in the END_DRAW state. END_DRAW copies the picture into the frame memory one pixel per clock, using "waddr" to count through all 19,200 pixels; because "won" is 1, it uses the YOU WIN colors:

<img width="407" height="19" alt="Screenshot 2026-12-12 030443" src="https://github.com/user-attachments/assets/7b4af870-a8fd-4f25-bd98-d3b762889082" />

Figure B20. Choosing the YOU WIN picture in END_DRAW 
The ROM answers one clock late, so each clock writes the pixel that was asked for the clock before "waddr - 1". When all pixels are copied, the FSM moves to END_HOLD and keeps the screen up. 

### Restarting 
The score stays on the 7-segment displays. To play again, flip SWO down and back up. This resets "won" to 0 and restarts the game. 

[You Win Screen Video](https://youtube.com/shorts/I38Di5kvAEY?si=nXWss9uuzMH9zVSD) 

## GAME OVER Screens

When Mario loses all 3 hearts, the whole screen is replaced with a full 120x160 **GAME OVER** picture, and the game stops on that screen until it is restarted with SW0.

### How the picture is stored 

Like the YOU WIN screen, the picture is stored in a ROM "game_over_image.v". It only uses 3 colors: red, white, and black, so each pixel is saved as a 2-bit color number in "game_over.hex". The ROM loads the file with "$readmemh" and turns each color number back into a 24-bit color. The pixels are stored in frame-memory order, already rotated for the sideways monitor. The GAME OVER ROM is instantiated in the top module "vga_driver_to_frame_buf.v" right below the YOU WIN ROM. Both share the same address counter "waddr". 

<img width="347" height="85" alt="Screenshot 2026-12-12 031503" src="https://github.com/user-attachments/assets/47fed3ae-575e-4fb2-90a7-483ce1e3a637" />

Figure B21. Instance of the GAME OVER screen in the top module 

### Where it is activated 

1. A barrel hit takes away a heart ERASE state. When a barrel hits Mario, he loses one heart and goes back to the start: 

<img width="301" height="70" alt="Screenshot 2026-12-12 031738" src="https://github.com/user-attachments/assets/fb3594c0-6104-46e2-abcb-889eaecc7a12" />

Figure B22. Losing a heart in the ERASE state 

2. No hearts left means game over. "game_over" is a wire that turns on as soon as lives reach 0:

<img width="355" height="14" alt="Screenshot 2026-12-12 031909" src="https://github.com/user-attachments/assets/d3aa18e2-0af7-4fe3-8713-ac014703f628" />

Figure B23. Game over condition

3. The FSM goes to the end screen WAIT_FRAME state. At the start of the next frame, if "game_over" is 1, the main FSM goes to END_DRAW instead of continuing the game: 

<img width="366" height="17" alt="Screenshot 2026-12-12 032057" src="https://github.com/user-attachments/assets/ab0f0d57-c16c-4928-a3ef-b455dcc0fbe1" />

Figure B24. Switching to the end screen in WAIT_FRAME
4. The picture is copied to the screen in the END_DRAW state. END_DRAW copies the picture into the frame memory one pixel per clock; because "won" is 0, it uses the GAME OVER colors. When all 19,200 pixels are copied, the FSM moves to END_HOLD and keeps the screen up. 

<img width="416" height="17" alt="Screenshot 2026-12-12 032202" src="https://github.com/user-attachments/assets/75d64d40-6417-4c84-be97-26b87bbfc88f" />

Figure B25. Choosing the GAME OVER picture in END_DRAW
### Restarting 

The final score stays on the 7-segment display. To play again, flip SWO down and back up. This resets "lives" to 3 and restarts the game.

[GAME OVER Screen Video](https://youtube.com/shorts/pn4elRCAEhQ?si=tK3frwA1zaLPs_S4)

