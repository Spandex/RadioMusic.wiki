## Rev 1 PCBs: 

### All Boards 
- Diode values - board says BAT81 - need to check if it should be BAT85 or BAT41
- LEDS a little bright - maybe 2.2k resistors 

### Front board 
- **Both CVs are wrongly grounded -R21 & R10 should go to GND_F, instead they go to GND. Fix: Add a small wire to connect the legs of R13 and R10 at the 'careful with' side** 
- Some noise on CV inputs - perhaps reduce size of pulldown R21 and R10 resistors. 
- SD Card - bigger holes are slightly off - buildable but slightly offset 
- Seems like Tune & Start CVs are swapped - easy software fix but mysterious

### Back board 
- Randomly two types of 100n caps - spacing wrong if want ceramic 100ns 
- Voltage regulator is labelled wrongly - should be 78L05 

### Panel 
- Type is slightly low resolution 
- 'Station' vs 'Tune' potentially confusing 
- Start under pot could be a little lower 