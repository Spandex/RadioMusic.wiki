#Hardware 
- Optimise pot range 
- Measure current draw: 
    - 5v - 60ma with all LEDs showing   
    - +12v = 75ma with all LEDs 
    - -12v = 8ma

- Issues 
    - Negative input current creates small positive reading on CV inputs 
    - Check range of useful travel on pots 


#Software 

Implement new SD directory system 
- Only load required directories 
- Only scan current directory 
- Fix crash on entering empty folder 


Save settings 
- Retain playhead position after powerup 

Interface
- Work on time pot behaviour - seems a bit random at the moment 
- Check on ENDS - are first and last files in directory playable? 

- ISSUES 
    - Check limits - get a burst of white noise on high voltage into channel pot 
    - Continue work on between-station jittering 

#Backlog 
- Hot Swap SD Cards 
- Support Wav Files 
- Pitch changing / reverse play 

#Done 

- Add 2nd pot & CV DONE 
- Add bank switching DONE
- Add reset input DONE 
- Research SD cards 
-- through hole 
-- vertical 
- Bank switching 
-- Decide on # of banks available DONE 4 LEDs = up to 16 banks
-- Consider pot & CV on separate ADC channels DONE
- Add LED for resets 
- Separate reset button and CV input 
- Remove Bank switch  

-- Files don't loop RESOLVED 
-- as station knob is moved, repeatedly calls the same file, causing clicking RESOLVED 
-- Many of white noise bursts in time pot - need to limit everything to 512 byte blocks? / RESOLVED - caused by odd numbers 
- Mute clicks on file changes DONE 
- Add time knob/CV DONE 
- Add Reset input DONE 
- Single button Bank Switching 
- allow up to 16 dirs
- Peak meter display 
- Retain Bank after powerup 
