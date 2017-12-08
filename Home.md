# Introduction
    
In this project, we design a simple game by using the keyboard and DE2_115 broads which is to test the player’s reaction. On the screen, some yellow blocks will suddenly occur on the screen. And the players would be required to hit the yellow blocks by using the keyboard to get the score. To accomplish this operation, we use VHDL to drive the VGA to connect the DE2_115 and the screen. And the yellow blocks will show up in three different-level frequencies. The yellow block will randomly appear in any place in the 3*3 matrix, use 1-9 keyboard to press it and get the score. When press correctly, it will count 1 and add one score to the segment display. Players can press the reset button to restart the game. Before the player gets the 9 points, one yellow block shows up per second. From 9 to 19 points, two yellow blocks show up twice per 0.5 seconds. After the player gets 19 scores, two yellow blocks also show up twice per 0.25 second. When the player gets 100 points, it will start again.



# Design 
   *  To make this project, we used the VGA screen, an external keyboard, and a DE2_115 board. The yellow blocks appear on the screen within a moving cursor, every cursor appears 1 seconds on the screen. In the keyboard control module, the player needs to press the corresponding keyboard to hit the black block, if the location of the keyboard and the location of the black block are the same, and then a correct signal "1" will transmit as output. In the scoring module, it will get the output from the keyboard module. If its output is ‘1’, it will add one. Through the DE2_115 board, the score will appear on the screen on the DE2_115 board. In the music module, each key will correspond to a unique tone.  Through a frequency division module, dividing the frequency of the clock signal, then it will get the different corresponding tones’ frequency. If the signal from the keyboard module shows ‘1’, then there will be a corresponding tone output display on the DE2_115 board, using the earphone to listen to the music.

The following is our top-level block diagram.
![](https://github.com/JessieCQY/ECE-287-Final-project/blob/master/Top%20Levle%20Diagram.jpg)



* **VGA Display**
      
    The VGA controller uses a 640x480 resolution with a 25.175Hz refresh rate, which is smaller than the maximum resolution of the monitor (1280x1024) used. All these pixels are provided directly by the FPGA. This defines the starting coordinates of a block of dynamic in VGA, and the pixels of each block. The controller contains two counters. One counter controls the horizontal timing signal, and the other controls the vertical timing signal. In this design, the image is 3x3 blocks, and each has 30 pixels. With the dynamic blocks, first, judge the coordinates and update the coordinates, then the graphics box to yellow. The dynamic blocks were determined by the time control code, when the score is smaller than the "9", only set one block to display, after "9" scores, set two blocks to display.
    We referred to the VHDL code from the eewiki and revised the resolution to 640x480 in order to suit our lab monitor. Adding the images and the elements that we need in our 3x3 matrix.

![VGA Display](https://github.com/JessieCQY/ECE-287-Final-project/blob/master/block_diagram.jpg)



* **Keyboard** 
      
    This part connected the keyboard and the DE2_115 board in order to generate the corresponding signal. First, register the generated data from the keyboard. When detecting the keyboard's clock falling edge, then get the data sample. It needs to capture the key code value on falling edge. Then come out the corresponding keyboard signal to the board. "The keyboard provides both the clock and data." The component outputs the received ps2 codes and sets the ps2's new code signal.
    We referred the code from the eewiki and revised the key that we wanted to use.

![](https://github.com/JessieCQY/ECE-287-Final-project/blob/master/ps2_keyboard_block_diagram.jpg)



* **Scorekeeper**
      
    According to the signal that received from the keyboard module, determine whether the correct signal from keyboard control module is '1',  and then determine whether the score need to be added '1' and display it on the segment display. When the signal is corresponding to the keyboard, the score will be added '1'. Using the four high-level numbers and four low-level numbers to compose a two digits number. So when the low-level 4 numbers achieve 9, the high-level 4 numbers will add '1'. When the score achieves 99, the number will reset to 0.



* **7 Segment Display**
      
    This module takes an 8-bit binary number and outputs a display on the seven segment display on the board. This module is going to take the current score from the previous step and allow the player to see what their score is.

![](https://github.com/JessieCQY/ECE-287-Final-project/blob/master/7%20segment%20diagram%20.jpg)



* **Music block**
      
    Using coding of the high and low frequency and the frequency division to get the frequency of every tone. When the keyboard signal corresponding the music signal, there will have the sound output. We could not achieve audio function, there had some bugs in this program.

![](https://github.com/JessieCQY/ECE-287-Final-project/blob/master/Music%20part%20diagram.jpg)



# Contribution
   * Jessie Cheng: vgacode and vga_game_control, tone and frequency division;
   * Yunhan Hu: seg_decode and vga_block_design;
   * Shuhan Feng: ps2 keyboard and clock;


# Known Issues 
   * Issues: 1. Only some keyboards had the signal to the scorekeeper.
             
             2. The music module cannot output the tone.
     We didn't know how to fix these issues.
   
          
# Intellectual Property
   * IP: Except some part of the VGA display and ps2 keyboard, we referred to the Internet and revised it.
         The details have been labeled in the code file.
   * Merits: The VGA display part was helped from Runqiu Hu, he taught us how to change the resolution.



# Conclusion

    Our project design is a very classic subject which is a kind of keyboard game. Because we think that it is relatively simple that just achieve the function on the DE2_115, in order to increase the difficulty, we add the display and the keyboard peripherals to enhance the functionality and variety. That can also better to exercise our practical ability.
  
    At the beginning of the design, we discussed what part that the game should include, each part should correspond to one or more modules of the program. The result of the discussion is that the functions are mainly divided into the keyboard and the scoring, wherein the squares appear randomly and are generated by the pseudo-random numbers. So the corresponding parts include the frequency division module, the keyboard control module, the scorer module, VGA display module, audio module, segments display module, clock module. We first typed and compiled each part, continuously modified and debugged, each module separately from the election. Then connect the various modules in the main code, debug and improve it. Through this design, the audio part cannot achieve its function. We still need more effort to fix it.
  
    In this course design, we encountered problems and solved the problem, exercise our ability to apply knowledge into practice


# References
  VGA Controller (VHDL). Created by Scott Larson. (Sep 08, 2017) 
                 https://eewiki.net/pages/viewpage.action?pageId=15925278

  PS/2 Keyboard Interface (VHDL). Created by Scott Larson. (Sep 08, 2017)
                 https://eewiki.net/pages/viewpage.action?pageId=28278929

  Whack-A-Mole. https://github.com/brotatos/Whack-A-Mole/tree/master/src
  Music player. https://wenku.baidu.com/view/414a48c2f5335a8103d2200c.html
