# Bildimport Vers. 1.2.1.    
Das größte Problem beim Bildimport ist die Farbzuordnung: jeder Bildfarbe muss eine begrenzte Anzahl von Werkzeugfarben (Stifte) zugeordnet werden, die sogenannte Farbquantisierung.  
Einige AForge Bildfilter wurden mit einer Echtzeit-Aktualisierung implementiert, um die Farbquantisierung zu verbessern.  
Um wellenförmige Kanten im horizontalen Zeichenmodus zu überdecken, kann eine umgebende Kontur gezeichnet werden.  
 
Hinweis: Wenn "Umrandung zeichnen" aktiviert ist, erfolgt die Bildverarbeitung intern mit einer bis zu 5x höheren Auflösung um eine glatte Kontur zu erzeugen, dies verlangsamt die Echtzeit-Aktualisierung.

Intern wird mit drei Bildspeichern gearbeitet:
* 'original' Bild, welches geladen wurde, bleibt unverändert - Halte den Knopf "Original" gedrückt um es zu sehen.
* 'adjusted' Bild zeigt das Ergebnis nach Anwendung der ausgewählten Filter auf das original Bild.
* 'result' Bild simuliert die Plotterausgabe, weißer Hintergrund zeigt Bereiche wo kein 'Werkzeug' verwendet wird - Halte den Knopf 'Vorschau' gedrückt um das ergebnis zu sehen.
  
  
#### Öffne eine Bild über den Dateidialog, drag & drop oder copy & paste.  
Das Beispielbild wurde per copy & paste von der Googlebildersuche nach "keith haring flying devil" importiert.  
<table><tr><td>
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImport2.png" title="Image Import" align="left" width="640"></td><td valign="top">    

#### Nach dem Laden des Bildes werden folgende Informationen angezeigt:  
* Anzahl der Farben im Originalbild  
  - Hinweis: JPG Bilder beinhalten normalerweise wesentlich mehr Farben als offensichtlich Erkennbar, wegen der Kompressionsartefakte.  
* Anzahl der verfügbaren Stifte (Number of pens = Anzahl der Werkzeuge / Farben in der Werkzeugliste)   
* Größe der Original und Ergebnisbilder  
</td></tr></table>
  
      
### Tab 1    
<table><tr><td valign="top" width="207px">
Es können vordefinierte Einstellungen für die Konvertierung verwendet werden:<br>
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab1.png" title="Image Import Tab 1" >  </td><td>
   
* Comic - wenige Farben   
  - Voreinstellung von Helligkeit, Kontrast und Gamma   
  - Reduzierung und Ersetzung der Farban auf Farben aus Werkzeugliste unter Verwendung von [AForge 'color quantiziser'](http://www.aforgenet.com/framework/docs/html/f5216194-b2d6-be30-929a-dd91706d1173.htm)   
    die Anzahl ergibt sich aus dem vorgegebenen Mindestvorkommen in %  
  - Setzte die Ausnahmefarbe auf weiß (ansonsten würde weißer Hintergrund durch die hellste Farbe in der Werkzeugliste ersetzt, z.B. 'apricot')    
  - Löschung einzelner Pixel  
  - Farbersetzungsmode 'Abstand im RGB Farbraum'   
  
* Grafik - viele Farben  
  - Anwendung des  [AForge 'Posterize'](http://www.aforgenet.com/framework/docs/html/e2047cea-f07d-6ded-acaa-1d71fbe8f5b3.htm) Filter 
  - Farbersetzungsmode 'Abstand in Farbwert, Helligkeit Sättigung' (HSV Farbraum)  
  
* Bild - dunkler Hintergrund  
  - Voreinstellung der Sättigung  
  - Anwendung der [AForge 'channel filtering'](http://www.aforgenet.com/framework/docs/html/e053df99-306d-1bbe-52ec-44f327fe789b.htm) um dunklen Hintergrund auf schwarz zu setzen   
  - Setzte die Ausnahmefarbe auf schwarz  
  - Abwählen der "Umrandung zeichnen" Option um Zeit zu sparen    
  
* Kontur
  - Setze Graustufenmpode  
  - Anwendung des [AForge 'Edge filter'](http://www.aforgenet.com/framework/docs/html/84de24c4-699d-6469-4948-c617c9338554.htm)  
  - Setze modifiziertes Bild als neues Originalbild  
  - Invertierung des Bildes  
  - Max. Farbanzahl = 2  
  </td></tr></table>

### Tab 2    
<table><tr><td width="422px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab2.png" title="Image Import Tab 2" ></td><td valign="top">
Einstellung der Bildgröße und Auflösung (= Stiftbreite).    
</td></tr></table>
   
### Tab 3   
<table><tr><td width="222px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab3.png" title="Image Import Tab 3" ></td><td valign="top">
Anwendung verschiedener Filter.      
</td></tr></table>
   
### Tab 4   
<table><tr><td width="422px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab4.png" title="Image Import Tab 4" ></td><td valign="top">
Einstellung zur finalen Farbersetzung (Farbquantisierung) und Abwählen von Farben (= Werkzeugen).  
</td></tr></table>
  
  
### Tab 5    
<table><tr><td width="422px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab5.png" title="Image Import Tab 5"  ></td><td valign="top">
Abschließend können die GCode Parameter für die Umwandlung gesetzt werden. <br>   
Hinweis: bei Verwendung von "Umrandung zeichnen" wird intern mit einer bis zu 5x höheren Auflösung gearbeitet um eine glatte Kontur zu erreichen. Dies bremst die Echtzeit-Aktualisierung.   
</td></tr></table>

 
### Beispiele   
(erstes Bild, 'Comic' Voreinstellung, Abwahl von gelb und rot, Bildbreite = 100, Auflösung = 1):  
<table><tr><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult4.png" title="Image Import Tab 2" height="200" ></td><td width="250px">    
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult5.png" title="Image Import Tab 2" height="200"></td><td valign="top">
Horizontal   </td></tr></table>  

<table><tr><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult1.png" title="Image Import Tab 2" height="200">   </td><td width="250px">     
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult2.png" title="Image Import Tab 2" height="200" >  </td><td width="250px">      
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult3.png" title="Image Import Tab 2" height="200" ></td><td>    
Horizontal mit Umrandung <br><br>
Nur Umrandung    </td></tr></table>  

<table><tr><td width="250px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult4.png" title="Image Import Tab 2" height="200" ></td><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult6.png" title="Image Import Tab 2" height="200" ></td><td>
Diagonal</td></tr></table>  
