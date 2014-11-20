##What is this module? 

Radio Music is a virtual radio module, so it behaves a bit like a radio.  It is designed to be a source of unexpected audio, not a drum loop player or a sample mangler.  

Like a radio, this module works on a series of banks and stations. Each of the 16 banks can contain many different stations. Each station is .raw audio file stored in a bank directory on the SD card. Choose a bank by pressing and holding the RESET switch. Choose a station by turning the STATION knob or plugging a voltage into TUNE.  

##Detailed controls and displays 

###Bank and meter LEDs  

The LEDs at the top do two jobs. When audio is playing, they act as a simple VU meter. While choosing banks, they show the bank number in binary  
    - 0 &#9675;&#9675;&#9675;&#9675;  
    - 1 &#9679;&#9675;&#9675;&#9675;  
    - 2 &#9675;&#9679;&#9675;&#9675;  
    - 3 &#9679;&#9679;&#9675;&#9675;  
    - 4 &#9675;&#9675;&#9679;&#9675;  
    - 5 &#9679;&#9675;&#9679;&#9675;  
    - 6 &#9675;&#9679;&#9679;&#9675;  
    - 7 &#9679;&#9679;&#9679;&#9675;  
    - 8 &#9675;&#9675;&#9675;&#9679;  
    - 9 &#9679;&#9675;&#9675;&#9679;  
    - 10 &#9675;&#9679;&#9675;&#9679;  
    - 11 &#9679;&#9679;&#9675;&#9679;  
    - 12 &#9675;&#9675;&#9679;&#9679;  
    - 13 &#9679;&#9675;&#9679;&#9679;  
    - 14 &#9675;&#9679;&#9679;&#9679;  
    - 15 &#9679;&#9675;&#9679;&#9679;  


###Station knob   
This is how you choose which file to play from the current folder. It works exactly like a radio tuning knob.  
- You can put up to 75 files in each folder, but with that many files it might be hard to accurately tune to a station.  
- If you're between stations, you might get a rapid juddering sound as the module slips between stations. Just retune the knob. If you find it a big problem, put fewer files in each directory so the channels are more spaced out.  
- Like real radio stations, the files continue to play in the background - they don't re-trigger each time you select a new station.  

###Start knob   
This knob sets where the file will play from if you press the RESET button. 
- It's quite a coarse control, with a resolution of 512 steps. So, if you have a 30 minute radio show, the smallest shift you can make will be around 3.5 seconds. Of course, if you're playing a 4 second loop, the control will be much finer.  

###Reset button & LED 
The Reset button restarts the current track at the point determined by the Start knob or the Start CV input.  
- If you're playing a large file (a 30 minute .raw file is 150mb) it will take a few milliseconds to skip to the end of the file, so the button feels less responsive than it does with smaller files, or the earlier parts of bigger files.  

###SD Card Slot 

###Tune CV Input 

###Start CV input 

###Reset Trigger input 

###Output 

