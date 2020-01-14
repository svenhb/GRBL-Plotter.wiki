# GRBL-Plotter
Short description / FAQ     
   
[Use Cases](###-Use-Cases)  
[Hardware suggestions](###-Suggested-Hardware)  
[How to control a 2nd controller with grbl](###-How-to-control-a-2nd-controller-with-grbl)   
   

***

### Use Cases  
If enabled, a "Use Case" selection window pops up, when importing a SVG or DXF file.  
<table><tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/screenshots/en_1330_use_case.png" align="left" title="Use Case" width="300">  
A use-case is a preset of some import options, which can be found in [Setup - Graphics Import]   
<br><br><b>Note:</b> when changing import options in Setup and reloading a file, select the yellow button "Close Dialog without changes". Otherwise the use case would overwrite the previous changings.
</td></tr></table>
  
  

***

### Suggested Hardware  
For most of my plotters I ordered complete sets (Arduino, CNC-Shield, motor-drivers) at ebay - just search for "Arduino CNC" or "Uno CNC" or "Nano CNC".   
  
Note: following hardware failures I got after a while with different Arduino-clones:  
* grbl status report was still sent continuously, but no other command were accepted until reset  
* no response at all after sending too  many jogging commands  
* streaming G-Code was not possible, but manual movement  
  
***

### How to control a 2nd controller with grbl  
Commands for the 2nd GRBL will be introduced via special formatted remarks in G-Code e.g.: (^2 G90 X2) to move 2nd GRBL to position X2.   
Video: https://youtu.be/fvYWyE2GBsg   
Check the scripts in data/scripts   script_pen_select, ..._remove, ..._pickup.   

To set set G54 to zero you may use "(^2 G10 L2 P0 X0 Y0)" P0 = active coordinate system, or use P1 to set G54 explicite..   
Better read this: http://linuxcnc.org/docs/html/gcode/g-code.html#gcode:g10-l2

***


