Setup the GCode for drilling an already etched PCB in offset, orientation and scale.  
The Camera must be setup already to go on with the following steps  

#### 1. Load the drill file (e.g. RS485_smd1.drd)
Load the file, e.g. by drag and drop  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_1.png width="400")  
Remove offset, mark 1st teachpoint by clicking into 2D-view    
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_2.png width="400")  

#### 2. Open Camera window and adjust GCode
Switch to 'Cam coord.', enable shape recognition if needed, select other parameter set is recognition result is not ok.  
Use mouse wheel to zoom into picture, press 'Space' on key board to hide 2D view  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_3.png width="400")  
Press right mouse button, select 'Set actual pos. to marker pos.' to apply offset to cam coordinate system.  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_4.png width="400")  



Just change the rotation angle until the picture is exactly horizontally aligned. The horizontal marker-line should be parallel to the cross hairs.  
![Adjustment](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_rotate_de.png) 
![Adjustment](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_rotate2_de.png)  

If the camera is mounted to the Z axis, it must be aligned in that way, that the center of the picture doesn't move if the Z position is changed. 
This can be done is this way: 
a) move Z axis to lowest point, move marker to center of cross hairs (XY position)  
b) move Z axis to highest point, tilt camera on it's fixture until marker is in center of cross hairs  
Repeat steps a) and b) until desired accuracy is reached.  

Furthermore a 'Homing' must be performed, because the scaling will be saved depending on the machine coordinates.
The work piece must be marked with markers of known size to be able to scale the grafics on it. In my example I used circles with r=5mm and r=15mm. 
#### 3. Adjustment of the Z depending scaling  
3.1 Move camera to owest point and click "Teach Lower Position", now click inside the picture to mark the distance from center given in the field "Set teach radius bottom" (in example circle with r=5)  
![scale bottom](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_scale_bot_de.png)  

3.2 Move camera to highest point and click "Teach Upper Position", now click inside the picture to mark the distance from center given in the field "Set teach radius top" (in example circle r=15)  
![scale top](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_scale_top_de.png)  
Now the scaling will be calculated depending on the machine Z position (not world position).

If the camera is not mounted on the Z axis, don't change height when teaching lower and upper scaling radius (both radii must be same) on same picture position.

#### 4. Adjustment of the camera offset
Now a separate coordinate system (G59) will be used to switch between tool and camera.  
- Switch to 'Tool coord.'  
- Set a marker with the tool on workpiece and zero the coordinate system (zero X and Y axis)   
- Move marker below cross hairs and click on "Teach Offset - Teach camera offset" 
- Switch to 'Cam coord.'
- Now the XY position can be switched between camera and tool position using the buttons 'Tool coord.' and 'Cam coord.'.

