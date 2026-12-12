# Images used for each Game Element 

All of the images were drawn as pixel art in Piskel at their real size, 8x8 or 16x16 pixels, exported as PNG files, and then turned into Verilog with a Python script. The script reads each pixel and writes a module with a case statement that returns the pixel's 24-bit color. Background pixels transparent, white, or black, depending on the image are marked see-through, so the girders and ladders show around the sprite. We used Claude to help us make the modules with that case statement that had the 24-bit color after we drew each image. 

## Mario 

Mario is an 8x8 sprite stored in "mario_sprite.v", a case statement lookup table that returns each pixel's color and whether it's see-through. It is instantiated in the top module "vga_driver_to_frame_buf.v". Each frame, the main FSM draws Mario one pixel per clock using a counter "cnt, 0-63" that walks through his 8x8 box:

1. **Erase:** Writes the background color over Mario's positions, so he doesn't leave a trail. 


## Donkey kong 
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