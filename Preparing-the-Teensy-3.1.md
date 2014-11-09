##Add the pins
Your Teensy 3.1 may arrive as a bare board, with holes around the edge. You have a few choices: 
 
On the Teensy: 
- Add simple header pins coming out the bottom of the board  
- Add long stackable headers [like these ones](https://www.sparkfun.com/products/11417) coming out the bottom of the board. You could potentially use these headers as an expansion port for the module, but they do add depth. 
- Add header pins out of the top of the board, and mount it between the two PCBs in the module  

On the module:  
- Add female pin sockets (so you can remove the Teensy) 
- Solder the Teensy directly to the boar (stronger and shallower)  


##Burn the firmware 
- Before doing anything else, follow the [instructions on the Teensy site](http://www.pjrc.com/teensy/tutorial.html) to install the Teensy loader and the Arduino software. 
