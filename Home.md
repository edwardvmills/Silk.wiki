## Silk's basic work flows are as follows:  
**1 - a few sketches of your choosing provide control over the main surfaces of a design.**
* Sketch(es) > Control Polygon  
* Control Polygon > Cubic Curve  
* 3 or 4 Control Polygons > Control Grid  
* Control Grid > Cubic Surface 

![Bezier main surface modeling](https://github.com/edwardvmills/NURBSlib_EVM/blob/master/development_FC_models/parametric/FreeCAD%200.17.9528/Bezier%20Primary%20Surfaces%20By%20Master%20Layout%20Sketch.gif?raw=true)  

  
**2 - subdivide the main surfaces and blend the corners**
* Cubic Curve > Points On Curve > Curve Segment Control Polygon  
* Various methods blend Control Polygons and Control Grids Segments

![Blending the Main Surfaces](https://github.com/edwardvmills/NURBSlib_EVM/blob/master/development_FC_models/parametric/FreeCAD%200.17.9528/Bezier%20primary%20Surface%20Volume%2066-07.bmp.png?raw=true)  
The model above shows the blending of a corner where three surfaces meet. A large 'radius' blends the top to the front surface, but the top-to-left and left-to-front surfaces have a small blend 'radius'. This model is G2 smooth or better along 95% of its seams (by seam length, approximately). The current technique does have some flaws, but they are fairly well understood and there is a clear plan to fix them. 

For a detailed summary of what is implemented and planned, please see the [development plan](https://github.com/edwardvmills/Silk/wiki/Development-Path)