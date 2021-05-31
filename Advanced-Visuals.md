Mini404 now supports advanced visuals much like its cousin MK404. Features include:

* 2D quick dashboard giving an overview of motor positions and sensor states. (`-append gfx-2d`)
* 3D "Lite" view showing a minimal set of 3D models for low-power systems. (`-append gfx-lite`)
* 3D "Full" view showing the full 3D model of the selected printer. (`-append gfx-full`)

3D views are capable of print visualizations using similar arguments as MK404 in the `-append` command line:

* `colour-extrusion` - Colours the extrusion by its width. 
* `extrusion=[option]` where `[option]` is one of the following (Case sensitive):
  * `Line` - Simple lines for extrusions. (Default if not specified) 
  * `Quad_Avg` - Averaged quadrilaterals, where co-linear segments are joined into a single "flat" rectangle. 
  * `Quad_HR` - High-resolution quadrilateral where each individual E-tick results in a small rectangle being drawn.
  * `Tube_Avg` - Averaged "tube" where co-linear segments are merged to form a single rectangular prism with height as well as width.
  * `Tube_HR` - High-resolution version of Tube. (VERY triangle-intensive. It's recommended you minimize the 3d graphics window until the print is complete)

**NOTE**

To use these features the `./configure` script _must_ detect OpenGL capabilities, and you will additionally need to install `glew` and `freeglut` development packages. 

If your system does not detect OpenGL support, use `./configure --enable-opengl` to see which packages are required by QEMU in addition to the above that are directly needed by Mini404. 