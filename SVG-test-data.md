#Test data for SVG Import
Just drag and drop links to GRBL-Plotter GUI to check Import function (doesn't work with IE but with Chrome).

Following SVG elements were implemented after evaluating a lot of different SVG files, e.g. from [openclipart.org](https://openclipart.org), and generating SVG code with Inkscape.  

###Basic shapes (check [W3C SVG shapes description](http://www.w3.org/TR/SVG/shapes.html))
[Test the ‘circle’ element](http://www.w3.org/TR/SVG/images/shapes/circle01.svg)  
[Test the ‘line’ element](http://www.w3.org/TR/SVG/images/shapes/line01.svg)  

###Path elements (check [W3C SVG path description](http://www.w3.org/TR/SVG/paths.html))
[Test cubic Bézier commands](http://www.w3.org/TR/SVG/images/paths/cubic01.svg)  
[Test quadratic Bézier curve commands](http://www.w3.org/TR/SVG/images/paths/quad01.svg)  
[Test elliptical arc curve commands](http://www.w3.org/TR/SVG/images/paths/arcs01.svg)  
[Test Transformation](http://www.w3.org/TR/SVG/images/coords/Nested.svg)  

###Difficult data
High amount of path data (generates 48500 GCode lines):  
Site: [https://openclipart.org/detail/231300/silhouette-flourish-design-14](https://openclipart.org/detail/231300/silhouette-flourish-design-14)  
Data: [Silhouette-Flourish-Design-14.svg](https://openclipart.org/download/231300/Silhouette-Flourish-Design-14.svg)  
Such kind of files were the reason to switch from string-variable to StringBuilder-object inside the SVGToGCode class, which drops the conversion time from minutes to seconds.