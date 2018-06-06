# Höhenprofil scannen  
### Aufnahme des Höhenprofils eines Werkstücks   
* Es muss ein Messtaster an die CNC Maschine gebaut werden, welcher den "Probe" Pin von grbl triggert (A5 beim Arduino) wenn die Oberfläche des Werkstücks berührt wird.
Ein NO (normally open) Taster, verbunden mit Masse und A5, wird benötigt. (Oder wenn ein NC (normally closed) Taster verwendet wird, ändere Setting $6=1).  
**Achtung:** wenn der Messtaster auslöst benötigt die Z Achse noch etwas Zeit und Weg um abzubremsen und anzuhalten, das kann mechanischen Stress am Messtaster verursachen (je nach Befestigung).  
Z Position an welcher der Messtaster ausgelöst hat -13.654: ![Z triggered](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/z_trigger.jpg)   
Z Position nach Stop -13.794:![Z stop](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/z_halt.jpg)   

* Die max. Geschwindikeiten $110, $111, $112 sollten nicht zu groß sein um Schrittverluste zu vermeiden  
* Ein Homing der Maschine wird empfohlen   
* Es muss der nötige Fahrweg der Z Achse nach unten ermittelt werden. 
Manuelles Probing kann mit dem Befehl "G38.3 Z-5 F200" (probe toward workpiece, stop on contact) gestartet werden, mit Z-5 als max. Fahrweg nach unten von 5 Units (mm) und einer Geschwindigkeit von 200. Wenn der Messtaster nicht auslöst bis Z=-5 eine Tiefe von -5 wird angenommen.   
Mit dem manuell ausgeführten Probing kann auch der Unterschied zwischen der Z Position wenn der Messtaster auslöst (siehe Meldung im COM Fenster) und der Stop Position überprüft werden (siehe Position im Hauptfenster).   
* Setup und starte das Scannen des Höhenprofils  
### Der Messtaster
Beispiele selbstgebauter Messtaster:  
![probes](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/probes.jpg)   
1 mit Mikroschalter, 2, 3 mit Nadel, 4, 5 aus Messing    

### Setup des Höhenprofilscanns
* Öffne das Fenster via [Maschine - Höhenprofil aufnehmen].   
![Surface scan](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan1.jpg)  
* Setze die zu scannende Fläche über den unteren-linken und oberen-rechten Eckpunkt oder den unteren-linken Eckpunkt und die Kantenlängen.  
* Setze "Grid size X and Y", der Abstand zwischen zwei Abtastpunkten in Units (mm)  
* Setze "Max. Tiefe", die max. Tiefe für das Probing bevor abgebrochen wird  
* Setze "Sichere Höhe" über dem Werkstück. Achtung: je geringer der Fahrweg der Z Achse ist, desto schneller wird das Oberflächenprofil aufgenommen.  
* Finally set "Probing speed Z" the speed of the downwards movement. The upwards speed is defined by the $112 setup, because "G0" is used.  
* Be sure the probe is above the work piece and Z coordinate is set to zero  
* Start the surface scan via "Generate Height Map"  

### During the surface scan
* The main window shows the scan grid in yellow  
* The depth will be measured from the lower-left to the upper-right point, line by line, raster-point by raster-point.  
* Because the final depth-range is not known during the surface scan the result picture looks strange at the beginning.   
* If the probe-switch is still triggered when the next probing started, an error occurs and the scan will be aborted.  
**Alarm 4** "Probe fail. The probe is not in the expected initial state before starting probe cycle, where G38.2 and G38.3 is not triggered and G38.4 and G38.5 is triggered."  
**Error 9** "G-code locked out during alarm or jog state" - because there are still commands in the queue.    
### After the surface scan
* After finishing the surface scan, the picture will be updated with the correct color-range and interpolated values (steps will be smoothed)  
* The offset to the max. measured Z value can be reomved from all measure points via "set max. value = 0"   
* The generated height map can be applied to an already loaded GCode. 
Be sure height map is greater than GCode object!  
All circles (G2, G3) will be converted to tiny line-segments 
All G1 movements will be converted to tiny line-segments 
The interpolated Z-value from the height map will be applied to each line-segment  
**Note:** any line-segment outside the height map area will be set to Zmax of the height map (lowest depth).

<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan9.jpg" height="220"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan4.jpg" height="220"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan5.jpg" height="220">   
  
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan3.jpg"> 
   
### Export des Höhenprofils als X3D Model
Für ein Raster von 181 * 181 = 32761 Punkten in 0,1 mm Abstand wurden fast 9 Stunden benötigt.   
Vor dem X3D Export wurde die max. Z-Tiefe beschnitten und die Z Achse mit dem Faktor 100 gestreckt.   
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan11.jpg" height="180">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan10.jpg" height="180">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/surface_scan/surface_scan12.jpg" height="180">   