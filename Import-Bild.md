# Ablauf für den Bildimport
Siehe auch Video unten...  

### Vorbereitung
* Gewünschtes Bild in IrfanView öffnen
* Farbtiefe auf 256 Farben reduzieren
* Palette "Stabilo_by_PN.pal" (Stabilo Fineliner Farben) in IrfanView importieren (/GRBL-Plotter/bin/Release/_misc/)
* Farbtiefe nochmals auf ein Minimum reduzieren (Anzahl der eindeutig unterscheidbaren Farben)
* Falls erforderlichn: Bildfarben über den "Show Paint dialog" anpassen
* Bild als png oder gif ohne! Transparenz speichern oder als BMP speichern

### Setup in GRBL-Plotter
* Öffne überarbeitetes Bild im GRBL-Plotter - 'Erzeuge GCode - Bild umwandeln'
* Wähle eine Farbe welche nicht als Stiftfarbe genutzt werden soll (z.B. Hintergrund) via 'Ausnahmen - Farbe': Klicke auf die entsprechende Farbe im Bild  
* Teste das Ergebnis mit verwendeten Palettenfarben via 'Ergebnis zeigen'
* Probiere die drei möglichen Farbbestimmungsmodi um anhand einer Bildfarbe die passende Palettenfarbe zu finden: 
* * 0: Abstand im RGB-Raum: Math.Sqrt((c1.R - c2.R) * (c1.R - c2.R) + (c1.G - c2.G) * (c1.G - c2.G) + (c1.B - c2.B)*(c1.B - c2.B)); }
* * 1: Abstand im Farbton (0°-360°) 
* * 2: Abstand im Farbton (0°-360°) + Farbsättigung + Helligkeit 
* Die passendste Palettenfarbe ersetzt die entsprechende Bildfarbe 

### Export GCode
Die Stifte werden nach GCodelänge in absteigender Folge sortiert  

[![Import an image](https://img.youtube.com/vi/E7_hsu7zYEw/0.jpg)](https://www.youtube.com/watch?v=E7_hsu7zYEw)