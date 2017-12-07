# Introduction
In this project, we will design a simple game with DE2_115 broads which testing the player’s reaction. On the screen, some white blocks will suddenly occur on the screen. And the players would be required to hit the white blocks through the keyboard to get the point. To accomplish this operation, we use VHDL to drive the VGA to connect the DE2_115 and the screen. And the block will show up in 3-level frequencies. Before the player get the 9 points, the blocks show up one per second. From 9 to 19 points, the blocks show up twice per 0.25 second. After the player get 19 points, the blocks also show up twice per 0.25 second.

# Contribution
      * Jessie Cheng: VGAcode and vga_game_control, tone and frequency division;
      * Yunhan Hu: seg_decode and vga_block_design;
      * Shuhan Feng: ps2 keyboard and clock;


