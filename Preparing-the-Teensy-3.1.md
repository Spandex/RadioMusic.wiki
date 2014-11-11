##Hardware  
- The Teensy3.1 is a tiny board that normally comes without any pins
- There are a couple of things to do before installing it on the module

###Cut the USB power trace
- When installing a Teensy with external power, you need to cut the tiny power trace between these pads on the underside of the board. The stock board is fully powered over USB. 
- Just cut the trace, and use a multimeter to check there is no longer any connection between the pads 
![Where to cut](http://www.teensypi.com/wp-content/gallery/teensy3-0/dynamic/teensy3_0cut-nggid013-ngg0dyn-0x0x100-00f0w010c010r110f110r010t010.png)  
![](https://github.com/TomWhitwell/RadioMusic/blob/master/Collateral/BuildImages/27.jpg)  



###Adding the pins 
- This module requires the Teensy to have 29 pins attached  
- These go down both sides, with one extra pin in A14/DAC (so the sound can get out!) 
![](https://github.com/TomWhitwell/RadioMusic/blob/master/Collateral/BuildImages/21.jpg)  
![](https://github.com/TomWhitwell/RadioMusic/blob/master/Collateral/BuildImages/23.jpg)  
- If you have a spare breadboard, you can use it to hold the pins and the Teensy while soldering 
![](https://github.com/TomWhitwell/RadioMusic/blob/master/Collateral/BuildImages/26.jpg)  
- You can also use [stackable headers](https://www.sparkfun.com/products/10007) in these pins. This would make it possible to use the headers as an expansion port for the module, but makes the overall module a little deeper. 



##Software 
- Before doing anything else, follow the [instructions on the Teensy site](http://www.pjrc.com/teensy/tutorial.html) to install the Teensy loader and the Arduino software. 
