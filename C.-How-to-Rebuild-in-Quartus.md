To rebuild and run our Donkey Kong game, follow the steps below to open the project in Quartus, compile the Verilog files, and program the DE1-SoC board. Have Quartus Prime installed and all of the project files downloaded before starting. These instructions walk through the process of getting the game running on the FPGA.

**Open the project**
1. Open Quartus Prime
2. Select File -> Open Project
3. Find and open the Quartus file (.qpf) for the Donkey Kong game

**Check the Project Files**

Make sure all of the Verilog files and other project files are included in the project. These files contain the game logic, VGA display, sprites, barrels, score, hammer, and lives.

**Compile the Project**
1. Select Processing -> Start Compilation
2. Wait for Quartus to finish compiling
3. If compilation succeeds, Quartus will generate the programming file

**Program the FPGA**
1. Connect the DE1-SoC board to your computer
2. Turn on the board
3. Open Tools -> Programmer in Quartus
4. Select the generated .sof file
5. Check the Program/Configure box and click Start


**Run the Game**

Once programming is complete, the game should appear on the VGA display. Use the switches and pushbuttons on the DE1-SoC board to reset and play the game.    











   
