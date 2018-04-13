### Platinen bohren (neu in 1.1.5.0)
Modifizierung des GCodes, für das Bohren von geätzten Platinen, in Offset, Drehung und Skalierung.  
Die Kamera muss bereits eingestellt sein, bevor die folgenden Schritte zum erwünschten Erfolg führen.  
Die folgenden Bilder zeigen einen Layout-Ausdruck und keine geätzte Platine.  
  
#### Beschreibung
Im GCode werden nacheinander zwei Passmarken ausgewählt (sie sollten möglichst weit voneinander entfernt sein) und Positionen im Kamerabild zugeordnet. Mit dieser Zuordnung wird der GCode gedreht und skaliert um Code und Kamerabild übereinander zu legen.  
Für eine automatische Erkennung von Passmarken müssen diese rund oder rechteckig sein - ohne wegführende Leiterbahnen.  
  
#### 1. Bohrdatei laden (z.B. RS485_smd1.drd)
Lade die Datei z.B. via 'Drag & Drop'    
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_1.png )  
Entferne vorhandenen Offset, markiere die erste Passmarke durch anklicken in der 2D Ansicht   
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_2.png )  

#### 2. Öffne das Kamera Fenster
Wechsle zu Kamera Koordinaten 'Cam coord.', schalte 'Formerkennung' ein, wenn gewünscht. Benutze andere Filter (Parameter set) wenn die Formerkennung nicht gut ist.  
Benutzte das Mausrad zum Zoomen, drücke die Leertaste um die 2D Ansicht auszublenden und die Zentrierung besser zu beurteilen.  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_3.png )  
  
Drücke die rechte Maustaste, wähle 'Setze aktuelle Pos. als Markerpos.' um den entsprechenden Offset auf das Kamera Koordinaten system anzuwenden.  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_4.png )  
  
Zweite Passmarke in der 2D Ansicht des Hauptfensters auswählen.  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_5.png )  
  
Fahre zur zweiten Passmarke und zentriere die Markierung.  
Drücke die rechte Maustaste, wähle 'Winkel und Skalierung ausgleichen' um den GCode entsprechend zu drehen und zu skalieren.  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_6.png )  
    
Jetzt ist der GCode an das Werkstück angepasst.  
### ACHTUNG! Vor dem Start das Koordinatensystem wieder auf G54 setzen ('Tool coord.')  
![Select video source](https://github.com/svenhb/GRBL-Plotter/blob/master/doc/PCB_drill/PCB_drill_7.png )  
