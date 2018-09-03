# DIY control
* Open connection window via menu [Machine control - DIY control] or enable "Open serial port on prog. startup" on Setup - Control.  
* Connect your DIY control pad / pendant via serial connection.  
* Send grbl conform commands to your machine (regular G-Code and grbl related commands). 
If no streaming is in progress, commands will pass through.  
Receive original GRBL-Plotter status:  
e.g.  
<Jog|MPos:0.000,9.912,0.000|FS:0,0|Pn:XYZ>  
<Idle|MPos:0.000,10.001,0.000|FS:0,0|Pn:XYZ>  
and streaming stati   

* Messages can also be checked without serial connection:  
![DIY control](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/DIYControl.png)   


