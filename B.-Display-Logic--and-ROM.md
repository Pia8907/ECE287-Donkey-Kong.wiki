# Images used for each Game Element 

All of the images were drawn as pixel art in Piskel at their real size, 8x8 or 16x16 pixels, exported as PNG files, and then turned into Verilog with a Python script. The script reads each pixel and writes a module with a case statement that returns the pixel's 24-bit color. Background pixels transparent, white, or black, depending on the image are marked see-through, so the girders and ladders show around the sprite. We used Claude to help us make the modules with that case statement that had the 24-bit color after we drew each image. 

## Mario 

Mario is an 8x8 sprite stored in "mario_sprite.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in the top module "vga_driver_to_frame_buf.v" (Figure B1). Each frame, the main FSM draws Mario one pixel per clock using a counter "cnt, 0-63" that walks through his 8x8 box:

1. **Erase:** Writes the background color over Mario's positions, so he doesn't leave a trail. 

<img width="540" height="146" alt="Screenshot 2026-12-11 220643" src="https://github.com/user-attachments/assets/427b7183-aa0a-4a7c-8f91-86c8f7b3eac2" />

Figure B1. Instance of Mario in the top module

We created many different Mario designs in Piskel. Below are the ones we were deciding between when creating our official Mario character:

<img width="600" height="500" alt="IMG_2853" src="https://github.com/user-attachments/assets/cfe180fb-bcec-4078-9134-ffd584c1a183" />

Figure B2. First Mario character drawing 
<img width="600" height="500" alt="IMG_2863" src="https://github.com/user-attachments/assets/3cda3dc6-9aa8-4403-807a-12b966c32b74" />
                                          Figure B3. Second Mario character drawing (Our final design) 

## Donkey Kong 
upload darwing image 
## Hammer
Upload drawing image 
## Hearts
Upload drawing image 

# ROM Usage 

The YOU WIN and GAME OVER screens are full 120X160 pictures, too big for a case statement. Each pixel was snapped to one of the picture's few colors and saved as a small color number in a ".hex" file, which ROM loads with "$readmemh".

## YOU WIN Screen
upload video 

## GAME OVER Screens

upload video 