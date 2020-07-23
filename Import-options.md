# Import options
   
#### Note: some settings will change the expected result a lot, these settings are marked with a yellow background when activated.  
  
[Format related](#format-related-options)   
[General options](#general-options)   
[Path modifications](#path-modifications)  
[Clipping](#Clipping)  
[Grouping and Tools](#grouping-and-tools)   
   

***

### Format related options  
<table width="100%"><tr><td>
<h3>Setup some graphic-format related options</h3>
</td></tr><tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/format_related.png" align="left" title="Format related options">  
</td></tr><tr><td><br>
<h4>SVG</h4>
<ul>
<li>'DPI setting' - the internal resolution of the drawings (inkscape uses 72 dpi in older version), 96 dpi is the actual CSS defined value.</li>
<li>'Try to resize graphic to an given value' - to avoid the need of later scaling to fill your drawing area.</li>
</ul>
<br> 
<h4>DXF</h4>
<ul>
<li>'Use color index +1' - the colors inside DXF are defined via a color-table (0=black, 1=red, 2=yellow, 3=green...), this index can be used to select tools.</li>
<li>'Handle white as black' - in LibreCAD the default drawing color is white - not so optimal for a plotter.</li>
</ul>
<br>
<h4>CSV Import </h4>
<ul>
<li>'Try automatic recognition' - a line at the end of the CSV-file will be analyzed for delimeter, amount of columns, resulting start line etc.</li>
</ul>
<br>
</td></tr></table>
  
[Top](#import-options)  
***  

### General Options
<table width="100%"><tr><td colspan="2">

<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/general_options.png" align="left" title="General options">  
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/general_options_general.png" align="left" title="General options">  
</td><td>
<h4>Graphics import general</h4>
<ul>
<li>'Target units' - import and 2D-view will be set to 'mm' or 'inch' ('inch' is not fully tested)</li>
<li>'Number of line segments' - as higher the number as less angular the curve will be</li>
<li>'Remove very short moves' - short moves can be eleminated to reduce code size and speed-up process time</li>
<li>'Distance to be assumed as equal' - little gaps in drawings will be closed and prevent unneeded pen-up/down</li>
<li>'Offset graphics to origin 0;0' - I found a lot of HPGL drawings with a huge offset, use this option to remove an offset during import</li>
<li>'Sort objects by shortest connections and merge', example:
'<a href="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/sort_off.png" target="_blank">unsorted</a>' '
<a href="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/sort_on.png" target="_blank">sorted</a>'
</li>
<li>'Avoid G2/3 commands' - some graphic objects will be converted to G2/G3 G-Code, this option will prevent G2/3 commands. Some other options automatically enable this option.</li>
</ul><br>
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/general_options_interpretation.png" align="left" title="General options">  
</td><td>

<h4>Path interpretation</h4>
<ul>
<li>'Process dashed line pattern' - breaks a line with pen-up/down commands in the given pattern (SVG, DXF)</li>
<li>'Translate pen width to Z value' - use a Z value other than 'Z-Height engrave', calculated from the pen width, used in the drawing (SVG, DXF)</li>
<li>'Process path nodes only' - Instead of lines, dots will be created at the start- and end-point of a line (or center of a circle)</li>
</ul><br>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/general_options_path.png" align="left" title="General options">  
</td><td>

<h4>Path repitition</h4>
The complete graphic can be repeated, e.g. when using a weak laser:
<ul>
<li>whole graphic by whole graphic</li>
<li>single path by single path</li>
</ul>

<h4>Flow control</h4>
To change pen or tool, a pause can be inserted before starting a new path.<br>

<h4>G-Code appearance</h4>
The resulting G-Code inside the editor can be folded.<br>

</td></tr></table>
  
[Top](#import-options)  
***  

### Path modifications
<table width="100%"><tr><td colspan="2">
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/path_modification.png" align="left" title="Path modifications">  
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/path_modification_drag.png" align="left" title="Drag knife">  
</td><td>
<h4><a href="https://github.com/svenhb/GRBL-Plotter/wiki/Drag-tool-compensation)">Drag tool compensation</a></h4>
Intended for use with a knife or brush, to compensate the axis offset of the tool.<br>
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/path_modification_tangential.png" align="left" title="Tangential axis">  
<br>
<a href="https://www.youtube.com/embed/uMFyTCK8Ggw" target="_blank"><img src="https://img.youtube.com/vi/uMFyTCK8Ggw/0.jpg" width="275"></a> Click to watch video
</td><td>

<h4>Tangential axis commands</h4>
Intended to use with a tangential knife - a knife which is attached to a vertical extra axis.<br>
With this option, all G-Code commands will be extended by a tangential axis command, which always points into the movement direction.<br>
<ul>
<li>Select the axis name to be used as G-Code command</li>
<li>'Swivel angle' defines when to lift the knife, adjust the angle and lower the knife - if the change in angle is too big.</li>
<li>'Correct start angle' - a single tangential axis command will be set before a straight line, if the change in angle is bigger than this value.</li>
<li>'Units per turn' - when using 'Z' as axis name, the feedrate for tangential axis is limited by the X and Y axis when together in motion. Using e.g. 3.6 units for a full turn, speeds up the tangential motion dramatically.</li>
<li>'Limit tool angle >=0°, < 360°' prevents the tool to exceed this angle-range (e.g. because the angle of rotation is limited by cables).</li>
</ul>

</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/path_modification_hatch.png" align="left" title="Hatch fill">  
</td><td>

<h4>Fill closed paths</h4>
A hatch fill can be applied to closed paths.
<ul>
<li>'Cross hatch' - create a scond line pattern, turned by 90°</li>
<li>'Line distance' - distance between the hatch lines</li>
<li>'Line angle' - angle of the hatch lines</li>
<li>'Change angle after each path' - after each filled object, the 'line angle' will change by this angle</li>
<li>'Inset fill from edges' - keep distance to the surrounding border</li>
</ul>
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/path_modification_overlap.png" align="left" title="Tangential axis">  
</td><td>

<h4>Closed path overlap</h4>
Intended to use with a laser-cutter.
The closed path will be repeated for the given length.
</td></tr></table>  

[Top](#import-options)  
*** 

### Clipping  
<table width="100%">
<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/clipping.png" align="left" title="Clipping">  
</td><td>

<h4>Clipping and Tiling</h4>
<ul>
<li>'Clipping / Tiling dimension' - set the size of the clipped graphic or tile</li>
<li>'Clip at lower left point' - select clipping and set the start point for clipping</li>
<li>'Convert graphics into tiles' - select tiling, to keep whole graphics information in several tiles</li>
<li>'Set origin of clipped tiles to 0;0' - if off, the whole graphic looks unchanged, but selected tiles will be highlighted</li>
<li>'G-Code before tile' - this code will be applied before the next tile-graphics information will be send. Some varaiable are available to control other axes:<br>
'#INDX' / '#INDY' - index of the following tile for X and Y axis<br>
'#OFFX' / '#OFFY' - offset of the following tile for X and Y axis in units<br>
</li>
</ul>
Note: Clipping and tiling enables 'Avoid G2/3 commands'. Tiling occupies the grouping option.
</td></tr></table>  

[Top](#import-options)  
***

### Grouping and Tools   
<table width="100%">
<tr><td colspan="2">
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/grouping.png" align="left" title="Grouping">  
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/grouping_group.png" align="left" title="Grouping">  
</td><td>
<h4>Grouping and sort</h4>
<ul>
<li>The graphic objects can be grouped by pen-color, pen-width or layer-name, e.g. to process them with different tools</li>
<li>The order of the groups can be sort by group-property (pen-color, pen-width, layer-name) or tool number (calculated from group-property), path-length or path-dimension</li>
Note: if 'Tiling' is selected, grouping is occupied by the tile information.
</ul>
</td></tr>

<tr><td>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/grouping_tool.png" align="left" title="Tool table">  
</td><td>
<h4>Tool table</h4>
With this option, following settings can be get from the tool table, instead from the setup-tab: XY-Feedrate, Spindle-speed (or Laser power), Z-axis settings (Z-Feedrate, Z-save, Z-engrave).<br>
See setup pages below and <b>note the 'from tool table' check boxes</b>.
</td></tr>

<tr><td colspan="2">
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/gcode_generation.png" align="left" title="G-Code generation"><br><br>
<img src="https://raw.githubusercontent.com/svenhb/GRBL-Plotter/master/doc/wiki_import/tool_table.png" align="left" title="Tool table">  
</td></tr>

</table>  

[Top](#import-options)  
***


