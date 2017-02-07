The camera needs to be mounted close to the tool - adjustable. 
Either connected to the Z axis, 
Entweder direkt an der Z-Achse, wie bei meinem Plotter  
![Justierbare Kamera](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_fix_de.png)  
or independent from the Z axis. 


For the next steps it is recommended to machine a horizontal marker for camera rotation and a small marker at position 0;0 to calculate the offset - using the tool.


### Setup of the camera  
####1. Selecting the video source 
![Auswahl der Videoquelle](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_video_de.png)

####2. Setup of the camera rotation
Just change the rotation angle until the picture is exactly horizontally aligned. The horizontal marker-line should be parallel to the cross hairs.  
![Ausrichtung](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_rotate_de.png) 
![Ausrichtung](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_rotate2_de.png)  

If the camera is mounted to the Z axis, it must be aligned in that way, that the center of the picture doesn't move if the Z position is changed. 
This can be done is this way: 
a) move Z axis to lowest point, move marker to center of cross hairs (XY position)  
b) move Z axis to highest point, tilt camera on it's fixture until marker is in center of cross hairs  
Repeat steps a) and b) until desired accuracy is reached.  

Außerdem muss ein Homing durchgeführt werden, da die Skalierung abhängig von den Maschinenkoordinaten gespeichert wird.
Das Werkstück muss nun mit Markierungen bekannter Größe versehen werden um die Grafik darauf zu skalieren. In
diesem Beispiel sind es zwei Kreise mit r=5mm und r=15mm.
####3. Einstellung der Z-Abhängigen Vergrößerung  
3.1 Kamera zum tiefsten Punkt fahren und "Setze Skalierung untere Position" anklicken, nun die in "Skalierungsradius unten" angegebene Entfernung (also den Kreis mit r=5) im Bild markieren 
![Skalierung unten](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_scale_bot_de.png)

3.2 Kamera zum höchsten Punkt fahren und "Setze Skalierung obere Position" anklicken, nun die in "Skalierungsradius oben" angegebene Entfernung (also den Kreis mit r=15) im Bild markieren 
![Skalierung oben](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/cam_setup_scale_top_de.png)  
Nun wird die Skalierung abhängig von der Maschinen-Z-Position (nicht 'Welt' Z-Position) berechnet.

Ist die Kamera nicht mit der Z-Achse verbunden, so darf die Höhe nicht verfahren werden, für "Skalierungsradius unten" und "Skalierungsradius oben" müssen die gleichen Werte angeben werden und im Bild muss die gleiche Position angeklickt werden für "Setze Skalierung obere und untere Position".

####4. Einstellung des Kameraoffsets
Setze mit dem Werkzeug eine Markierung und nulle das Koordinatensystem  
Fahre die Markierung in das Fadenkreuz der Kamera und klicke auf 'Bild Offset - Kameraoffset setzen' 
Nun kann mit den Knöpfen 'Tool -> Cam' und 'Cam -> Tool' zwischen Werkzeug und Kameraposition hin und her gefahren werden.

