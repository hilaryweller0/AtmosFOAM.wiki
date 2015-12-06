Uses [Generic Mapping Tools](http://gmt.soest.hawaii.edu/) to create postscript/PDF plots of OpenFOAM data.

* Plot cell/face data as heatmap: `[theta_diff rawValues -0.5 0.5 0.05 "$GMTU/colours/red_white_blue.cpt"]` where `-0.5 0.5` define the value bounds and `0.05` specifies the step
* Plot contours: `[T contours -0.5 0.5 0.1 "black"]`
* Plot vectors: `[Uf_diff vectors 100 1 "gray"]` where `100` is the magnitude rescaling and `1` is the skip (to plot, for example, every n'th vector encountered when iterating over the mesh)
* Plot mesh: `[none mesh "black"]`
* Number cells and faces: `[none numbered 0]`

Global tweaks
* `plotZeroValuePolys [true|false]` -- defaults to `true`.  When set to `false`, rawValue plots do not plot polygons with a value of (or very close to) zero, to speed up plotting.
* Added functionality for plotting data from cylindrical meshes using cylindrical polar coordinates (to avoid having to use periodic boundary conditions)