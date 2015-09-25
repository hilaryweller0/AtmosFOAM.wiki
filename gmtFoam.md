Uses [Generic Mapping Tools](http://gmt.soest.hawaii.edu/) to create postscript/PDF plots of OpenFOAM data.

* Plot cell/face data as heatmap: `[theta_diff rawValues -0.5 0.5 0.05 "$GMTU/colours/red_white_blue.cpt"]` where `-0.5 0.5` define the value bounds and `0.05` specifies the step
* Plot mesh: `[none mesh "black"]`
* Number cells and faces: `[none numbered 0]`