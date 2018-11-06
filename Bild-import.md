# Bildimport Vers. 1.2.1.    
Das größte Problem beim Bildimport ist die Farbzuordnung: jeder Bildfarbe muss eine begrenzte Anzahl von Werkzeugfarben (Stift) zugewiesen werden, die sogenannte Farbquantisierung.
Einige AForge Bildfilter wurden mit einer Echtzeit-Aktualisierung implementiert, um die Farbquantisierung zu verbessern.
Um wellenförmige Kanten im horizontalen Zeichenmodus zu überdecken, kann eine umgebende Kontur gezeichnet werden. Hinweis: Wenn "Aussenkontur" aktiviert ist, erfolgt die Bildverarbeitung intern mit einer bis zu 5x höheren Auflösung um eine glatte Kontur zu erzeugen, dies verlangsamt das Echtzeit-Aktualisierung.

Intern wird mit drei Bildspeichern gearbeitet
Internally the color processing works with three images:
* 'original' image from loading, stays untouched - Keep the button "Original" pressed to check image.
* 'adjusted' image shows the result after applying all filters to the original image.
* 'result' image simulates the plotter output, white background shows areas where no tool will be applied - Keep the button "Preview" pressed to check result.
  
  
#### Open Image via file dialog, drag & drop or copy & paste.  
Example picture was copied & pasted from google picture search result "keith haring flying devil".  
<table><tr><td>
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImport2.png" title="Image Import" align="left" width="640"></td><td valign="top">    

#### After loading an image, the first tab shows some information:  
* amount of colors (original image)  
  - Note: JPG images usually have many more colors than obviously visible, due to compression artifacts  
* Number of pens (= amount of tools/colors in tool table)   
* Size of original and result image  
</td></tr></table>
  
      
### Tab 1    
<table><tr><td valign="top" width="207px">
Use predefined settings to convert image:<br>
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab1.png" title="Image Import Tab 1" >  </td><td>
   
* Comic - few colors   
  - preset brightness, contrast, gamma   
  - reduce amount of colors to amount of tool-colors using [AForge 'color quantiziser'](http://www.aforgenet.com/framework/docs/html/f5216194-b2d6-be30-929a-dd91706d1173.htm)   
    which exceeds the setted occurence in %  
  - set exception color to white (otherwise white background would be replaced by brightest color in tool-table - e.g. 'apricot')    
  - remove isolated pixels  
  - finally use color replacing 'Distance in RGB space'   
  
* Graphic - many colors  
  - apply [AForge 'Posterize'](http://www.aforgenet.com/framework/docs/html/e2047cea-f07d-6ded-acaa-1d71fbe8f5b3.htm) filter 
  - finally use color replacing 'Distance in color hue, saturation and brightness' (HSV color range)  
  
* Image - dark background  
  - set saturation  
  - apply [AForge 'channel filtering'](http://www.aforgenet.com/framework/docs/html/e053df99-306d-1bbe-52ec-44f327fe789b.htm) to set dark areas to black  
  - set exception color to black  
  - uncheck "Draw outline" to save processing time  
  
* Contour
  - set grayscale mode  
  - apply [AForge 'Edge filter'](http://www.aforgenet.com/framework/docs/html/84de24c4-699d-6469-4948-c617c9338554.htm)  
  - set adjusted image to new original image  
  - invert image  
  - set max. colors to two  
  
Or do manual settings on the corresponding tabs  
</td></tr></table>

### Tab 2    
<table><tr><td width="422px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab2.png" title="Image Import Tab 2" ></td><td valign="top">
Set the dimension and resolution (= pen width) of the result image.    
</td></tr></table>
   
### Tab 3   
<table><tr><td width="222px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab3.png" title="Image Import Tab 3" ></td><td valign="top">
Apply some filters.      
</td></tr></table>
   
### Tab 4   
<table><tr><td width="422px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab4.png" title="Image Import Tab 4" ></td><td valign="top">
Set final color quantization and deselect colors (= tools) if not needed.  
</td></tr></table>
  
  
### Tab 5    
<table><tr><td width="422px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportTab5.png" title="Image Import Tab 5"  ></td><td valign="top">
Finally check gcode parameters for conversion. <br>   
Note: using "Draw outline" causes image processing with up to 5x higher resolution to get smooth outline path. This will slow down the realtime update.
</td></tr></table>

 
### Examples   
(first image, 'Comic' preset and deselected colors yellow and red, Output width = 100, resolution = 1):  
<table><tr><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult4.png" title="Image Import Tab 2" height="200" ></td><td width="250px">    
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult5.png" title="Image Import Tab 2" height="200"></td><td valign="top">
horizontal   </td></tr></table>  

<table><tr><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult1.png" title="Image Import Tab 2" height="200">   </td><td width="250px">     
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult2.png" title="Image Import Tab 2" height="200" >  </td><td width="250px">      
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult3.png" title="Image Import Tab 2" height="200" ></td><td>    
horizontal with outline <br><br>
outline only    </td></tr></table>  

<table><tr><td width="250px">
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult4.png" title="Image Import Tab 2" height="200" ></td><td width="250px"> 
<img src="https://github.com/svenhb/GRBL-Plotter/blob/master/doc/ImageImport/ImageImportResult6.png" title="Image Import Tab 2" height="200" ></td><td>
diagonal</td></tr></table>  
