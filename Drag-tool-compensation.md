# Drag tool compensation  
To take account of the behavior of a brush, not to follow the gcode path exactly:  
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/DragToolBrush.jpg" title="Brush" height="100">    
A compensation is needed:  
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/DragToolCompensation.png" align="left" title="Compensation" height="300">  
* The yellow path shows the orginal graphics  
* The red lines shows the needed extension of the path to compensate the drag of the brush  
* The green lines shows the final path - drag tool compensated  
Depending on the swivel angle between two lines, the path will be shorten or an arc will be drawn.   



