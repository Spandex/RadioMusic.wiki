##Before doing anything else  
- Take a break, ideally overnight. It might be something really obvious (on breadboard, I've often torn up a circuit that wasn't working, before realising the power wasn't switched on)  
- Check the soldering on every point. I sometimes tack one pin on a PCB socket, then forget to do the rest, which gives lots of spurious inconsistent problems  
- If you can face it, check every resistor value  
- Check the orientation of every diode, transistor, LED and IC  
- Have you installed the ICs?  
- Are you using inputs as outputs, or vice-versa? (This is a classic guitar pedal building mistake)  

##Test Sketches 
- BLINK: When installing [Teensy Loader](http://www.pjrc.com/teensy/loader.html), you used two blink sketch .hex files to check the upload process was working. Reinstall these on the finished module. If you cut the power trace, you'll need both +/-12v ribbon cable power and USB power to make it work.  If these sketches work, you know the Teensy is happy, and USB connection is healthy.  
- MODULETEST.INO: To go further, you'll need to install the full [Teensyduino environment](http://www.pjrc.com/teensy/td_download.html). Once that is installed and working (i.e. you can install Blink and see expected results) download and run the [Module Test Sketch](https://github.com/TomWhitwell/RadioMusic/tree/master/Collateral/ModuleTest).  
    - NB these are draft notes, written from memory, I'll improve details later  
    - You'll see all the LEDs flash in sequence  
    - The module will generate audio - various sine wave sweeps  
    - Once the startup routine is finished, the 4 LEDs are linked to 2xknobs and 2xCV inputs  
    - If you run the serial monitor in Arduino, you'll see the knob / CV input values as 0-1024. Expect to see some jitter from noise - maybe jumping up and down 10 points (these numbers are smoothed by the firmware later on), but you should be able to move each pot from 0 - 1024 smoothly.  

##Reset firmware settings file   
- The firmware settings file can be edited ways that makes the module behave badly (i.e. excessively sensitive, glitchy).  
- Details of the firmware settings are in the [tweak your settings](https://github.com/TomWhitwell/RadioMusic/wiki/Customise-your-module%3A-Editing-settings.txt) page  
- To reset the settings file and start again, just put the SD card into a computer and delete settings.txt completely. The module will create a new settings.txt the next time it boots up

 